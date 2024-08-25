## 구현 기능 🚀

### Step 구현

Step의 범위는 GET 요청 한 번의 데이터를 처리하고, 청크 지향 프로세싱을 사용

- [X] ItemReader 구현
  - [X] 종류별 부동산 데이터 API 호출 (아파트 매매; 아파트, 단독다가구, 연립다세대, 오피스텔 전월세)
  - [X] 부동산 Json 데이터 파싱 (Json to Dto)
- [X] ItemProcessor 구현
  - [X] Dto to Entity 변환
- [X] ItemWriter 구현
  - [X] Entity 저장 시 Chunk Size 만큼 트랜잭션

### Job 구현

Job의 범위는 1개의 법정동 코드이고 따라서 여러 Step으로 구성이 됨

- [X] 약 300개의 계약 연월에 해당하는 Step을 한 번에 처리
  - [X] '계약 연월'을 기준으로 나누는 파티셔너 구현
  - [X] 마스터 Step, 슬레이브 Step에 적용

### JobLauncher 구현

JobLauncher의 범위는 1개의 부동산 타입임. 법정동 개수인 439개의 Job을 실행 함

- [X] HTTP 쿼리 파라미터 생성 (법정동 코드, 계약 연월, 인증키)
  - [X] Job 실행 전 JobParameter에 쿼리 파라미터 주입
- [X] Job 실패 시 재실행 로직 구현
  - [X] 실패 이유 로깅
- [X] CommandLineRunner로 모든 부동산 타입에 대해 JobLauncher 실행

### API 구축

배치 모듈에서 저장한 부동산 데이터를 조회하는 API 구축. 이전 Spring MVC 프로젝트를 재활용

- [X] 조회 구현
  - [X] 부동산 검색 (search key, search value 사용)
  - [X] 부동산 상세정보 조회
- [X] API 명세서 (Springfox Swagger)
- [X] 퍼블릭 클라우드에 배포
  - [X] CI 구현 (Travis CI 사용)
  - [X] CD 구현 (Amazon CodeDeploy 사용)

### 스케쥴링

- [ ] 매월 1일 `00:00 KST`에 법정동 코드 갱신
- [ ] 매월 1일 `00:00 KST`에 이전 달 연월일에 대한 부동산 데이터 호출

## [월별 개발 기록 링크 🌱](https://github.com/dsadara/batch-estate-engine/wiki/Montly-Dev-Log-%F0%9F%8C%B1)

## 좌충우돌 서비스 개발기 🦧
서비스를 개발하면서 생긴 문제점과 해결책을 정리하였습니다.

1. [데이터 테이블 최적화](https://github.com/dsadara/batch-estate-engine/wiki/1.-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%84%A4%EA%B3%84)   

2. [데이터 마이그레이션](https://github.com/dsadara/batch-estate-engine/wiki/2.-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98)

3. [재실행 문제](https://github.com/dsadara/batch-estate-engine/wiki/3.-%EC%9E%AC%EC%8B%A4%ED%96%89-%EB%AC%B8%EC%A0%9C)