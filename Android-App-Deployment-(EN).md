This document is a WIP.

Currently, the deployment of the beta flavor is done automatically by [Gradle Play Publisher](https://github.com/Triple-T/gradle-play-publisher) and [Travis-CI](https://travis-ci.org/). Human intervention is only needed to update the message and the screenshots published on the Play Store. Here are the steps done by those tools for the beta flavor:

### Step 1: Commit on master
The process starts when a commit is made to master. A build is normally run by Travis according the [travis.yml](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml) file. If the build succeeded, Travis will also execute the [deploy block](https://github.com/ApplETS/Notre-Dame/blob/master/.travis.yml#L51) which simply execute the [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh).

### Step 2: Decrypt file secret files
The [deploy_beta.sh script](https://github.com/ApplETS/Notre-Dame/blob/master/android/scripts/deploy_beta.sh) will start by decrypting and placing the following files in the right directory:
* google-services.json: A config file used for Firebase
* secrets.xml: A file containing API keys
* etsm_upload_ks.jks: 
* keystore.properties
* service_account_credentials_beta.json