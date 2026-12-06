# 언제 놀까? 📅

친구들과 링크 하나로 되는 날짜(가능 / 애매 / 불가)를 체크하고, 다 같이 되는 날을 찾는 웹페이지예요.
GitHub Pages(무료 호스팅) + Firebase(무료 데이터 저장)로 동작합니다.

---

## 1단계. Firebase 프로젝트 만들기 (5분)

1. https://console.firebase.google.com 접속 → 구글 계정으로 로그인
2. **프로젝트 만들기** → 이름 입력 (예: `when-play`) → Google 애널리틱스는 **사용 안 함** → 만들기

## 2단계. 데이터베이스 만들기

1. 왼쪽 메뉴 **빌드 → Realtime Database** → **데이터베이스 만들기**
2. 위치: **싱가포르(asia-southeast1)** 선택 (한국에서 가장 가까움)
3. 보안 규칙: **잠금 모드로 시작** → 사용 설정
4. 상단 **규칙** 탭 클릭 → 내용을 전부 지우고 아래를 붙여넣기 → **게시**

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "rooms": {
      "$roomId": {
        ".read": true,
        ".write": "!data.exists() || newData.exists()",
        "title": { ".validate": "newData.isString() && newData.val().length <= 40" },
        "members": {
          "$member": {
            "name": { ".validate": "newData.isString() && newData.val().length <= 12" }
          }
        }
      }
    }
  }
}
```

> 모임 링크(방 번호)를 아는 사람만 해당 모임을 보고 쓸 수 있고, 모임 전체 목록은 아무도 볼 수 없어요.
> 모임 자체를 통째로 지우는 것도 막혀 있어요.

## 3단계. 설정값 복사해서 index.html에 붙여넣기

1. 왼쪽 위 ⚙️ **프로젝트 설정** → 아래쪽 **내 앱** → **`</>`(웹)** 아이콘 클릭
2. 앱 닉네임 입력 (아무거나) → Hosting 체크 **안 함** → 앱 등록
3. 화면에 나오는 `const firebaseConfig = { ... }` 안의 값들을 복사
4. `index.html`을 메모장으로 열고, 위쪽의 ① 표시 부분에 값을 붙여넣기 후 저장

```js
const firebaseConfig = {
  apiKey: "AIza....",
  authDomain: "when-play.firebaseapp.com",
  databaseURL: "https://when-play-default-rtdb.asia-southeast1.firebasedatabase.app",
  ...
};
```

> ⚠️ `databaseURL`이 꼭 들어가야 해요. 안 보이면 Realtime Database 화면 맨 위의 주소(https://...firebasedatabase.app)를 복사해서 넣으세요.
> (apiKey는 공개돼도 괜찮은 값이에요. 보안은 2단계 규칙이 담당합니다.)

## 4단계. GitHub에 올리기

1. https://github.com 로그인 → 오른쪽 위 **+** → **New repository**
2. Repository name: 예) `when-play` → **Public** 선택 → **Create repository**
3. 만들어진 화면에서 **uploading an existing file** 링크 클릭
4. `index.html`(설정값 넣은 것)과 `README.md`를 끌어다 놓기 → 아래 **Commit changes**

## 5단계. GitHub Pages 켜기 (링크 만들기)

1. 저장소 상단 **Settings** → 왼쪽 메뉴 **Pages**
2. Source: **Deploy from a branch** / Branch: **main**, 폴더 **/(root)** → **Save**
3. 1~2분 뒤 새로고침하면 위쪽에 주소가 나와요
   → `https://내아이디.github.io/when-play/`

이 주소로 들어가서 모임을 만들고, **친구 초대하기** 버튼으로 카톡에 공유하면 끝! 🎉

---

## 사용법

- 첫 화면에서 모임 이름·인원·시작 달을 정해 **새 모임**을 만들어요 (모임마다 링크가 따로 생겨요)
- **① 휴무 입력**: 1년치 달력에서 내 연차·휴무를 눌러 표시 → **휴무 입력 완료!**
- **② 겹치는 날**: 모두 쉬는 날만 모아서 보여줘요. 놀 수 있는 날에 🙋를 눌러요
- **③ 노는 날**: 인원 전원이 🙋를 누른 날이 노는 날로 확정돼요 → 카톡으로 알리기
- 첫 화면의 **내 모임** 목록은 그 폰(컴퓨터)에 저장돼요. 다른 폰에서는 링크로 한 번 들어가면 목록에 생겨요
- 다른 폰에서 들어와도 **같은 이름**을 입력하면 이어서 수정돼요

## 수정하고 싶을 때

GitHub 저장소에서 `index.html` 클릭 → 연필(✏️) 아이콘 → 수정 → Commit changes.
1~2분 뒤 사이트에 반영돼요.
