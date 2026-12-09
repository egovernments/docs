# Integration Testing With Github Actions

## **About Git Actions** <a href="#about-git-actions" id="about-git-actions"></a>

<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FXSTyJa19YaEcyRPrnDBq%252Fimage.png%3Falt%3Dmedia%26token%3D67367036-fc95-4316-b171-3736aa66af7b&#x26;width=41&#x26;dpr=4&#x26;quality=100&#x26;sign=b6f7909d&#x26;sv=1" alt="" data-size="line">GitHub Actions enables you to create custom software development lifecycle workflows directly in your GitHub repository. This enables you to include Continuous Integration (CI) and continuous deployment (CD) capabilities. **It makes it** easier to automate how you build, test, and deploy your projects on any platform, including Linux, macOS, and Windows.

Run your workflows in a virtual machine and a local machine as well.

### **Why Use Git Action** <a href="#why-use-git-action" id="why-use-git-action"></a>

* It is easy to build the app in artefacts.
* Analyze, build, test and deploy our applications on any platform.
* Easily release the app bundle in the Play Store.
* The speed of GitHub Actions is good.

#### **Reference Links** <a href="#reference-links" id="reference-links"></a>

[<img src="https://docs.github.com/assets/cb-600/images/site/favicon.png" alt="Logo" data-size="line">GitHub Actions Documentation - GitHub DocsGitHub Docs](https://docs.github.com/en/actions)

[<img src="https://miro.medium.com/fit/c/152/152/1*sHhtYhaCe2Uc3IU0IgKwIQ.png" alt="Logo" data-size="line">Github Actions for FlutterMedium](https://medium.com/mobile-development-group/github-actions-for-flutter-cf02923d7b5d)

[<img src="https://docs.github.com/assets/cb-600/images/site/favicon.png" alt="Logo" data-size="line">About self-hosted runners - GitHub DocsGitHub Docs](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)

#### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files **-** [**https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/SelectLanguage/languageSelection.dart**](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/SelectLanguage/languageSelection.dart)

## **Integrating GitHub Actions In Project** <a href="#integrating-github-actions-in-project" id="integrating-github-actions-in-project"></a>

<div align="left"><figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F4YOpihLus7Oluylw8X4E%252Fimage.png%3Falt%3Dmedia%26token%3D5fd98dc5-e903-4715-a646-460ab1efe190&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ca96395b&#x26;sv=1" alt=""><figcaption></figcaption></figure></div>

* Every command will be written in yml files and all these files will be in the .github/workflows/ directory of your repository, then only git will identify our script files.
* In our repository we are maintaining this file as main.yml, In this yml file we are executing the android drive job, which will run the integration testing scripts, once all the tests are passed then only it will build the app in QA ENV and store it in the artefacts as shown image.
* Explained every line of main.yml file with comments below.

```

# Name of your workflow.
name: integration-test

# Trigger the workflow on push or pull requests.
on:
  push:
    branches: [ IFIX-732 ]

# A workflow run is made up of one or more jobs.
jobs:
  # id of job, a string that is unique to the "jobs" node above.
  drive_android:
    # The type of machine to run the job on.
    runs-on: ubuntu-latest
    # Creates a build matrix for your jobs. You can define different
    # variations of an environment to run each job in.
    strategy:
      # A set of different configurations of the virtual  
      # environment.
      matrix:
        api-level: [ 30 ]
        target: [ default ]
    # Contains a sequence of tasks.
    steps:
      # The branch or tag ref that triggered the workflow will be 
      # checked out.
      - uses: actions/checkout@v2
      # Sets up a java environment.
      - uses: actions/setup-java@v1
        with:
          java-version: '1.8.x'
      # Sets up a Flutter environment.
      - uses: subosito/flutter-action@v1
        with:
          flutter-version: '2.5.2'
          channel: 'stable'
      - name: "Run Flutter Driver tests"
        #Operation for installing, configuring and running Android emulator
        # https://github.com/marketplace/actions/android-emulator-runner
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: ${{ matrix.api-level }}
          target: ${{ matrix.target }}
          arch: x86_64
          profile: Nexus 6
          script: "cd ./frontend/mgramseva && flutter drive  --dart-define=BASE_PATH=https://mgramseva-qa.egov.org.in/
          --driver=test_driver/integration_test_driver.dart   --target=integration_test/login_test.dart"
      # checking out to respective directory and building the apk
      - name: "flutter pub get"
        run: cd ./frontend/mgramseva && flutter build apk
      # uploading the release build to artifact
      - uses: actions/upload-artifact@v1
        with:
          name: release-apk
          path: frontend/mgramseva/build/app/outputs/apk/release/app-release.apk
```

## Integrating **S**elf-hosted Runners <a href="#integrating-self-hosted-runners" id="integrating-self-hosted-runners"></a>

### **About Self-hosted Runner** <a href="#about-self-hosted-runner" id="about-self-hosted-runner"></a>

We can host your runners and customize the environment used to run jobs in your GitHub Actions workflows. Self-hosted runners can be physical, virtual, in a container, on-premises, or a cloud.

With self-hosted runners, you can choose to create a custom hardware configuration with more processing power or memory to run larger jobs, install software available on your local network, and choose an operating system not offered by GitHub-hosted runners.

### **Integrating Self-hosted Runner With Local Machine** <a href="#integrating-self-hosted-runner-with-local-machine" id="integrating-self-hosted-runner-with-local-machine"></a>

* On [https://github.com/](https://github.com/) navigate to the main page of the repository.
*   Under your repository name, click **Settings** as shown in the image.

    <figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F68K2ckPqAcxJ7u73381k%252Fimage.png%3Falt%3Dmedia%26token%3D3159b5c9-fad9-4db4-bbba-c3c69b53da4b&#x26;width=300&#x26;dpr=4&#x26;quality=100&#x26;sign=9dc6278d&#x26;sv=1" alt=""><figcaption></figcaption></figure>
* In the left sidebar, click **Actions**.
* In the left sidebar, under "Actions", click **Runners**.
* Click **New self-hosted runner.**
* Select the operating system image and architecture of your self-hosted runner machine.
* You will see instructions showing you how to download the runner application and install it on your self-hosted runner machine.
* After completing the steps to add a self-hosted runner, the runner and its status are now listed under "Runners".
* Now you will have to edit the main.yaml file for using our local machine, replace the runs on with `self-hosted` as shown below.

`runs-on: ubuntu-latest` >> `runs-on: self-hosted`

### **Reference Link** <a href="#reference-link" id="reference-link"></a>

[<img src="https://docs.github.com/assets/cb-600/images/site/favicon.png" alt="Logo" data-size="line">Adding self-hosted runners - GitHub DocsGitHub Docs](https://docs.github.com/en/actions/hosting-your-own-runners/adding-self-hosted-runners)



<br>
