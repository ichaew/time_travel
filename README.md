# TIME TRAVEL — 과거와 현재를 잇는 여행

한국관광공사 TourAPI를 활용해 국내 문화시설과 관광지를 탐색하고, 마음에 드는 장소를 개인 보관함에 저장하는 웹앱입니다.

## 주요 기능
- TourAPI를 통한 문화시설(분류 코드 14) 및 관광지(분류 코드 12) 조회
- 지역 선택 및 키워드 검색
- 관광지 상세 정보 모달
- 네이버 지도 검색 연결
- localStorage 기반 나만의 여행 보관함(찜하기)

## 실행 방법
1. `index.html`을 브라우저에서 열거나 VS Code Live Server로 실행합니다.
2. 공공데이터포털에서 발급받은 한국관광공사 국문 관광정보 서비스 일반 인증키(Encoding)를 화면의 인증키 입력란에 입력합니다.
3. `관광지 불러오기`를 누릅니다.

## GitHub Pages 배포
1. GitHub에 새 Public Repository를 만듭니다.
2. `index.html`과 `README.md`를 저장소 최상위(root)에 업로드합니다.
3. Settings → Pages → Deploy from a branch → `main` / `/(root)` → Save를 선택합니다.
4. 생성된 GitHub Pages 주소로 접속해 동작을 확인합니다.

## 기술 스택
- HTML5
- CSS3
- Vanilla JavaScript (Fetch API)
- 한국관광공사 국문 관광정보 서비스 TourAPI (KorService2)
- Browser localStorage
- GitHub Pages

## 유의사항
- 인증키는 코드에 하드코딩하지 않고 페이지에서 직접 입력하도록 구성했습니다. 입력한 키는 브라우저에 저장하지 않습니다.
- GitHub Pages는 정적 호스팅이므로 브라우저에서 API를 직접 호출합니다. API의 CORS 정책이나 인증키 상태에 따라 호출이 제한될 수 있습니다.
- 실제 배포 전 인증키 노출 및 호출 제한 정책을 확인하세요.
