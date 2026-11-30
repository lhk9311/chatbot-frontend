# SoftDesk AI — 소프트웨어 라이선스 헬프데스크 챗봇 (Frontend)

사내 소프트웨어 설치·라이선스·반납 문의 챗봇의 React 화면입니다.
FAQ 버튼으로 자주 묻는 질문을 바로 보내거나 자유롭게 질문할 수 있고, 답변은 Socket.IO로 실시간 수신합니다.

- Backend: [chatbot-backend](https://github.com/lhk9311/chatbot-backend) — FAQ 매칭, AI fallback 로직은 백엔드 README 참고
- 블로그: [AWS EC2 배포 정리](https://lhk9311.tistory.com/12)

<img src="./images/chatbot1.png" width="800"/>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| UI | React 19 (Create React App) |
| 통신 | Socket.IO Client 4, Axios |
| 스타일 | 컴포넌트 내 CSS, 미디어쿼리 반응형 (768px / 480px) |
| 배포 | `npm run build` 결과물을 EC2 Nginx로 서빙 |

## 화면 구성

| 영역 | 내용 |
|---|---|
| SW 자산 목록 (사이드바) | 사내 소프트웨어 16종과 라이선스 유형(기간제/계정형, 영구제/키형), 이름 검색. 모바일에서는 드로어로 전환 |
| FAQ 카테고리 | 신청/승인, 재고/구매, 설치, 라이선스/키, 기간제/갱신, 반납/이관, NetHelper, 기술지원. 질문 버튼을 누르면 바로 전송 |
| 채팅 | 사용자/봇 말풍선, 전송 시각, 응답 대기 표시 |
| 미처리 문의 | FAQ로 답하지 못하고 AI로 넘어간 질문 최근 3건 |

## 데이터 흐름

```mermaid
sequenceDiagram
    participant U as 화면 (App.js)
    participant B as Backend

    Note over U: 최초 렌더링
    U->>B: GET /messages
    B-->>U: 이전 대화 → chatList 복구
    U->>B: socket 연결 + 이벤트 리스너 등록

    Note over U: 질문 전송
    U->>U: 내 말풍선 추가, isLoading = true
    U->>B: emit("chat message", text)
    B-->>U: on("chat response", reply)
    U->>U: 봇 말풍선 추가, isLoading = false
    B-->>U: on("admin-request", data) (AI로 넘어간 질문일 때)
    U->>U: 미처리 문의 목록 앞에 추가
```

## 구현 포인트

### 소켓 연결은 한 번만, 리스너는 정리

```javascript
const socket = io(BACKEND_URL);          // 컴포넌트 밖: 렌더링마다 새 연결이 생기지 않음

useEffect(() => {
  socket.on("chat response", handler);
  socket.on("admin-request", handler2);
  return () => {                          // cleanup: 리스너 중복 등록 방지
    socket.off("chat response");
    socket.off("admin-request");
  };
}, []);
```

개발 모드의 `React.StrictMode`는 effect를 일부러 두 번 실행합니다. cleanup이 없으면 리스너가 두 번 등록되어 답변이 두 번 출력됩니다.

### 백엔드 주소는 환경변수로

```javascript
const BACKEND_URL = process.env.REACT_APP_BACKEND_URL || "http://52.78.28.91:4000";
```

로컬은 `.env`의 `http://localhost:4000`, 배포 빌드는 서버 주소를 씁니다.
`REACT_APP_` 변수는 빌드할 때 JS 파일에 그대로 박히므로 **API 키 같은 비밀값은 절대 넣으면 안 됩니다.** OpenAI 키를 백엔드에만 두는 이유이기도 합니다.

## 트러블슈팅

### 한글 입력 후 Enter 시 마지막 글자가 한 번 더 전송됨

| | |
|---|---|
| 문제 | "설치"를 입력하고 Enter를 누르면 "설치"와 "치"가 따로 전송되는 경우가 있음 |
| 원인 | 한글은 IME가 글자를 조합하는 중에도 `keydown`이 발생함. 조합 중 Enter와 조합 완료 후 Enter로 이벤트가 두 번 처리됨 |
| 해결 | `e.nativeEvent.isComposing`이 `true`면(조합 중) 무시 |

```jsx
onKeyDown={(e) => {
  if (e.key === "Enter" && !e.nativeEvent.isComposing) sendMessage();
}}
```

### AI 답변 줄바꿈이 표시되지 않음

| | |
|---|---|
| 문제 | AI 답변의 `\n`이 화면에서 한 줄로 붙어 나옴 |
| 원인 | HTML은 기본적으로 연속 공백과 줄바꿈을 공백 하나로 합침 |
| 해결 | 말풍선에 `white-space: pre-line` 적용 |

### 클론 후 실행 시 `Module not found: axios`

| | |
|---|---|
| 문제 | 새로 클론해서 `npm install` 하면 `axios`를 찾지 못해 빌드 실패 |
| 원인 | 코드는 `axios`를 쓰는데 `package.json` 의존성에 빠져 있었음 (로컬에만 설치돼 있었음) |
| 해결 | `package.json`에 `axios` 추가 |

## 실행 방법

```bash
npm install
npm start          # http://localhost:3000, 백엔드는 .env 의 REACT_APP_BACKEND_URL
npm run build      # 배포용 정적 파일 → build/
```

백엔드 `.env`의 `CORS_ORIGINS`에 프론트 주소가 있어야 연결됩니다.

## 개선할 점

### 서버 데이터와 화면 데이터가 따로 놀음

- FAQ 카테고리와 질문 버튼(`faqCategoryMap`), 소프트웨어 목록(`softwareList`)이 `App.js`에 하드코딩되어 있습니다.
  FAQ를 DB에 추가해도 버튼에는 안 나옵니다.
- `/chat/faqs`를 호출해서 `faqList`에 받아 두지만 화면에서 쓰지 않습니다. 이 데이터로 카테고리와 버튼을 만들면 FAQ 관리가 DB 한 곳으로 모입니다.

### 사용자 화면과 관리자 화면이 섞여 있음

- 미처리 문의 패널이 일반 사용자 화면에 있어서 **다른 사람이 한 질문이 보입니다.** 관리자 페이지로 분리하고 권한을 확인해야 합니다.
- 새로고침하면 미처리 문의가 사라집니다 (DB에 저장하지 않고 소켓 이벤트로만 받음).
- 대화 이력도 사용자 구분 없이 전체를 불러옵니다.

### 상태 처리

| 현재 | 문제 | 개선 |
|---|---|---|
| `isLoading` boolean 하나 | 답변을 기다리는 중에 질문을 또 보내면 첫 답변에 로딩이 꺼짐 | 대기 중 전송 버튼 비활성화, 또는 질문마다 ID를 붙여 응답과 매칭 |
| FAQ 답변에도 "AI 답변 생성중" 표시 | 실제로는 DB 조회만 하는 경우에도 AI가 답하는 것처럼 보임 | "답변 준비 중"처럼 중립적인 문구 |
| 헤더의 `LIVE` 배지가 고정 | 서버가 꺼져도 LIVE로 보임 | `socket.on("connect" / "disconnect")`로 연결 상태 표시 |
| 소켓/HTTP 오류 시 화면 반응 없음 | 사용자는 계속 기다리게 됨 | 응답 타임아웃과 오류 메시지 |

### 코드 구조

- `App.js` 한 파일에 600줄 (CSS 문자열 포함). `Sidebar`, `FaqPanel`, `ChatBox`, `PendingPanel`처럼 컴포넌트로 나누고 CSS는 파일로 분리하면 읽기 쉬워집니다.
- 사이드바 목록이 데스크톱/모바일에 같은 JSX로 두 번 작성되어 있습니다. 컴포넌트 하나로 재사용할 수 있습니다.
- 메시지 목록의 `key`가 배열 index입니다. 지금은 뒤에만 추가돼서 문제없지만, 삭제나 정렬이 생기면 서버의 메시지 `id`를 써야 합니다.
