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

실행하면 브라우저에 채팅 화면(http://127.0.0.1:5000)이 자동으로 열립니다. 서버를 끌 때는 터미널에서 `Ctrl+C`를 누릅니다.

예) `이번 주말 서울 축제 알려줘`, `요즘 성수동 팝업스토어 뭐 있어?`, `서울에서 볼 만한 전시회 추천해줘`

## 동작 흐름도 (Flowchart)

```mermaid
flowchart LR
    U(["🙋 질문"]):::user --> Q

    subgraph S1["🤖 ① 질문 이해 · AI"]
        Q[/"검색어 추출<br/>+ 질문 분류<br/>Groq → Gemini"/]:::ai
    end

    Q -->|"인사 · 잡담"| G(["💬 일반 대화<br/>행사 이름 없이"]):::stop
    Q -->|"서울 밖 지역"| O(["🚫 서울만<br/>안내해요"]):::stop
    Q -->|"서울 행사"| N

    subgraph S2["🖥️ ② 글 모으기 · 서버"]
        N[("네이버 검색<br/>뉴스 10<br/>블로그 10")]:::srv --> F["최근 30일만<br/>중복 제거<br/>최신순 정렬"]:::srv
    end

    F -->|"0건"| NF(["🔍 찾지<br/>못했어요"]):::stop
    F -->|"1건 이상"| P

    subgraph S3["🤖 ③ 글 고르기 · AI"]
        P{{"번호 + 요약<br/>최대 5개<br/>JSON"}}:::ai
    end

    P --> A

    subgraph S4["🖥️ ④ 답변 조립 · 서버"]
        A["제목 · 날짜<br/>출처 · 링크<br/>채우기"]:::srv
    end

    A --> R(["🎉 채팅 화면<br/>제목 → 원문"]):::user

    classDef user fill:#ffe3cc,stroke:#d9480f,stroke-width:2px,color:#2b2118
    classDef ai fill:#ffd8b8,stroke:#d9480f,color:#2b2118
    classDef srv fill:#ffffff,stroke:#8a7566,color:#2b2118
    classDef stop fill:#f8f1ea,stroke:#b39c8c,stroke-dasharray:4 3,color:#5c4a3d
    style S1 fill:#fff0e3,stroke:#d9480f
    style S3 fill:#fff0e3,stroke:#d9480f
    style S2 fill:#fdf8f3,stroke:#8a7566
    style S4 fill:#fdf8f3,stroke:#8a7566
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
| 질문 분류·글 고르기 (기본) | Groq `openai/gpt-oss-20b` | `.env`의 `GROQ_MODEL`로 변경 가능. 추론 강도는 `low` (`GROQ_REASONING_EFFORT`, 내부 추론이 길어져 JSON이 끊기는 것 방지) |
| Groq 한도 소진 시 대체 | Gemini `gemini-3.5-flash-lite` | `.env`의 `GEMINI_MODEL`로 변경 가능 |
| 뉴스·블로그 검색 | NAVER API HUB 검색 API (뉴스, 블로그) | 하루 25,000회 (현재 한시적 무료), 질문 1개에 2회 호출 |
