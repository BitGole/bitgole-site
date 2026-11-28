# My-Library 포트폴리오 사이트 (bitgole.co.kr)

김범준 개인 포트폴리오 전시 사이트입니다. GitHub Pages로 호스팅하고 bitgole.co.kr 도메인에 연결합니다.

## 폴더 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 사이트 전체 (디자인, 효과, 작품 데이터 포함) |
| `CNAME` | 연결할 도메인 (`bitgole.co.kr`). 지우지 마세요 |
| `.nojekyll` | GitHub가 파일을 그대로 올리도록 하는 표시 파일 |
| `videos/` | 영상 파일 넣는 곳: `atlantis.mp4`(첫 화면 배경), `making-01.mp4` ~ `making-07.mp4`(메이킹 영상) |
| `images/` | 작품 이미지(1920×1080) 넣는 곳 |

## 1. GitHub에 올리기 (처음 한 번)

1. github.com 에 가입하거나 로그인합니다.
2. 오른쪽 위 **+ → New repository**를 누릅니다.
   - Repository name: `bitgole-site` (원하는 이름 가능)
   - **Public** 선택 (무료 계정에서 GitHub Pages를 쓰려면 공개 저장소여야 함)
   - Create repository
3. 만든 저장소 화면에서 **uploading an existing file**을 누르고, 이 폴더 안의 파일을 모두 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   - `.nojekyll`처럼 점으로 시작하는 파일이 안 보이면, 탐색기/Finder에서 숨김 파일 보기를 켜고 함께 올리세요.
4. 저장소의 **Settings → Pages**로 갑니다.
   - Source: **Deploy from a branch**
   - Branch: **main**, 폴더 **/ (root)** → Save
5. 1~2분 뒤 `https://<GitHub아이디>.github.io/bitgole-site/` 에서 사이트가 열리면 성공입니다.

## 2. 도메인 연결 (블루웹)

### 2-1. GitHub 쪽
**Settings → Pages → Custom domain**에 `bitgole.co.kr` 입력 후 Save.
(`CNAME` 파일을 함께 올렸다면 이미 채워져 있을 수 있습니다.)

### 2-2. 블루웹 쪽 (DNS 레코드)
블루웹에 로그인 → 내 도메인 → `bitgole.co.kr` → **DNS 관리(레코드 관리)** 메뉴에서 아래 레코드를 추가합니다.
메뉴 이름은 블루웹 화면에 따라 다를 수 있습니다. 찾기 어려우면 블루웹 고객센터에 "A 레코드와 CNAME 레코드를 추가하고 싶다"고 문의하세요.

| 종류 | 호스트(이름) | 값 |
|---|---|---|
| A | @ (비워두기) | 185.199.108.153 |
| A | @ (비워두기) | 185.199.109.153 |
| A | @ (비워두기) | 185.199.110.153 |
| A | @ (비워두기) | 185.199.111.153 |
| CNAME | www | `<GitHub아이디>.github.io` |

- 기존에 `@`나 `www`에 걸린 다른 A/CNAME 레코드(파킹 페이지 등)가 있으면 지워야 충돌하지 않습니다.
- 메일 관련 레코드(MX)는 건드리지 마세요.
- 반영까지 몇 분에서 최대 48시간까지 걸릴 수 있습니다.

### 2-3. HTTPS 켜기
DNS가 반영되면 **Settings → Pages**에서 **Enforce HTTPS**에 체크합니다.
(체크 칸이 회색이면 아직 인증서를 만드는 중이니 잠시 후 다시 확인하세요.)

완료되면 `https://bitgole.co.kr` 과 `https://www.bitgole.co.kr` 모두 사이트로 연결됩니다.

## 3. 계속 수정하고 관리하기

### 방법 A. Claude에게 맡기기 (추천)
1. Claude에서 GitHub를 연결합니다 (claude.ai 설정 → 커넥터 → GitHub).
2. 대화에서 "bitgole-site 저장소 연결해서 수정해줘"라고 요청하면, Claude가 저장소를 받아 `index.html`을 고치고 바로 반영(push)합니다.
3. 반영 후 1~2분이면 bitgole.co.kr에 적용됩니다. 모든 수정은 GitHub에 이력으로 남아 언제든 이전 상태로 되돌릴 수 있습니다.

### 방법 B. 직접 올리기
1. Claude에게 수정을 요청하고 새 `index.html`을 받습니다.
2. GitHub 저장소에서 `index.html`을 열고 **연필(편집) 아이콘** 또는 **Add file → Upload files**로 새 파일을 덮어쓴 뒤 Commit.

### 영상·이미지 넣기
- `videos/` 폴더에 `atlantis.mp4`, `making-01.mp4` ~ `making-07.mp4` 이름으로 올리면 자동으로 재생됩니다.
- 작품 이미지는 `images/` 폴더에 올린 뒤 `index.html`의 `WORKS` 목록에서 `img:"images/파일이름.jpg"`로 지정합니다.
- GitHub는 파일 하나당 100MB까지 올릴 수 있습니다. 영상은 웹용으로 압축해서(20MB 이하 권장) 올리세요.
