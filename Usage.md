    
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
                .setApiHost("https://apiUrl/graphql")
                .setSubscriptionHost("wss://apiUrl/subscriptions")
                .setUploadHost("https://apiUrl/upload-file")
                .build(this);
    }
}

```
## Step 2. Start chat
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