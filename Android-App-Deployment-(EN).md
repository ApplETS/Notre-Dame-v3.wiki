This document is a WIP.

## What do I have to do to publish a new version of ÉTSMobile bêta?
Not much. Currently, the deployment of the beta flavor is done automatically by [Travis-CI](https://travis-ci.org/) and [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher). The release process starts when a commit is made on master. Even though the process is automated, human intervention is still and only needed to update the release notes published on the Play Store. The app's release notes are stored [here](https://github.com/ApplETS/Notre-Dame/tree/master/android/app/src/main/play/release-notes). Before committing on master, the release notes and should be changed. If not, the previous release notes will be used. 

## What are steps done by Gradle Play Publisher and Travis-CI?
Here are the steps done by  [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) and [Travis-CI](https://travis-ci.org/) to release the beta version:

### Step 0: Commit on master
The process starts when a commit is made to master. 

### Step 1: Run a build
A build is normally run by Travis according the [travis.yml](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml) file. If the build succeeded, Travis will also execute the [deploy block](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml#L51) which simply execute the [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh).

### Step 2: Decrypt secret files
The [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh) will start by decrypting and placing the following files in the right directory:
* google-services.json: A config file used for Firebase
* secrets.xml: A file containing API keys used by the app to access various API's such as Google Maps or Buglife.
* etsm_upload_ks.jks: The keystore containing the upload key
* keystore.properties: A keystore property file that contains the keystore's name, the keystore's password, the upload key's alias and the upload key's password. Those information are used in the `signingConfigs` block of the app's [build.gradle](https://github.com/ApplETS/Notre-Dame/blob/master/android/app/build.gradle)
* service_account_credentials_beta.json: A file containing the private key of the service account used by Gradle Play Publisher to access the Play Developer API

### Step 3: Publish on the Play Store
The [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh)  will run the `publishBetaReleaseApk` Gradle command which will deploy the app on the Play Store. After a moment, the update should be available to the users.

## How is [Travis-CI](https://travis-ci.org/) configured?
## How is [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) configured?
## How is the app signing configured?
## What about the production version?