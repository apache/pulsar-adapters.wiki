# WORK-IN-PROGRESS


This page contains instructions for Pulsar committers on how to perform a release for Pulsar Adapters

Please refer to the wiki on the main Pulsar repo in order to setup your environment
[https://github.com/apache/pulsar/wiki](https://github.com/apache/pulsar/wiki)

If you haven't already done it, [create and publish the GPG key](https://github.com/apache/pulsar/wiki/Create-GPG-keys-to-sign-release-artifacts) to sign the release artifacts.

Before you start the next release steps, make sure you have installed the **JDK8** and maven **3.6.1**. 

## Ensure the Pulsar has been released

Usually a release from this repo matches a release of the main repo, so for instance the 2.8.0 release will be based on Pulsar 2.8.0.
This means that Pulsar 2.8.0 must be released before cutting the 2.8.0 release from this repo.

## Release workflow

The steps for releasing are as follows:
1. Create release branch
2. Update project version and tag
3. Build and inspect the artifacts
4. Inspect the artifacts
5. Stage artifacts in maven
6. Move master branch to next version
7. Write release notes
8. Run the vote
9. Promote the release
10. Update release notes
11. Update the site
12. Announce the release 
13. Remove old releases

The following are details for each step.

## 1. Create the release branch

We are going to create a branch from `master` to `branch-v2.X`
where the tag will be generated and where new fixes will be
applied as part of the maintenance for the release.

The branch needs only to be created when creating major releases,
and not for patch releases like `2.3.1`. For patch and minor release, goto next step.

Eg: When creating `v2.3.0` release, the branch `branch-2.3` will be created; but for `v2.3.1`, we
keep using the old `branch-2.3`.

In these instructions, I'm referring to a fictitious release `2.X.0`. Change the release version in the examples accordingly with the real version.

It is recommended to create a fresh clone of the repository to avoid any local files to interfere
in the process:

```shell
git clone git@github.com:apache/pulsar-adapters.git
cd pulsar
git checkout -b branch-2.X origin/master
git push origin branch-2.X
```shell

## 1. Ensure that the build is passing



Probably you have to build the integration tests artifacts from Pulsar repo
```shell
git clone https://github.com/apache/pulsar
git checkout v2.8.0
cd pulsar
mvn clean install -DskipTests -f tests/pom.xml
```

Run the build from the sources
```shell
mvn clean install -DskipTests
```

## 2. Update project version and tag

During the release process, we are going to initially create
"candidate" tags, that after verification and approval will
get promoted to the "real" final tag.

In this process the maven version of the project will always
be the final one.

```shell
mvn release:prepare -Darguments="-DskipTests" -DautoVersionSubmodules -Papache-release
```
Answer to the questions. The tag name should be like 'v2.8.0'

# Stage artifacts

mvn release:perform -DreleaseProfiles=apache-release  -Darguments="-DskipTests"  -Papache-release

git commit -m 'Release 2.X.0' -a

# Create a "candidate" tag
export GPG_TTY=$(tty)
git tag -u $USER@apache.org v2.X.0-candidate-1 -m 'Release v2.X.0-candidate-1'

# Push both the branch and the tag to Github repo
git push origin branch-2.X
git push origin v2.X.0-candidate-1
```

For minor release, tag is like `2.3.1`.

## 3. Build and inspect the artifacts

```shell
mvn install
```

After the build, there will be 4 generated artifacts:

TODO

Inspect the artifacts:
 * Check that the `LICENSE` and `NOTICE` files cover all included jars for the -bin package)
   - Use script to cross-validate `LICENSE` file with included jars:
      ```
      src/check-binary-license distribution/server/target/apache-pulsar-2.x.0-bin.tar.gz
      ```
 * Unpack src package: `distribution/server/target/apache-pulsar-2.X.0-src.tar.gz`
   - Run Apache RAT to verify the license headers in the `src` package:
      ```shell
      cd apache-pulsar-2.X.0
      mvn apache-rat:check
      ```
 * Unpack bin package: `distribution/server/target/apache-pulsar-2.X.0-bin.tar.gz`, Check that the standalone Pulsar service starts correctly:
 ```shell
 cd apache-pulsar-2.X.0
 bin/pulsar standalone
 ```


## 4. Sign and stage the artifacts

The `src` and `bin` artifacts need to be signed and uploaded to the dist SVN
repository for staging.

Before running the script, make sure that the `user@apache.org` code signing key is the default gpg signing key.
One way to ensure this is to create/edit file `~/.gnupg/gnupg.conf` and add a line
```
default-key <key fingerprint>
```
where `<key fingerprint>` should be replaced with the private key fingerprint for the `user@apache.org` key. The key fingerprint can be found in `gpg -K` output.

```shell
svn co https://dist.apache.org/repos/dist/dev/pulsar pulsar-dist-dev
cd pulsar-dist-dev

# '-candidate-1' needs to be incremented in case of multiple iteration in getting
#    to the final release)
svn mkdir pulsar-2.X.0-candidate-1

cd pulsar-2.X.0-candidate-1
$PULSAR_PATH/src/stage-release.sh .

svn add *
svn ci -m 'Staging artifacts and signature for Pulsar release 2.X.0'
```

## 5. Stage artifacts in maven

Upload the artifacts to ASF Nexus:

```shell
export APACHE_USER=$USER
export APACHE_PASSWORD=$MY_PASSWORD
export GPG_TTY=$(tty)
mvn deploy -DskipTests -Papache-release --settings src/settings.xml
```

This will ask for the GPG key passphrase and then upload to the staging repository.

Login to ASF Nexus repository at https://repository.apache.org

Click on "Staging Repositories" on the left sidebar and then select the current
Pulsar staging repo. This should be called something like `orgapachepulsar-XYZ`.

Use the "Close" button to close the repository. This operation will take few
minutes. Once complete click "Refresh" and now a link to the staging repository
should be available, something like
https://repository.apache.org/content/repositories/orgapachepulsar-XYZ


## 6. Move master branch to next version

We need to move master version to next iteration `X + 1`.

```
git checkout master
./src/set-project-version.sh 2.Y.0-SNAPSHOT

git commit -m 'Bumped version to 2.Y.0-SNAPSHOT' -a
```

Since this needs to be merged in `master`, we need to follow the regular process
and create a Pull Request on github.

## 7. Write release notes

Check the milestone in Github associated with the release.
https://github.com/apache/pulsar-adapters/milestones?closed=1

In the release item, add the list of most important changes that happened in the
release and a link to the associated milestone, with the complete list of all the
changes.

## 8. Run the vote

Send an email on the Pulsar Dev mailing list:

```
To: dev@pulsar.apache.org
Subject: [VOTE] Apache Pulsar AdaptersRelease 2.X.0 Candidate 1

This is the first release candidate for Apache Pulsar, version 2.X.0.

It fixes the following issues:
https://github.com/apache/pulsar-adapters/milestone/8?closed=1

*** Please download, test and vote on this release. This vote will stay open
for at least 72 hours ***

Note that we are voting upon the source (tag), binaries are provided for
convenience.

Source and binary files:
https://dist.apache.org/repos/dist/dev/pulsar/pulsar-adapters-2.X.0-candidate-1/

SHA-512 checksums:

f7cc55137281d5257e3c8127e1bc7016408834b1  apache-pulsar-adapters-2.x.0-SNAPSHOT-src.tar.gz

Maven staging repo:
https://repository.apache.org/content/repositories/orgapachepulsar-169/

The tag to be voted upon:
v2.X.0-candidate-1 (21f4a4cffefaa9391b79d79a7849da9c539af834)
https://github.com/apache/pulsar-adapters/releases/tag/v2.X.0-candidate-1

Pulsar's KEYS file containing PGP keys we use to sign the release:
https://dist.apache.org/repos/dist/dev/pulsar/KEYS

Please download the the source package, and follow the README to build
and run the Pulsar standalone service.
```

The vote should be open for at least 72 hours (3 days). Votes from Pulsar PMC members
will be considered binding, while anyone else is encouraged to verify the release and
vote as well.

If the release is approved here, we can then proceed to next step.

## 9. Promote the release

Create the final git tag:

```shell
git tag -u $USER@apache.org v2.X.0 -m 'Release v2.X.0'
git push origin v2.X.0
```

Promote the artifacts on the release location(repo https://dist.apache.org/repos/dist/release limited to PMC, You may need a PMC member's help if you are not one):
```shell
svn move -m "release 2.X.Y" https://dist.apache.org/repos/dist/dev/pulsar/pulsar-adapters-2.X.0-candidate-1 \
         https://dist.apache.org/repos/dist/release/pulsar/pulsar-adapters-2.X.0
```

Promote the Maven staging repository for release. Login to `https://repository.apache.org` and
select the staging repository associated with the RC candidate that was approved. The naming
will be like `orgapachepulsar-XYZ`. Select the repository and click on "Release". Artifacts
will now be made available on Maven central.

## 17. Announce the release

Once the release artifacts are available in the Apache Mirrors and the website is updated,
we need to announce the release.

Send an email on these lines:

```
To: dev@pulsar.apache.org, users@pulsar.apache.org, announce@apache.org
Subject: [ANNOUNCE] Apache Pulsar Adapters 2.X.0 released

The Apache Pulsar team is proud to announce Apache Pulsar Adapters version 2.X.0.

Pulsar is a highly scalable, low latency messaging platform running on
commodity hardware. It provides simple pub-sub semantics over topics,
guaranteed at-least-once delivery of messages, automatic cursor management for
subscribers, and cross-datacenter replication.

For Pulsar release details and downloads, visit:

https://pulsar.apache.org/download

Release Notes are at:
http://pulsar.apache.org/release-notes

We would like to thank the contributors that made the release possible.

Regards,

The Pulsar Team
```

Send the email in plain text mode since the announce@apache.org mailing list will reject messages with text/html content.
In Gmail, there's an option to set `Plain text mode` in the `⋮`/ `More options` menu.

## 19. Remove old releases

Remove the old releases (if any). We only need the latest release there, older releases are
available through the Apache archive:

```shell
# Get the list of releases
svn ls https://dist.apache.org/repos/dist/release/pulsar

# Delete each release (except for the last one)
svn rm https://dist.apache.org/repos/dist/release/pulsar/pulsar-adapters-2.Y.0
```
