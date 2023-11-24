## Docker를 활용한 배포
### 좋았던 점
- 왜? 라는 부분을 알 수 있었다.
- 기존의 불편함을 해소할 수 있었다.
- https://musicspot.notion.site/f35cfea3e6bf454398dc612a892e5c0a?v=c1d8f43a0f9b4468aca81ac45d770e95&p=6a845439466f431ea4281fc09d938648&pm=s
### 아쉬운 점
- github action을 사용하지 못해 완전 자동화는 수행하지 못했다.
- 그래서 아직 server에 직접 접근을 해야하는 상황이 발생
### 향후 목표
- github 액션을 사용해서 완전 자동화를 시도한다.

## TDD
### 좋았던 점
- 테스트 코드를 작성해야했다.
- 플로우를 먼저 작성할 수 있어 모듈화를 더 잘할 수 있었다.
### 아쉬운 점
- Mocking을 사용하지 못해 유닛 테스트 시 데이터베이스를 연결해야 사용할 수 있었다.
- 유닛 테스트의 의미가 없어짐
- 테스트 코드를 무조건 작성해야 함

## Object Storage
- 계정에서 토큰을 발급받고 이에 접근하는데 등록되지 않는 토큰이라고 접근이 안 됐음
- 서브 계정의 토큰을 발급받아서 접근해야함
![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/82d8c5d9-6e90-4f39-af53-671248a09812/ba931782-c2c0-4ba5-aede-db712c65434d/Untitled.png)