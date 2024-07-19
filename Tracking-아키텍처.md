## Tracking 부분 아키텍쳐


Tracking 쪽에서는 실제 사용자의 위치 정보를 저장하고, 해당 정보를 원하는 또 다른 사용자에게 제공해주는 기능을 담당합니다.

주요 기능은 다음과 같습니다.

- 사용자별 커스텀 토큰 제공
- 위치 정보 저장
- 위치 정보 제공

아래는 토큰이 이동하는 대략적인 구조를 나타냅니다.

![image](https://github.com/user-attachments/assets/91f73538-9ae7-4acc-a125-570819b60e1f)

성능 개선을 위한 Redis 도입과 최종 캐시 구조를 나타냅니다.

![image](https://github.com/user-attachments/assets/d5929f64-a357-4fa6-92fe-265f61ef530f)
