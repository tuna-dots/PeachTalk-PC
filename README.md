# PeachTalk PC

> **Windows · macOS PC 전용 · 100% 로컬 오프라인 공개판**  
> 블루 아카이브 전체 학생 152명과 나누는 모모톡 스타일 AI 데스크톱 메신저

![PeachTalk PC 사용 가이드](docs/peachtalk-pc-guide-v6.png)

---

## 실제 화면 미리보기

### 동아리 · 자유 조합 단톡방 & 152명 공식 호칭 · 기억 연동
![PeachTalk PC 단톡방 및 공식 호칭·기억 연동 미리보기](docs/preview-groupchat.png)

### 카톡 PC 스타일 독립 채팅 창 & 블아 SD 이모티콘 36종
![PeachTalk PC 멀티 윈도우 및 SD 이모티콘 미리보기](docs/preview-multiwindow-v2.png)

### 투명한 기억 메모 · 감정 시스템 & 시크릿 임시 채팅 창
![PeachTalk PC 투명한 기억 메모 및 시크릿 임시 채팅 미리보기](docs/preview-profile-secret.png)

---

## 다운로드

**[최신 버전 다운로드 (Release v1.0.0)](https://github.com/tuna-dots/PeachTalk-PC/releases/latest)**

- **Windows (10 / 11 · 64-bit):** **`PeachTalk-PC-Windows.zip`** — 압축을 풀고 폴더 안의 **`peachtalk.exe`**를 실행하면 별도 설치 없이 바로 사용할 수 있습니다.
- **macOS (12 Monterey 이상 · Apple Silicon / Intel):** **`PeachTalk-PC-macOS.zip`** — 압축을 풀고 **`PeachTalk.app`**을 `응용 프로그램(Applications)` 폴더로 옮겨 실행하세요.
  - *macOS 최초 실행 시 Apple 개발자 서명이 없는 앱 경고가 뜨면, 터미널에서 아래 한 줄을 실행한 뒤 열면 정상 실행됩니다:*
    ```bash
    xattr -cr /Applications/PeachTalk.app
    ```

---

## 주요 기능

- **전체 학생 152명 & SD 프로필:** 공식 프로필·대사·상태 메시지를 반영한 152명 전원 수록, 학원 필터·검색·최애 상단 고정 지원
- **동아리·자유 조합 단톡방 & 공식 호칭·기억 연동:** 동아리 전체를 원클릭으로 모으거나 원하는 학생(2~8명)을 자유롭게 골라 단톡방에서 대화 가능! 152명 공식 상호 호칭(1,282쌍)·1인칭과 학년/나이 설정이 자동 적용되며, 자연스러운 티키타카와 닫힌 방 자율 수다(수면 시간 보호), 단톡방 자체 기억 + 참여 학생 전원의 1:1 기억 자동 연동을 지원합니다.
- **카톡 PC판 스타일 독립 채팅 창:** 메인 목록 창에서 학생·단톡방을 누르면 별도 창으로 열려 여러 방을 동시에 대화 가능 (백그라운드 응답 유지, 14인치 고DPI·전체화면 위 팝업 최적화, 임시 시크릿 채팅 창 지원)
- **블아 SD 이모티콘 36종 & 이모지 피커:** 응원·사과·말잇못·멘붕·아무 생각 없음 등 36종 투명 SD 이모티콘과 4개 카테고리 이모지 제공
- **투명한 감정 & 2차창작 밈 ON/OFF:** 대화 흐름에 따라 변하는 투명한 감정 상태와 설정에서 켜고 끌 수 있는 2차창작 밈 반영
- **랜덤 선톡 & 데스크톱 알림 · 수면 보호:** 고정한 학생 또는 대화한 학생이 자연스러운 랜덤 간격으로 먼저 말을 걸며(Windows·macOS 시스템 알림 지원), 설정한 수면 시간에는 알림과 감정 쌓임이 멈춥니다.
- **투명한 기억 메모 & 자유로운 편집:** 학생별 기억(최대 15줄)과 성격·말투 지침 직접 수정, 보낸 메시지 수정, 특정 시점 되돌리기, 전체 초기화 지원

---

## 1분 시작 가이드

1. **[Release v1.0.0](https://github.com/tuna-dots/PeachTalk-PC/releases/latest)** 에서 OS에 맞는 파일(`PeachTalk-PC-Windows.zip` 또는 `PeachTalk-PC-macOS.zip`)을 다운로드해 압축을 풉니다.
2. Windows는 `peachtalk.exe`, macOS는 `PeachTalk.app`을 실행합니다.
3. 우측 상단 **톱니바퀴(설정)** 에서 **ChatGPT로 로그인**하거나 **Claude(Anthropic) · OpenAI · Gemini · Grok(xAI) API 키**, **로컬 CLI (`claude` · `codex` · `gemini` · 사용자 지정 CLI)**, 또는 로컬 Ollama를 연결합니다. *(BYOK 모델 칸의 새로고침 버튼으로 최신 모델 목록을 바로 불러올 수 있습니다!)*
4. 상단 **선생님 소개**에 본인의 소개와 수면 시간을 적어 두고 대화를 시작하세요!

---

## 보안 & 개인정보 안내

- 본 공개판은 외부 동기화 서버가 전혀 없는 **100% 로컬 오프라인 PC 전용판**입니다.
- 모든 대화 내용, 기억 메모, ChatGPT 로그인 토큰과 API 키는 오직 사용자의 PC 내부에만 저장됩니다.
- 본 앱은 블루 아카이브(Blue Archive)에서 영감을 받아 제작된 비공식 팬 프로젝트이며, 사용자가 본인의 AI 계정을 직접 연결해 사용합니다.
