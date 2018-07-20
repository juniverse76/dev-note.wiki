Android build related

* Gradle
  - Signing configuration
  <pre>
  android {
    signingConfigs {
        config {
            keyAlias 'appKeyAliasName'
            keyPassword 'password'
            storeFile file('/path/of/keystore.file.jks')
            storePassword 'password'
        }
    }
    ...
  }
  </pre>
  - Applying signing config : Add `signingConfig signingConfigs.config` in buildTypes
  - Enable ProGuard setting : set `minifyEnabled true`
  - pom관련해서 빌드 안될때는 repositories 안에 `google()` 또는 `maven { url "http://jcenter.bintray.com"}` 있는지 확인.

* Build Fail 관련
  - 대부분 timeout 관련 에러는 proxy 때문.
  - proxy 설정이 있는 위치
    - `~/.gradle/gradle.properties`
    - 각 프로젝트의 gradle.properties
  - git도 proxy 설정이 있다.
    - `~/.gitconfig`
    - 분명히 이거는 git client가 사용하는 녀석이겠지.
  - Android Studio에도 proxy 설정이 있다.
    - 세팅에...