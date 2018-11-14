* http 통신
  - Retrofit 이라는 라이브러리가 있네... 좀 괜찮은 듯...
  - http://square.github.io/retrofit/
* App내 통신
  - EventBus
  - https://github.com/greenrobot/EventBus
* 이미지 타일 최적화 뷰
  - https://github.com/moagrius/TileView
  - 주로 확대/축소 가능한 지도 형식의 이미지 보여주기에는 좋은 듯
* Vector graphic 관련
  - https://www.w3.org/TR/SVG/paths.html
  - Arc의 경우!!! 값은 총 7개.
  - rx,ry ? a,b tx,ty
  - rx,ry : 지름. x지름, y지름. 둘다 같으면 원.
  - tx,ty : 종착점.
  - a,b : 설명하기 힘듬.. 위 경로 안 참조.
* App Link
  - 웹 도메인을 가진 녀석이 앱도 해당 도메인의 주인으로 설정해서 해당 도메인 열려고 할때, 앱이 있으면 **바로** 앱을 열고, 없으면 브라우저를 여는 방식
  - 메니페스트 설정 방법 : https://developer.android.com/training/app-links/deep-linking#java
  - App Link 처리 방법 : https://developer.android.com/training/app-links/verify-site-associations
  - 요약 : 웹서버에 파일 넣어서 검증을 하게 한다. 검증되면 해당 도메인은 앱에 고정이 됨.