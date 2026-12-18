<img src="docs/images/banner.jpg" alt="AI 손글씨 교정 플랫폼 — 학습 효율성을 높이는 필기 혁명">

# 두둥실 — AI 손글씨 교정 플랫폼
**학습 효율성을 높이는 필기 혁명** · 2026 한이음 드림업 프로젝트

본 프로젝트는 사용자의 손글씨를 AI가 문자 단위로 검출·분석하여, 획순·모양·크기·기울기·자간 등을 **정량적으로 교정 피드백**하는 AI 손글씨 교정 플랫폼입니다.
시중 필기 인식 서비스가 "무엇을 썼는지(텍스트 인식)"에 집중하는 것과 달리, 본 시스템은 "**어떻게 썼는지(필기 품질)**"를 문자 단위로 짚어줍니다.

입력 방식은 **캔버스 모드(실시간 필기)** 와 **실전 모드(카메라 촬영)** 두 가지이며, 두 파이프라인은 입력부터 분석까지 완전히 독립적으로 동작하고 피드백 생성·데이터 저장 단계에서만 합류합니다. 웹과 Android 태블릿 앱으로 동작합니다.

- 프로젝트 기간: 2026. 4. 1. ~ 2026. 10. 30.

<br>

## 💡 주요 기능

**캔버스 모드 — 단계별 4축 채점**
- 앱이 목표 글자를 먼저 보여 주고, 사용자는 따라 씁니다. 서버는 획 좌표를 받아 글자 단위로 묶은 뒤 표준 획 템플릿과 기하적으로 비교해 채점합니다.
- 연습 단계(자모음 → 한 글자 → 문장)마다 배우는 것을 **획순 · 모양 · 짜임새 · 배치** 4개 축으로 채점합니다. 자모음은 획순·모양, 한 글자는 여기에 짜임새, 문장은 여기에 배치를 더합니다.
- 학습 데이터 없이 동작하는 획순 분석: 획 모양을 분류하는 모델 대신 "N번째로 그린 획이 표준상 기대되는 위치와 모양인가"를 비교합니다.
- 한 글자 연습은 초·중·종성 성분마다, 문장 연습은 글자마다 **초록/빨강 박스**로 고칠 위치를 표시하고, 우측 패널에 글자별 사유를 한 줄씩 보여 줍니다.

**실전(이미지) 모드 — 촬영 사진 분석**
- 조명 정규화와 측지 재구성 기반 잉크 추출로 뒷면 비침·노트 괘선을 제거하고, 연한 연필 글씨는 보존합니다.
- **CRAFT** 기반 문자 검출과 4단계 후처리로 붙여 쓴 손글씨도 음절 단위로 분리합니다.
- **크기 균일성 · 기울기 균일성 · 줄 정렬 · 자간 · 행간** 5개 항목을 채점하고, 종합 1문장 + 항목 5문장의 피드백을 제공합니다. 글자를 지나치게 기울여 쓰는 습관은 따로 지적합니다.

**학습 관리**
- 학습 대시보드: 기간별·모드별 점수 추이와 축별 취약 항목을 보여 줍니다.
- 측정할 수 없는 지표(한 줄만 쓴 경우의 행간 등)는 만점이 아니라 **미측정**으로 처리해 점수와 통계에서 제외합니다.
- 저장에 실패하면 로컬 큐에 보관했다가 자동으로 다시 보냅니다(오프라인 복원).
- Firebase 기반 Google·카카오 소셜 로그인, 계정 삭제를 지원합니다.

<br>

## 🧑‍💻 팀원 구성

| 주희윤 | 이지우 | 김은찬 |
| :---: | :---: | :---: |
| [@gmldbs3104](https://github.com/gmldbs3104) | [@zzziwoo0120](https://github.com/zzziwoo0120) | [@eunchan98](https://github.com/eunchan98) |

<br>

## 🛠️ 개발 환경

- **Frontend**: Flutter, Dart, Riverpod, go_router
- **Backend**: Python, FastAPI(async), SQLAlchemy 2.0, Alembic
- **AI**: PyTorch, torchvision, OpenCV, CRAFT
- **Database / Cache**: PostgreSQL, Redis
- **Auth / Storage**: Firebase Authentication, AWS S3
- **Tools**: Android Studio, VS Code, Docker, Kaggle Notebook(GPU 학습), Firebase CLI
- **Collaboration**: GitHub, Discord, Notion
- **Platform**: Web, Android(태블릿)

<br>

## ⚙️ 프로젝트 설계도

> 서비스 흐름도·구성도·유스케이스·ERD는 설계 단계(제작설계서) 산출물입니다. 이후 구현에서 캔버스 획순 분석은 LSTM 대신 표준 템플릿과의 기하 비교로 바뀌었고, Firebase Firestore 동기화는 구현하지 않았습니다.

### 서비스 흐름도
<img src="docs/images/design_service_flow.png" width="800">

### 서비스 구성도 · 유스케이스
| 서비스 구성도 | 유스케이스 |
| :---: | :---: |
| <img src="docs/images/design_service_structure.png" width="300"> | <img src="docs/images/design_usecase.jpg" width="550"> |

### 메뉴 구성도
<img src="docs/images/design_menu.png" width="800">

### ERD
<img src="docs/images/design_erd.png" width="700">

### 기능 흐름도
| 로그인 | 결과 확인 및 저장 |
| :---: | :---: |
| <img src="docs/images/flow_login.png" width="250"> | <img src="docs/images/flow_result_save.png" width="250"> |

| 실전(이미지) 모드 분석 | 캔버스 모드 채점 |
| :---: | :---: |
| <img src="docs/images/flow_image_pipeline.png" width="400"> | <img src="docs/images/flow_canvas_pipeline.png" width="450"> |

<br>

## 📱 주요 화면

| 홈 | 손글씨 연습(캔버스) | 캔버스 분석 결과 |
| :---: | :---: | :---: |
| <img src="docs/images/screen_home.png" width="280"> | <img src="docs/images/screen_canvas.png" width="280"> | <img src="docs/images/screen_canvas_result.png" width="280"> |

| 실전 모드 촬영 | 학습 대시보드 | 마이페이지 |
| :---: | :---: | :---: |
| <img src="docs/images/screen_camera.png" width="280"> | <img src="docs/images/screen_dashboard.png" width="280"> | <img src="docs/images/screen_mypage.png" width="280"> |

<br>

## 🔬 AI 분석 과정

| 이미지 전처리 (원본 → 잉크 추출) | CRAFT 문자 검출 | 크기·기울기 분석 |
| :---: | :---: | :---: |
| <img src="docs/images/ai_preprocess.jpg" width="300"> | <img src="docs/images/ai_craft_detect.jpg" width="250"> | <img src="docs/images/ai_slant.jpg" width="250"> |

**이미지 파이프라인**
1. **전처리**: 조명 정규화 → 측지 재구성(Geodesic Reconstruction) 기반 잉크 추출 → 기울기 보정(Deskew) → 품질 검사. 사진에 진한 잉크가 있으면 비침 제거 모드, 없으면 연한 획 보존 모드로 이미지마다 분기합니다.
2. **문자 검출**: CRAFT(VGG16-BN + U-Net) region score를 Distance Transform 입력으로 디코딩하고, 잉크 연결요소 높이로 입력 배율을 이미지마다 자동 결정합니다.
3. **후처리 4단계**: 과폭 박스 분할(잉크 골짜기 검증) → region score 피크 기반 밀착 2음절 분할 → 자소→음절 병합(Union-Find) → 잘린 자소 복원.
4. **채점**: 세로획 검출(HoughLinesP) 기반 글자별 기울기, 행별 중심선 선형회귀 기반 줄 정렬, 행 중앙값 대비 크기 비율로 5개 항목을 산출합니다.

**캔버스 파이프라인**
1. **그룹핑**: 문장 연습은 화면 가이드의 글자 칸(`char_positions`) 기준으로 획을 배정하고, 칸 수가 맞지 않으면 "획 간격이 가장 크게 벌어진 (N−1)곳"을 경계로 나눕니다.
2. **표준 템플릿 생성**: `(초성×21+중성)×28+종성+0xAC00` 유니코드 산술로 목표 글자를 분해해 11,172자 전체의 표준 획 템플릿을 데이터셋 없이 생성합니다.
3. **4축 기하 채점**: 표준을 사용자 글자 테두리에 맞춰 같은 좌표 공간에서 비교합니다.

<br>

## 📊 채점 기준

**캔버스 4축**

| 축 | 보는 것 | 적용 단계 |
| --- | --- | --- |
| 획순 | 순서 어긋남, 반대로 그은 획, 획 수 다름 | 자모음 · 한 글자 · 문장 |
| 모양 | 기울어짐, 둥글린 모서리, 표준과 다른 모양 | 자모음 · 한 글자 · 문장 |
| 짜임새 | 초·중·종성의 크기·비율·자리 | 한 글자 · 문장 |
| 배치 | 크기, 자간, 화면 글자 칸 위치 | 문장 |

- 축 점수는 걸린 세부 판정이 0건·1건·2건 이상일 때 각각 **100 · 70 · 40점**입니다.
- 글자 점수는 측정된 축의 평균, 문장 점수는 글자 점수의 평균입니다. 같은 습관(획 기울기와 글자 전체 기울기)은 한 번만 셉니다.
- 경고가 있는 축은 만점이 될 수 없어서 점수와 피드백의 방향이 항상 같습니다.
- 채점 거부 조건: 획 없음, 획 수가 표준의 2배 초과, 획 모양과 잉크 위치가 모두 표준과 다른 경우. 문장에서는 거부된 글자만 0점 처리합니다.

**실전(이미지) 5항목**

| 항목 | 기준 |
| --- | --- |
| 크기 균일성 | 행 중앙값 대비 글자 크기 편차 |
| 기울기 균일성 | 글자들끼리 기울기가 고른지 |
| 줄 정렬 | 행 기준선의 수평 여부와 글자가 줄에 놓였는지 중 나쁜 쪽 |
| 자간 | 글자 간격의 균등성 |
| 행간 | 행 간격의 균등성 |

- 피드백은 80점을 기준으로 수치 없이 전달합니다. 기울여 쓴 습관(글자 기울기 10° 초과)은 별도로 지적합니다.

<br>

## 📈 성능 및 검증

| 항목 | 결과 |
| --- | --- |
| CRAFT 문자 검출 정확도 | **F1@0.3 = 0.891** (검증 이미지 12장, 사전학습 가중치 + 전처리·후처리 개선) |
| 캔버스 채점 오탐 | 11,172자 전체를 표준대로 쓴 경우 **오탐 0건**, 연습 글자에 1% 떨림을 넣은 경우에도 오탐 0건 |
| 이미지 분석 속도 | CPU 환경 이미지당 평균 약 2.9초(입력 해상도 1280→960 조정으로 약 1.8배 단축, 모델 싱글턴 로드) |

- AI Hub 손글씨 데이터(3,500장)로 CRAFT 파인튜닝을 세 차례 시도했으나 배포 임계값(0.7)에서 탐지가 되지 않아 사전학습 가중치로 롤백하고, 전처리·후처리 개선으로 성능을 끌어올렸습니다.

<br>

## 📊 API 명세서

Base URL: `/api/v1` · 인증이 필요한 API는 `Authorization: Bearer <Firebase ID Token>` 헤더를 사용합니다. 전체 스키마는 서버 실행 후 `/docs`(Swagger)에서 확인할 수 있습니다.

| 구분 | 메서드 | URL | 설명 |
| --- | --- | --- | --- |
| 서버 | GET | `/health` | 서버 상태 확인 |
| 인증 | POST | `/auth/login` | Firebase ID Token 검증 후 사용자 생성·갱신 |
| 인증 | POST | `/auth/kakao/custom-token` | 카카오 access token 검증 후 Firebase Custom Token 발급 |
| 인증 | DELETE | `/auth/account` | 계정 및 학습 기록·S3 이미지 삭제 |
| 캔버스 | POST | `/canvas/analyze` | 획 좌표 접수, `canvas_session_id` 발급 |
| 캔버스 | POST | `/canvas/{canvas_session_id}/group` | 획을 글자 단위로 그룹핑 |
| 캔버스 | POST | `/canvas/{canvas_session_id}/analyze-detail` | 4축 상세 분석 |
| 캔버스 | GET | `/canvas/{canvas_session_id}/feedback` | 점수·피드백 조회 |
| 캔버스 | POST | `/canvas/{canvas_session_id}/confirm` | 분석 결과 저장 |
| 이미지 | POST | `/image/preprocess` | 이미지 업로드 및 전처리, `image_session_id` 발급 |
| 이미지 | POST | `/image/{image_session_id}/detect` | CRAFT 문자 검출 |
| 이미지 | POST | `/image/{image_session_id}/analyze` | 5항목 분석 |
| 이미지 | GET | `/image/{image_session_id}/feedback` | 점수·피드백 조회 |
| 이미지 | POST | `/image/{image_session_id}/confirm` | 분석 결과 저장(동의 시 S3 업로드) |
| 대시보드 | GET | `/dashboard` | 기간·모드별 학습 통계(Redis 캐시) |

<br>

## 🗂️ 프로젝트 구조

```
├── frontend/   # Flutter 앱 (Web · Android)
├── backend/    # FastAPI 서버, DB 마이그레이션(Alembic), 표준 데이터 시딩
├── ai/         # 이미지 전처리, CRAFT 문자 검출, 크기·기울기 분석, 캔버스 4축 채점
├── scripts/    # 개발 환경 자동 설치 스크립트
└── docs/       # 설계 문서, README 이미지
```

<br>

## 🚀 실행 방법

처음 설치할 때는 자동 설치 스크립트를 사용합니다. 자세한 내용은 [SETUP.md](docs/SETUP.md)를 참고하세요.

```bash
# Windows
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
# Mac / Linux / WSL
bash scripts/setup.sh
```

```bash
# 백엔드 (backend/.env 설정 필요)
cd backend
venv\Scripts\activate          # Mac/Linux: source venv/bin/activate
alembic upgrade head
uvicorn app.main:app --reload --port 8000   # http://localhost:8000/docs

# 프론트엔드 (새 터미널, PostgreSQL·Redis·백엔드 실행 상태에서)
cd frontend
flutter pub get
flutter run -d chrome --web-port=5000
```

<br>

## 🧑‍💻 역할 분담

- 김은찬: AI 개발
- 이지우: 프론트엔드
- 주희윤: 백엔드
