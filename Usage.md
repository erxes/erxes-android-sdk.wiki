    
## Step 1. Default configuration
* brandCode - generated unique code of your brand
* apiHost - erxes-widgets-api server url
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
## Step 2. Start chat
Call a chat with login form
```java
public void onClick(View view) {
    config.Start();
}
```
following example user will log-in to erxes with email without login form
```java
public void onClick(View view) {
    config.Start_login_email("example@email.com");
}
```
following example user will log-in to erxes with phoneNumber without login form
```java
public void onClick(View view) {
    config.Start_login_email("phoneNumber");
}
```