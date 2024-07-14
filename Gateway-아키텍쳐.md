# Gateway 부분 아키텍쳐

Gateway 쪽에서는 모든 마이크로 서비스로서의 진입점을 담당하고 있습니다.

주요 기능은 다음과 같습니다.

1. 사용량 제한 기능
2. 사용량 모니터링
3. 사용량 기반 비용 집계 기능

아래는 어떠한 방식으로 사용량 로그를 처리하는지를 나타냅니다.

<img width="993" alt="image" src="https://github.com/user-attachments/assets/6598fdf2-41f6-4ee1-8dd3-c4244449d84c">