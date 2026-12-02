# 자기류 워크숍 웹사이트

책 『자기류』의 동반 실습 공간이자, 단독으로도 쓸 수 있는 퍼스널 브랜드 워크숍 사이트입니다.
로그인 없이 누구나 쓸 수 있고, 결과는 방문자의 컴퓨터에 파일로 내려받습니다.

## 들어 있는 파일

| 파일 | 하는 일 |
|---|---|
| `index.html` | 사이트 전체 (이해하기, 연결하기, 사례, 워크숍, 결과) |
| `functions/api/brand.js` | 'AI로 정리하기' 버튼이 부르는 서버 함수. Gemini API 키를 숨겨 두고 대신 호출합니다 |
| `_headers` | 기본 보안 설정 |

## 배포하는 방법 (처음 한 번, 약 30분)

화면의 메뉴 이름은 서비스가 바뀌면서 조금씩 다를 수 있습니다.

### 1단계. Gemini API 키 만들기

1. https://aistudio.google.com 에 Google 계정으로 로그인합니다.
2. **Get API key** → **Create API key**를 누릅니다.
3. 만들어진 키를 메모장에 잠시 복사해 둡니다. **이 키는 다른 사람에게 보여 주거나 대화창, 이메일에 붙여넣지 마세요.**

### 2단계. GitHub에 파일 올리기

1. https://github.com 에서 계정을 만들고 로그인합니다.
2. 오른쪽 위 **+** → **New repository**를 누릅니다.
3. 이름에 `jagiyu-workshop`을 쓰고, **Private**(비공개)를 고른 뒤 **Create repository**를 누릅니다.
4. 다음 화면에서 **uploading an existing file**을 누르고, 이 폴더의 파일과 폴더(`index.html`, `_headers`, `functions` 폴더, `README.md`)를 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   - `functions/api/brand.js`가 폴더 구조 그대로 올라갔는지 확인하세요.

### 3단계. Cloudflare Pages로 게시하기

1. https://dash.cloudflare.com 에서 계정을 만들고 로그인합니다.
2. **Workers & Pages** → **Create** → **Pages** → **Connect to Git**을 누릅니다.
3. GitHub 연결을 허락하고, `jagiyu-workshop` 저장소를 고릅니다.
4. 빌드 설정:
   - Framework preset: **None**
   - Build command: **비워 둠**
   - Build output directory: **/** (또는 비워 둠)
5. **Save and Deploy**를 누릅니다. 1~2분 뒤 `jagiyu-workshop.pages.dev` 같은 주소가 생깁니다.

### 4단계. API 키 넣기

1. 만든 Pages 프로젝트 → **Settings** → **Variables and Secrets**(환경 변수)로 갑니다.
2. **Add**를 누르고 아래를 넣습니다. Production 환경에 넣으면 됩니다.

| 이름 | 값 | 종류 |
|---|---|---|
| `GEMINI_API_KEY` | 1단계에서 만든 키 | **Secret**(암호화) |
| `GEMINI_MODEL` | (선택) AI Studio에서 무료로 쓸 수 있는 Flash 모델 이름. 비워 두면 `gemini-flash-latest` | Text |
| `DAILY_LIMIT` | (선택) 방문자 한 명당 하루 사용 횟수. 기본 5 | Text |

3. **Deployments** 탭에서 가장 최근 배포의 **Retry deployment**(다시 배포)를 눌러 설정을 반영합니다.

### 5단계. (권장) 방문자별 하루 사용 횟수 제한 켜기

무료 등급의 한도는 사이트 전체가 함께 씁니다. 한 사람이 많이 쓰지 못하게 하려면:

1. **Workers & Pages** → **KV** → **Create a namespace**, 이름은 `jagiyu-rate-limit`.
2. Pages 프로젝트 → **Settings** → **Bindings** → **Add** → **KV namespace**.
   - Variable name: `RATE_LIMIT`
   - KV namespace: `jagiyu-rate-limit`
3. 다시 배포합니다.

### 6단계. (선택) 내 도메인 연결

Pages 프로젝트 → **Custom domains** → **Set up a custom domain**에서 갖고 계신 도메인을 연결합니다.

## 동작 방식

- **AI로 정리하기**: 답변을 `/api/brand`로 보내면, 서버 함수가 Gemini API를 호출해 Brand House를 만들어 돌려줍니다.
- **AI를 쓸 수 없을 때** (키가 없거나, 무료 한도가 찼거나, 오늘 사용 횟수를 다 썼을 때): 사이트가 멈추지 않고 '내 AI로 정리하기' 화면으로 바뀝니다. 방문자는 프롬프트를 복사해 평소 쓰는 AI에서 정리하고, 결과를 붙여넣습니다. 'AI 없이 답변 그대로 엮기'도 있습니다.
- **개인정보**: 답변은 방문자의 브라우저에만 임시로 남고, 결과는 방문자가 내려받은 파일로 보관됩니다. 사이트 서버에는 답변이 저장되지 않습니다. 무료 등급 Gemini는 요청 내용이 Google 서비스 개선에 쓰일 수 있어, 화면에 그 사실을 안내합니다. 유료 등급으로 바꾸면 이 안내 문구도 고쳐 주세요.

## 내용을 고치려면

GitHub 저장소에서 `index.html`을 열고 연필 아이콘으로 고친 뒤 **Commit changes**를 누르면, 1~2분 뒤 사이트에 반영됩니다.

## 공개 전에 확인할 것

- 사례 속 실존 인물(마사 스튜어트, G드래곤, 워렌 버핏)은 공개 자료를 바탕으로 한 해석이며, 각 사례에 그 사실을 표시했습니다. 출판·홍보 목적이라면 출판사 법무 검토를 권합니다.
- 무료 등급 모델 이름은 자주 바뀝니다. AI 정리가 계속 실패하면 AI Studio에서 지금 무료로 쓸 수 있는 Flash 모델 이름을 확인해 `GEMINI_MODEL`에 넣어 주세요.
