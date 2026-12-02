# Animal Harmony World

인간과 동물이 함께 살아가는 WebGL 가상 전시입니다.

## 실행

`index.html`을 브라우저로 열거나, 이 폴더에서 `python3 -m http.server 8000`을 실행하고 http://localhost:8000 으로 접속합니다.

## 조작

- 숲으로 들어가기: 전시 시작
- W / A / S / D: 이동
- 드래그: 시점 조절
- E: 대화
- 화면 아래 지점 버튼: 장소 이동
- 촬영: 장면 저장

## GitHub Pages 배포

이 폴더를 GitHub 공개 저장소에 올린 다음, 저장소의 **Settings → Pages → Build and deployment**에서 **Deploy from a branch**, **main**, **/ (root)** 를 선택하고 저장합니다.

원본 HTML을 `index.html`로 보존했으며 별도 빌드나 외부 패키지가 필요하지 않습니다.
