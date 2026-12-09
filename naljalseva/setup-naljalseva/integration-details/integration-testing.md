# Integration Testing

### About Integration Testing <a href="#about-integration-testing" id="about-integration-testing"></a>

Integration testing (also called end-to-end testing or GUI testing) is used to simulate a user interacting with your app by doing things like clicking buttons, selecting items, scrolling items, etc. Integration testing is used to test how individual pieces work together as a whole or capture the performance of an application running on a real device.

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F32HX5doHEN0zf7JSVA46%252Fimage.png%3Falt%3Dmedia%26token%3Da84898ef-a4ad-4582-9e2f-cebed4535075&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f4049f2&#x26;sv=1" alt=""><figcaption></figcaption></figure>

### **Plugins Used** <a href="#plugins-used" id="plugins-used"></a>

integration\_test

### **Integration Test Setup** <a href="#integration-test-setup" id="integration-test-setup"></a>

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FcbrADBKVrJoozNRbs99N%252Fimage.png%3Falt%3Dmedia%26token%3D80176da8-b773-4ca2-89bd-08a321631e3d\&width=768\&dpr=4\&quality=100\&sign=2f5cf99b\&sv=1)

We declared the integration\_test package in pubspec.yaml as shown in the image above.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FrCb06EKBRRElee5eVKk4%252Fimage.png%3Falt%3Dmedia%26token%3Dccb1a355-dbf6-4d0f-b2a4-401eee109664\&width=300\&dpr=4\&quality=100\&sign=7b89c0d5\&sv=1)

* The test\_driver directory contains the integration\_test\_driver.dart file. (The folder structure is shown in the image above). The integration driver is called from this file.
* The integration\_test directory contains the test script files of different screens.
* The Test Inputs directory contains the test\_inputs.dart file. This file has the user action inputs in JSON format. We can change user actions in this file.

### **Integration Test Run** <a href="#integration-test-run" id="integration-test-run"></a>

There are two ways to start the integration testin&#x67;**:**

* To run the integration test on a virtual emulator/mobile, run the command on your terminal : `cd ./frontend/mgramseva && flutter drive --driver=test_driver/integration_test_driver.dart` `--target=integration_test/login_test.dart`

(...or...)

* Go to `./frontend/mgramseva/utils/execute_integration.sh` and run the `execute_integration.sh` file on the virtual emulator/mobile. The integration test will start.

### **File Path** <a href="#file-path" id="file-path"></a>

User actions Inputs - `.frontend/mgramseva/integration_test/Test Inputs/test_inputs.dart`

Integration Test Driver - `.frontend/mgramseva/test_driver/integration_test_driver.dart`

Execute Integration Test - `.frontend/mgramseva/utils/execute_integration.sh`

### **Reference Links** <a href="#reference-links" id="reference-links"></a>

[An introduction to integration testingflutterdev](https://docs.flutter.dev/cookbook/testing/integration/introduction)

<br>
