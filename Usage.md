    
## Step 1. Default configuration
* brandCode - generated unique code of your brand
* apiHost - erxes-api server url
* subsHost - erxes-api subscription url
* uploadUrl - erxes-api server url

```java
public class CustomActivity extends AppCompatActivity {
    Config config;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        config = new Config.Builder("brandid")
                .setApiHost("https://url/graphql")
                .setSubscriptionHost("wss://url/subscriptions")
                .setUploadHost("https://url/upload-file")
                .build(this);
    }
}

```
## Step 2. Help configuration
If your server uses TLS1.2 and the min-api level of the Android application is below 21 (Android 5.0), you need to use it
* ProviderInstaller.installIfNeeded(context);

```
## Step 3. Start chat
Call a chat with login form
```java
public void onClick(View view) {
    config.Start();
}
```
If your application has already registered user provide info with this function

```java
public void onClick(View view) {
    JSONObject customData = new JSONObject();
    customData.put("firstName","itgel");
    customData.put("lastName","galt");
    config.start(email: "info@erxes.co", phone: "88998899", data: customData)
}
```