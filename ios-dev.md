pod
* https://guides.cocoapods.org/using/the-podfile.html

app간 연동 방법
* https://developer.apple.com/documentation/uikit/core_app/allowing_apps_and_websites_to_link_to_your_content/communicating_with_other_apps_using_custom_urls
* custom scheme을 통해 가능
* Caller : info.plist에 다음 항목이 필요함
  - LSApplicationQueriesSchemes (Array), 호출할 scheme 추가
* Receiver
  - info.plist에 `URL Types`가 필요함. 설정에서 넣을 수 있음.
  - 또한 받는 메커니즘 필요. Delegate에 `application(_:open:options:)` 함수 필요.
  <pre>
  scheme = url.absoluteString
  path = url.path
  query = url.query
  </pre>
  - 대충 위와 같은거 필요.
  - 특정 ViewController 띄울때는...
  <pre>
        let mainStoryboardIpad : UIStoryboard = UIStoryboard(name: "Main", bundle: nil)
        let initialViewControlleripad : UIViewController = mainStoryboardIpad.instantiateViewController(withIdentifier: "mainScreen") as UIViewController
        self.window = UIWindow(frame: UIScreen.main.bounds)
        self.window?.rootViewController = initialViewControlleripad
        self.window?.makeKeyAndVisible()
  </pre>
- Universal Link
  - 안드로이드의 App Link와 같은거.
  - http://ohgyun.com/707