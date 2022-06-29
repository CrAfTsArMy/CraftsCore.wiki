```gradle
repositories {
  ...
  maven { url 'https://jitpack.io' }
  mavenCentral()
  jcenter()
}
```
```gradle
dependencies {
  ...
  implementation 'com.github.CrAfTsArMy:CraftsCore:v3.3-SNAPSHOT'
  implementation 'club.minnced:java-discord-rpc:2.0.2'
  implementation 'com.squareup.okhttp3:okhttp:4.9.3'
  implementation 'com.google.code.gson:gson:2.9.0'
  implementation 'mysql:mysql-connector-java:8.0.29'
}
```