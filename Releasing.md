## New releasing using technical account:
1. check that everything you want to release is pushed in the `master` branch: https://github.com/gooddata/gooddata-java/commits/master
1. decide right version (use semantic versioning scheme)
1. use java-libraries/gooddata-java-release Jenkins job

    * Use full `LIBRARY_VERSION` including API version (from `gooddata-java-model/src/main/resources/GoodDataApiVersion`), e.g. `3.8.0+api3`


    (In case there are some problems uploading to Sonatype, check [status page](https://status.maven.org/). If staging repository operations are timing out from cmdline, one can kill mvn task after it uploads artefacts to staging repo and then close and/or release it in [the web UI](https://oss.sonatype.org/#stagingRepositories).)
1. close (and rename if necessary) [current milestone](https://github.com/gooddata/gooddata-java/milestones) (and create new one named "next")
1. create a [new release](https://github.com/gooddata/gooddata-java/releases)
1. wait for [Maven Central sync](https://repo1.maven.org/maven2/com/gooddata/gooddata-java/)

***
## Old, manual releasing using personal accounts:
1. decide right version (use semantic versioning scheme)
1. check your current fork and branch to be `gooddata/gooddata-java:master`
1. run the release using `./release.sh -v <decided version>` (you'll be asked for your GPG password or you can add `-g <gpg password>` parameter)

    (API version is appended automatically from `gooddata-java-model/src/main/resources/GoodDataApiVersion`.)

    (JDK 11 is required for build.)

    (In case there are some problems uploading to Sonatype, check [status page](https://status.maven.org/). If staging repository operations are timing out from cmdline, one can kill mvn task after it uploads artefacts to staging repo and then close and/or release it in [the web UI](https://oss.sonatype.org/#stagingRepositories).)
1. close (and rename if necessary) [current milestone](https://github.com/gooddata/gooddata-java/milestones) (and create new one named "next")
1. create a [new release](https://github.com/gooddata/gooddata-java/releases)
1. wait for [Maven Central sync](https://repo1.maven.org/maven2/com/gooddata/gooddata-java/)

***

In case the release script (`release.sh`) somehow fails, or you don't like the auto-magic, you can replace that step with:
* change version in `README.md` and commit "bump version"
* release using Maven release plugin `mvn release:prepare release:perform`
* `git push origin --tags HEAD`
