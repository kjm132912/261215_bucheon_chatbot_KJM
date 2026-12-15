# 261215_bucheon_chatbot_KJM

Groq API로 만든 서울 행사·소식 웹 챗봇 **"서울의 축제"**

## 기능

- 서울의 축제·전시·공연·팝업스토어를 물어보면 **최근 30일 안에 올라온 네이버 뉴스·블로그 글**에서 찾아 줍니다.
- 질문에 맞는 글을 최대 5개 골라 **한 줄 요약 + 날짜·출처**와 함께 보여주고, 제목을 누르면 원문으로 이동합니다.
- 서울 밖 지역(부산, 인천 등) 질문에는 "서울만 안내해요"로 답하고, 인사·잡담에는 일반 대화로 답합니다.
- Groq 무료 한도가 소진되면 **Gemini API로 자동 전환**됩니다.
- AI는 글 번호만 고르고 제목·날짜·링크는 네이버 데이터로 채우기 때문에, **없는 행사를 지어내지 않습니다.**

## 파일 구성

```
261215_bucheon_chatbot_KJM/
├── app.py               # Flask 서버: 질문 분류 → 네이버 검색 → AI 글 고르기 → 답변 조립
├── templates/
│   └── index.html       # 채팅 화면: 답변의 [[글 제목]]을 원문 링크로 바꿔 표시
├── requirements.txt     # 필요 라이브러리 (flask, groq, python-dotenv, httpx)
├── .env.example         # API 키 견본 (실제 키는 .env에 작성)
├── .gitignore           # .env, __pycache__ 등 커밋 제외 목록
└── README.md
```

## 설치

```
python -m pip install -r requirements.txt
```

## API 키 설정

`.env.example`을 복사해 `.env`를 만들고 키를 입력합니다.

```
GROQ_API_KEY=발급받은_groq_키
GEMINI_API_KEY=발급받은_gemini_키   # 선택, Groq 한도 소진 시 사용
NAVER_CLIENT_ID=발급받은_client_id
NAVER_CLIENT_SECRET=발급받은_client_secret
```

| 키 | 발급 위치 |
|---|---|
| Groq | https://console.groq.com/keys |
| Gemini | https://aistudio.google.com/apikey |
| 네이버 | [NAVER API HUB](https://www.ncloud.com/product/applicationService/naverApiHub) 콘솔 → Application 등록 (API 선택: **뉴스**, **블로그**) → API 관리 → **인증 정보**에서 Client ID / Secret 확인 |

- 기존 네이버 개발자센터(developers.naver.com) 키와는 호출 주소·헤더가 다릅니다.
  이 프로젝트는 API HUB 방식(`X-NCP-APIGW-API-KEY-ID`, `X-NCP-APIGW-API-KEY`)을 사용합니다.
- `.env`는 `.gitignore`에 포함돼 있어 깃허브에 올라가지 않습니다. **키를 절대 커밋하지 마세요.**

## 실행

```
conda activate base
python app.py
```

실행하면 브라우저에 채팅 화면(http://127.0.0.1:5000)이 자동으로 열립니다. 열리지 않으면 직접 접속하세요.
서버를 끌 때는 터미널에서 `Ctrl+C`를 누릅니다. 코드를 고친 뒤에는 서버를 껐다가 다시 실행해야 반영됩니다.

예) `이번 주말 서울 축제 알려줘`, `요즘 성수동 팝업스토어 뭐 있어?`, `서울에서 볼 만한 전시회 추천해줘`

## 동작 흐름도 (Flowchart)

```mermaid
flowchart TD
    U["사용자 질문<br/>예: 이번 주말 서울 축제 알려줘"] --> Q["① AI: 검색어 추출<br/>(Groq, 실패 시 Gemini)"]
    Q --> C{"질문 종류"}
    C -->|"행사 질문 아님<br/>(인사, 잡담)"| G["AI가 일반 대화로 답변<br/>(행사 이름은 말하지 못함)"]
    C -->|"서울 밖 지역<br/>(부산, 인천 등)"| O["고정 문구<br/>'서울만 안내해요'"]
    C -->|"서울 행사 질문<br/>예: 서울 크리스마스 축제"| N["② 네이버 뉴스 10건 + 블로그 10건 검색"]
    N --> F["최근 30일 글만 남기고<br/>같은 제목 제거, 최신순 정렬"]
    F --> E{"결과가 있나?"}
    E -->|"없음"| NF["고정 문구<br/>'찾지 못했어요'"]
    E -->|"있음"| P["③ AI: 번호와 한 줄 요약만 선택 (최대 5개)"]
    P --> S["④ 서버가 번호로 제목·날짜·출처·링크를 채움"]
    S --> A["⑤ 화면 출력<br/>🔗 제목 클릭 → 원문"]
    G --> A
    O --> A
    NF --> A
```

| 단계 | 하는 일 | 누가 |
|---|---|---|
| ① 검색어 추출 | 질문을 `서울 크리스마스 축제` 같은 검색어로 바꾸고, 행사 질문인지·서울인지 분류 | AI |
| ② 글 검색 | 네이버 뉴스·블로그 검색, 최근 30일 글만 남김 | 서버 |
| ③ 글 고르기 | 목록 번호와 한 줄 요약만 JSON으로 선택 (제목은 쓰지 못함) | AI |
| ④ 답변 조립 | 번호로 글을 찾아 제목·날짜·출처·링크를 네이버 데이터로 작성 | 서버 |

- 목록에 없는 글은 답변에 나올 수 없습니다. AI가 JSON 형식을 어기면 1회 재시도하고, 그래도 실패하면 최신 글을 그대로 보여줍니다.
- "최근 30일"은 **글이 올라온 날짜** 기준입니다. 행사 기간 자체는 원문이나 공식 안내에서 확인하세요.
  기준 일수는 `app.py`의 `RECENT_DAYS`로 바꿀 수 있습니다.

## 실행 화면

![실행 화면](images/screenshot.png)

## 사용 모델

| 용도 | 모델 / API | 비고 |
|---|---|---|
| 질문 분류·글 고르기 (기본) | Groq `openai/gpt-oss-20b` | `.env`의 `GROQ_MODEL`로 변경 가능 |
| Groq 한도 소진 시 대체 | Gemini `gemini-3.5-flash-lite` | `.env`의 `GEMINI_MODEL`로 변경 가능 |
| 뉴스·블로그 검색 | NAVER API HUB 검색 API (뉴스, 블로그) | 하루 25,000회 (현재 한시적 무료), 질문 1개에 2회 호출 |
