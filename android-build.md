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
