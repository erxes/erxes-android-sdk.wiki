# 
## Step 1. Add the JitPack repository to your build file

Add it in your root build.gradle at the end of repositories:
```groovy
allprojects {
            repositories {
            ...
            maven { url 'https://jitpack.io' }
	    }
}
```
## Step 2. Add the dependency
```groovy
dependencies {
             implementation com.github.erxes:erxes-android-sdk:v1.0.1
}
```
	
## Step 3. Add in your own code
* brandCode - generated unique code of your brand
* apiHost - erxes-widgets-api server url
* subsHost - erxes-api subscription url
* uploadUrl - erxes-api server url

```java
public class CustomActivity extends AppCompatActivity {
    Config config;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        config = Config.getInstance(this);
        config.Init("brand_code","apiHost","subsHost","uploadUrl" );
        config.Start();
        // or you can start with 
        config.Start_login_email("email@example.com");
        //or 
        config.Start_login_phone("phonenumber");
    }
}
```
### Start chat
Call a chat with login form
```java
public void onClick(View view) {
    config.Start();
}
```
following example user will log-in to erxes with email wihtout login form
```java
public void onClick(View view) {
    config.Start_login_email("example@email.com");
}
```
following example user will log-in to erxes with phoneNumber wihtout login form
```java
public void onClick(View view) {
    config.Start_login_email("phoneNumber");
}
```
## Permissions	
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```