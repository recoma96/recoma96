<div align="center">
  <img src="profile.png" alt="profile" height="100px" />
</div>


# 👋Introduction
* Python 기반의 백엔드 개발을 주로 해왔으나. 다른 분야에 대한 학습도 좋아합니다.<br>
* 어떤 것이든 좋지만, 취미와 관심있는 것들을 위주로 개발하는걸 좋아합니다<br>

# 📓Carear
* ScalarData | Python Backend Developer | 2022.09.19 ~ 2026.04.30 | 3 years 7 months
* Archisketch | Python Developer (Intern) | 2020.09.01 ~ 2020.12.31 | 4 months


# 🛠Tech Stacks
* **Core**: **Python**, Django, MySQL, Redis, Celery, AWS(EC2, RDB, Lambda, etc...), Docker
* **Expanding**: **FastAPI**, **Typescript**, PostgreSQL, React(Web, Native), NextJS


# 🚧Projects

## 🥾 [WalkRoadMap](https://github.com/walkroadmap)

* 등산 및 트레킹을 포함한 도보여행 관련 도메인을 위주로 진행하는 프로젝트
* 여행 명소와 등산·트레킹 등 도보 코스 데이터를 수집하고, 수집한 데이터를 기반으로 웹/앱 서비스를 개발 및 제공을 목표

### TrailNote

> 등산 코스를 구간별 난이도, 지도 경로, 고도 그래프로 정리해 하이킹 및 트레킹을 하기 전에 코스를 한눈에 파악할 수 있게 하는 코스 가이드 웹 서비스

* **진행 상태**
  * ⏳ 진행 중
  * _웹(프론트엔드) 우선 런칭 및 추가 개발과 유지보수 진행중_
  * _백엔드 개발 진행 중_
* **특징**
  * 코스를 구간 단위로 나눠 구간마다 난이도, 소요 시간, 고도 변화를 보여 주고, 네이버 지도 위에 경로와 주요 장소(폭포, 사찰, 해변 등)를 표시.
  * 코스 데이터를 빌드할 때 정적 페이지로 생성(SSG)해서, 방문할 때 API를 호출하지 않아 빠르게 로딩 될 수 있게 구현
  * 카카오톡 공유, 네이버 지도 길찾기 연동, 다크모드를 지원해 모바일에서 코스를 공유하고 찾아가기 편하게 구성
* **기술 스택**
  * Frontend:  Next.js/React · TypeScript · Naver Maps API · Kakao SDK
  * Backend(예정): Next.js(동일) · PostgreSQL(Supabase)
  * Infra: Vercel · GitHub Actions, AWS S3
* **Repo**
  * https://github.com/walkroadmap/trailnote
* **웹사이트(예시)**
  * https://trailnote-xi.vercel.app/courses/juwangsan-joobong


### Data Management API

> 서비스에 쓰일 명소(장소)와 코스 트랙, 그리고 이에 딸린 부가 정보를 수집하고 관리하는 서버리스 관리자 API로, 별도 DB 서버 없이 적은 운영 비용으로 데이터를 안정적으로 쌓는 것이 목표

* **진행 상태**
  * ⏳ 진행 중
* **특징**
  * 파일 기반 저장소의 동시 쓰기 충돌을 막기 위해, 쓰기 요청은 SQS FIFO 큐를 거쳐 단일 worker가 순차 처리
  * DB 트랜잭션 없이도 여러 테이블을 한 번에 반영하기 위해, 데이터는 S3에 GeoParquet 파일로 새로 쓰고 manifest.json 갱신을 커밋 지점으로 삼아 원자적으로 반영
  * Lambda별 독립 배포와 공통 규칙 유지를 위해, uv workspace 모노레포에서 Lambda마다 컨테이너 이미지로 배포하고 입력 검증·응답 형식·로깅은 공통 모듈로 통일
* **기술 스택**
  * AWS: Lambda(Container), API Gateway, Congnito, SQS(FIFO), S3, ECR
  * Data: Parquet
  * Language: Python(3.14)
* **Repo**
  * https://github.com/walkroadmap/data-management-api

## 📈MyStocks

투자 데이터를 수집·적재하고 수익률을 웹페이지로 시각화

> 토스증권 계좌의 보유 종목·수익률·매수/매도 내역을 주기적으로 수집해 S3에 적재하는 개인 프로젝트 MyStocks의 데이터 수집·배치 인프라

* **진행 상태**
  * 🌇 운영 종료 준비중
  * 종료 사유
    * WalkRoadMap 프로젝트에 집중
    * 주삭 투자에 생각보다 시간을 많이 소비하고 있다고 판단하여 자수추종외 나머지 종목 정리
  * 일정
    * 런칭: 2026.08.13
    * 종료 준비 및 포트폴리오 작성: 2026.12.01 ~ 2026.12.02
    * 종료: 2026.12.03
* **특징**
  * 토스증권 OpenAPI를 호출해 보유 종목, 수익률, 비교군(VOO/QQQ) 시세, 체결 내역 수집
  * S3 + Parquet 데이터 인프라 구축, DuckDB로 SQL 가공 후 view JSON 생성
  * CloudFront + WAF IP Set으로 개인 투자 정보 접근 통제
  * Lightsail + crontab 기반 정기 배치, 월 약 $7 수준으로 운영
* **기술 스택**
  * Python · DuckDB · AWS(S3, CloudFront, WAF, Lightsail)
* **Repo**
  * 📊 Data Collector: https://github.com/recoma96/mystocks-data-collector
  * 🌐 Web Dashboard: https://github.com/recoma96/mystocks
