# AI 모듈 인수인계 문서 (HANDOFF)

> 2026 한이음 드림업 — AI 손글씨 교정 플랫폼
> 최종 갱신: 2026-07-31 (연한글씨 수정 + T4/T5/T7 완료 — 새 파이프라인 F1@0.3 0.891, 상세 `DEVLOG.md` 12막)
> **이 문서는 새로운 세션(계정 변경 등으로 이전 대화 기록이 없는 상태)이 처음 열었을 때
> 가장 먼저 읽어야 할 문서입니다.** 아래 순서대로 읽으면 지금까지의 판단 근거와 현재
> 상태를 처음부터 다시 조사하지 않고도 파악할 수 있습니다.

## ⚡ 현황 요약 (2026-07-18 ~ 07-19)

상세 경위는 `archive/DETECTION_IMPROVEMENT_PLAN.md` 11~17단계 진행 기록 참고. 핵심만:
> ⚠️ 아래 1번의 수치(4장 197음절 / F1@0.3 0.968)는 이 시점 기준입니다. 7장 확장은 아래
> 2026-07-23 항목(7장 537음절 / 0.938)을 보세요.
> ⚠️ **2026-07-27~31 전처리를 측지 재구성 + 연한글씨 보존 라우팅으로 재작성**(아래 07-27·07-30~31 항목 /
> `DEVLOG.md` 11·12막)하면서 전처리·좌표계가 바뀌었습니다. **위 옛(adaptiveThreshold) F1(0.968/0.938)은 폐기.**
> **새 파이프라인 F1@0.3 0.891 / @0.5 0.820**(12장, T5·T7 완료)이 현재 값 — `STATUS.md` §1.

1. **탐지 정확도** — 손글씨 공식 평가셋 4장(test/test2/test3_crop/test6, 수동 GT
   197음절, 2차 검수 완료): **평균 F1@0.3 0.968 / F1@0.5 0.946**. 평가 실행:
   `ai/venv/Scripts/python.exe eval/evaluate_detection.py` (AI Hub 양식지는 `--aihub`
   지정 시에만 포함).
2. **기울기 측정 개편 (16단계)** — minAreaRect 폐기 → 세로획 slant(HoughLinesP) +
   신뢰도 게이트(`angle_reliable`). 개별 slant를 전체 중앙값과 비교해 ±10° 초과
   이탈 글자는 흘림으로 보고 통계 제외(이상치 조정). 기울기 피드백은 문서 단위만.
3. **평가 지표 전면 구현 (17단계)** — `handwriting_evaluation.md` 지표 ①~⑥
   (높이·기울기·자간·행간·회귀선 기준선·획 굵기) + **명료도**(탐지 이상 글자 =
   못 쓴 글자로 감점, 통계에서 제외 — 팀 결정) + 지표별 등급·점수·종합 점수.
   지표 ⑦(자소 비율)은 제외 확정. `analyze_size_angle(chars, binary_image=None)`.
4. **E2E 수동 점검** — `ai/debug_e2e_image_mode.py` (백엔드 어댑터 경로 그대로
   전처리→탐지→평가 실행, 4장 종합점수 test 68.2 / test2 80.3 / test3_crop 59.4 /
   test6 63.4).
5. **잔여 과제** — 파인튜닝 재시도(이제 F1 하니스+정밀 GT로 체크포인트 선택 가능),
   test4 GT 확장, GPU/500ms 팀 협의, 백엔드 병합(팀 결정 대기), 윤곽선 이진화
   사진에서 획 굵기 지표 왜곡 보완.

### 2026-07-20 — 설계 인터뷰 결정 (상세·구현 계획: `IMPLEMENTATION_PLAN.md`)

인터뷰로 아래가 확정됨(대부분 **구현 예정**, 코드 미반영):
- **이미지 모드 = 자유 촬영**(OCR 없음): 자기 일관성 + **절대 규범(별도 축 — 기울기 수직 이탈 /
  자간 띄어쓰기 뭉개짐(이봉 분포) / 행간 줄 겹침)**. 규범 근거는 필기 교본/조판.
- **종합점수** = 지표별 + 교육적 가중(정렬·균일 3:3:3:2:2), **명료도는 경고만(점수 제외)**.
- **캔버스**: 표준=명조(기하 기준점), 획순 **복수 정본**, 엔진은 **LSTM 교체 목표**(위치기반 임시),
  기간 내 소규모 LSTM 학습 시도. 종합점수는 현행 감점 방식 유지.
- **모델**: pretrained 확정 후 **조건부 파인튜닝 재시도**, 평가셋 확장.
- **성능/통합**: 레이턴시 실측 기반 하향, 오버레이는 **전처리 이미지 기준**(좌표 역변환 불필요),
  백엔드 통합은 협의.
- **범위**: 두 모드 + 학습 대시보드까지. 개인화·실시간 영상·OCR·자유필기 획순은 청사진(범위 밖).

### 2026-07-21 — 2.1 획순 복수 정본 + 3.1 리사이즈 측정 구현 (상세: `IMPLEMENTATION_PLAN.md`)

인터뷰 후 아래를 **구현·검증 완료**(커밋은 대기):
1. **2.1 획순 복수 정본** — 근거 명확한 **ㅌ만** 대안 순열(`[0,2,1]`, 가운데 가로 마지막) 허용.
   `canvas/stroke_standards.py`에 `ALTERNATIVE_STROKE_ORDERS`, 채점부(`canvas_quality_analyzer.
   analyze_stroke_order_by_position`)가 자모 블록별 (표준+대안) 데카르트 곱 중 **최소 오류** 채택.
   대안 수용 시 **감점 없음 + 안내 병기**(`used_alternative_order`, `notes` 필드, "표준 필순은 …").
   ㅋ·ㅂ·ㄹ·ㅅ·ㅎ은 교과서 근거 확보 시 dict 한 줄로 확장(§3 미결). 테스트 5개(TDD) 통과.
2. **3.1 리사이즈 on/off** — `eval/measure_resize.py`로 실측. **리사이즈 제거는 대형 원본에서
   박스 손실+지연 급증** → **현행 유지(리사이즈 on) 확정**. `ImagePreprocessor(apply_resize=False)`
   토글만 자산으로 남김(기본 True, 동작 불변).
3. **검증 인프라** — `tests/test_preprocessor.py` 난수 시드 고정(간헐 실패 제거). 전체 29개 통과.
- ⚠️ **현재 CRAFT는 pretrained**(이 sparse clone엔 `models/*.pth` 없음 → 무조건 pretrained 폴백).
  파인튜닝은 여전히 미배포.

### 2026-07-23 — 평가셋 확장 + 라벨링 GUI + 평가 지표 강화 (상세: `DEVLOG.md` 9막 / 커밋 `d6faa53`)

1. 평가셋 **4장(197음절) → 7장(537음절)**: test4(239)·test5(39)·test7(62) 수동 라벨링.
   탐지기 미사용 **독립 라벨**(blob 그룹핑). 문장부호 제외, 영문(TEST)은 글자별 1박스.
2. `eval/label_helper.py`에 **blob 분할 기능** 추가(`"splits"`: x/y/격자 절단) — 흘림에서
   음절 경계를 넘는 blob을 잉크 픽셀 tight bbox로 나눔. 기존 groups 형식 하위 호환.
3. test4는 검수 지적(60여 박스) 반영해 2차 검수 완료 — 절단 위치를 잉크 프로파일 골짜기
   기준으로 재조정(경위·교훈은 `DEVLOG.md` 9막).
4. 확장 7장 평균 **F1@0.3 0.938 / F1@0.5 0.894** (기존 4장만은 0.968 — 흘림 포함으로
   상방 편향 축소가 목적이므로 하락은 의도된 것). 흘림 개별 0.87~0.93, 과병합 경향.
5. **브라우저 라벨링 GUI** `eval/label_gui.py`(+`label_gui_template.html`) — 사람이 클릭으로
   blob을 음절로 묶고 분할선을 그으면 `groups.json` 생성 → 기존 `label_helper.py build`가 소비.
   **AI가 이미지를 판독하지 않아 토큰을 거의 안 쓰고** 흘림도 정확. 앞으로 GT는 이 경로로 만든다.
   절차·관례는 `.claude/skills/gt-labeling/SKILL.md`(skill).
6. **merge/split 분리 측정**(`evaluate_detection.py`의 `count_merge_split`) — F1·count_ratio가
   상쇄로 숨기던 오류 구성이 보인다(test4 병합 43/분할 5, test3_crop은 ratio 0.95인데 병합 14/분할 9).
7. **순환성 편향 측정** — test3_crop을 독립 재라벨링해 기존 GT와 비교: 상호 평균 IoU **0.992**,
   탐지 F1 차이 ≤0.007 → **편향 사실상 0**. 기존 4장 재작업 불필요, 7장 통합 평균 그대로 사용 확정.
- ⚠️ **아직 안 한 것**: 이 7장이 개발셋=테스트셋이라 **후처리 과최적화가 미측정**이다. 미라벨 홀드아웃
  후보(`test_images/test8~10.jpg`, `test_line1~3.jpg`)는 확보돼 있음 → `STATUS.md` §1.

### 2026-07-24 — 문서 체계 정리 (코드 변경 없음, 상세: `DEVLOG.md` 10막)

1. **다음 할 일 확정** — 미착수 3건 중 **후처리 과최적화 측정(A)을 최우선**으로 결정.
   저비용·AI 파트 단독 가능이고, 결과가 어느 쪽이든 백엔드 통합(B)보다 앞선다. → `STATUS.md` §5.
2. **문서 작성 규칙 신설** — `ai/CLAUDE.md` 추가. **정리 요청에 새 `.md`를 만들지 말고 기존 문서에
   성격별로 배분·최신화**할 것, **시간순 배치**, **DEVLOG에는 문답도 기록**. 세션 단위 파일
   (`SESSION_*.md`) 금지. 이에 따라 `SESSION_2026-07-23.md`를 해체해 DEVLOG·STATUS·HANDOFF로 배분.
3. **수치 정정** — `eval/gt/*.json` 실측 기준 **test4=239, 합계 537음절**. 여러 문서에 2차 검수 전
   숫자(238/536)가 남아 있던 것을 통일. 문서 수치는 문서에서 베끼지 말고 원 데이터에서 확인할 것.
4. **누락 보완** — 파일 지도에 `eval/`·`.claude/skills/` 추가, `test_images/`를 라벨링/미라벨로 구분.

### 2026-07-27 — 이미지 전처리 개편 실행 (상세: `DEVLOG.md` 11막 / `IMAGE_PIPELINE_REBUILD_PLAN.md`)

`IMAGE_PIPELINE_REBUILD_PLAN.md`(07-24)의 T1·T2를 반영하고, 리사이즈·게이트 정책을 A/B/C 실측으로 확정.

1. **전처리 재작성(T1)** — adaptiveThreshold → **채널 max 그레이 + 조명 정규화(division) + 측지 재구성**.
   비침·괘선을 진짜 획으로 승격하던 문제를 원천 제거. 공개 API·`PreprocessResult` 계약 유지.
2. **🐛 close 버그(11막 핵심)** — 마무리 close가 배경을 닫아 가는 획을 **43% 깎아 끊던** 것을,
   잉크 전경을 닫도록 수정(`255-CLOSE(255-fg,2×2)`). data/ 재현율 0.38→0.99로 폭등.
3. **리사이즈 = A방향(풀해상도)** — A/B/C 실측 결과 close 고친 뒤 A≈C 동률 + A가 원본 충실 → **다운스케일
   제거**(장축<800만 업스케일). ⚠️ 8막 "리사이즈 유지가 정답"은 close 버그로 인한 오판이었음이 드러나 정정됨.
4. **보존율 게이트 = coverage 방식** — percentile→coverage((1) 방식). 연한 획 복구(04399 "세계적으로"),
   비침 이미지엔 recon 유지(비침 안전).
5. **탐지 크래시(T2)** — 풀해상도 `poly=True` 폴리곤 크래시를 `get_prediction(poly=False)`로 해결.
6. **검증** — 단위 테스트 32개 통과(비침 억제 포함), 프로덕션 경로 풀해상도 탐지 크래시 없음(재현율 0.99대).
   시각 근거는 `hanium_out/05~10`(작업자 로컬, 리포 외).
- (07-27 시점 남은 것 T4·T5·T7·연한글씨는 아래 07-30~31 항목에서 모두 완료됨.)

### 2026-07-30~31 — 연한글씨 수정 + T4·T5·T7 완료, 새 파이프라인 F1 측정 (상세: `DEVLOG.md` 12막)

1. **🐛 연한 글씨 손실 수정(커밋 `1fc09cb`)** — 측지 재구성이 seed 없는 연한 획을 비침처럼 지우던 버그
   (test7·test5·data/). **이미지별 라우팅** 도입: near-black 진짜 잉크(진한 앵커) 없으면 gentle(연한 글씨 보존),
   있으면 geodesic(비침 제거). 세기·sharpness로는 연한글씨≡비침 구분 불가라 이미지 단위로 갈랐다. 단위 테스트 34개.
2. **T4 분석기 정리(커밋 `b9d7ed5`)** — 획 굵기·글자별 slant 제거, 문장 기울기(행별 중심선 회귀, 전처리 좌표)
   도입, 채점 5지표(3:3:3:2:2).
3. **T5 GT 재라벨 + T7 F1(커밋 `386c71c`)** — 평가셋 재구성: 옛 7장 폐기 → **12장**(사진 test·test2·test5·test6·
   test7 + 홀드아웃 test8·test_line1 + data/ 태블릿 5장). test4·test3_crop 배제. **새 파이프라인 F1@0.3 0.891 /
   @0.5 0.820**. 오류는 과병합(merge) 우세 = 붙여쓴/흘림·소형 밀집(비학습 레버 소진, 개선은 파인튜닝 영역).
4. **후처리 과최적화 육안 확인** — 홀드아웃 on/off 델타 렌더로 "후처리가 새 오류 안 만듦·괘선 유령 없음" 확인.
5. **문서 최신화(07-31)** — 위 반영해 STATUS/HANDOFF/requirement/handwriting_evaluation/IMPLEMENTATION_PLAN 갱신.
- ⚠️ **남은 것(팀/통합 위주)**: 백엔드 통합·속도(GPU)·캔버스 데이터 수집. AI 단독 후보: "재촬영 안내" 구현,
  파인튜닝 재도전(조건부). → `STATUS.md` §5.

### 2026-08-01 — 백엔드 인계 패키지 준비 (상세: `DEVLOG.md` 14막)

방향 결정(사용자): **파인튜닝은 보류, pretrained 확정본으로 백엔드 통합 먼저.** 준비 내용:
1. **`BACKEND_INTEGRATION.md` 신설** — 백엔드 팀원용 통합 가이드(병합·환경·함정 8·변경 금지·자가 검증·
   팀 결정 5). 수치는 당일 재실측(F1@0.3 0.891/@0.5 0.820 재현, pytest 34 passed, test.jpg 13박스·2.9s/장).
2. **🐛 `eval/evaluate_detection.py` 2건 수리** — ① 삭제된 training/ 모듈의 최상단 import로 기본 평가까지
   죽던 것 → --aihub 전용 lazy import화 ② GT만 있고 이미지 없는 클론(팀원 환경)에서 죽던 것 → skip+안내.
3. 파인튜닝 학습 코드 삭제분 커밋 반영 + 홀드아웃 이미지(test8·test_line1) 추적 추가로 원격 GT 정합.

### 2026-08-02 — 백엔드 병합 완료 (원격 `feature/ai-integration` 확인)

백엔드 팀원이 `BACKEND_INTEGRATION.md` 절차대로 병합 완료(`3eefcb3`, ai-setup `af6eba6` 포함). 원격 검증:
어댑터 = ai-setup 실구현과 동일(§2.1대로 충돌 해결), `ai/` 무손실 반입, 라우트 `image.py`가 표준 흐름
(`preprocess_image_full→craft_detect_chars→analyze_size_angle`) 사용, 가이드 §7 기대값 재현을 커밋 메시지에
명시(`812024e`). 오버레이용 `preprocessed_image_base64` 응답 추가(프론트 반영은 백엔드 쪽 후속). 이 클론은
fetch만 수행 — 작업 브랜치는 `feature/ai-setup` 그대로.

---

## 0. 문서 읽는 순서

**살아있는 참조 (자주 읽음 — ai/ 최상위):**
0. **`CLAUDE.md`** — 문서 작성 규칙. **정리·기록 요청에 새 파일을 만들지 말고 기존 문서에 배분**할 것.
   어떤 내용이 어느 문서로 가는지 표가 있음.
1. **이 문서(`HANDOFF.md`)** — 전체 지도. 무엇이 어디 있는지, 뭐가 되고 뭐가 안 되는지 요약.
2. **`STATUS.md`** — 현재 상태·남은 일·미결·팀논의의 **단일 출처**. "지금 뭐 하면 되나"는 여기.
3. `IMPLEMENTATION_PLAN.md` — 설계 결정 + 구현 계획(배경).
4. `AI_MODEL_INTERFACE.md` — 백엔드와 약속한 함수 시그니처 3개. **함수 이름/파라미터/
   반환 형식은 절대 바꾸면 안 됨** — 내부 구현만 교체 가능.
5. **`BACKEND_INTEGRATION.md`** — **백엔드 팀원용 통합 가이드**(2026-08-01): 병합·환경 구축·함정·
   자가 검증·팀 결정 목록. 백엔드 통합 작업자는 이 문서부터.
5-0. **`../CHANGES_2026-08-17.md`**(통합본 루트) — **2026-08-16~17 변경 내역 + 남은 문제**.
   `ab9de5a`(당겨온 시점) 대비 무엇을 고쳤고·무엇이 남았고·무엇을 되돌렸는지, 그리고
   **팀원이 각자 해야 할 일 2가지**(마이그레이션, `.env` 8줄 삭제)가 있다. 사용자 요청으로
   신설한 인수인계 문서 — 이 기간 작업을 넘겨받는 사람은 여기부터 읽으면 된다.
5-1. **`DATA_FLOW.md`** — **세 파트가 주고받는 값의 개념 대조표**(2026-08-06, 사용자 요청). 변수 이름
   없이 "무슨 값을 다루고 어디서 사라지는가". **불일치 17건**(이미지 11 = 필수 7·선택 4 / 캔버스 6)과
   남은 논의 목록 포함. 3파트 회의 자료용.
   ⚠️ **캔버스 A항**: AI의 캔버스 분석기(`analyze_canvas_writing`·`analyze_stroke_order_by_position`)는
   3함수 계약 밖이라 **통합본에 연결된 적이 없다**. 통합본 획순은 스텁(개수 비교)이 전부다.
5-2. **`FINETUNE_RETRY_PLAN.md`** — **CRAFT 파인튜닝 설계 정본**(2026-08-07 재설계, 착수 결정).
   데이터·구조·10분 관문·학습 강도·Kaggle 절차. ⚠️ `IMPLEMENTATION_PLAN.md` §4.1(07-31 구안)보다 **이쪽이 우선**.
6. `requirement.md` — 전체 SFR(기능 요구사항) 목록.
7. `handwriting_evaluation.md` — 이미지 모드 평가 지표 정의. `NORM_STROKE_RESEARCH.md` — 규범
   임계값·획순 정본 문헌 근거.
8. `CANVAS_DATA_PLAN.md` (프로젝트 루트) — 캔버스 모드 실사용자 데이터 수집 전략, 팀 논의용.

**회고 (사람용):**
- **`DEVLOG.md`** — 처음부터 지금까지의 개발일지/TIL/트러블슈팅. 왜 이렇게 됐는지 시간순 서사.

**아카이브 (`ai/archive/` — 보존용, 드물게 참조):**
- `archive/IMPLEMENTATION_HISTORY.md` — 이미지 모드 개발사 전체(Phase 1~15). **파인튜닝이 왜
  실패했는지(Phase 12) 다시 시도 전 반드시 읽을 것.**
- `archive/DETECTION_IMPROVEMENT_PLAN.md` — 탐지 개선 17단계 진행기록.
- `archive/2026년_..._수행계획서.md` — 최초 기획서(청사진, 일부는 이제 범위 밖).

**외부 제출용 (`ai/report/`):**
- `report/PROJECT_REPORT_AI.md` (보고서 양식용) · `report/KEY_CODE_SUMMARY.md` (PPT용 압축).

> 이 문서는 **현재 상태 요약(지도)**, `STATUS.md`는 **남은 일(트래커)**, `DEVLOG.md`는 **과거 서사**,
> `archive/`는 **상세 원본**입니다. 서로 대체하지 않고 보완합니다.

---

## 1. 프로젝트 한 줄 요약

사용자가 (1) 카메라로 찍은 손글씨 사진(**이미지 모드**) 또는 (2) 태블릿/터치스크린에 직접
쓴 획 데이터(**캔버스 모드**)를 입력하면, AI가 글자 단위로 분석해서 크기·기울기·자간·
획순 교정 피드백을 만들어주는 게 이 프로젝트의 AI 파트 역할입니다. 이미지 모드와 캔버스
모드는 **완전히 독립된 파이프라인**이며(요구사항 문서가 로직 공유를 명시적으로 금지),
코드도 `ai/detection`·`ai/analysis` (이미지) vs `ai/canvas` (캔버스)로 분리돼 있습니다.

AI 모듈은 백엔드와 **3개의 함수 계약**으로만 연결됩니다(`AI_MODEL_INTERFACE.md`):
`craft_detect_chars`, `lstm_refine_grouping`, `lstm_analyze_stroke_order`.
**2026-07-18: 이 브랜치(feature/ai-setup)에 `backend/app/services/ai_adapters.py` 실구현
연결본을 작성 완료** — 3개 계약 함수가 `ai/` 패키지의 실제 구현으로 연결되고, AI 전처리
드롭인(`preprocess_image`)과 `analyze_size_angle`도 함께 제공됩니다 (상세는 5.1절).

---

## 2. 전체 파일 지도

```
ai/
├── CLAUDE.md                         ← 문서 작성 규칙 (새 파일 금지 · 내용별 배분표)
├── HANDOFF.md                        ← 지금 읽고 있는 문서 (전체 지도)
├── STATUS.md                         ← 현재 상태·남은 일·미결 (단일 출처, 트래커)
├── DEVLOG.md                         ← 개발일지/TIL/트러블슈팅 (회고·복기용)
├── IMPLEMENTATION_PLAN.md            ← 2026-07-20 설계 결정 + 구현 계획
├── AI_MODEL_INTERFACE.md             ← 백엔드 연동 함수 계약 3개 (절대 준수)
├── BACKEND_INTEGRATION.md            ← 백엔드 팀원용 통합 가이드 (병합·환경·함정·검증, 2026-08-01)
├── DATA_FLOW.md                      ← 세 파트가 주고받는 값 개념 대조표 + 불일치 9건 (2026-08-06)
├── requirement.md                    ← 전체 SFR 요구사항 원문
├── handwriting_evaluation.md         ← 이미지 모드 평가 지표 정의
├── NORM_STROKE_RESEARCH.md           ← 규범 임계값·획순 정본 문헌 근거
│
├── archive/                          ← 보존용 상세 원본 (드물게 참조)
│   ├── IMPLEMENTATION_HISTORY.md         ← 이미지 모드 개발사 (Phase 1~15, 파인튜닝 실패 경위)
│   ├── DETECTION_IMPROVEMENT_PLAN.md     ← 탐지 개선 17단계 진행기록
│   └── 2026년_..._수행계획서.md          ← 최초 프로젝트 기획서
│
├── report/                           ← 외부 제출용
│   ├── PROJECT_REPORT_AI.md              ← 한이음 보고서 양식용 (이미지 모드만)
│   └── KEY_CODE_SUMMARY.md               ← PPT용 압축 요약
│
├── .claude/skills/
│   └── gt-labeling/SKILL.md          ← GT 라벨링 절차·관례 (`/gt-labeling`으로 호출)
│
├── eval/                             ← 탐지 정확도 평가 · GT 제작 도구
│   ├── evaluate_detection.py         ← F1@0.3/0.5 + count_ratio + merge/split 분리 측정
│   ├── label_gui.py                  ← **브라우저 라벨링 GUI 생성** (사람이 클릭으로 음절 묶기/분할)
│   ├── label_gui_template.html       ← 위 GUI의 HTML 템플릿
│   ├── label_helper.py               ← blob 추출 + groups.json → GT 빌드 (`"splits"` 분할 지원)
│   ├── measure_latency.py            ← 레이턴시 실측 (500ms 목표 대비)
│   ├── measure_resize.py             ← 전처리 리사이즈 on/off 실측 (→ 현행 유지 확정)
│   ├── gt/                           ← **정답지 12장**(2026-07-31 재라벨: 사진 7 + data/ 태블릿 5 —
│   │                                    태블릿 5장 이미지는 AI Hub 원본이라 로컬 전용, git엔 GT만)
│   └── gt_work/                      ← 라벨링 작업물 (groups.json, 생성된 label.html)
│
├── preprocessing/
│   └── image_preprocessor.py         ← SFR-003I, 완성. 이진화/deskew/품질검사
│
├── detection/
│   └── craft_detector.py             ← SFR-004I, 완성. 현재 pretrained 가중치로 동작 중
│                                        (파인튜닝 가중치는 존재하면 자동 사용, 로드 실패 시
│                                        자동 pretrained 폴백)
│
├── analysis/
│   └── handwriting_analyzer.py       ← SFR-005I, 완성. analyze_size_angle()
│                                        2026-09-02: 항목 5개 재정의 + 글자별 ok/failed_items
│
├── tests/                            ← `python -m pytest ai/tests -q` (git 루트에서)
│   ├── test_scoring.py               ← 이미지 5지표 등급·종합점수
│   ├── test_norm_deviations.py       ← 절대 규범 축(기울기·자간·행간) — ⚠️ '기울기'는 **행 수평 이탈**
│   ├── test_image_item_scoring.py    ← **이미지 채점 5항목 + 글자 단위 초록/빨강 판정** (2026-09-02)
│   ├── test_canvas_item_scoring.py   ← **캔버스 항목 독립성 + 허용치 양쪽 끝 고정** (2026-09-01)
│   ├── test_jamo_layout_contract.py  ← **프론트 dart를 파싱해** 자모 배치·획수·모양·순서 대조
│   ├── test_grouping_expected_count.py / test_solo_jamo_stroke_order.py /
│   │   test_stroke_order_variants.py ← 그룹핑·낱자 획순·복수 정본
│   └── test_preprocessor.py          ← 전처리 (난수 시드 고정)
│
├── canvas/                           ← 캔버스 모드 (아래 4절에서 상세 설명)
│   ├── stroke_grouping.py            ← SFR-004C 규칙 기반 그룹핑 (LSTM 스텁은 2026-09-01 제거)
│   ├── stroke_standards.py           ← SFR-005C 표준 획순 데이터 (LSTM 스텁은 2026-09-01 제거)
│   ├── synthetic_stroke_generator.py ← **자모 배치 정본**(jamo_boxes) + 표준 획 경로.
│   │                                    실측 명조 글리프 기준(2026-09-01). 프론트와 계약 테스트로 고정
│   ├── canvas_quality_analyzer.py    ← SFR-005C 종합 분석 (실제 동작하는 규칙 기반 구현체).
│   │                                    2026-09-01: 항목 6개 + 성분 박스 build_component_boxes()
│   ├── debug_canvas.py               ← 그룹핑/표준데이터 검증 스크립트
│   └── debug_synthetic.py            ← 합성 데이터 생성 검증 스크립트
│
│   (training/ 파인튜닝 코드는 2026-07-31 트리에서 제거 — 3회 실패 잔재. git `ec3f0fb`에 보존:
│    `git checkout ec3f0fb -- ai/training`. 경위=archive Phase 5~12, 재도전 방침=STATUS §4·DEVLOG 13막)
│
├── models/
│   ├── craft_finetuned_epoch9.pth.bak  ← 파인튜닝 최종 결과물이나 **미배포** (pretrained보다 성능 낮음)
│   └── craft_ep007_wrapped.pth.bak     ← 더 이전 파인튜닝 결과물 (참고용 보관)
│   (craft_finetuned_raw.pth가 없으면 craft_detector.py가 자동으로 pretrained 가중치 사용)
│
├── test_images/                      ← 평가셋 사진 7장(test·test2·test5~7·test8·test_line1) **라벨링됨**.
│                                        test9~10·test_line2~3: 미라벨(로컬 전용). test3계열·test4: 평가 배제
├── debug_craft.py                    ← CRAFT 탐지 결과 시각화
├── debug_analysis.py                 ← SFR-005I 판단 모듈 검증
└── debug_preprocess.py               ← 전처리 전/후 비교 이미지 생성
   (debug_gt.py·debug_compare_production.py는 파인튜닝 도구라 training/과 함께 2026-07-31 제거 — git `ec3f0fb`)
```

---

## 3. 이미지 모드 — 현재 상태 요약

**상세 서술은 `archive/IMPLEMENTATION_HISTORY.md`에 있습니다. 여기서는 결론만.**

| 구성요소 | 상태 |
|---|---|
| 이미지 전처리 (SFR-003I) | ✅ 완성, 정상 동작 |
| CRAFT 글자 탐지 (SFR-004I) | ✅ 완성 — **pretrained + region단독 디코딩(link=1.0) + 적응형 long_size + 과폭 분할 + 자소→음절 병합**. 실사용 유사 3장 평균 F1@0.3=**0.970** (test.jpg 10/10 완벽, 2026-07-18 11단계에서 행 그룹핑·병합 오작동 3건 수정으로 0.960→0.970, 밀집 다행 텍스트의 문단 통짜 박스 문제도 해소). 소형 밀집 글씨는 개선됐으나 한계 잔존. 정량 평가셋/전 과정은 `archive/DETECTION_IMPROVEMENT_PLAN.md` 참고 |
| 손글씨 도메인 CRAFT 파인튜닝 | ❌ 세 차례 시도(도메인 일치 → OHEM → peak-weighted OHEM) 전부 pretrained보다 낮은 성능. **최종 롤백, 미배포** |
| 크기·기울기 판단 (SFR-005I) | ✅ 완성. `craft_detect_chars()` 출력을 그대로 받아 행 분류, 크기 균일성, 기울기, baseline 정렬 분석 |
| 채점 항목·문구·박스 (2026-09-02 개편) | ✅ 항목 5개 재정의 + **문구 6문장 고정** + **글자 단위 초록/빨강 박스** (DEVLOG 32막) |

> ⚠️ **2026-09-02에 이미지 채점이 개편됐습니다(DEVLOG 32막).** 아래 표의 "기울기"는
> 이제 **글자들끼리 기울기가 고른가**입니다. 줄이 올라가나 내려가나는 점수에서 빠지고
> **줄 정렬 문구의 방향**으로만 쓰입니다.
>
> **항목 5개** — 크기 균일성 · **기울기 균일성** · **줄 정렬**(수평인가 + 줄에 앉았나) ·
> 자간 · 행간. 화면에는 **항상 6문장**이 나갑니다(종합 1 + 항목 5). 항목 기준은 **80점**
> (= `_band_score`의 '우수' 경계). **수치는 문구에 넣지 않습니다.**
>
> **박스는 기본 초록**, 크기·기울기·줄 정렬 중 **하나라도** 미흡한 글자만 빨강입니다
> (항목별 OR — 종합 점수로 색을 정하지 않습니다). 자간·행간은 글자 하나에 귀속되지 않아
> 박스에 반영하지 않고 **문구로만** 나갑니다.
>
> **글자를 너무 기울여 쓰는 습관**은 균일성과 **별개 축**입니다(`CHAR_SLANT_NORM_DEG = 10°`).
> 전부 똑같이 기울여 쓰면 균일성은 만점이므로 따로 봅니다. **박스는 치지 않습니다** —
> 글씨체 전체의 습관이라 짚을 글자가 없습니다(사용자 결정).
>
> ⚠️ **`slant_consistency_score`는 이름은 그대로인데 의미가 바뀌었습니다** — 대시보드에
> 이전에 쌓인 값과 뜻이 다릅니다. `mean_char_slant`는 **DB에 저장하지 않습니다**(컬럼 없음).
>
> ⚠️ **`NORM_STROKE_RESEARCH.md` ①이 코드와 어긋나 있습니다** — 문서는 세로획 기준이라
> 적었는데 코드·테스트는 행 수평 이탈을 잽니다. 정정 대기(STATUS §1).

**CRAFT 파인튜닝이 왜 실패했는지, 무엇을 시도했는지는 `archive/IMPLEMENTATION_HISTORY.md` Phase
5~12를 반드시 읽으세요.** 요약하면:

1. 아키텍처 불일치(학습용 모델 클래스 vs 추론 패키지의 state_dict 키가 다름) → clovaai
   공식 구조를 그대로 복제(vendor)해서 해결
2. 학습/추론 입력 도메인 불일치(학습은 원본 사진, 추론은 이진화+deskew+distance-transform
   이미지) → 학습 파이프라인에도 동일 전처리 적용해서 해결
3. 극심한 배경 클래스 불균형으로 인한 collapse → OHEM 적용해서 해결
4. **val_loss 기준 체크포인트 선택이 실제 탐지 성능과 반대로 움직이는 현상 발견** → GT 피크
   가중치 손실함수 + `peak_quality` 지표로 재시도했으나 **역시 실제 탐지 성능과 상관관계
   없음을 확인**
5. **결정적으로**, 그동안의 모든 검증이 실제 배포 클래스(`CraftDetector`, 기본 threshold
   0.7/0.4/0.4)가 아니라 임의로 낮춘 threshold(0.05)의 커스텀 스크립트로 이뤄지고
   있었다는 것을 뒤늦게 발견. 실제 배포 경로로 재검증하니 **모든 파인튜닝 체크포인트가
   AI Hub 이미지에서도, test_images에서도 전부 0개 탐지**로 나타남 (pretrained는 정상
   동작). 이 시점에 파인튜닝을 최종 포기하고 pretrained로 롤백.

**교훈(중요, 다음에 파인튜닝을 다시 시도한다면 반드시 지킬 것)**: 학습 중 자체 정의한
지표(loss, peak_quality 등)로 체크포인트를 고르지 말고, **매번 실제 배포 클래스를 그대로
호출해서 검증**해야 한다. (이 용도의 `debug_compare_production.py`는 2026-07-31 제거 — 실제
`CraftDetector`로 채점하는 `eval/evaluate_detection.py`가 그 역할을 흡수. 옛 스크립트는 git `ec3f0fb`.)

---

## 4. 캔버스 모드 — 현재 상태 상세 (이 문서가 유일한 종합 출처)

> ⚠️ **2026-09-01에 채점 체계가 전면 개편됐습니다(DEVLOG 30막).** 아래 4.1~ 절의 서술 중
> "획순/자간/크기 3항목", "LSTM 스텁 유지"는 낡은 내용입니다. 최신 요약은 바로 아래 상자를,
> 상세는 `STATUS.md` §2를 보세요.
>
> **채점 항목이 5개입니다** — 획순 · **획방향** · **성분비율**(초·중·종성 크기 균형) · 크기 · 자간.
> **연습 종류마다 채점되는 항목이 다릅니다**: 자음·모음(낱자)은 3개(획순·획방향·크기),
> 한 글자는 +성분비율, 단어·문장은 +자간. 합산은 **가중 평균**이고 **측정 불가는 0점이 아니라
> 분모에서 빠집니다**.
>
> **LSTM 스텁 2개는 제거됐습니다** — 새 채점이 전부 기하 계산으로 풀리고 학습 데이터도
> 없어서입니다. ⚠️ 단 `requirement.md`의 `REQ-004C-1`·`REQ-005C-3`은 아직 LSTM을 요구하는
> 상태이고, **명세 개정은 팀 결정 대기 중**입니다.
>
> **필압은 제거**(늘 1.0 상수라 신호가 아니었음), **속도는 채점 미반영·수집만** 유지합니다.
>
> 아래 4.1의 "2단계 학습 전략"에서 **1단계(합성 데이터)는 학습용이 아니라 채점기 검증용으로
> 용도가 바뀌었습니다** — "표준대로 그린 입력이 만점인가"를 확인하는 자리입니다. 실제로 이
> 검증이 2026-09-01에 결함 3건(좌표 프레임 불일치·1획 낱자 오판·임계값 미보정)을 잡았습니다.
>
> **2026-09-01 추가 개편(DEVLOG 31막)** — 채점 항목이 **6개**가 됐습니다: 위 5개에
> **기울기**(곧게 그어야 할 획이 15° 초과로 어긋남)가 더해졌고, 획방향은 **역방향(135° 초과)만**
> 봅니다. 바운딩 박스는 음절 → **성분(초·중·종성) 단위**로 내려갔고 색은 **초록/빨강 2색**,
> 판정은 **항목별 OR**입니다. 낱자는 박스를 치지 않고, 문장은 **빨강만** 그립니다.
>
> **자모 배치 정본이 실측 명조 글리프로 교체됐습니다.** 종전에는 합성 획 경로가 기준이었고
> 그 획이 자기 상자를 안 채워(ㄱ은 45%만) 실측과 최대 57% 어긋나 있었습니다. 이제
> `상자 == 잉크`이고, `tests/test_jamo_layout_contract.py`가 **프론트 dart를 파싱해**
> 배치와 **획수·모양·순서**를 함께 고정합니다 — 하루에 자모 정의가 네 번 어긋난 뒤 만든
> 장치입니다(ㄱ·ㄴ 획수, ㅁ 획수, ㄹ 사선, ㅓ·ㅕ 순서, ㅗ↔ㅜ·ㅛ↔ㅠ 뒤바뀜).

캔버스 모드는 `requirement.md`의 SFR-003C(프론트엔드 담당, 이 저장소 `ai/`의 범위 밖) →
SFR-004C(획 그룹핑) → SFR-005C(채점) 흐름입니다. **실사용자 필기 데이터가 전혀 없는 상태**에서
시작했기 때문에 ML(LSTM) 학습은 불가능했고, 대신 **규칙·기하 기반 알고리즘 + 프로그래밍적으로
생성한 표준 데이터**로 구현했습니다.

### 4.1 왜 데이터가 없는가

이미지 모드는 AI Hub에 기존 데이터셋(053 손글씨 OCR)이 있었지만, 캔버스 모드에 필요한
"펜 좌표+시간 기록(온라인 필기 데이터)"은 한국어 공개 데이터셋을 찾지 못했습니다
(`CANVAS_DATA_PLAN.md`에 조사 내용 기록됨). 그래서 **2단계 학습 전략**을 세웠습니다:

```
1단계: 합성 데이터로 pretrain   ← 구현 완료 (synthetic_stroke_generator.py)
2단계: 실사용자 데이터로 fine-tune ← 팀 논의 대기 (데이터 수집 방법이 CANVAS_DATA_PLAN.md에 제안됨)
```

**핵심 아이디어(사용자가 직접 제안, 채택함)**: 앱의 "제시형" 연습 기능("이 글자를
써보세요: 가") 자체가 곧 자동 라벨링 도구가 된다 — 목표 글자를 앱이 이미 알고 있으므로
사용자가 쓴 획 데이터에 정답이 자동으로 붙는다. 별도 데이터 수집 프로젝트가 필요 없고,
서비스가 배포되어 사용자가 연습 기능을 쓰기 시작하는 순간부터 학습 데이터가 쌓인다.

### 4.2 SFR-004C — 획 그룹핑 (`stroke_grouping.py`)

- `group_strokes_by_rules()`: 획 간 bbox 중심 거리 + 시간 간격 임계값으로 클러스터링.
  ML 없이 순수 규칙.
- `group_strokes_into_chars()`: 위 규칙 기반 그룹핑 + 신뢰도 점수 + `low_confidence` 플래그를
  더한 전체 파이프라인. **실제로 쓰이는 함수는 이쪽.**
- `lstm_refine_grouping(stroke_groups)`: `AI_MODEL_INTERFACE.md`가 약속한 백엔드 연동
  함수. **현재는 입력을 그대로 반환하는 placeholder** — 실사용자 데이터 확보 후 LSTM으로
  교체 예정. 정직하게 스텁으로 남겨둔 것이며 가짜로 구현하지 않았음.

### 4.3 SFR-005C 표준 데이터 — `stroke_standards.py`

- 초성 19개·중성 21개·종성 27개 단위로 표준 획순 라벨을 하드코딩.
- `decompose_syllable(char)`: 완성형 한글 음절을 유니코드 산술
  (`syllable_index = (초성idx×21 + 중성idx)×28 + 종성idx`)로 분해 — **외부 데이터셋 없이
  11,172자 전체**를 프로그래밍적으로 다룸.
- `get_expected_sequence(char)`: 음절 분해 → 초성·중성·종성 획순 라벨 연결 (예:
  `["ㄱ_1", "ㅏ_1", "ㅏ_2"]` 형태).
- `lstm_analyze_stroke_order(strokes, expected_sequence)`: `AI_MODEL_INTERFACE.md`가
  약속한 백엔드 연동 함수. **현재는 stroke 개수 비교만 수행하는 단순 placeholder.**

### 4.4 합성 학습 데이터 — `synthetic_stroke_generator.py`

- 자모별 기하학적 획 경로(`_BASE_CONSONANT_PATHS`, `_BASE_VOWEL_PATHS`)와 음절 내 배치
  규칙(`_syllable_layout` — 세로/가로/복합 모음에 따른 레이아웃)을 코드로 정의.
- `generate_synthetic_strokes()` / `generate_synthetic_line()`: 위 템플릿에 손떨림/속도
  노이즈를 섞어 대량 생성 — 1단계 pretrain용 데이터.
- **버그 수정 이력**: 처음에 지터(noise)를 정규화 좌표([0,1])에 더한 뒤 스케일링해서
  노이즈가 100배 증폭되는 버그가 있었음(스케일링 후에 지터를 더하도록 수정). 이 문서
  기록 전까지 실제로 발생했던 실수이니, 좌표 변환 순서를 건드릴 때 주의.

### 4.5 SFR-005C 종합 판정 — `canvas_quality_analyzer.py` (실제 동작하는 핵심 구현체)

**여기가 인터페이스 문서와 실제 구현이 갈라지는 지점이니 주의해서 읽으세요.**

`AI_MODEL_INTERFACE.md`가 문서화한 `lstm_analyze_stroke_order`(단순 개수 비교 스텁)와
별개로, `canvas_quality_analyzer.py`에는 **훨씬 정교하게 실제로 동작하는**
`analyze_stroke_order_by_position()`이 있습니다:

- **아이디어**: "이 획이 무슨 모양인지"를 처음부터 분류하는 대신(그건 진짜 학습 데이터가
  필요한 문제), "제시형" UI라 목표 글자를 이미 안다는 점을 이용해 "N번째로 그린 획이
  표준상 기대되는 위치에 있는가"만 순수 기하 비교로 판단. **학습 데이터 없이도 실질적으로
  동작하는 획순 오류 감지기**입니다.
- 위치(중심점)만 보면 자모 내 서로 가까운 두 획(예: ㅏ의 세로선+가로 짧은 획)을
  헷갈리므로, 모양(가로/세로 bbox 비율, `SHAPE_WEIGHT=1.5`)도 함께 비교.
- **채점 거부(`assess_character_match`, 2026-10-08 기준)**: 획이 없음(`missing`) · 획 수가
  표준의 2배 초과(`too_many_strokes`) · **획 모양이 다르고 잉크도 제자리에 없음**(`shape_mismatch`,
  획끼리 짝지은 거리 평균 0.20/최대 0.32 **그리고** 점구름 잉크 어긋남 0.15를 둘 다 넘어야)이면
  점수를 매기지 않고 "다시 써 주세요"만 돌려준다. 기울여 쓴 글씨는 거부하지 않는다(모양 축의 몫).
  종전의 `likely_wrong_character`/`MATCH_QUALITY_THRESHOLD`(0.6) 경로는 2026-09-17에 이것으로 대체됐다.
- `analyze_canvas_writing(char_groups, target_text, guide_box, char_positions)`: SFR-005C 최종 종합
  함수(2026-10-08 축 재설계). 글자마다 `axes`(획순·모양·짜임새·배치 각 `{score: 100|70|40|None,
  reasons}`), `overall_score`(측정된 축 평균; 문장의 거부 글자는 0, 낱자·한 글자 거부는 None),
  `failed_items`(화면 문구), `component_boxes`(한 글자는 성분 박스, 문장은 글자 박스), 세부 결과와
  `speed_profile`·`correction_flags`를 반환. 설계: `docs/superpowers/specs/2026-10-08-canvas-scoring-axes-design.md`.

**왜 두 개의 획순 분석 함수가 공존하는가**: `lstm_analyze_stroke_order`는 백엔드와의
공식 계약 시그니처를 지키기 위한 자리이고(문서에 이미 "현재: 개수 비교, 교체 목표: LSTM"
로 명시돼 있어 나중에 실사용자 데이터로 LSTM을 학습시키면 이 함수 내부를 교체하는 게
계획), `analyze_stroke_order_by_position`은 **그 전까지 실질적으로 쓸만한 결과를 내기
위한 별도의, 더 나은 근사치**입니다. `analyze_canvas_writing()`은 후자를 사용합니다.

> ⛔ **중대 정정(2026-08-06)** — 위 문단은 **`ai/` 패키지 안에서만 참**입니다.
> **통합본(backend)은 `analyze_canvas_writing`도 `analyze_stroke_order_by_position`도
> 부르지 않습니다.** 3함수 계약이 캔버스 쪽은 스텁 2개(`lstm_refine_grouping`·
> `lstm_analyze_stroke_order`)만 노출하고, 백엔드는 그룹핑·크기·자간·점수를 **자체 구현**했습니다.
> 즉 **실사용 경로의 획순 판정은 지금도 "획 개수 비교"가 전부**입니다.
> 이건 백엔드 잘못이 아니라 **계약의 구멍**입니다 — 연결하려면 계약에 함수를 추가해야 합니다.
>
> ✅ **재정정(2026-08-11 `ab9de5a`)** — `ai_adapters`가 `analyze_canvas_writing`을 "추가 제공" 함수로
> 노출하고 백엔드 `routes/handwriting.py`가 직접 호출한다. 위 ⛔ 문단은 2026-08-06~11 사이에만 참이었다.
> 상세: [DATA_FLOW.md](../docs/DATA_FLOW.md) §8-A.

> ✅ **재정정(2026-08-11, `ab9de5a`)** — 위 정정도 이제 낡았습니다. `ai_adapters.py`가
> `analyze_canvas_writing`을 "추가 제공" 함수로 노출하고, `routes/handwriting.py`의
> `analyze-detail`이 이를 **직접 호출**합니다. 자체 구현이던 `services/canvas_analysis.py`는
> **삭제**됐습니다. 단, 공식 3함수 계약(`lstm_refine_grouping`·`lstm_analyze_stroke_order`)의
> 시그니처는 안 바꿨으므로 스텁 2개는 여전히 존재합니다 — **스텁을 고친 게 아니라 계약 밖에서
> 우회 연결한 것**입니다. 이 문단은 두 번 뒤집혔으니, 상태를 볼 때는 항상 근거 커밋·날짜를
> 같이 적으세요. 상세: [DATA_FLOW.md](../docs/DATA_FLOW.md) §8-A, [../CLAUDE.md](../CLAUDE.md) 아키텍처 절.

### 4.6 캔버스 모드의 한계 (정직하게 기록)

- 이 모든 규칙 기반 구현은 "제시형"(목표를 먼저 보여주고 따라 쓰게 하는) UI 패턴을
  전제로 합니다. 목표 텍스트를 모르는 자유 필기에서는 획순 채점이 불가능합니다
  (`target_text=None`이면 크기/자간만 채점).
- 위치+모양 기반 매칭은 자모 내 두 획이 극단적으로 겹치거나 사용자가 표준과 완전히 다른
  위치에 그리면 오판할 수 있습니다(코드 docstring에 명시).
- 필압(pressure)은 센서 미지원 기기에서 항상 1.0 고정이라 의미 있는 신호가 아닐 수
  있습니다.
- 실사용자 데이터가 쌓이기 전까지는 이 근사치가 최선이고, `lstm_refine_grouping`/
  `lstm_analyze_stroke_order`의 실제 ML 교체는 데이터 수집 이후 과제로 남아있습니다.

---

## 5. 통합 — 아직 안 된 것 / 알아야 할 함정 모음

### 5.1 아직 안 된 것

- **AI↔백엔드 연동 — 어댑터 구현은 완료(2026-07-18), 백엔드측 반영이 남음.**
  이 브랜치(feature/ai-setup)의 `backend/app/services/ai_adapters.py`에 실구현 연결본이
  있음: 3개 계약 함수(craft_detect_chars → CRAFT 싱글턴 / lstm_* → ai/canvas 구현) +
  `preprocess_image`(백엔드 `image_preprocessing.preprocess_image`와 동일 반환 계약의
  AI 전처리 드롭인, Otsu 도메인 불일치 해소용) + `preprocess_image_full`(REQ-003I-4
  품질/재촬영 판정 포함) + `analyze_size_angle`. 이를 위해 `ai/`를 패키지화(`ai/__init__.py`
  추가, canvas 상대 import 전환)하고 CraftDetector를 프로세스당 1회 로드 싱글턴+Lock으로
  전환함(1차 호출 10.4s → 2차 1.9s 실측). 남은 것:
  1. **브랜치 병합**: `origin/feature/backend-setup`에도 같은 경로에 스텁 버전이 있어
     병합 시 충돌 발생 — **ai-setup 쪽(실구현)을 채택**하면 됨 (계약 문서에 명시된
     의도된 교체).
  2. **백엔드 라우트 반영(백엔드 트랙 결정)**: `image_preprocessing.preprocess_image`를
     어댑터의 AI 전처리로 교체할지, `image_analysis.py`(자체 SFR-005I 구현)를
     `analyze_size_angle`로 교체할지. **탐지 정확도 평가(F1@0.3=0.960)는 전부 AI 전처리
     전제이므로 Otsu 입력과 섞으면 성능 보장 안 됨.**
  3. **좌표계 계약**: AI 전처리는 deskew+리사이즈를 하므로 bbox는 **"전처리 후" 좌표계**다.
     오버레이(SFR-007)는 **전처리 이미지 위에 그리는 것으로 확정**(역변환 불필요,
     `IMPLEMENTATION_PLAN.md` §3.1). ⚠️ 프론트가 **원본 사진 위에 그리면 전부 어긋난다** —
     통합 첫날 터지는 종류의 버그이므로 프론트와 명시적으로 합의할 것. 위험 정리는 `STATUS.md` §3.
  4. **의존성**: 백엔드 requirements.txt에 torch/craft_text_detector 추가 필요
     (canvas 경로는 torch 없이 동작하도록 lazy import 처리돼 있음).
- **캔버스 모드 2단계(실사용자 데이터 fine-tuning)** — 데이터 수집 방법은
  `CANVAS_DATA_PLAN.md`에 제안돼 있으나 팀 논의/구현 전.
- **이미지 모드 CRAFT 파인튜닝** — 3차 시도까지 실패, 근본 원인 미확정(아래 5.2 참고).
- **캔버스 모드의 멀티라인(여러 줄) 처리** — `handwriting_analyzer.py`(이미지 모드)에
  해당하는 행(row) 그룹핑이 캔버스 모드에는 아직 없음. 한 글자씩 연습하는 화면이라면
  당장은 불필요할 수 있음.

### 5.2 CRAFT 파인튜닝 재시도 판단
→ **`STATUS.md` §4(파인튜닝 재도전 판단 메모)** 로 통합. 예전 실패 이유 · 지금 달라진 점 ·
다시 한다면 바꿔볼 가설 · 절대 규칙 · 재사용 자산이 한곳에 정리돼 있음. 상세 원본 경위는
`archive/IMPLEMENTATION_HISTORY.md` §14.6.

### 5.3 개발 환경 관련 함정 (Windows 로컬 개발 시 반복 발생했던 문제)

- **`cv2.imwrite`/`cv2.imread`가 한글 경로에서 조용히 실패**함(Windows). 반드시
  `cv2.imencode` + 수동 파일 쓰기, 또는 바이트 단위로 직접 읽는 방식(`np.frombuffer` +
  `cv2.imdecode`) 사용. 이 저장소의 모든 `debug_*.py`가 이미 이 패턴을 씀 — 새로 스크립트
  짤 때도 그대로 따라할 것.
- PowerShell/cp949 콘솔 인코딩 문제로 한글/이모지 포함 `print()`가 깨지거나 에러날 수
  있음 → `PYTHONIOENCODING=utf-8` 환경변수로 실행.
- Kaggle Internet:Off 환경에서는 `torchvision`의 온라인 ImageNet 가중치 다운로드가 전부
  실패함 — `pretrained_backbone=False`로 고정하고 자체 보유 가중치만 사용.
- AI Hub 데이터셋 경로: `C:\Users\dmack\Downloads\053.대용량 손글씨 OCR 데이터\` (이
  저장소 밖의 별도 다운로드 폴더, 이 세션의 "Additional working directories"로 잡혀있음).

---

## 6. 다음에 할 일 · 우선순위
→ **`STATUS.md`** 로 통합(단일 트래커). 현재 상태·남은 일·미결·팀논의·우선순위가 한곳에 있음.

---

*이 문서는 "새 세션이 아무 사전 지식 없이 읽고 프로젝트를 이어갈 수 있게" 하는 목적으로
작성되었습니다. 코드 자체의 최신 상태는 항상 `git log`와 실제 파일을 우선하고, 이 문서와
어긋나는 부분을 발견하면 이 문서를 업데이트하세요.*
