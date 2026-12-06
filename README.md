# checkin-app

하루 한 번, 폰에서 30초 안에 생활 루틴 실행 여부를 기록하는 웹앱. 기록은 **별도의 private GitHub 저장소**에 있는 월별 Markdown 표(`log/YYYY-MM.md`)에 한 줄씩 커밋된다.

`index.html` 파일 하나. 서버, 빌드, 외부 라이브러리가 없다.

## 구조와 보안

```
[public]  이 저장소 → GitHub Pages → 빈 입력 화면 (데이터 없음)
                          │  사용자가 입력한 토큰으로 요청
                          ▼
[private] 기록 저장소의 log/YYYY-MM.md
```

- 이 저장소와 배포된 페이지에는 기록 데이터, 저장소 이름, 토큰이 없다. 모두 사용자가 설정에서 입력한다.
- 토큰 없이 private 저장소를 요청하면 GitHub은 404를 돌려준다. URL을 아는 다른 사람은 빈 화면만 본다.
- 토큰은 기본적으로 그 기기의 브라우저 localStorage에 저장된다. "이 브라우저에 토큰 저장"을 끄면 탭 메모리에만 두고 매번 입력한다.
- 주의: localStorage는 도메인 단위로 공유된다. `<user>.github.io` 아래의 다른 페이지(예: 포트폴리오)에 외부 스크립트가 있으면 저장된 토큰을 읽을 수 있다. 그런 경우 토큰 저장을 끈다.
- 피해 범위 제한: 토큰은 기록 저장소 하나에 Contents 권한만, 만료일을 두고 만든다. 유출이 의심되면 GitHub에서 즉시 폐기한다.

## 동작

- 날짜를 고르면 해당 월 파일을 읽어 그날 기록이 있으면 채운다. 04시 이전에 열면 기본 날짜는 전날이다.
- 저장하면 같은 날짜 줄은 교체, 없으면 날짜순 위치에 추가하고 `체크인: YYYY-MM-DD`로 커밋한다. 월 파일이 없으면 양식과 함께 만든다.
- 표 밖의 내용은 건드리지 않는다. 메모의 `|`는 `/`로 바꾼다.
- 다른 곳에서 같은 파일을 먼저 고쳐 충돌하면 최신본을 다시 읽어 한 번 재시도한다.

## 설정 방법

1. GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token
   - Repository access: **Only select repositories** → 기록 저장소 하나
   - Repository permissions → **Contents: Read and write**
   - Expiration: 90일 정도
2. 배포된 페이지 → 설정 → 토큰, 기록 저장소(`owner/repo`) 입력 → 저장
3. 홈 화면에 추가 (iOS: 공유 → 홈 화면에 추가)

## 설계 결정

| 결정 | 선택 | 이유 | 대가 |
|---|---|---|---|
| 기록 저장 위치 | 기록 저장소의 Markdown 표 | 사람과 AI가 같은 파일을 읽고 주간 점검에 쓴다 | 저장마다 GitHub API 호출 |
| 앱과 데이터 분리 | 앱은 public 저장소 + GitHub Pages, 데이터는 private | 무료 정적 호스팅, 앱이 공개돼도 데이터 노출 경로가 없음 | 기록 형식을 바꾸면 두 저장소를 함께 고쳐야 함 |
| 토큰 보관 | 브라우저 (끄면 메모리) | 서버 불필요 | 기기·같은 도메인 스크립트에 노출 가능. 최소 권한·만료로 범위 제한 |
| 커밋 단위 | 저장할 때마다 | 단순, 이력 정확 | 커밋 수가 많음 |
| 스택 | HTML 한 파일 | 유지 비용 최소 | 기능이 커지면 구조화 필요 |

## 기록 형식을 바꿀 때

`index.html`의 `HEADER`, `ITEMS`, `formatRow`, `parseRow`, `template`과 기록 저장소의 log 머리말·운영 문서를 함께 바꾼다.
