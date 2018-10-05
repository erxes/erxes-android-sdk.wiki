# 
## Installation with Gradle
#### Step 1. Add the JitPack repository to your build file

Add it in your root build.gradle at the end of repositories:
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```
#### Step 2. Add the dependency
```gradle
dependencies {
        implementation com.github.erxes:erxes-android-sdk:v1.0.2-alpha2
}
```
## Installation with Maven
#### Step 1. Add the JitPack repository to your build file

```xml
<repositories>
     <repository>
          <id>jitpack.io</id>
          <url>https://jitpack.io</url>
     </repository>
</repositories>
```
#### Step 2. Add the dependency
```xml
<dependency>
   <groupId>com.github.erxes</groupId>
   <artifactId>erxes-android-sdk</artifactId>
   <version>v1.0.2-alpha2</version>
</dependency>
```
## Installation with Sbt
#### Step 1. Add the JitPack repository to your build file

```sbt
  resolvers += "jitpack" at "https://jitpack.io"
```
#### Step 2. Add the dependency
```sbt
libraryDependencies += "com.github.erxes" % "erxes-android-sdk" % "v1.0.2-alpha2"	
```
## Installation with leiningen
#### Step 1. Add the JitPack repository to your build file

```sbt
:repositories [["jitpack" "https://jitpack.io"]]
```
#### Step 2. Add the dependency
```sbt	
:dependencies [[com.github.erxes/erxes-android-sdk "v1.0.2-alpha2"]]		
```