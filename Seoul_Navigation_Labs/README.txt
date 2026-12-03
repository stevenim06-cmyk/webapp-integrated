서울 GPS 기반 네비게이션 웹앱 단계별 실습

1. VS Code에서 폴더 열기 → Live Server 실행. index.html은 전체 강의교안.
2. 01_ui_url.html은 키 없이 외부 Google 지도를 실행.
3. 개인 Google 계정으로 https://developers.google.com/maps/demo-key?hl=ko 에서 무료 Demo Key 발급.
4. 02~05는 각 예제의 Demo Key 입력란, 06은 API 설정에서 키 입력.
5. 서울 대중교통 우선 실습. 실제 경로가 제공될 때만 선 표시. 자동차·도보·자전거 Google API 지원 제한.
6. GPS는 HTTPS/localhost 및 사용자 위치 권한 필요. 키와 실제 개인 GPS 좌표는 제출 시 가림.
7. Maps Embed API는 Demo Key 지원 목록에 없고 별도 일반 키 필요. 선택적 openrouteservice는 별도 키 및 동의 필요.
8. 실제 Google API 인증과 경로 검색은 사용자 키로 직접 확인해야 함.
