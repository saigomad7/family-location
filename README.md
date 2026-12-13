# 우리 가족 위치 (Family Location)

엄마·아빠·딸이 서로의 위치를 확인하는 모바일 웹앱입니다.
가족 모두의 동의 하에, 학원 오가는 길 안전 확인 용도로 만들었습니다.

- 프론트엔드: HTML 단일 파일 + Leaflet 지도 → **GitHub Pages** 배포
- 위치 동기화: **Firebase Realtime Database** (무료 Spark 플랜)

> ⚠️ **웹앱의 한계**: 화면이 꺼지거나 브라우저를 닫으면 위치 전송이 멈춥니다.
> "필요할 때 켜서 서로 확인하는" 용도이며, 상시 추적이 필요하면
> Google 지도의 위치공유 기능을 병행하세요.

---

## 1. Firebase 설정 (최초 1회)

1. https://console.firebase.google.com 접속 → **프로젝트 추가** (이름 예: `family-location`)
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: `asia-southeast1` (싱가포르)
   - 보안 규칙: 일단 "잠금 모드"로 시작
3. Realtime Database → **규칙** 탭에 아래를 붙여넣고 게시:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "families": {
      "$family": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

> 루트 읽기를 막았기 때문에, 정확한 가족 코드(경로)를 아는 사람만 접근할 수 있습니다.

4. 프로젝트 설정(톱니바퀴) → **일반 → 내 앱 → 웹 앱 추가(`</>`)** → 앱 등록
5. 화면에 나오는 `firebaseConfig` 값을 복사해서 `index.html`의
   `firebaseConfig` 부분(`REPLACE_ME` 자리)에 붙여넣기
   - `databaseURL`이 없으면 Realtime Database 페이지 상단의 URL을 복사해서 추가

> `firebaseConfig`의 apiKey는 원래 공개되는 값이라 GitHub에 올라가도 괜찮습니다.
> 접근 제어는 위의 규칙 + 가족 코드가 담당합니다.

## 2. GitHub Pages 배포

```bash
cd ~/family_location
git add -A && git commit -m "Firebase config 입력"
gh repo create family-location --public --source=. --push
```

GitHub 저장소 → **Settings → Pages → Branch: main, / (root)** 선택 → 저장.
1~2분 후 `https://saigomad7.github.io/family-location/` 에서 접속 가능.

> Pages는 HTTPS라서 브라우저 위치 권한(Geolocation)이 정상 동작합니다.

## 3. 가족 폰에 설치

1. 각자 폰에서 위 주소 접속
2. **가족 코드 입력**: 가족끼리만 아는 6자 이상 문자열 (예: 랜덤 20자 추천).
   셋 다 **똑같이** 입력해야 같은 지도에 보입니다.
   코드는 각자 폰에만 저장되며 GitHub에는 올라가지 않습니다.
3. 자기 역할(엄마/아빠/딸) 선택
4. 홈 화면에 추가: iPhone은 Safari 공유 → "홈 화면에 추가",
   Android는 Chrome 메뉴 → "홈 화면에 추가"
5. "내 위치 공유 시작"을 누르면 위치 권한 요청 → **허용**

## 4. 사용 방법

- **내 위치 공유 시작/중지**: 켜져 있는 동안 8초마다 위치를 전송 (화면 꺼짐 방지 wake lock 포함)
- 하단 카드에서 각 가족의 마지막 위치 시각 확인, 카드를 누르면 지도가 그 사람 위치로 이동
- 딸이 학원 갈 때 공유를 켜두면 엄마·아빠가 실시간으로 확인 가능

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 전체 (지도 + Firebase 연동 + UI) |
| `manifest.json` | 홈 화면 설치(PWA)용 매니페스트 |
| `family_study/` | **우리 가족 공부** 앱 (공부 시간 기록·응원) — [설명 보기](family_study/README.md) |
| `science_quest/` | **과학 등반 12주** 중2 과학 주차별 학습 문서 — [설명 보기](science_quest/README.md) |
| `history_quest/` | **역사 항해 12주** 중2 한국사 주차별 학습 문서 — [설명 보기](history_quest/README.md) |
| `answers.html` | 아빠 | **정답과 해설 480제** — 네 과목 문제집의 답안지 |
| `math_quest/` | **수학 사다리 12주** 중2 수학 주차별 학습 문서 — [설명 보기](math_quest/README.md) |
| `tech_quest/` | **기술·가정 단원 정리** Ⅳ·Ⅴ·Ⅵ단원 개념 + 문제 60 — [설명 보기](tech_quest/README.md) |
| `korean_quest/` | **국어 집중 문서** 논증 방법(연역·귀납) — [설명 보기](korean_quest/README.md) |
| `world_quest/` | **세계사 항해 12주** 중2 역사①(세계사) 주차별 학습 문서 — [설명 보기](world_quest/README.md) |

## 같이 쓰는 앱

- 📚 **우리 가족 공부**: `https://saigomad7.github.io/family-location/family_study/`
  같은 Firebase 프로젝트와 **같은 가족 코드**를 쓰므로, 여기서 등록한 가족 이름이 그대로 나옵니다.

- 🔬 **과학 등반 12주**: `https://saigomad7.github.io/family-location/science_quest/`
  중2 과학을 하루 20분씩 밟아 가는 주차별 학습 문서입니다. 폰에서 보도록 만들었습니다.
  - 🫀 **심장과 혈액 순환** (단원 집중 문서, 도식 10장): `.../science_quest/heart.html`
  - 🌿 **광합성** (단원 집중 문서, 도식 9장): `.../science_quest/photo.html`

- ✍️ **국어 · 연역과 귀납** (단원 집중 문서, 도식 10장): `https://saigomad7.github.io/family-location/korean_quest/logic.html`
  논증 방법을 화살표 방향 하나로 가르고, 예제는 모두 중학생 생활에서 가져왔습니다.

- 📘 **세계사 Ⅵ·Ⅶ단원 정리** (교과서 소단원별 · 외울 문장 36개 + 문제 72개)
  `.../world_quest/unit67.html` · 답안지 `.../world_quest/unit67-answers.html`
  교과서 목차로 확인한 「역사 ①」(세계사) 기준. 두 대단원을 한 줄기로 묶어 정리했습니다.

- 🔥 **세계사 Ⅵ·Ⅶ 실전 2차** (기말 난이도 · 자료 제시형 · 합답형 · 서술형)
  `.../world_quest/unit67-plus.html` · 답안지 `.../world_quest/unit67-plus-answers.html`
  심화 포인트 24개 + 객관식 36개 + 서술형 6개. 1차 세트를 마친 뒤 푸는 2차입니다.

- 🎯 **역사 기말 쪽집게** (기말고사 대비 · 핵심 요약 + 문제 40개)
  - 한국사(역사②): `.../history_quest/final.html` · 답안지 `.../history_quest/final-answers.html`
  - 세계사(역사①): `.../world_quest/final.html` · 답안지 `.../world_quest/final-answers.html`

  양을 최대한 줄인 문서입니다. 단원마다 핵심 6~7개와 쪽집게 문제 10개, 한 단원에 20분.

- 🔧 **기술·가정 Ⅳ·Ⅴ·Ⅵ단원** (개념 정리 + 단원별 문제 20개)
  - Ⅳ 기술과 발명: `.../tech_quest/unit4.html`
  - Ⅴ 재료의 활용과 제품 제작: `.../tech_quest/unit5.html`
  - Ⅵ 친환경 에너지와 수송 기술: `.../tech_quest/unit6.html`
  - 🗝️ 정답과 해설 60제 (답안지, 부모용): `.../tech_quest/answers.html`
- 🏛️ **역사 항해 12주**: `https://saigomad7.github.io/family-location/history_quest/`
  한국사 전체 흐름을 연표 한 장으로 잇는 주차별 학습 문서입니다. 과학과 같은 리듬으로 진행합니다.
- 📐 **수학 사다리 12주**: `https://saigomad7.github.io/family-location/math_quest/`
  중2 수학 전 범위를 개념 사다리로 밟아 오릅니다. 목요일은 일부러 틀려 보는 날입니다.

- 🌏 **세계사 항해 12주**: `https://saigomad7.github.io/family-location/world_quest/`
  중학교 「역사 ①」(세계사)의 여섯 대단원을 12주로 나눴습니다. 목요일은 사건을 지도 위에 놓는 날입니다.
  학교에 따라 중2가 「역사 ①」(세계사)일 수도, 「역사 ②」(한국사)일 수도 있어 **두 과정을 모두 준비**했습니다.

- ✏️ **주차별 문제집 120제** (네 과목 각각 한 문서, 12주 × 10문제 · 객관식 7 · 단답형 3)
  - 과학: `https://saigomad7.github.io/family-location/science_quest/quiz.html`
  - 한국사: `https://saigomad7.github.io/family-location/history_quest/quiz.html`
  - 수학: `https://saigomad7.github.io/family-location/math_quest/quiz.html`
  - 세계사: `https://saigomad7.github.io/family-location/world_quest/quiz.html`

  선택지를 누르면 바로 채점되고 해설이 열립니다. 점수는 폰 안에만 저장됩니다.

- 🗝️ **정답과 해설 480제** (답안지, 부모용): `https://saigomad7.github.io/family-location/answers.html`
  네 과목 480문제의 정답을 한 문서에 모았습니다. 문제집의 선택지 번호와 그대로 맞습니다.