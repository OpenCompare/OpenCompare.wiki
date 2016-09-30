# Deployment to server
To deploy a new version of OpenCompare on opencompare.org, you just need to push the new version in the _production_ branch.

```
git checkout production
git merge master
git push
```
Then, a Jenkins hosted at Inria (https://ci.inria.fr/pcm) will check that the new version passes all the tests.
Finally, the final jar is copied on the server and restarted.

# Deployment to Maven Central
The first step to deploy to Maven central is to change the version of OpenCompare by removing _SNAPSHOT_ from it.
```
mvn versions:set -DnewVersion=X.Y.Z
```
Then, you can start the deployment.
```
mvn clean deploy -P release
```
To finalize the release, you may need to connect to https://oss.sonatype.org and validate the artifact.
The artifacts will appear in a few hours on Maven central (https://search.maven.org)
If the deployment is successful, you can commit the new version and tag it.
```
git commit -m "release vX.Y.Z"
git tag vX.Y.Z
git push --tags
```

Finally, you can start the development of the future version.
It's important to identify this new version with _SNAPSHOT_ because it is not yet ready to be released.
```
mvn versions:set -DnewVersion=X.Y.Z-SNAPSHOT
git commit -m "start development of vX.Y.Z"
```

