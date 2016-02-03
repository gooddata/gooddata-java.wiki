1. decide right version (use semantic versioning scheme)
1. release using Maven release plugin `mvn release:prepare release:perform`
1. push changes to git
  1. change version in `README.md`
  1. `git push origin --tags HEAD`

1. promote packages in [Nexus](https://oss.sonatype.org/#stagingRepositories)
  1. close repository
  1. release repository
1. close [current milestone](https://github.com/martiner/gooddata-java/milestones) (and possibly create new)
1. create a [new release](https://github.com/martiner/gooddata-java/releases)
1. wait for [Maven Central sync](http://repo1.maven.org/maven2/com/gooddata/gooddata-java/)