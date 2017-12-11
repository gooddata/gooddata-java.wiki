1. decide right version (use semantic versioning scheme)
1. run the release using `./release.sh -v <decided version> -g <gpg password>`
1. close [current milestone](https://github.com/gooddata/gooddata-java/milestones) (and possibly create new)
1. create a [new release](https://github.com/gooddata/gooddata-java/releases)
1. wait for [Maven Central sync](http://repo1.maven.org/maven2/com/gooddata/gooddata-java/)

In case the release script somehow fails, or you don;t like the magic, you can go the old way
1. release using Maven release plugin mvn release:prepare release:perform
1. push changes to git
1. change version in README.md
1. git push origin --tags HEAD
