## What do I have to do to publish a new version of ÉTSMobile bêta?
Not much. Currently, the deployment of the beta version is done automatically by [Travis-CI](https://travis-ci.org/) and [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher). The release process starts when a commit is made on master. 

Even though the process is automated, human intervention is still and only needed to update the release notes and the screenshots published on the Play Store. The app's release notes are stored [here](https://github.com/ApplETS/Notre-Dame/tree/master/android/app/src/main/play/release-notes). Before committing on master, the release notes should be changed. If not, the previous release notes will be used. 

## Steps done by Gradle Play Publisher and Travis-CI
Here are the steps done by [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) and [Travis-CI](https://travis-ci.org/) to release the beta version:

### Step 0: Commit on master
The process starts when a commit is made to master. 

### Step 1: Start a build
A build is normally run by Travis according the [travis.yml](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml) file. If the build succeeded, Travis will also execute the deploy block which simply execute the [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh).

### Step 2: Decrypt secret files
Since the source code is open-source, some files have been encrypted because they need to be kept secret. During a build, Travis will decrypt them and place them where to need to be.

### Step 3: Build the app and run tests

### Step 4: Publish on the Play Store
The [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh) will run the `publishBetaReleaseApk` Gradle command which will deploy the beta version of the app on the Play Store. After a moment, the update should be available to the users.

## [Travis-CI](https://travis-ci.org/)
If your are not familiar with Travis, you should take a look at their doc [here](https://docs.travis-ci.com/).

The `travis.yml` configuration file is located [here](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml). Since the repo also contains the iOS app, a matrix has been specified to run a job for Android and another job for iOS.

Moreoever, during the process, Travis will decrypt secret files.  The passwords are stored as [encrypted environment variables](https://docs.travis-ci.com/user/environment-variables/#encrypting-environment-variables).

## App Signing
Before an app can be released to the Play Store, it needs to be signed. For more information, take a look at the official doc [here](https://developer.android.com/studio/publish/app-signing). This project make use of [App Signing by Google Play](https://developer.android.com/studio/publish/app-signing#app-signing-google-play) which let Google manages our signing key for us. We simply need to sign our app with an upload key. This key is stored in a keystore called `etsm_upload_ks.jks`. The encrypted version is stored [here](https://github.com/ApplETS/Notre-Dame/tree/master/android/encrypted). 

Furthermore, the signing information have been removed from the build files since they are sensitive information. Take a look [here](https://developer.android.com/studio/publish/app-signing#secure-shared-keystore) to know how it has been done. To summarize briefly, the signing configuration in the app module [build.gradle](https://github.com/ApplETS/Notre-Dame/blob/master/android/app/build.gradle) refers to properties stored in file called `keystore.properties`. The encrypted version of this file is located [here](https://github.com/ApplETS/Notre-Dame/tree/master/android/encrypted).

## [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher)
[Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) is a Gradle plugin that let you upload your app and other details to the Play Store. Please start by reading through their doc [here](https://github.com/Triple-T/gradle-play-publisher).

In this project, the configuration for Gradle Play Publisher is done in the app module's [build.gradle](https://github.com/ApplETS/Notre-Dame/blob/master/android/app/build.gradle) file.

At the moment, Gradle Play Publisher has only set been for the beta flavor.

## How do I deploy manually?
You shouln't have to deploy manually, but if needed, here are to steps for deploying the app without relying on Travis CI or Gradle Play Publisher :
1. In order to start, you need to have access to the encrypted files's passwords. They are kept by App|ETS because only members should be able to access them. Furthermore, you also need to have access to the app on the university's Play Store account. 
2. Decrypt the files and move each file to the right directory. Check the [travis.yml](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml) file and the script to know how it is done. You should be aware that if you enter the passwords on the command line, someone could look at your terminal window history or list of running processes, get the password, and then have access to password that you have typed.
3. Bump the `versionCode`. It should be higher than the `versionCode` of the last APK uploaded otherwise the new APK will be refused.
4. Next, you need to tell Android Studio to generate a signed APK. Follow the official instructions [here](https://developer.android.com/studio/publish/app-signing#sign_release).
5. Publish the APK on the Play Store. Follow the instructions [here](https://support.google.com/googleplay/android-developer/answer/7159011) to know how.

## Production version
At the moment, nothing have been configured to automate the deployment process of the production version.

### How it was done for the [second version of ÉTSMobile](https://github.com/ApplETS/ETSMobile-Android2)
First of all, the things described above was done manually. For example, API keys was set manually and files such as `google-services.json` was added manually. 

Moreover, the members of App|ETS wasn't allowed to deploy the production version to the Play Store. To do so, an email has to be sent to a member of the [sTI](https://www.etsmtl.ca/services/sti/) which are the IT staff of the university. They own the Google Play account and manage various web services from which the app fetches its content from. The email sent would include details such as the release notes and the APK. 

### Ideas
Even though App|ETS members are not allowed to deploy the production version, the process can still be automated. Here are some ideas below:
#### Trigger the deployment with a tag
In the deploy block of the Travis configuration, check for a tag. If the condition is verified, build the production version of the app in release mode. Check [here](https://developer.android.com/studio/build/building-cmdline) to know to do it from the command line.

Then, an email would be built and sent automatically. The email would contains the releases notes and the APK file. If the APK couldn't attached to the email, it would be possible to upload the file to storage service such as Amazon S3 beforehand and include a link to the APK file in the email.

#### Use [fastlane](https://fastlane.tools/)
Gradle Play Publisher could be replaced by [fastlane](https://fastlane.tools/). It's an open-source platform that let developers automate their release process for their Android and iOS apps. 

It seems that it would possible to configure an action that send an custom email with an attachment. For more information, check [here](https://docs.fastlane.tools/actions/mailgun/).

During the development of the beta version, even though fastlane was considered initially, [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) was chosen instead because [fastlane](https://fastlane.tools/) seemed to be more aimed toward iOS developers. For example, the first step of the [setup guide](https://docs.fastlane.tools/getting-started/android/setup/) tells the user to install Xcode. However, most members don't have a macOS device and it would be impossible for them to configure fastlane.