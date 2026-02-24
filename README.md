# 🦞 openclaw-cli

OpenClaw 인터페이스 테스트 **1단계 — CLI (터미널)**

gcube 워크로드 컨테이너에서 git clone 후 실행하는 방식으로 동작합니다.

---

## 사전 준비

- Google AI Studio API 키 발급 (무료, 신용카드 불필요)
  👉 https://aistudio.google.com/apikey
- Node.js 22 이상 (컨테이너 환경에는 이미 포함됨)

---

## 실행 방법

### 1. Clone
```bash
git clone https://github.com/[your-username]/openclaw-cli.git
cd openclaw-cli
```

### 2. 환경변수 설정
```bash
cp .env.example .env
```
`.env` 파일을 열고 API 키 입력:
```
GEMINI_API_KEY=여기에_발급받은_키_입력
```

### 3. Setup (최초 1회)
```bash
bash setup.sh
```
→ `~/.openclaw/openclaw.json` 및 `~/.openclaw/agents/main/agent/auth-profiles.json` 자동 생성

### 4. 실행
```bash
bash run.sh
```

---

## 테스트 성공 기준

| 레이어 | 명령어 | 성공 기준 |
|--------|--------|----------|
| 1. 설치 확인 | `openclaw --version` | 버전 번호 출력 |
| 2. 설정 확인 | `openclaw doctor` | 오류 없이 완료 |
| 3. AI 응답 확인 | `openclaw agent --agent main --message "Hello, what can you do?"` | AI 텍스트 응답 출력 |

---

## 파일 구조

```
openclaw-cli/
├── README.md        ← 실행 방법 (이 파일)
├── setup.sh         ← 최초 1회: ~/.openclaw 설정 자동 생성
├── run.sh           ← gateway 실행 + 테스트 안내
├── .env.example     ← API 키 형식 가이드 (git 추적됨)
├── .env             ← 실제 API 키 (git 무시됨)
└── .gitignore
```

---

## 문제 해결

**API 키 오류**
→ `.env` 파일의 `GEMINI_API_KEY` 값 확인

**gateway 실행 실패**
→ `cat ~/.openclaw/gateway.log` 로 로그 확인

**rate limit 에러**
→ 1~2분 대기 후 재시도 (무료 플랜: 분당 10회 제한)