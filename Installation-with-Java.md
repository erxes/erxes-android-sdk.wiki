Step 1. Add the JitPack repository to your build file

Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
  
Step 2. Add the dependency

	dependencies {
	        implementation com.github.erxes:erxes-android-sdk:v{release version}
	}
	
Step 3. Add in your own code

	Config config;
	config  = Config.getInstance(this);
	config.Init("brand_code",
		"http://your_host_address:3100/graphql",
		"ws://your_host_address:3300/subscriptions",
		"http://your_host_address:3300/upload-file" );
	config.Start();
	// or you can start with 
	config.Start_login_email("email@example.com");
	//or 
	config.Start_login_phone("99001100");
	