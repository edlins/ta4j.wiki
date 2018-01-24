### Check license headers

```bash
mvn license:check
```

### Format license headers

```bash
mvn license:format
```

### Deploy a snapshot

```bash
mvn clean deploy
```

### Deploy a release

```bash
mvn clean
mvn release:prepare -Darguments=-Dgpg.passphrase="My\ passphrase"
mvn release:perform -Darguments=""
```

### Internal notes

  * http://central.sonatype.org/pages/ossrh-guide.html
  * http://central.sonatype.org/pages/releasing-the-deployment.html
  * http://datumedge.blogspot.de/2012/05/publishing-from-github-to-maven-central.html