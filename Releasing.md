Quick guide for cutting a release.

## Prep

1. Create a release branch. This branch won't be pushed up anywhere public so name it what you like. Something like "release_<version>" is a good convention.

        git checkout -b release_0.7 master

1. Update pom versions on the release branch and commit.

        find . -name pom.xml -exec sed -i '' 's/0-SNAPSHOT/0.7'/g' {} \;
        git commit -a -m "Tagging version 0.7"

1. Build with maven enabling the `release` profile.

        mvn clean install -P release

   There must be no build errors or test failures.

## Release Maven Artifacts

1. Deploy with maven, again with the `release` profile. Tests can be skipped this time to save time. For this step you need permission to the OSSRH staging repository. Talk to the jeo devs about gaining access but the short of it is:

   1. Create an account in [Sonatype JIRA](https://issues.sonatype.org/secure/Signup!default.jspa)
   1. Create a [new ticket](https://issues.sonatype.org/browse/OSSRH) asking to be associated with the jeo project as a developer
   1. Setup a GPG signing key as described [here](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
        
   Once ready stage the release artifacts:

        mvn deploy -P release -DskipTests -Dgpg.passphrase=<passphrase>

1. Once artifacts have uploaded log into the [Sonatype repository manager](https://oss.sonatype.org/) using the same credentials as JIRA. Release the deployment as described in this [guide](http://central.sonatype.org/pages/releasing-the-deployment.html).

