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
  - Applying signing config
  - add `signingConfig signingConfigs.config` in buildTypes
