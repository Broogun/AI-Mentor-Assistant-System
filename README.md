<div align="center">

# 🎓 Nova Coach — AI 강사 수업 코칭 시스템

**강사가 지도안을 보고, 모의수업을 녹화하면, 공통 루브릭 기준으로 근거 있는 피드백을 돌려주는 수업 코치**<br>
점수 계산·근거 대조·접근 제어는 코드가 맡고, LLM은 채점 판단과 피드백 문장만 맡습니다.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Whisper·GPT-412991?logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Onpod-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-실사용·부스_시연-orange)
![Solo](https://img.shields.io/badge/개인_프로젝트-1인_개발-success)

</div>

---

## 📸 예시 화면

<p align="center">
  <img src="docs/screenshots/booth-report.png" alt="AI 수업 코칭 리포트: 루브릭 13개 항목별 점수 막대, 펼친 항목의 1~5점 수준과 근거 발언, 수업 점수 62/100" width="960">
</p>
<p align="center"><sub><b>AI 수업 코칭 리포트</b>: 루브릭 항목을 누르면 1~5점 수준(받은 점수 강조), 판단 이유와 근거 발언, 다음 행동이 펼쳐집니다</sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/home.png" alt="홈: 다음 수업과 지도안 읽기·녹화·피드백 단계, 12차시 진행"></td>
    <td width="50%"><img src="docs/screenshots/lesson.png" alt="수업 지도안: 차시 목록, 학습 목표·수업 형태·준비 자료·수업 흐름"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>홈</b>: 다음 수업과 지도안 → 녹화 → 피드백 진행 단계</sub></td>
    <td align="center"><sub><b>수업 지도안</b>: 12차시 지도안·운영 제안서·루브릭·AI 피드백 기준</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/practice.png" alt="모의수업 녹화: 카메라 미리보기와 지도안 단계별 타임라인"></td>
    <td width="50%"><img src="docs/screenshots/feedback.png" alt="AI 피드백: 100점 환산 총점, 검토 체크리스트 통과, 루브릭 항목별 점수와 잘한 점"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>모의수업 녹화</b>: 브라우저에서 바로 녹화, 지도안 단계를 옆에 띄움</sub></td>
    <td align="center"><sub><b>AI 피드백</b>: 총점·체크리스트 8/8 통과·항목별 점수(근거 없으면 판단 불가)</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/booth-analyzing.png" alt="부스 운영: 녹음 파형과 분석 단계, 실시간 음성 기록과 AI 장면 관찰"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub><b>부스 운영</b>: 녹음을 4배속으로 훑으며 발화·게임 기록·AI 장면 관찰이 실시간으로 쌓이고, 음성 분석 → 루브릭 채점 → 근거 대조 → 자체 검토 → 리포트 단계를 보여 줍니다</sub></td>
  </tr>
</table>

<sub>※ 로컬 실행 화면입니다. AI 피드백 화면은 앱에 들어 있는 예시 세션(가짜 데이터)입니다.</sub>

## ✨ 한눈에 보기

```mermaid
flowchart LR
    A["📖 지도안 읽기<br/>12차시 · 공통 루브릭 13개"] --> B["🎥 모의수업 녹화<br/>브라우저에서 바로"]
    B --> C["🚀 AI 분석 시작<br/>(강사가 직접 누름)"]
    C --> D["📝 AI 피드백 확인<br/>항목별 점수·근거·다음 행동"]
    D -. 다음 차시 .-> A
```

1. **강사 흐름**: 지도안 읽기 → 사이트에서 모의수업 녹화 → AI 분석 시작 → 루브릭 13개 항목별 점수·근거 발언·다음 행동 확인. 차시별 점수 추이가 홈 화면에 쌓입니다.
2. **분석 한 번의 안쪽 (5단계)**: 음성 추출 → 음성 인식 → 채점 → 자체 검토 → **근거 대조(코드)**. 모델이 든 인용이 실제 녹취에 없으면 버리고, 근거가 하나도 없는 점수는 "판단 불가"로 돌립니다.
3. **운영진 흐름**: 강사 가입 승인·정지, 모든 강사의 녹화·피드백 열람. 강사는 본인 기록만 봅니다.

> 초등 STEM 방과후 수업(진로탐험대) 강사들의 수업 품질을 같은 기준으로 맞추기 위해 만든 시스템입니다. 기획·설계·개발·배포·부스 시연까지 **혼자** 진행했습니다.

## 🏗️ 시스템 아키텍처

```mermaid
flowchart TB
    subgraph UI["화면 (Next.js App Router)"]
        H["홈 · 진도"]
        L["지도안 · 루브릭 · 피드백 기준"]
        P["모의수업 녹화<br/>Recorder + IndexedDB 임시 저장"]
        F["피드백 화면<br/>AnalysisPanel · CriterionDetail"]
        AD["강사 관리 (운영진)"]
        BO["부스 운영 /booth"]
    end
    subgraph API["API Routes"]
        S["/api/sessions<br/>업로드 · 재생(Range)"]
        AN["/api/sessions/:id/analyze<br/>202 + 단계 표시"]
        AU["/api/signup · login · admin"]
        C["/api/lessons · rubric · program"]
    end
    subgraph Core["서버 로직 (src/server)"]
        PL["analysis/pipeline.ts<br/>순서 · 동시 실행 제한"]
        AX["audio.ts<br/>ffmpeg 16kHz Opus, 20분 분할"]
        TR["transcribe.ts<br/>Whisper, 무음 환각 제거"]
        FB["feedback.ts<br/>채점 → 검토 → 1회 재작성"]
        GQ["transcript.ts<br/>groundQuote 근거 대조"]
        ST["sessions.ts · users.ts<br/>data/ JSON 저장, scrypt 해시"]
    end
    EXT["OpenAI API<br/>whisper-1 · gpt-4o-mini / gpt-5.4"]
    CT["content/*.json<br/>지도안 12 · 루브릭 13 · 원칙 9 · 체크리스트 8"]

    UI --> API --> Core
    TR --> EXT
    FB --> EXT
    Core --> CT
```

| 층 | 구성 | 위치 |
|---|---|---|
| 화면 | 홈·지도안·녹화·피드백·강사 관리·부스 운영. 녹화 조각은 IndexedDB에 임시 저장, 같은 차시는 한 탭에서만(Web Locks) | `src/app/`, `src/components/` |
| API | 세션 업로드·Range 재생, 분석 시작(202 응답 후 백그라운드), 가입·로그인·운영진 승인 | `src/app/api/` |
| 분석 파이프라인 | 음성 추출 → 인식 → 채점 → 검토 → 근거 대조. 녹취는 저장해 재시도 시 인식을 건너뜀 | `src/server/analysis/` |
| 저장·계정 | 로컬 `data/`(녹화·세션·녹취·계정). 비밀번호 scrypt 해시, 30일 서명 쿠키 | `src/server/sessions.ts`, `users.ts`, `auth.ts` |
| 콘텐츠 | 커리큘럼팀 원본 문서(docx 등)를 JSON으로 추출. 앱은 정리본만 씀 | `content/`, `scripts/extract_content.py` |
| 외부 서비스 | OpenAI 음성 인식(Whisper)과 채점 모델 | `src/server/analysis/openai.ts` |
| 배포 | Docker 이미지(포트 3000), Onpod `--persistent`로 `/workspace/data` 보존 | `Dockerfile`, `.onpodignore` |

## 🔁 파이프라인

### AI 분석 순서 (`src/server/analysis/pipeline.ts`)

| 단계 | 하는 일 | 주체 |
|---|---|---|
| `audio` | 녹화에서 음성만 16kHz 모노 Opus로 뽑아 20분씩 나눈다 (Whisper 25MB 제한) | 코드 (ffmpeg) |
| `transcribe` | 문장별 시각이 붙은 녹취 생성. 지도안 제목·목표를 힌트로 넣고, 무음 구간에서 지어낸 문장(`no_speech_prob`·`compression_ratio`)은 버린다 | Whisper |
| `score` | 지도안 + 루브릭 13개(1~5점 기준 문장) + 피드백 원칙 9개로 항목별 점수·근거·지도안 대조·다음 행동을 JSON Schema(strict)로 받는다 | LLM ✅ |
| `review` | 같은 모델이 검토 체크리스트 8개로 초안을 확인. 통과 못 한 항목이 있으면 지적을 붙여 **한 번** 다시 쓰고 재검토 | LLM ✅ |
| 근거 대조 | 인용이 실제 녹취에 있는지 글자쌍(bigram) 커버리지로 찾아 시각을 바로잡고, 없는 인용은 버린다. 근거 0개인 점수는 "판단 불가" | **코드** |
| 총점 | 배점 × 점수로 100점 환산. 판단 불가 항목은 분모에서 뺀다 | **코드** |

- 분석은 강사가 **"AI 분석 시작"을 눌러야만** 시작합니다. 녹화 음성이 해외(OpenAI) 서버로 가므로 자동 전송하지 않습니다.
- 한 번에 하나만 분석하고, 분석 중 서버가 꺼지면 "분석 실패"로 보여 다시 시도할 수 있습니다.

### 채점 프롬프트의 판단 규칙 (`src/server/analysis/feedback.ts`)

```mermaid
flowchart LR
    D["초안 작성<br/>13개 항목 전부"] --> R["검토자<br/>체크리스트 8개"]
    R -- 모두 통과 --> G["근거 대조 (코드)"]
    R -- 실패 항목 있음 --> W["지적 반영해 1회 재작성"]
    W --> R2["재검토"] --> G
    G --> O["피드백 저장<br/>점수 · 근거 · 다음 행동 · 강점 · 개선점"]
```

| 규칙 | 이유 |
|---|---|
| 4·5점은 기준 문장의 조건이 녹취에서 **직접** 확인될 때만 | "무난해 보여서 4점" 같은 점수 부풀리기 방지 |
| 모의수업(`mock`)에서 강사가 상상해 되받는 학생 대답은 학생 반응으로 보지 않음. 학생 반응이 필요한 항목은 `null` | 혼자 녹화하는 모의수업의 특성 |
| 실제 수업(`live`)은 화자 구분을 믿지 않고 말의 내용으로 강사·학생을 가림. 학생 말을 강사 질문으로 세지 않음 | 교실 녹음의 화자 분리 오류 |
| 발음이 비슷한 오인식(buoyancy→"fluency", 부력→"부럭")은 감점 근거로 쓰지 않음 | 음성 인식 오류를 강사 실수로 오판하지 않기 |
| 몸짓·판서·시범은 녹취에 없으므로 했다고도 안 했다고도 단정하지 않음 | 음성만 보는 분석의 한계를 정직하게 |
| 다음 행동은 "이 장면에서 할 행동 + 실제로 할 말"을 큰따옴표로 | "~을 강조해 보세요" 같은 막연한 조언 금지 |
| 안전(필수) 항목이 4점 미만이면 개선점 맨 앞 | 실습 수업에서 가장 중요한 항목 |

### 공통 루브릭 13개

| 영역 | 항목 (배점) |
|---|---|
| 수업 안내 | 학습 목적 알림(6) · 활동 절차 안내(7) |
| 내용·설명 | STEM 내용 정확성(10) · 눈높이 설명(7) |
| 사고·확인 | 사고를 이끄는 질문(8) · 이해 확인(7) · 이해 증거에 따른 조정(8) |
| 지원·피드백 | 스캐폴딩 조절(7) · 다음 행동 피드백(8) · 피드백 뒤 수행 확인(5) |
| 참여 | 직접 수행 시간 보장(9) · 참여 기회 배분(6) |
| 안전 | **실습 안전수칙 실행·점검(12, 필수)** |

## 🎪 부스 운영 모드 (`/booth`)

전시 부스에서 관람객에게 보여 주는 "레이저 챌린지" 3분 체험 수업 시연 화면입니다. 실제 분석은 미리 해 두고, 화면은 녹음 시각에 맞춰 재생합니다(마이크·카메라 사용 안 함).

| 단계 | 화면 |
|---|---|
| 1. 분석 대기 | 녹음 파형 · 수업 흐름 · 학습 목표. Enter로 시작 |
| 2. 음성 분석 | 4배속으로 훑으며 발화가 받아 적히고, 게임 기록(발사·명중)과 AI 장면 관찰이 함께 뜸 |
| 3. 채점·검토 | 루브릭 채점 → 근거 대조 → 자체 검토 → 리포트 단계와 진행률 |
| 4. 코칭 리포트 | 모의수업 결과지 형식. 항목을 누르면 1~5점 수준·판단 이유·근거 발언·다음 행동. A4 한 장 인쇄·PDF |

시연 자료(`content/booth/`)는 **실제 채점 파이프라인 원본 → 대본 의도와 어긋난 점수를 녹취 근거로 수정 → 같은 검토 체크리스트로 재검증** 순서로 만들어, 손본 결과도 파이프라인과 같은 기준을 통과하게 했습니다.

## 🧭 원칙

| | 원칙 |
|---|---|
| 🧮 | **점수 계산은 코드가.** 100점 환산·판단 불가 처리·평균은 코드, LLM은 항목별 1~5점 판단만 |
| 🔍 | **근거 없는 점수는 없다.** 모든 점수는 실제 녹취 발언과 시각으로 추적 가능해야 하며, 대조에 실패하면 점수를 지움 |
| 🙋 | **전송은 사람이 결정.** 녹화 음성은 강사가 버튼을 눌러야 외부로 나감. 실제 수업 녹취 분석 스크립트는 이름 가리기(`--redact`)와 `--dry` 지원 |
| 🔒 | **영상은 저장소 밖에.** 녹화·녹취·계정(`data/`)과 회사 원본 문서는 git 제외. 미성년자 음성이 담길 수 있음 |
| 🗣️ | **행동을 말한다, 사람이 아니라.** 해요체, 2인칭, 바꿀 수 있는 행동과 실제로 할 말 중심 |

> ⚠️ AI 피드백 품질 평가는 지어낸 대본을 음성 합성한 가짜 녹취로 합니다. 사람 검토 단계(강사·관리자가 AI 피드백 확인)는 아직 없습니다.

---

## 🚀 시작하기

Node.js 20 이상이 필요합니다. ffmpeg는 `ffmpeg-static`으로 함께 설치됩니다.

```bash
git clone https://github.com/Broogun/AI-Mentor-Assistant-System.git
cd AI-Mentor-Assistant-System
npm install
cp .env.example .env.local   # OPENAI_API_KEY, OPENAI_MODEL 채우기
npm run dev                  # http://localhost:3000
```

`.env.local`은 Git에서 제외됩니다. 로컬 개발 중 `LOCAL_NO_LOGIN=1`이면 이 컴퓨터에서는 로그인 없이 "로컬 관리자"로 들어옵니다(배포 이미지에서는 무시).

원본 문서가 바뀌면 콘텐츠를 다시 추출합니다.

```bash
python scripts/extract_content.py
```

### 실제 수업 녹취 분석 (클로바노트)

```bash
# --dry: OpenAI로 보내지 않고 변환 결과만 확인
npx vite-node --config vitest.config.mts scripts/analyze-clova.ts -- <녹취.txt> --redact 이름1,이름2 --dry
```

결과는 git 제외 폴더 `data/external/`에 JSON·Markdown으로 남습니다.

## ✅ 검증

```bash
npm test           # 단위 + 화면·API 테스트 전부
npm run test:unit  # Vitest: 총점 계산, 근거 대조, 구간 재생, 접근 권한, 지도안·루브릭 구조
npm run test:e2e   # Playwright: 녹화 복구·탭 잠금(가짜 카메라), 업로드 제한, 접속 제한, 부스 화면
```

화면·API 테스트는 따로 빌드한 서버(3200번)와 `test-data/` 폴더를 써서 개발 서버와 실제 녹화를 건드리지 않습니다.

AI 피드백 품질은 실제 OpenAI API로 따로 평가합니다(유료, `npm test`에 미포함).

```bash
npm run eval:ai                                       # .env.local의 모델로
EVAL_MODELS=gpt-4o-mini,gpt-5.4-mini npm run eval:ai  # 여러 모델 비교 → test-results/eval/
```

평가 녹취(`tests/eval/fixtures/`)에는 일부러 약점(안전 안내 한 마디, 자원자만 발표, 학생 발언 없음)을 넣어 AI가 잡아내는지 확인합니다.

## 🛡️ 녹화 보호 · 접근 제어

| 관점 | 코드가 막는 것 | 위치 |
|---|---|---|
| 녹화 유실 | 녹화 조각을 IndexedDB에 임시 저장해 새로고침·이동 뒤 이어서 제출. 같은 차시는 한 탭에서만 녹화(Web Locks) | `src/lib/draftStore.ts`, `src/components/Recorder.tsx` |
| 업로드 | 1개 1GB, 전체 20GB(`RECORDINGS_QUOTA_GB`), 디스크 여유 2GB 유지, 동시 2개, WebM/MP4만 | `src/app/api/sessions/route.ts`, `src/server/sessions.ts` |
| 계정 | 가입 후 운영진 승인 필요, 정지하면 즉시 차단, 마지막 운영진은 해제·정지 불가 | `src/server/users.ts`, `auth.ts`, `src/proxy.ts` |
| 열람 범위 | 강사는 본인 녹화·피드백만, 운영진은 전체 | `src/server/viewer.ts` |
| 배포 | 검색 노출 차단(`robots.ts`), 업로드 제외 목록(`.onpodignore`), 비밀 값은 `.env.onpod`(git 제외) | `Dockerfile`, `src/app/robots.ts` |

## 📡 API

| 경로 | 내용 |
|---|---|
| `GET /api/lessons`, `/api/lessons/:no` | 차시 목록, 차시 지도안 전체 |
| `GET /api/rubric` · `/api/feedback-standard` · `/api/program` | 공통 루브릭 13개 · 피드백 원칙 9개와 체크리스트 8개 · 교육 운영 제안서 |
| `GET/POST /api/sessions` | 모의수업 녹화 목록, 녹화 업로드 |
| `GET /api/sessions/:id`, `/api/sessions/:id/media` | 세션 정보(분석 상태 포함), 녹화 영상 Range 재생 |
| `POST /api/sessions/:id/analyze` | AI 분석 시작(202). 진행은 `status`·`analysis.stage`로 확인 |
| `POST /api/signup` · `/api/login` · `/api/logout` | 가입 신청, 로그인, 로그아웃 |
| `POST /api/admin/users/:id` | 운영진의 계정 승인·정지·운영진 지정 |

## 🙋 개인 프로젝트 · 담당 범위

1인 프로젝트로 전 과정을 직접 했습니다.

| 영역 | 한 일 |
|---|---|
| 기획·요구 정리 | 커리큘럼팀 원본 문서(지도안·루브릭·피드백 명세) 검토, 요청자 흐름 정리, 범위 결정 |
| 데이터 | 원본 문서 → 지도안 12차시·루브릭·피드백 기준 JSON 추출 스크립트 |
| AI 파이프라인 | 음성 추출·인식, 채점·검토 프롬프트와 JSON Schema, 근거 대조 알고리즘, 모의/실제 수업 모드 |
| 웹앱 | Next.js 화면 전체, 녹화 복구·탭 잠금, 계정·운영진 승인, 접근 제어 |
| 평가·테스트 | Vitest 단위, Playwright E2E(가짜 카메라), 모델 비교 eval |
| 배포·운영 | Docker·Onpod 배포, 전시 부스 시연 화면과 A4 리포트 |

## 📁 폴더

| 위치 | 내용 |
|---|---|
| `src/app/` | 화면과 API (Next.js 16 App Router) |
| `src/components/` | 녹화기, 분석 패널, 루브릭 상세, 부스 화면(`booth/`) |
| `src/server/` | 콘텐츠 읽기, 세션·계정 저장, 인증·열람 권한 |
| `src/server/analysis/` | 음성 추출 → 인식 → 채점·검토 → 근거 대조 |
| `content/` | 지도안·루브릭·피드백 기준·제안서 JSON, 부스 시연 자료(`booth/`) |
| `scripts/` | 원본 문서 추출, 클로바노트 녹취 분석, 부스 피드백 생성 |
| `tests/` | `unit/`(Vitest), `e2e/`(Playwright), `eval/`(AI 피드백 평가) |
| `docs/design/` | 화면 디자인 시안 |
| `data/` | 녹화·세션·녹취·계정 (git 제외) |
| `보류/` | 이전 설계(Python 공통 스키마 `nova_core`, TTS 비교 실험, 결정 리포트) |

## 🚧 아직 안 된 것

- 분석을 마친 녹화의 재분석, 사람 검토 단계
- 저장소: 로컬 `data/` → 배포 시 Supabase로 전환 예정
- 비밀번호 찾기·변경
- 표준 강의 영상

## 🗄️ 이전 버전

- 초기 설계는 Python 모노레포(`apps/` · `services/asr` · `services/llm` · `packages/core`)와 공통 스키마 v0(`nova_core`: 지도안·세션·이벤트·채점 모델)였습니다. 웹앱 하나로 방향을 바꾸면서 `보류/`에 남겨 두었습니다.
- 모의수업 음성 처리 흐름과 로컬 TTS 비교 실험(MeloTTS vs CosyVoice 2) 기록은 `보류/docs/reports/`에 있습니다.
