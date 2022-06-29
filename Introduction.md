# Setup
## Maven
```xml
<repositories>
  ...
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
  <repository> 
    <id>jcenter</id>
    <url>https://jcenter.bintray.com</url>
    <name>jcenter-bintray</name>
  </repository>
</repositories>
```
```xml
<dependencies>
  ...
  <dependency>
    <groupId>com.github.CrAfTsArMy</groupId>
    <artifactId>CraftsCore</artifactId>
    <version>v3.3-SNAPSHOT</version>
  </dependency>
  <dependency>
    <groupId>com.squareup.okhttp3</groupId>
    <artifactId>okhttp</artifactId>
    <version>4.9.3</version>
  </dependency>
  <dependency>
    <groupId>com.google.code.gson</groupId>
    <artifactId>gson</artifactId>
    <version>2.9.0</version>
  </dependency>
  <dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.29</version>
  </dependency>
</dependencies>
```

## Gradle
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