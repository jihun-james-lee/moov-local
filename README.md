# MOOV 무인차 플랫폼 앱 프로토타입

고령자와 이동약자를 포함한 사용자가 택시·렌트·나들이·AI 말동무 기능을 하나의 모바일 화면에서 경험할 수 있도록 만든 팀 프로젝트입니다. 프론트엔드 프로토타입에서 출발해 지도, 인증, 추천, RAG, PostgreSQL 연동까지 확장했습니다.

## 주요 기능

- 택시·렌트 경로 탐색과 예상 요금 계산
- 네이버 지도 기반 장소 검색, 경유지 및 승차 위치 설정
- Google 로그인과 계정별 설정·설문·코스 저장
- 취향 설문과 규칙 기반 나들이 코스 추천
- Azure AI Search를 연결한 다중 페르소나 AI 말동무
- 관리자 상품 등록과 Blob Storage 이미지 연동

## 담당한 작업

- AI 말동무 페르소나·대화 기록·TTS·위기 감지 흐름 구현
- Azure AI Search 기반 RAG 연결과 검색 최소 점수 정책 적용
- 나들이 코스 DB 연동 및 지역·시간·취향 기반 추천 점수 계산
- 지도·Google 로그인·요금 기능 등 팀원별 기능 브랜치 통합과 병합 충돌 해결
- 계정 데이터 분리, 인증 정보 암호화 및 세션 저장 개선
- 통합본 실행 환경을 정리하고 Azure App Service에 배포

## 기술 구성

| 영역 | 기술 |
| --- | --- |
| Frontend | Next.js, React, JavaScript |
| Backend | FastAPI, Python |
| Data | PostgreSQL, pgvector, SQLite |
| Cloud & AI | Azure AI Search, Azure OpenAI, Azure Blob Storage, Azure App Service |
| Integration | Naver Maps API, Google OAuth |
| Collaboration | Git, 기능 브랜치 통합, 병합 충돌 해결 |

## 로컬 실행

Windows PowerShell 기준입니다.

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r backend/requirements.txt
cd front
npm install
npm run dev
```

브라우저에서 **http://localhost:3000**을 여세요. 전체 기능 실행에는 팀 내부 환경변수와 외부 서비스 자격 증명이 필요하며, 시연 계정 정보와 비밀값은 공개 저장소에 포함하지 않습니다.

상세 설정은 [로그인 설정](docs/google-login-setup.md), [코스 사진](docs/course-covers.md), [차량·요금 정책](docs/taxi-fare-policy.md), [설문·추천](docs/login-survey-setup.md)을 참고하세요.

## 프로젝트 성격

이 저장소는 실제 차량 관제·결제 서비스가 아닌 서비스 흐름 검증용 프로토타입입니다. 일부 기능은 예시 데이터 또는 외부 API 연결이 있어야 동작합니다.
