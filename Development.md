# TODO (see [Issue 6](https://github.com/airpartners/Android/issues/6)) or delete if we pursue another documentation strategy.

## Android Emulation

Different android operating systems can be run using the emulator tool built into [android studios](https://developer.android.com/studio). To run a local version of the web app in an emulator make sure to

1. Clone the `Android` repository
2. If using a http web page (current setup) make sure the following line of code is added to the `application` section in `Android/app/src/main/AndroidManifest.xml`

```
android:usesCleartextTraffic="true">
```
3. Change the url in `Android/app/src/main/java/com/airpartners/rtaq/MainActivity.java` to reflect the following line where `3333` equals the port number found when running a local version of the web app. 

```
webView.loadUrl("http://10.0.2.2:3333/");
```
4. Run `npm start` to run a local version of the web app in your browser. 
5. Load and run the emulator tool in Android studios. 