**Steps for creating the android in class program**
1. Open Android studio and create a new project named "ASE_ICP_4"
2. Then create a new Activity named "Login" which is the first screen when the android app is launched
3. Now android studio by default binds the above created activity "Login" in the android_manifest.xml file with the following code:
<activity android:name=".Login">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
</activity> 
4. When an activity is created android studio by default creates xml file for that screen. In my case the xml is "activity_login".This xml is used to how the front end view of the screen.