# 웹앱 실습 모음

HTML·CSS·JavaScript로 만든 웹앱 세 개를 한곳에 모았습니다.
`index.html`에서 앱 이름을 누르면 같은 화면 안에서 앱이 열립니다.

🔗 **바로 보기:** 저장소 오른쪽 **About** 영역 또는 **Settings → Pages**에 표시되는 사이트 주소로 접속하세요.

---

## 📱 수록 앱

| 앱 | 파일 | 설명 | 사용 기술 |
|---|---|---|---|
| 🗺️ 서울 길찾기 | `Seoul_GoogleMaps_GPS_Navigation.html` | 출발지·도착지를 입력해 서울 안 경로를 찾아 지도에 표시합니다. 현재 위치(GPS)를 출발지로 쓸 수 있습니다. | Google Maps JavaScript API, Places API (New), Routes API, Geolocation API, openrouteservice(선택) |
| 🌤️ 지역별 날씨 | `weather-app-integrated.html` | 현재 날씨, 24시간 기온 그래프, 시간별 예보, 7일 예보를 보여 줍니다. 도시 검색, 현재 위치, 즐겨찾기, °C/°F 전환을 지원합니다. | Open-Meteo Forecast·Geocoding API, SVG, localStorage, Geolocation API |
| 🏯 경복궁 문화유산 탐방 | `gyungbokgung.html` | 경복궁 소개, 영상, 테마 음악, 사진 갤러리로 구성된 모바일 앱입니다. | jQuery 1.11.1, jQuery Mobile 1.4.5, HTML5 audio·video, YouTube embed |

---

## 📂 폴더 구조

```
.
├── index.html                              # 메인 화면 (앱 목록 + 미리보기)
├── Seoul_GoogleMaps_GPS_Navigation.html    # 서울 길찾기
├── weather-app-integrated.html             # 지역별 날씨
├── gyungbokgung.html                       # 경복궁 문화유산 탐방
├── style.css                               # 경복궁 앱 스타일
├── imges/                                  # 경복궁 앱 이미지·음악·영상
└── README.md
```

> 세 HTML 파일은 `index.html`과 같은 폴더에 있어야 합니다. 파일 이름은 대소문자까지 똑같아야 링크가 열립니다.

---

## 🚀 실행 방법

### 로컬에서 실행

위치(GPS) 기능은 `https` 또는 `localhost`에서만 동작합니다. 파일을 더블클릭해서 열지 말고 로컬 서버로 실행하세요.

- **VS Code:** Live Server 확장 설치 → `index.html` 우클릭 → *Open with Live Server*
- **Python:**
  ```bash
  python -m http.server 5500
  ```
  브라우저에서 `http://localhost:5500` 접속

### GitHub Pages 배포

1. 저장소에 위 폴더 구조대로 파일을 올립니다.
2. **Settings → Pages**로 이동합니다.
3. **Source**를 `Deploy from a branch`, 브랜치를 `main` / `/(root)`로 선택하고 저장합니다.
4. 1~2분 뒤 같은 화면 위쪽에 나타나는 **Your site is live at …** 주소로 접속합니다.

---

## 🔑 API 설정

### 서울 길찾기 (Google Maps)

앱 안에서 지도를 보려면 Google Maps API 키가 필요합니다. 키 없이도 **Google 지도 열기** 버튼은 동작합니다.

1. [Google Cloud Console](https://console.cloud.google.com/google/maps-apis/overview)에서 결제 계정을 연결합니다.
2. **Maps JavaScript API, Places API (New), Routes API**를 활성화합니다. *지도에 직접 표시* 기능에는 **Maps Embed API**도 필요합니다.
3. API 키의 **웹사이트 제한(HTTP 리퍼러)**에 사용할 주소를 등록합니다.
   - GitHub Pages: **Settings → Pages**에 나오는 사이트 주소 끝에 `*`를 붙여 등록
   - 로컬 실행: `http://localhost:5500/*`
4. 앱 왼쪽 메뉴의 **API 설정**에 키를 입력합니다. 키는 현재 탭의 sessionStorage에만 저장되고 저장소에는 올라가지 않습니다.

> ⚠️ API 키를 코드에 직접 써서 커밋하지 마세요.
> ℹ️ Google은 한국 내 자동차·도보·자전거 경로를 제한적으로 제공합니다. 이 경로가 필요하면 [openrouteservice](https://openrouteservice.org/dev/#/home) 키를 함께 설정하세요.

### 지역별 날씨 (Open-Meteo)

API 키 없이 사용할 수 있습니다. 처음에는 **모의 데이터** 모드로 시작하고, **Open-Meteo API** 버튼을 누르면 실제 날씨를 불러옵니다.

---

## ⚠️ 알려진 제한

- 미리보기 창(iframe) 안에서 위치 권한이 막히는 브라우저가 있습니다. 이때는 **↗ 새 탭으로 열기**를 사용하세요.
- 경복궁 앱의 이미지·음악·영상은 `imges/` 폴더에 있어야 표시됩니다.

---

## 📄 출처

- 날씨 데이터: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0)
- 지도·경로: [Google Maps Platform](https://developers.google.com/maps), [openrouteservice](https://openrouteservice.org/) / © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- UI 라이브러리: [jQuery](https://jquery.com/), [jQuery Mobile](https://jquerymobile.com/)
- 경복궁 앱의 음악·영상 저작권은 각 원작자에게 있으며, 수업 실습용으로만 사용합니다.

---

## 👤 만든 사람

- 김대균 · 한양대학교 교육공학과
