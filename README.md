<p align="center">
  <img src="./src/assets/humming-bird-title.svg" alt="Humming Bird" width="500" />
</p>

<p align="center"><b>허밍과 간단한 선택만으로 AI가 음악을 만들어주는 웹 서비스</b></p>

<p align="center">중앙대학교 소프트웨어학부 캡스톤디자인 · 프론트엔드 레포지토리</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/172c6083-0238-48f4-abf7-25e66eafacb6" alt="Humming Bird 서비스 화면" width="90%" />
</p>

<br>

## 💡 개발 배경

떠오른 멜로디를 음악으로 완성하려면 악기 연주나 작곡 지식이 필요합니다.<br>
Humming Bird는 전문 지식이 없어도 허밍과 몇 가지 선택만으로 음악을 만들 수 있도록 돕습니다.

| 기존 방식 | Humming Bird |
|---|---|
| 악기를 연주하거나 악보를 작성 | **허밍**을 녹음하거나 업로드 |
| 작곡 프로그램의 사용법을 학습 | 질문에 답하며 **단계별로 선택** |

<br>

## 🧭 사용 흐름

| 1. 허밍 입력 | 2. 스타일 선택 |
|:---:|:---:|
| <img src="docs/images/step1-humming.png" width="400" alt="허밍 업로드 및 녹음 화면"> | <img src="docs/images/step2-style.png" width="400" alt="키 선택 화면"> |
| 파일을 업로드하거나 브라우저에서 녹음 | 장르, 분위기, 키 등을 단계별로 선택 |
| **3. 음악 생성** | **4. 결과 확인** |
| <img src="docs/images/step3-generating.png" width="400" alt="생성 중 미니게임 화면"> | <img src="docs/images/step4-result.png" width="400" alt="생성 결과 화면"> |
| 생성되는 동안 미니게임 제공 | 재생, 다운로드, 보관함 저장 |

<details>
<summary><b>단계별 상세 설명</b></summary>

<br>

| 단계 | 주요 기능 |
|:---:|---|
| **1. 허밍 입력** | ① 시작·메인·끝 세 구간으로 나누어 입력 (메인 필수)<br>② MP3 파일 업로드 또는 브라우저 녹음<br>③ 업로드 전 미리 듣기 |
| **2. 스타일 선택** | ① 장르 → 분위기 → 악기 → 키 → 길이 → 템포 순서로 선택<br>② 선택한 장르에 맞는 분위기 제시<br>③ 검토 화면에서 원하는 항목만 수정 |
| **3. 음악 생성** | ① 생성 요청을 작업으로 등록<br>② 3초 간격으로 완료 여부 확인<br>③ 대기 중 미니게임 제공 |
| **4. 결과 확인** | ① 생성된 음악 재생 및 다운로드<br>② 이름을 지정해 보관함에서 관리 |

현재 AI 음악 생성에는 메인 멜로디, 장르, 분위기, 길이가 반영됩니다.

</details>

<br>

## 🔧 핵심 구현

| 과제 | 해결 방법 | 기술 |
|---|---|---|
| 음악 생성에 오랜 시간이 걸림 | 요청과 결과 수신을 분리하고 완료 여부를 주기적으로 확인 | Job 폴링 |
| 페이지를 이동하면 선택한 값이 사라짐 | 단계마다 선택값을 저장하고 검토 화면에서 복원 | sessionStorage |
| 생성이 끝날 때까지 기다려야 함 | 대기 화면에서 즐길 수 있는 미니게임 구현 | Canvas API |
| 페이지가 많아 처음 불러올 코드가 많음 | 화면에 필요한 페이지만 나누어 로드 | React.lazy |

<br>

## 🏗️ 시스템 구조

```mermaid
flowchart LR
    Web["웹<br/>React"] -->|허밍 업로드 · 생성 요청| API["백엔드<br/>Spring Boot"]
    Web -.->|3초마다 상태 확인| API
    API --> DB[("AWS RDS<br/>MySQL")]
    API --> S3[("AWS S3")]
    API -->|멜로디 + 스타일| AI["AI 서버<br/>FastAPI"]
    subgraph GEN["음악 생성"]
        BP["Basic Pitch<br/>허밍의 음 추출"] --> MG["MusicGen<br/>음악 생성"]
    end
    AI --> GEN
```

- **비동기 처리**: 백엔드는 생성 요청을 작업으로 등록해 바로 응답합니다. 프론트엔드는 작업 번호로 완료 여부를 최대 5분 동안 확인합니다.
- **음악 생성**: AI 서버는 허밍에서 음을 추출한 뒤, 그 멜로디와 선택한 스타일을 바탕으로 음악을 만듭니다.

<details>
<summary><b>인증과 데이터 저장 방식</b></summary>

<br>

로그인하면 발급되는 JWT를 저장하고, API를 요청할 때 `Authorization` 헤더에 담아 전송합니다.

| 저장소 | 저장하는 데이터 | 유지 범위 |
|---|---|---|
| `sessionStorage` | 단계별 선택값, 마지막 생성 결과 | 브라우저 탭 |
| `localStorage` | JWT, 사용자 정보, 보관함 목록 | 브라우저 |
| AWS S3 | 업로드한 허밍, 생성된 음악 | 서버 |

</details>

<br>

## 🛠️ 기술 스택

| 영역 | 기술 |
|---|---|
| **프론트엔드** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **백엔드** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **AI** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![MusicGen](https://img.shields.io/badge/MusicGen-0467DF?style=flat-square&logo=meta&logoColor=white) ![Basic Pitch](https://img.shields.io/badge/Basic%20Pitch-1DB954?style=flat-square&logo=spotify&logoColor=white) |
| **인프라** | ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square) ![AWS RDS](https://img.shields.io/badge/AWS%20RDS-527FFF?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) |

<br>

## 🚀 실행 방법

Node.js 20.19 이상이 필요합니다.

```bash
npm install
npm run dev
```

개발 서버는 `/api` 요청을 로컬 백엔드(`http://localhost:8080`)로 전달합니다. 백엔드 실행 방법은 [Back-End 레포지토리](https://github.com/CAU-Capstone1/Back-End#readme)에 있습니다.

<details>
<summary><b>환경 변수와 배포용 빌드</b></summary>

<br>

```bash
# .env.development (기본값을 사용하면 생략 가능)
VITE_API_BASE_URL=/api

# .env.local (선택) 개발 서버가 연결할 백엔드 주소
API_PROXY_TARGET=http://localhost:8080

# .env.production
VITE_API_BASE_URL=https://your-backend-url/api
```

```bash
npm run build
npm run preview
```

</details>

<details>
<summary><b>폴더 구조</b></summary>

<br>

```
src/
├── api/          # 백엔드 API 호출 (인증, 업로드, 작곡 요청, 상태 확인)
├── components/   # 공통 UI, 녹음·업로드, 미니게임
├── hooks/        # 오디오 재생, 상태 확인, 자동 저장
├── layout/       # 공통 레이아웃
├── lib/          # API 클라이언트
├── pages/        # 화면 14개
├── router/       # 라우팅
└── utils/        # 인증, 선택값·보관함 저장, 다운로드
```

</details>

<br>

## 📁 레포지토리

| 레포 | 내용 |
|---|---|
| **Front-End** (현재) | 웹 프론트엔드 |
| [Back-End](https://github.com/CAU-Capstone1/Back-End) | 인증, 파일 저장, 생성 작업 관리 |
| [AI](https://github.com/CAU-Capstone1/AI) | 허밍 분석, 음악 생성 서버 |
