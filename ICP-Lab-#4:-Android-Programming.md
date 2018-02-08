Source Code Link:
[Source code Link](https://github.com/sharathk91/ASE-ICP-Spring-2018/tree/master/ICP%204/Source/ASE_ICP_4)
**Steps for creating the android in class program**
1. Open Android studio and create a new project named "ASE_ICP_4"
2. Then create a new Activity named "Login" which is the first screen when the android app is launched
3. Now android studio by default binds the above created activity "Login" in the android_manifest.xml file 
4. When an activity is created android studio by default creates xml file for that screen. In my case the xml is "activity_login".This xml is used to show the front end view of the screen.
5.Now create two EditText controls by drag & drop to read username/password from the UI in the xml file
6.Give the id to each control created in the xml file.
7.Now read the values in the Login activity to check whether the credentials given by user are correct or not
8.Make sure the username/password is sharath in the method "convertText".If it is correct then move forward and go to translate screen.
9.Now create a new activity named "Translate" which contains the logic to convert from the text from one language to other language.
10.Then create an xml file named "activity_translate" to show the UI of translate screen that contains the source language,destination language,text to convert,converted text output to show on the UI and the logout button.
11.Now bind this xml to the activity "Translate" by using SetContentView method
12.Method is created convertText() in the Translate activity to convert the text from one language to other language by reading the values from the User and appending it to the API URL (Translate Yandex).
13.Create new API keys by registering into the Translate Yandex API 
14.on successful response, show the received text in the UI.
ScreenShots:
1.![Login Screen](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%204/Documentation/login.png)
2.![credentials](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%204/Documentation/creds.png)
3.![Translate screen](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%204/Documentation/translate%20screen.png)
4.![Input given to be translated](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%204/Documentation/translate%20data.png)
5.![Converted text output](https://raw.githubusercontent.com/sharathk91/ASE-ICP-Spring-2018/master/ICP%204/Documentation/output.png)