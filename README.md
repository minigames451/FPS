# OPEN RANGE 3D

브라우저에서 실행하는 PC/모바일용 3D 사격장 프로토타입입니다.

## GitHub Pages 배포
1. ZIP 내용물 전체를 GitHub 저장소 최상위(root)에 업로드합니다.
2. Settings → Pages → Deploy from a branch → `main` / `/(root)`를 선택합니다.
3. 배포된 HTTPS 주소에서 실행합니다. PWA 설치는 Chrome 메뉴의 '앱 설치'를 사용합니다.

## 조작
- PC: WASD 이동, 마우스 조준, 좌클릭 발사, R 재장전, Shift 달리기, C 웅크리기, 1/2/3 무기 변경, ESC 마우스 잠금 해제
- 모바일: 왼쪽 조이스틱 이동, 오른쪽 화면 드래그 조준, FIRE 발사, ↻ 재장전, 화면 아래 CARBINE/PULSE/HEAVY 버튼으로 무기 변경

무기는 카메라에 붙는 3D 메시로 구성된 세 가지 가상 모델입니다. Three.js는 jsDelivr CDN에서 불러오므로 첫 실행에 인터넷 연결이 필요합니다.
