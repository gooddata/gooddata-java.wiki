1. check that everything you want to release is pushed in the `master` branch: https://github.com/gooddata/gooddata-java/commits/master
1. decide right version (use semantic versioning scheme)
1. use release-java-oss-component workflow in github-actions repository
    * Use full `LIBRARY_VERSION` including API version (from [GoodDataApiVersion](https://github.com/gooddata/gooddata-java/blob/master/gooddata-java-model/src/main/resources/GoodDataApiVersion)), e.g. `3.8.0+api3`
    * In case there are some problems uploading to Sonatype, check [status page](https://status.maven.org/). If staging repository operations are timing out from cmdline, one can kill mvn task after it uploads artefacts to staging repo and then close and/or release it in [the web UI](https://oss.sonatype.org/#stagingRepositories).

1. close (and rename if necessary) [current milestone](https://github.com/gooddata/gooddata-java/milestones) (and create new one named "next")
1. create a [new release](https://github.com/gooddata/gooddata-java/releases)
1. wait for [Maven Central sync](https://repo1.maven.org/maven2/com/gooddata/gooddata-java/)
