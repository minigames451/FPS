# OPEN RANGE 3D

브라우저에서 실행하는 모바일/PC용 3D 사격장 프로토타입입니다.

## GitHub Pages 배포 및 설치
1. 이 ZIP의 **내용물 전체**를 GitHub 저장소 최상위(root)에 업로드합니다. `index.html`, `manifest.json`, `sw.js`, `assets/`가 같은 위치에 있어야 합니다.
2. 저장소의 **Settings → Pages**에서 배포 소스를 `Deploy from a branch`, 브랜치 `main`, 폴더 `/ (root)`로 선택하고 저장합니다.
3. 배포된 `https://계정.github.io/저장소/` 주소를 Android Chrome에서 엽니다.
4. 페이지가 로드된 뒤 브라우저 메뉴의 **앱 설치** 또는 페이지 상단 **설치** 버튼을 누릅니다. 설치 메뉴가 바로 나타나지 않으면 페이지를 새로고침한 뒤 잠시 기다립니다.

`file://`로 index.html을 직접 열거나 GitHub 저장소의 코드 미리보기에서 열면 PWA 설치가 되지 않습니다. HTTPS로 배포된 GitHub Pages 주소를 사용해야 합니다.

## 조작
- 모바일: 왼쪽 원형 조이스틱 이동, 화면 오른쪽 드래그 조준, FIRE 발사, ↻ 재장전, FPS/3P 시점 전환
- PC: WASD 이동, 마우스 조준 및 클릭 발사, R 재장전, V 시점 전환

Three.js는 jsDelivr CDN에서 불러옵니다. 첫 실행에는 인터넷 연결이 필요합니다.
