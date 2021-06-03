    
## Step 1. Default configuration

Opensource version:
* brandCode - generated unique code of your brand
* erxesApiUrl - erxes-api url

```java
public class CustomActivity extends AppCompatActivity {
    Config config;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        config = new Config
                .Builder(brandCode)
                .setApiHost(apiHost)
                .build(this);
    }
}

```

Saas version:
* brandCode - generated unique code of your brand
* companyName - Your registered company name

```java
public class CustomActivity extends AppCompatActivity {
    Config config;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        config = new Config
                .Builder(brandCode)
                .setOrganizationName(companyName)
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
    JSONObject jsonObject = new JSONObject();
    try {
        jsonObject.put("email","example@gmail.com");
        jsonObject.put("phone","99887766");
        jsonObject.put("name","itgel");
    } catch (JSONException e) {
        e.printStackTrace();
    }
    
    String customData = String.valueOf(jsonObject);
    config.Start(customData);
}
```