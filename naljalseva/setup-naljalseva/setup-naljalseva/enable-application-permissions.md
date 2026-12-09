# Enable Application Permissions

Make sure the below-mentioned permissions are allowed or accepted:

1. Internet access
2. FileStore read and write
3. Bluetooth connection
4. Request packages
5. Query all packages

### **Code Snippet** <a href="#code-snippet" id="code-snippet"></a>

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"></uses-permission>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"></uses-permission>
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES"/>
```

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/pubspec.yaml at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/pubspec.yaml)

### Steps To Setup The Project <a href="#steps-to-setup-the-project" id="steps-to-setup-the-project"></a>

Download the Flutter sdk [2.8.1](https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_2.8.1-stable.zip) from [Flutter SDK releases](https://docs.flutter.dev/development/tools/sdk/releases)

Install [Android Studio](https://developer.android.com/studio?gclid=Cj0KCQiAoNWOBhCwARIsAAiHnEhdk4OIpKE17YONk6ivWbnEFDrc5RKLxJpYQldYx2v6E714Lb5W-jEaAnTHEALw_wcB\&gclsrc=aw.ds) for setting the IDE.

Open Android Studio. Open plugin preferences (**File > Settings > Plugins**) and select **Marketplace.** Select the Flutter plugin and click **Install** as shown in the image below. Click **Yes** when prompted to install the Dart plugin.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FDJPuS6v2D2yhjfbyB5cI%252Fimage.png%3Falt%3Dmedia%26token%3De8281532-9c96-458d-874a-ef4454a2bb67\&width=768\&dpr=4\&quality=100\&sign=221a1472\&sv=1)

Set the Flutter SDK path in Android Studio by navigating to (**File > Settings > Plugins > Language & Frameworks >> Flutter**) flutter as shown in the image below.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FkqgoQwMTMGVxc9cVrvmu%252Fimage.png%3Falt%3Dmedia%26token%3Dceabbd1c-2049-4b64-beba-1095f79d3140\&width=768\&dpr=4\&quality=100\&sign=a4b2a45c\&sv=1)

Add the flutter path to the system path variable for running the flutter commands as shown in the image below.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252Fhl838FPm7klwYnPr8JNl%252Fimage.png%3Falt%3Dmedia%26token%3Dc2dce47e-6dbc-4cae-bbba-392a1efe6896\&width=768\&dpr=4\&quality=100\&sign=d213dc4a\&sv=1)

Open a new terminal and run the **flutter doctor** command. This downloads the respective Dart SDK version and runs **flutter doctor--android-licenses** to accept the Android licenses.

The steps below guide us to run the project on both Web and Mobile&#x20;

1. Clone the project from the [Git repo](https://github.com/misdwss/punjab-mgramseva).&#x20;
2. Open the project in Android Studio by selecting (**File > open**), and select the flutter project (punjab-mgramseva/frontend/mgramseva) from the cloned path as shown in the image below.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F34ZWCj8hXxSOykOlBck2%252Fimage.png%3Falt%3Dmedia%26token%3Da5fc23b1-04ea-4c81-bb78-802a9ca4bd65\&width=768\&dpr=4\&quality=100\&sign=f6cad3ca\&sv=1)

### **Running On an Android Emulator** <a href="#running-on-android-emulator" id="running-on-android-emulator"></a>

Select the AVD manager from the right-side top corner as shown in the image. Now, select any device by tapping on the play button. The Android Studio launches the emulator and the device is auto-selected. There are two modes for running the application - play and debug. Tap on any one of the modes to launch the mGramSeva application in the emulator as shown in the image.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FKCD6PqxML9RdEbAb0Bjd%252Fimage.png%3Falt%3Dmedia%26token%3Dcc7cf4b4-40c5-4d11-bc16-b6ada923b47c\&width=300\&dpr=4\&quality=100\&sign=cbcd4238\&sv=1)

### **Running On Web** <a href="#running-on-web" id="running-on-web"></a>

Select the Chrome option from the device selection and tap on the play button. This launches the application on a Chrome window.

Note: To resolve the cors error follow the steps provided in this [link.](https://stackoverflow.com/questions/65630743/how-to-solve-flutter-web-api-cors-error-only-with-dart-code)

### **Build Prod App Bundle - Steps** <a href="#build-prod-app-bundle-steps" id="build-prod-app-bundle-steps"></a>

1. key storeGoogleClone the Repo → git clone [<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">GitHub - misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva.git)
2. Navigate to mgramseva folder → cd punjab-mgramseva/frontend/mgramseva
3.  Upgrade the version in the [pubspec.yml](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/pubspec.yaml) (version: 1.0.2+3) 1.0.2 => version name (which is displayed in the playstore)

    +3 => version code (increment by +1 every time)
4. Replace the base Url with Prod Url File → [app.config.dart](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/Env/app_config.dart) \_baseUrl: window.location.origin + "/", => \_baseUrl: "[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fmgramseva-dwss.punjab.gov.in%2Fmgramseva%2Ficons%2FIcon-192.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=723b6935&#x26;sv=1" alt="" data-size="line">mgramseva](https://mgramseva-dwss.punjab.gov.in/) "
5. Comment the below line File → [link](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/components/HouseConnectionandBill/jsconnnector.dart) export 'dart:js' show allowInterop, allowInteropCaptureThis;
6. Execute the flutter clean command → **flutter clean**
7. Execute the flutter pub get command → **flutter pub get**
8. Download the key store from the below link [<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fdevelopers.google.com%2Fdrive%2Fimages%2Fdrive_icon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=9dea7ae3&#x26;sv=1" alt="" data-size="line">https://drive.google.com/file/d/14teTA0nqHaFLEkgg\_LCHTcji5cRJDnXR/view?usp=sharing - Restricted link, try another account](https://drive.google.com/file/d/14teTA0nqHaFLEkgg_LCHTcji5cRJDnXR/view?usp=sharing) Add this properties file to the android app folder as shown in the image below - **android → key.properties**

&#x20;![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FjQfQlIW7hHdejhtXEUvb%252Fimage.png%3Falt%3Dmedia%26token%3Dd8043bda-bcfd-43c3-bbe0-65d055f1c42b\&width=300\&dpr=4\&quality=100\&sign=77dead15\&sv=1)

9. Download the Google service JSON from the link below [<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fdevelopers.google.com%2Fdrive%2Fimages%2Fdrive_icon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=9dea7ae3&#x26;sv=1" alt="" data-size="line">google-services.json](https://drive.google.com/file/d/1USBY0a2sluHh2VwWxVcKhR7nzjkYnAmW/view?usp=sharing) Add this JSON file to the Android app folder as shown in the image below **android → app → google-services.json**

&#x20;![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FcFqsek4NFGREYComVk7u%252Fimage.png%3Falt%3Dmedia%26token%3De03bd009-7e22-4a94-875e-9105aeee4779\&width=300\&dpr=4\&quality=100\&sign=d5506409\&sv=1)

10. Build the prod app bundle → **flutter build appbundle** Check the attached drive link below which includes the key-store, and version tracker. Update the version and release date in the sheet. Path → **D:\mgramseva\_prod\punjab-mgramseva\frontend\mgramseva\build\app\outputs\bundle\release\app-release.aab**
11. [https://docs.google.com/spreadsheets/d/1aH596FxtPISIlQzxw9jO\_Ex1dttpJJvweib2F9nJj9o/edit#gid=0 - Restricted link, try another account](https://docs.google.com/spreadsheets/d/1aH596FxtPISIlQzxw9jO_Ex1dttpJJvweib2F9nJj9o/edit#gid=0)

### **Steps To Run The Integration Test On Android Device** <a href="#steps-to-run-the-integration-test-on-android-device" id="steps-to-run-the-integration-test-on-android-device"></a>

1\. Enable the USB debugging option on your Mobile Phone. ([Reference Link](https://www.howtogeek.com/129728/how-to-access-the-developer-options-menu-and-enable-usb-debugging-on-android-4.2/) )

2\. Connect your Phone to the system and enable File transfer.

3\. Select the AVD manager(your Phone) from the right side top corner in Android Studio

4\. Go to the frontend/mgramseva/utils/execute\_integration.sh file and run it.

5\. The integration test will start on your device.
