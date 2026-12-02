# 🏡 우리 가족 집 (family_meet)

가족이 온라인에서 만나는 2D 집이에요. 👉 **https://soeui1505.github.io/family_meet/**

## 무료로 올리는 방법

필요한 것: **Google 계정 1개**와 **GitHub 계정 1개**. 비용은 0원이고, 20분 정도 걸려요.

| 역할 | 서비스 | 하는 일 |
|---|---|---|
| 화면 | GitHub Pages | `index.html` 을 웹사이트로 보여줌 |
| 실시간 연결 | Firebase Realtime Database (무료 Spark 요금제) | 누가 어디 있는지, 대화 내용을 서로 전달 |

---

## 1단계. Firebase 프로젝트 만들기 (약 10분)

1. https://console.firebase.google.com 에 Google 계정으로 들어가요.
2. **프로젝트 추가(만들기)** 를 누르고 이름을 정해요(예: `our-home`). Google 애널리틱스는 **사용 안 함**으로 해도 돼요.
3. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: **싱가포르 (asia-southeast1)** (한국에서 가장 가까워요)
   - 보안 규칙: **잠금 모드**로 시작
4. 데이터베이스 화면의 **규칙** 탭에서 기존 내용을 모두 지우고, `database.rules.json` 파일 내용을 그대로 붙여 넣은 뒤 **게시**를 눌러요.
5. 왼쪽 메뉴 **빌드 → Authentication → 시작하기 → 로그인 방법** 탭에서 **익명**을 **사용 설정**하고 저장해요.
   - 가족이 회원가입 없이 들어오게 해 주는 설정이에요.
6. 같은 Authentication 화면의 **설정 → 승인된 도메인**에서 **도메인 추가**를 누르고 `soeui1505.github.io` 를 넣어요.
7. 왼쪽 위 ⚙️ **프로젝트 설정 → 일반** 탭 아래쪽 **내 앱**에서 웹 아이콘 **`</>`** 을 눌러 앱을 등록해요(이름은 아무거나, Hosting 체크는 안 해도 돼요).
8. 화면에 나오는 `const firebaseConfig = { ... }` 의 **중괄호 부분**을 복사해 두세요.
   - 그 안에 `databaseURL: "https://...firebasedatabase.app"` 줄이 꼭 있어야 해요. 없으면 Realtime Database 화면 맨 위의 주소(`https://...`)를 복사해서 직접 한 줄 추가하세요.

## 2단계. index.html 에 설정값 넣기 (1분)

메모장 같은 편집기로 `index.html` 을 열고, `const FIREBASE_CONFIG = null;` 줄을 찾아서 이렇게 바꿔요.

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza....",
  authDomain: "our-home-1234.firebaseapp.com",
  databaseURL: "https://our-home-1234-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "our-home-1234",
  storageBucket: "...",
  messagingSenderId: "...",
  appId: "1:...:web:..."
};
```

> 이 설정값은 비밀번호가 아니에요. 웹페이지에 공개돼도 괜찮고, 실제 보호는 1단계에서 붙여 넣은 **보안 규칙**이 맡아요.

## 3단계. GitHub Pages로 올리기 (약 5분)

1. https://github.com 에 로그인하고, 오른쪽 위 **+ → New repository**
   - 이름: `family_meet` (이미 만들었어요 ✅)
   - **Public** 선택 (무료 계정은 공개 저장소에서만 Pages를 쓸 수 있어요)
   - **Create repository**
2. 만든 저장소에서 **uploading an existing file** 링크(또는 **Add file → Upload files**)를 눌러 `index.html`, `sw.js`, `README.md`, `database.rules.json` 을 함께 끌어다 놓고 **Commit changes**를 눌러요.
3. 저장소 **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더 **/(root)** 선택 후 **Save**
4. 1~2분 뒤 같은 화면 위쪽에 주소가 나와요.
   **`https://soeui1505.github.io/family_meet/`**

이 주소를 가족 단톡방에 보내면 끝이에요! 🎉
(휴대폰 브라우저의 **공유 → 홈 화면에 추가**를 누르면 앱처럼 아이콘이 생겨요.)

---

## 사용법

- **입장:** 닉네임 → 캐릭터(성인 남자, 성인 여자, 남자 어린이, 남자 아기) → 옷 색깔(8가지) → 꾸미기(안경, 모자, 리본, 왕관, 꽃) 순서로 골라요. 다음 접속 때는 지난번 선택이 기억돼요.
- **🔔 접속 알림:** 가족이 들어오면 진동과 "띵동" 소리로 알려 줘요. 처음 켤 때 휴대폰 알림을 허용하면, 다른 앱을 보고 있을 때도 알림이 떠요(아이폰은 진동이 없고, 휴대폰 알림은 홈 화면에 추가한 경우에만 와요). 다시 누르면 꺼져요(🔕).
- **대화 기록:** 누가 들어오고 나갔는지가 날짜·시간과 함께 남아요. 새로고침처럼 잠깐 나갔다 바로 돌아온 경우는 남기지 않아요.
- **🚪 나가기:** 오른쪽 위 문 버튼을 누르면 집에서 나가 캐릭터를 다시 고를 수 있어요.
- **이동:** 가고 싶은 곳을 손가락으로 톡 누르면 걸어가요. 벽은 피해서 문으로 다녀요.
- **앉기 / 눕기:** 소파, 침대, 아기 침대, 욕조, 벤치, 그네, 돗자리 근처에서 누르면 그 자리에 앉거나 누워요. 다른 곳에서는 바닥에 앉거나 누워요.
- **인사:** 손을 흔들어요(2~3초).
- **말하기:** 멈춰 있을 때 💬 **말하기**를 누르면 글쓰기 창이 열려요. 보내면 내 머리 위에 말풍선이 뜨고, 위쪽 **💬 대화** 창에 기록이 남아요(최근 60개).
- **👨‍👩‍👦 숫자:** 누르면 지금 접속한 가족과 각자 있는 방이 보여요.

## 알아두면 좋은 것

- **비용:** 가족끼리 쓰는 정도는 Firebase 무료 요금제 한도 안에 충분히 들어와요. 결제 수단을 등록하지 않으면 요금이 나갈 일도 없어요.
- **수정할 때:** GitHub 저장소에서 `index.html` 을 다시 올리면 1~2분 뒤 반영돼요.
- **집 바꾸기:** `index.html` 의 `HOME_ID` 를 바꾸면 기록이 없는 새 집이 돼요.
- **대화 지우기:** Firebase 콘솔 → Realtime Database → 데이터 탭에서 `homes / our-home / chat` 을 삭제하면 돼요.
- **보안:** 링크를 아는 사람은 누구나 들어올 수 있어요. 링크는 가족에게만 공유하세요.
- **설정 전 미리보기:** 설정값 없이 열면 "데모 모드"로 열리고, 같은 컴퓨터의 다른 탭끼리만 서로 보여요.

## 잘 안 될 때

| 증상 | 확인할 것 |
|---|---|
| 입장하면 "연결하지 못했어요" | 익명 로그인을 사용 설정했는지, `databaseURL` 이 들어갔는지 |
| `auth/unauthorized-domain` 오류 | 승인된 도메인에 `soeui1505.github.io` 를 추가했는지 |
| 들어가지는데 다른 가족이 안 보임 | 규칙을 붙여 넣고 **게시**를 눌렀는지, 모두 같은 주소로 접속했는지 |
| 주소가 404 | Pages 설정 후 1~2분 기다리기, 파일 이름이 정확히 `index.html` 인지 |
