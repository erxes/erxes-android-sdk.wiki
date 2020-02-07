## Requirement
* minSdkVersion is 14
## Dependency graph
erxes-android-sdk uses following libraries
### You must add the library in the app gradle:
    implementation 'com.android.support:multidex:1.0.3'
### After, add in the defaultConfig of the app gradle:
    multiDexEnabled true
### Shared with your app
    implementation "com.android.support:appcompat-v7:28.0.0"
    implementation "com.android.support:support-v4:28.0.0"
    implementation "com.android.support:design:28.0.0"
    implementation "com.android.support:cardview-v7:28.0.0"
    implementation 'com.android.support:recyclerview-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation "com.android.support:mediarouter-v7:28.0.0"

    implementation 'com.apollographql.apollo:apollo-runtime:1.2.3'
    implementation 'com.apollographql.apollo:apollo-android-support:1.2.3'
    implementation 'com.apollographql.apollo:apollo-rx2-support:1.2.3'
    implementation 'io.reactivex.rxjava2:rxandroid:2.1.1'
    implementation 'io.reactivex.rxjava2:rxjava:2.2.8'

    implementation("com.github.bumptech.glide:glide:4.9.0@aar") {
        transitive = true
    }
    annotationProcessor 'com.github.bumptech.glide:compiler:4.9.0'

    implementation 'com.squareup.okhttp3:logging-interceptor:3.12.3'
    implementation 'com.mikepenz:iconics-core:3.0.4@aar'

    implementation 'com.google.code.gson:gson:2.8.5'
    implementation 'com.google.android.gms:play-services:12.0.1'

    implementation 'com.github.stfalcon:frescoimageviewer:0.5.0'
    implementation 'com.facebook.fresco:fresco:1.13.0'


    compileOnly 'org.jetbrains:annotations:13.0'
    testCompileOnly 'org.jetbrains:annotations:13.0'