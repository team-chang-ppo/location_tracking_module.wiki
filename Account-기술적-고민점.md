# 멀티 모듈 구조 도입
이번 프로젝트에서 Account 서비스는 사용자와 관리자 기능을 포함하여 다양한 API와 배치 작업을 처리해야 했습니다. API와 Batch의 로직들을 단일 모듈에서 운영하면서 스파게티 코드, 의존성 덩어리, 설정 등 여러 가지 문제가 발생하였습니다. 이를 해결하기 위해 멀티 모듈 구조로 전환했습니다.

프로젝트를 멀티 모듈로 전환하여 API 서버와 Batch 서버를 분리했습니다. 이를 통해 기능 구현과 테스트 코드 작성이 편리해졌고, 리소스 관리 및 배포 과정에서도 수월해졌습니다. 초기에는 Common 폴더를 이용하여 공용 코드를 관리하려 했지만, 이는 유지보수를 더욱 어렵게 만드는 결과를 초래했습니다. 이에, [멀티모듈 설계 이야기 with Spring, Gradle](https://techblog.woowahan.com/2637) 및 [[Server] 멀티 모듈을 설계하는 관점과 고려사항 with Spring & Gradle](https://mangkyu.tistory.com/304)를 참고하여 각 모듈별로 명확한 역할과 책임을 정의함으로써 문제를 해결할 수 있었습니다.

아래는 프로젝트를 진행하며 구성한 멀티 모듈 구조입니다. 

<p align="center"><img src = "https://github.com/user-attachments/assets/846a7e87-3c61-4097-99cc-00cb1b60625d" width="500" height="350"></p>

# Meta 데이터베이스 분리
프로젝트에서 Spring Batch를 활용하면서 발생한 Domain Data와 Meta Data의 혼합 문제를 해결하기 위해 Meta 데이터베이스를 분리했습니다. 이 분리로 데이터베이스 가독성과 관리가 용이해졌으며, 각 서버의 데이터베이스 커넥션 풀 크기를 유연하게 조정할 수 있게 되었습니다.

# Batch에서 Update, Delete 페이징이 깨지는 문제 해결
프로젝트에서는 위치추적모듈의 결제 처리를 위한 Batch 작업 중 데이터 페이징 문제가 발생했습니다. 데이터를 10개 단위로 처리할 때, 페이징이 깨져 다음 데이터 처리가 올바르게 이루어지지 않는 현상이 발생했습니다. 이 문제를 해결하기 위해 다양한 ItemReader를 고려해보았습니다.
### 1. CustomRepositoryItemReader
처음으로 도입한 방법은 Read 동작을 항상 0페이지에서 시작하도록 설정한 CustomRepositoryItemReader였습니다. 이 방식은 매일 실행되는 회원 탈퇴 처리에는 유용했지만, 매월 실행되는 정기 결제 처리에는 문제가 있었습니다. 정기 결제 처리에서는 이미 처리된 데이터를 반복해서 읽어와 중복 결제가 발생할 수 있는 위험이 있었습니다.

### 2. CursorItemReader
다음으로, CursorItemReader 도입도 고려했습니다. 이는 데이터베이스 커서를 사용해 데이터를 연속적으로 읽어오는 방식으로, 한 번의 쿼리로 시작하여 세션을 유지하며 필요한 데이터를 순차적으로 가져올 수 있습니다. 하지만 CursorItemReader들은 몇 가지 문제점을 안고 있었습니다.
- HibernateCursorItemReader는 사용이 중단되었고, JpaCursorItemReader는 Iterator를 사용해 구현되었기 때문에 Out of Memory 문제를 유발할 수 있습니다.
- 결제 처리 시 회원 데이터를 읽어오는 과정에서 데이터베이스 커넥션을 지속적으로 유지하는 것은 비효율적입니다. 특히, 회원 수가 증가함에 따라 필요한 커넥션의 수도 늘어나게 되는데, 이는 시스템의 전반적인 성능에 부담을 줄 수 있습니다.
- 정기 결제 및 회원 탈퇴 기능에는 대용량 데이터 처리나 멀티 쓰레딩 요구가 없습니다. 이 때문에 성능을 중시하는 CursorItemReader의 도입은 과하다고 판단했습니다. 따라서, 저는 편의성을 우선시하는 접근 방식을 선택했습니다.

### 3. QuerydslItemReader
따라서 편의성을 고려하여, 이미 잘 구현된 JPA 기반의 NoOffset과 ZeroPaging 기능을 갖춘 ItemReader들을 사용하기로 했습니다. 프로젝트에는 이미 Querydsl이 적용되어 있어 향로님이 개발한 QuerydslItemReader를 선택하게 되었습니다.

- 정기 결제 : 정기 결제 처리를 위해 NoOffset 기반의 QuerydslNoOffsetPagingItemReader를 사용하여, 이전 조회 결과의 마지막 ID를 이용해 다음 결과부터 데이터를 읽는 방식을 도입했습니다. 이 방법은 데이터 반복 처리 문제를 해결하고, 결제 실패한 회원에 대해서만 업데이트를 수행할 수 있게 했습니다.

- 회원 탈퇴 : 회원 탈퇴 처리를 위해 ZeroPaging 기반의 QuerydslZeroPagingItemReader를 사용하여 항상 첫 페이지부터 데이터를 읽어와 처리했습니다. 이는 매일 실행되는 탈퇴 처리가 정확하게 이루어지도록 보장합니다.

# Batch를 위한 Quartz 스케줄링 및 Spring Cloud Data Flow 모니터링
현재 프로젝트에서는 사용자의 요청이 아닌, 서버 자체적으로 자동 결제가 필요한 상황이며, 집계 서버가 금액 정보를 수집하고 있습니다. 이러한 구조로 인해 자동 결제 과정에서 중복 결제가 발생할 가능성이 있었기 때문에, Batch Job의 성공 시 재시작이 되지 않는 기능을 이용하여 결제를 구현하였습니다.
이로 인해 Batch Server는 계속 작동 상태를 유지하며, 재결제 요청이 있을 경우 결제 Batch Job을 실행하게 되었습니다. 이러한 구조 때문에 Jenkins와 같은 일반적인 Batch 스케줄링 도구를 사용할 수 없었고, K8S 환경이 아니기 때문에 SCDF의 스케줄링 기능도 사용할 수 없었습니다.

따라서, Quartz를 사용해 스케줄링을 구성하였습니다. 또한 결제 작업을 수행하기 때문에 Batch 작업의 모니터링은 중요하다고 판단하여 Spring Cloud Data Flow를 도입하여 실행 결과를 모니터링했습니다. 이를 통해 중복 결제를 방지하고, 모든 결제 작업의 진행 상황을 모니터링할 수 있게 되었습니다.

아래는 Spring Cloud Data Flow를 통한 Batch 모니터링 결과입니다.

### 정기 결제 프로세스
<p align="center"><img src = "https://github.com/user-attachments/assets/6aa8febe-97fb-4355-889f-339aada784db" width="1000" height="230"></p>

### 회원 탈퇴 프로세스
<p align="center"><img src = "https://github.com/user-attachments/assets/25173130-2ce6-4fbb-baab-922653768da6" width="1000" height="230"></p>

### 결제의 실행 상태 
<p align="center"><img src = "https://github.com/user-attachments/assets/465db6d3-a467-4863-b82c-1552ac7d0382" width="1000" height="130"></p>


# 테스트 코드 작성
Account 서비스는 다른 서버들과 높은 의존성을 가지고 있어, 서비스적으로도 많은 연관성을 갖고 있습니다. 이러한 상황에서 테스트 코드를 작성하는 것은 필수적이라고 생각했습니다.

API 서버에서는 총 328개의 통합 테스트와 단위 테스트를 작성하여 모든 기능을 검증했습니다. 특히, 통합 테스트는 실제 서비스와 유사한 환경을 제공하기 위해 H2 데이터베이스를 사용하고, 외부 API와 통신하는 객체를 mocking 하는 것보다는 호출하는 행위의 검증을 위해 mockServer를 이용하여 외부 API 호출을 대체했습니다. 또한, mockServer 이외에는 최대한 mock을 사용하지 않고 테스트를 진행했습니다.

Batch 서버에서는 로컬 환경에서 테스트를 위해 배치 애플리케이션을 실행할 때마다 로컬 DB의 데이터를 원상태로 복구하고 다시 수행하는 작업을 반복해야 했습니다. 이러한 반복 작업을 줄이기 위해, 정기 결제 프로세스 3개, 회원 탈퇴 프로세스 2개, 결제의 실행 상태 1개 등 총 6개의 통합 테스트를 작성하여 배치 작업을 자동으로 검증할 수 있도록 했습니다.