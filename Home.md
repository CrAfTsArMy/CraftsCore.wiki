# Introduction

# Setup
## Maven
```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
  <groupId>com.github.CrAfTsArMy</groupId>
  <artifactId>HypeAPI</artifactId>
  <version>2.6</version>
</dependency>
```

## Gradle
```gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
```
```gradle
dependencies {
  implementation 'com.github.CrAfTsArMy:HypeAPI:2.6'
}
```