Quick guide for cutting a release.

1. Create a release branch. This branch won't be pushed up anywhere public so name it what you like. Something like "release_<version>" is a good convention.

        git checkout -b release_0.7 master

1. Update pom versions on the release branch and commit.

        find . -name pom.xml -exec sed -i '' 's/0-SNAPSHOT/0.7'/g' {} \;
        git commit -a -m "Tagging version 0.7"

1. Build with maven enabling the `release` profile.

        mvn clean install -P release

   There must be no build errors or test failures.

1. Deploy with maven, again with the `release` profile. Tests can be skipped this time to save time. For this step you need permission to the OSSRH staging repository. Talk to the jeo devs about gaining access. It also requires that you set up a gpg key for signing artifacts. See the [OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html) for details.

   Once ready stage the release artifacts:

        mvn deploy -P release -DskipTests -Dgpg.passphrase=<passphrase>

