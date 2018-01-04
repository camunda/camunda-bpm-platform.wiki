# Release Procedure

Steps marked with (*) are be performed by the "Release Manager".  
SD = Svetlana Dorokhova     
DM = Daniel Meyer     
RS = Roman Smirnov      
MS = Michael Schöttes      
CL = Christian Lipphardt      

The release itself procedure has 4 phases:

## [Phase 1: Setup Tasks](#phase-1)

These tasks can be done within the two weeks before the release:

- [ ] [Adjust and migrate Getting Started guides](#adjust-and-migrate-getting-started-guides) (*)
- [ ] [Adjust and migrate Examples](#adjust-and-migrate-examples) (*)
- [ ] [Write Update Guide](#write-update-guide) (*)
- [ ] [Test standalone webapps](#test-standalone-webapps) (*)
- [ ] [Stage a Blogpost](#stage-the-blog-post) (*)
- [ ] [Release all secondary Camunda projects](#release-all-secondary-camunda-projects) (*)
- [ ] [Update the Entity Relationship Diagrams](#update-the-entity-relationship-diagrams) (*)
- [ ] Schedule the Spring Boot Starter release - [Release guide](https://github.com/camunda/camunda-bpm-spring-boot-starter/wiki/Minor-release)

## [Phase 2: Prepare the Release](#phase-2)

These steps can be done a couple of days before the release:

- [ ] [Check Preconditions](#check-preconditions) (*)
- [ ] [Trigger the release build](#trigger-the-release-build) (*)
- [ ] [Test Release](#test-release) (MS)
- [ ] [Stage new version of the docs](#stage-new-version-of-the-docs) (*)
- [ ] [Stage Enterprise Download Page](#stage-enterprise-download-page) (*, MS)
- [ ] [Stage Community Download Page](#stage-community-download-page) (*)

## [Phase 3: Publish the Release](#phase-3)

This is done on the release day:

- [ ] [Release Jira](#release-jira) (SD, RS)
- [ ] [Add new Version to Delivery Manager](#add-new-version-to-delivery-manager) (MS)
- [ ] [Release Maven Central](#release-maven-central) (*)
- [ ] [Release Javadocs](#release-javadocs) (*)
- [ ] [Release the Staged Docs](#release-the-staged-docs) (*)
- [ ] [Push Redirects / URL rewrites adjustments](#push-redirects--url-rewrites-adjustments) (*)
- [ ] [Adjust Google Custom Search Engine](#adjust-google-custom-search-engine) (RS)
- [ ] [Release the Getting Started](#release-the-getting-started) (*)
- [ ] [Release the Enterprise Download Page](#release-the-enterprise-download-page) (*)
- [ ] [Release the Community Download Page](#release-the-community-download-page) (*)
- [ ] [Release the Blog Post](#release-the-blog-post) (*)
- [ ] [Publish the release on Twitter](#publish-the-release-on-twitter) (*+DM)
- [ ] [Send Mailings](#send-mailings) (MS)
- [ ] [Make a Forum Announcement](#forum-announcement) (*)

## [Phase 4: After the Release](#phase-4)

- [ ] [Camunda BPM Platform code changes](#camunda-bpm-platform-code-changes) (*)
- [ ] [Camunda CI tasks](#ci-tasks) (CL)

***

# Phase 1

## Adjust and migrate Getting Started guides
      
Before updating the get started guides make sure the following
settings are present in your `.gitconfig`:

```
[alias]
    ll = log --color --graph --pretty=format:'%C(yellow)%h%Creset -%C(bold yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
    l = log --color --graph --pretty=format:'%C(yellow)%h%Creset -%C(bold yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit -n20

[rebase]
    autosquash = true
```

The following steps to update the get started guides must be done for each repository. Like bpmn20, dmn11 and so on.

- At first clone the corresponding get started repository which should be updated.
- Fix the minor camunda bpmn version in the `pom.xml`.
- Check out on which commit the pom.xml was first created. We use the corresponding commit hash
for the next steps as `HASH`.
- Commit the changes as fixup for the commit on which the `pom.xml` was added.
In most cases it will be the commit which is tagged as `Step-1`.
- Rebase the commit in interactive mode.
The `HASH~1` should be the commit hash which was before the commit, on which the pom.xml was added.
If the autosquash is present in the `.gitconfig` the rebase orders the commits in the opened editor.
The editor can simply be closed. The changes are now propagated to the other commits.
```
  $ vim pom.xml
  $ git ll
  $ git commit -a --fixup=HASH
  $ git rebase -i HASH~1
```
- Overwrite the exsting tags with the new commit hashs. Since the commits are rebased the commit hashes are changed, too. So use for the next step `git ll` to
get the actual hashes. The tags must be overridden with the new commits and changes.
For this you can use the following script:
```sh
#!/bin/bash

git tag -l -n1 | while read tag; do
    name=$(echo $tag | cut -d " " -f 1)
    msg=$(echo $tag | cut -d " " -f 2-)
    echo "$name | $msg"
    echo -n "Which commit hash to use: "
    read hash < /dev/tty
    git tag -f -a $name -m "$msg" $hash
done
```
The script asks for each tag after a corresponding commit hash.
So each tag can be reassigned to a new commit. The old messages are reused.

Alternatively you can do it per hand for each tag with the following command:
```
  $ git tag -f -a "TAG_NAME" -m "TAG_MESSAGE" NEW_COMMIT_HASH
```
After the execution the tags must be **force** pushed.
```sh
$ git ll
$ ./tag.sh
$ git push --tags --force origin master
```

## Adjust and migrate Examples

Test and adjust the existing Camunda BPM Examples for the new minor release. Do the following steps for this.

* Clone the Git Repository https://github.com/camunda/camunda-bpm-examples
* Adjust the `camunda-version` in the Maven `pom.xml` of the current example
* Follow the README of the current example to test it
* Push the changes to the master branch
* Do the steps before for all examples
* Add the new tag to the overview [README](https://github.com/camunda/camunda-bpm-examples/blob/master/README.md) and push it to master
* Create a tag for the minor release version

Optional: Create a new branch for the minor release to push all the changes to the branch and merge it to master when the new minor release exists. This allow to have the examples runnable until the release is finished.

## Write Update Guide

Document the steps which are necessary to update from Camunda BPM 7.4.x to 7.5.0 for the different application server.

* Go into the cloned Git repository `camunda-docs-manual`
* Create a new folder `74-to-75` under `content/minor`
* Describe the different steps for the current application server in an own file.


## Test standalone webapps

You have to download the CE standalone webapps
([`camunda-webapp-SERVER-standalone-VERSION.war`](https://camunda.org/release/camunda-bpm/))
and the EE standalone webapps
([`camunda-webapp-ee-SERVER-standalone-VERSION-ee.war`](https://camunda.org/enterprise-release/camunda-bpm/)).

**Note:** There is no separate standalone webapp for wildfly, use the jboss one
for testing.

To test the standalone webapp you need a vanilla version of the application
servers (without camunda installed). You can download the vanilla distros
from our nexus:

- [Tomcat](https://app.camunda.com/nexus/content/groups/public/org/apache/tomcat/tomcat/)
- [JBoss](https://app.camunda.com/nexus/content/groups/public/org/jboss/as/jboss-as-dist/)
- [Widlfly](https://app.camunda.com/nexus/content/groups/public/org/wildfly/wildfly-dist/)

The versions to use can be found in the current [parent
pom.xml](https://github.com/camunda/camunda-bpm-platform/blob/master/parent/pom.xml#L31-L37).

To test websphere and weblogic I would suggest to ask Christian Lipphardt or
Sebastian Menski to spin up a docker image in the HQ for testing. An
alternative would be the developer VM.

To deploy the standalone webapp follow the [installation
guide](http://stage.docs.camunda.org/manual/develop/installation/standalone-webapplication/#deploy). Normally
you have to copy the war file to the corresponding webapps folder of the
application server or use the web console for websphere and weblogic.

You can configure the process engine and database by editing the
`WEB-INF/applicationContext.xml` in the war file, if you want to test something
special.

After starting the standalone webapp test the webapps by starting some
processes, completing task, adding users and so one. Also focus on new
features introduced in the upcoming release.

**Note:** The job executor is disabled in the standalone webapps, which means
no jobs will be executed. So for example batches will not be executed either.

After finishing the test compare the process engine configuration in
`WEB-INF/applicationContext.xml` of the war file with the configuration
of the process engine shipped with the distribution. In general the engines
should be configure identical.

## Stage the blog post

#### 1. Update the 'master' and create a branch 7.6.0 on the [blog repository](https://github.com/camunda/blog.camunda.org).

```
git checkout master
git pull origin master
git checkout -b 7.6.0
```

#### 2. Create a file 'camunda-bpm-760-released.md' at /content/post/2016/11/ and push it to the repo.

```
git add /content/post/2016/11/camunda-bpm-760-released.md
git commit
git push origin 7.6.0
```

#### 3. Ask Roman write the blog post.

## Release all secondary Camunda projects

1. Check the [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml#L34-L43), if there there are secondary projects with an alpha/snapshot version.
2. If that's the case we need to release them. Follow this [procedure](https://github.com/camunda/camunda-bpm-platform/wiki/Release-secondary-projects)

**Hint:**
When releasing a secondary project, other secondary projects might have cross references to it and you should update the accordingly. E.g., for camunda-commons you need to update the `pom.xml` files of the following projects as well:
* dmn-engine
* spin
* connect
* engine

## Update the Entity Relationship Diagrams

1. Go the [database upgrade scripts](https://github.com/camunda/camunda-bpm-platform/tree/master/engine/src/main/resources/org/camunda/bpm/engine/db/create) and check what change in the database structure.
2. Update the ERD's accrodingly in the [documentation](https://docs.camunda.org/manual/7.5/user-guide/process-engine/database/#entity-relationship-diagrams).

-----

# Phase 2

## Check Preconditions

- There are no Snapshot dependencies to secondary projects like Spin Connect (check [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) for snapshot dependencies)
- There are no code problems ([check ci](https://hq2.camunda.com/broken.html) section "master")
- [Release Test Job](https://ci.camunda.com/jenkins/release/view/Release-Test/) passed successfully recently
- There are no code tickets in review or test
- Send an email to camundabpm@camunda.com:
```
Hey,

please stop pushing to master since we are going to build the 7.x release.
```
*Keep in mind that staged artifacts are kept up to 6 days, arrange the build no more than 6 days before the official release.

## Trigger the Release Build

Open the following URL in Jenkins:

https://ci.camunda.com/jenkins/release/view/Release-Master/

Set correct versions, select Release Type = "Final" and click on the "Run" icon.

Wait for the following jobs to turn green before continuing with the next step:
* 7.6/MASTER-RELEASE-upload-artifacts
* 7.6/MASTER-RELEASE-virus-scan-camunda-bpm-artifacts
* 7.6/MASTER-RELEASE-upload-artifacts-EE
* 7.6/MASTER-RELEASE-virus-scan-camunda-bpm-EE-artifacts

## Test Release

Let Michael test the release. If everything is satisfying with the release, send an email to camundabpm@camunda.com:

```
Hey,

the release test passed, you can commit to master again :)

```

## Stage new version of the docs

### Create new Manual Branch

First a new branch needs to be created in the camunda-docs-manual repository

```sh
git checkout -b 7.4
```

### Adjust config on branch

On the new branch, adjust the configuration. Open the file `config.yaml` with an editor and edit it as follows:

```diff
--- a/config.yaml
+++ b/config.yaml
@@ -1,5 +1,5 @@
 ---
-baseurl: "/manual/develop/"
+baseurl: "/manual/7.4/"
 languageCode: "en-us"
 title: "Camunda BPM documentation"
 theme: "camunda"
@@ -20,10 +20,10 @@ params:
       url: "/enterprise"
   section:
     id: "manual"
-    version: "develop"
+    version: "7.4"
-    versionAlias: "7.4"
     versions:
       - "latest"
+      - "7.4"
       - "7.3"
       - "7.2"
       - "7.1"
@@ -31,5 +31,5 @@ params:
       - "develop"
   github:
     repositoryName: "camunda/camunda-docs-manual"
-    branch: "master"
+    branch: "7.4"
 ...
```

Test the changes by running

```sh
hugo server -w
```

and opening http://localhost:1313/manual/7.4/ in the browser.

Commit changes and push the branch:

```sh
git commit -a -m "chore(release): create 7.4 branch"
git push origin 7.4
```

### Create docs stage and release jobs for new branch

Clone the camunda-ci/jenkins-job-dsl-seed-jobs repository and go into it.

Now you need to create new jobs for staging and releasing the new docs branch.

This is easily be done by adding the new maintenance version to the [Versions.groovy](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/master/src/main/groovy/version/Versions.groovy) file.

Commit and push the changes

```sh
git commit -a -m "chore(release): create 7.6 docs jobs"
git push origin master
```

After drinking 1 espresso, the new jobs should now appear on https://cambpm.ci.camunda.cloud/view/Docs/

Trigger `camunda-docs-manual-stage (7.6, 7.6)` and check the result at http://stage.docs.camunda.org/manual/7.6/

### Release new version as latest

You also need to release the new version as "latest".

Checkout the latest branch of the camunda-docs-manual repository and set to new version

```sh
git checkout latest
git reset 7.4 --hard
```

Next, adjust the configuration for the latest version

```diff
--- a/config.yaml
+++ b/config.yaml
@@ -1,5 +1,5 @@
 ---
-baseurl: "/manual/7.4/"
+baseurl: "/manual/latest/"
 languageCode: "en-us"
 title: "Camunda BPM documentation"
 theme: "camunda"
@@ -20,7 +20,8 @@ params:
       url: "/enterprise"
   section:
     id: "manual"
-    version: "7.4"
+    version: "latest"
+    versionAlias: "7.4"
     versions:
       - "latest"
       - "7.4"
```

Commit and force-push

```sh
git commit -a -m "chore(release): release 7.4 as latest"
git push origin latest --force
```

### Add new version of the manual to all other versions

Next we need to make sure the user can select the new version in the version select boxes on all other branches.
This procedure is different for hugo and docpad based branches.
For hugo based branches (master, 7.4+) this means:

```diff
--- a/config.yaml
+++ b/config.yaml
@@ -21,9 +21,10 @@ params:
   section:
     id: "manual"
     version: "develop"
     versions:
       - "latest"
+      - "7.4"
       - "7.3"
       - "7.2"
       - "7.1"
```

```sh
git commit -a -m "chore(release): add 7.4"
git push origin 7.4
```

On master, we also bump the version alias to the next minor version:

```diff
--- a/config.yaml
+++ b/config.yaml
@@ -21,9 +21,10 @@ params:
   section:
     id: "manual"
     version: "develop"
-    versionAlias: "7.4"
+    versionAlias: "7.5"
     versions:
       - "latest"
+      - "7.5"
       - "7.4"
       - "7.3"
       - "7.2"
       - "7.1"
```

```sh
git commit -a -m "chore(release): add 7.4, bump to 7.5 "
git push origin master
```

For docpad based branches (7.0 - 7.3), this means:

```diff
--- a/site/docpad.conf.js
+++ b/site/docpad.conf.js
@@ -40,6 +40,7 @@ module.exports = {
         current: process.env.DOCS_VERSION || '7.3',
         all: [
           { id: 'latest', name: 'Latest' },
+          { id: '7.4', name: '7.4 (stable)' },
           { id: '7.3', name: '7.3 (stable)' },
           { id: '7.2', name: '7.2 (stable)' },
           { id: '7.1', name: '7.1 (stable)' },
```

```sh
git commit -a -m "chore(release): add 7.4"
git push origin <branch-name>
```

### Adjust Redirects / URL rewrites

Next we need to adjust the URL rewrites. First for stage. Go into the repository `camunda-docs-static`:

```diff
--- a/config/stage/.htaccess
+++ b/config/stage/.htaccess
@@ -6,7 +6,7 @@ RewriteRule ^$ /manual/
 RewriteRule ^latest/api-references/java/ /manual/7.3/reference/javadoc/

 # Javadoc
-RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4-SNAPSHOT [R=301,L]
+RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5-SNAPSHOT [R=301,L]
 RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4 [R=301,L]
 RewriteRule ^manual/([^/]+)/reference/javadoc/$ /javadoc/camunda-bpm-platform/$1 [R=301,L]
 # Manual without version
 RewriteRule ^manual/$ /manual/7.4/ [R=301,L]
```

Commit & push to master

```sh
git commit -a -m "chore(release): set next javadocs redirect"
git push origin master
```

This is all that needs to be done for stage. For live we need to set the new version as the default "stable version". However, we should not commit and push this directly to master since it will become visible right away. Instead we prepare a pull request:

```sh
git checkout -b 7.4-release
```

Perform the following edits:

```diff
--- a/config/live/.htaccess
+++ b/config/live/.htaccess
@@ -11,12 +11,12 @@ RewriteRule ^$ /manual/
 RewriteRule ^latest/api-references/java/ /manual/7.3/reference/javadoc/

 # Javadoc
-RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4-SNAPSHOT [R=301,L]
+RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5-SNAPSHOT [R=301,L]
 RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4 [R=301,L]
 RewriteRule ^manual/([^/]+)/reference/javadoc/$ /javadoc/camunda-bpm-platform/$1 [R=301,L]

 # Manual without version
-RewriteRule ^manual/$ /manual/7.3/ [R=301,L]
+RewriteRule ^manual/$ /manual/7.4/ [R=301,L]

-# Redirect /manual/X to /manual/7.3 if folder X does not exits
+# Redirect /manual/X to /manual/7.4 if folder X does not exits
 RewriteCond %{REQUEST_URI} ^/manual/([^/]+)
 RewriteCond %{DOCUMENT_ROOT}/manual/%1 !-d
-RewriteRule ^manual/(.*) /manual/7.3/$1 [R=301,L]
+RewriteRule ^manual/(.*) /manual/7.4/$1 [R=301,L]
```

commit and push to branch:

```sh
git commit -a -m "chore(release): set 7.4 as default version"
git push origin 7.4-release
```

Merge this branch into master on the release day.

### Stage Enterprise Download Page

The new minor version needs to be added to the enterprise download page.
Perform the following edits:

```diff
--- a/enterprise/content/download.md
+++ b/enterprise/content/download.md
@@ -35,13 +35,17 @@ downloads:
     - war

   selected:
-    branch: "7.3"
-    version: "7.3.3"
+    branch: "7.4"
+    version: "7.4.0"
     server: "tomcat"

   branches:
   - branch: "7.4"
     releases:
+    - number: "7.4.0"
+      note: "http://blog.camunda.org/post/2015/11/camunda-bpm-740-released/"
+      date: "2015.11.30"
+
     - number: "7.4.0-alpha3"
       note: "http://blog.camunda.org/post/2015/11/ReleaseCandidateAvailable/"
       date: "2015.11.20"
```

Commit and push to master:

```sh
git commit -a -m "chore(release): add 7.4.0 to download page"
git push origin master
```

-----

# Phase 3

## Release Jira

Talk to Svetlana or Roman.

## Add new Version to Delivery Manager

Select the **Versions** tab on the [Delivery Manager](https://delivery-manager.camunda.com/delivery-manager/) dashboard. Add the latest version to the list of versions.

## Release Maven Central

We have several CI jobs which upload artifacts to Maven Central into their staging repository section. In order to make them publicly available, we need to manually close the staging repositories and release the artifacts.

1. Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts)
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Camunda staging repositories there.
4. Mark each repository you want to release.
    
    *For Example:*  

    >org.camunda.bpm:camunda-bom:7.6.0  
    >org.camunda.bpm.webapp:camunda-webapp:7.6.0  
    >org.camunda.bpm.model:camunda-bpmn-model:7.6.0  
    >org.camunda.bpm.model:camunda-dmn-model:7.6.0  
    >org.camunda.bpm.model:camunda-cmmn-model:7.6.0  
    >org.camunda.bpm.dmn:camunda-engine-dmn-bom:7.6.0  
    >org.camunda.bpm.model:camunda-xml-model:7.6.0

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

## Release Javadocs

1. The javadocs are staged automatically by the release build. Checkout if the javadocs are available at http://stage.docs.camunda.org/javadoc/camunda-bpm-platform/7.6 (you need to adapt the version in the link to the release version).
2. Verify that the correct javadocs are present.
3. Go to [Jenkins Camunda Docs Jobs](https://cambpm.ci.camunda.cloud/view/Docs/). After that, release the javadocs by triggering the the job `camunda-docs-release (javadoc-camunda-bpm-platform-7.6)` and `camunda-docs-release (javadoc-camunda-bpm-platform-7.7-SNAPSHOT)` (adapt versions).


## Release the Staged Docs

#### 1. Go to [Jenkins Camunda Docs Jobs](https://cambpm.ci.camunda.cloud/view/Docs/)
#### 2. Start job `camunda-docs-release (manual-7.4)`
#### 3. Start all other `camunda-docs-release (manual-7.X)` jobs
#### 4. As part of an minor release, the current `master` content needs to be released as `latest` at the [docs repository](https://github.com/camunda/camunda-docs-manual).
##### 4.1 Tag the docs
```
git checkout master
git pull
git tag -a 7.6.0 # the comment should be '7.6.0'
git push origin 7.6.0
```

##### 4.2 Release the tag as latest

Set the branch `latest` to the tag

```
git checkout latest
git reset --hard 7.6.0
```

Edit the config file on the branch

```diff
--- a/config.yaml
+++ b/config.yaml
@@ -1,5 +1,5 @@
 ---
-baseurl: "/manual/develop/"
+baseurl: "/manual/latest/"
 languageCode: "en-us"
 title: "Camunda BPM documentation"
 theme: "camunda"
@@ -20,7 +20,7 @@ params:
       url: "/enterprise"
   section:
     id: "manual"
-    version: "develop"
+    version: "latest"
     versionAlias: "7.6"
     versions:
       - "latest"
```

##### 4.3 Run `hugo` and check result

##### 4.4 Commit changes
```
git commit -a -m "chore(release): release master as latest"
```

##### 4.5 Force push to latest
```
git push -f origin latest
```

##### 4.6 Release Stage

* The content will be published to http://stage.docs.camunda.org/manual/latest/

* Make sure, that [this](https://cambpm.ci.camunda.cloud/view/Docs/job/docs/job/camunda-docs-manual-stage%20(latest,%20latest)/) build has already been triggered and successfully passed through.  

* Once the release is staged there, release it by triggering the following build:
[camunda docs release](https://cambpm.ci.camunda.cloud/view/Docs/job/docs/job/camunda-docs-release%20(manual-latest)/)   

* Now the new content is available in http://docs.camunda.org/manual/latest/

#### 5. Send an email to `camundabpm@camunda.com`

```
Hi all,

I have now released the current version of the docs as 7.5 and latest. Master has been bumped to 7.6.
If you are still documenting things that are relevant for 7.5, you need to

- commit to master
- cherry-pick to 7.5 branch
- cherry-pick to latest branch

Thanks
```

## Push Redirects / URL rewrites adjustments

1. Go the [camunda-docs-static](https://github.com/camunda/camunda-docs-static) repository, check that the branch `7.4-release` is available and [these steps](#adjust-redirects--url-rewrites) were performed.
2. Merge the `7.4-release` branch into master:
```
git checkout master
git merge 7.4-release
git push origin master
```

## Adjust Google Custom Search Engine

Talk to Roman
https://cse.google.com/cse/setup/basic?cx=007121298374582869478:yaec0vxmc7e

## Release the Getting Started

1. Go to [Jenkins Camunda Docs Jobs](https://cambpm.ci.camunda.cloud/view/Docs/)
2. Start job `camunda-docs-release (get-started)`

## Release the Enterprise Download Page

1. Go to [Jenkins Camunda Docs Jobs](https://cambpm.ci.camunda.cloud/view/Docs/)
2. Start job `camunda-docs-release (enterprise)`

## Release the Community Download Page

> TODO: this section needs to be updated to new process. 

> Also, this page needs to be updated: https://docs.camunda.org/manual/7.8/installation/standalone-webapplication/#download

Sources are here: https://github.com/camunda/camunda.org-new

#### 1. Change the download hyperlinks in the download page (download/index.php) and home page (index.php):

```diff
--- a/download/index.php
+++ b/download/index.php
@@ -28,9 +28,9 @@
 
 <div class="page-section">
   <div class="container">
-    <h1>7.7.0</h1>
+    <h1>7.8.0</h1>
 
-    <p>Current stable version, released on May 30, 2017 (<a target="_blank" href="http://blog.camunda.org/post/2017/05/camunda-bpm-770-released/">Release Notes</a>).</p>
+    <p>Current stable version, released on November 30, 2017 (<a target="_blank" href="http://blog.camunda.org/post/2017/11/camunda-bpm-780-released/">Release Notes</a>).</p>
 
 
 
@@ -43,8 +43,8 @@
           <div class="panel-body">
             <p>This distribution includes Camunda BPM as part of <strong>Apache Tomcat 8</strong></p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/tomcat/7.7/camunda-bpm-tomcat-7.7.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/tomcat/7.7/camunda-bpm-tomcat-7.7.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
           <div class="panel-footer">
@@ -61,8 +61,8 @@
           <div class="panel-body">
             <p>This distribution includes Camunda BPM as part of <strong>JBoss AS 7</strong></p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/jboss/7.7/camunda-bpm-jboss-7.7.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/jboss/7.7/camunda-bpm-jboss-7.7.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
           <div class="panel-footer">
@@ -79,8 +79,8 @@
           <div class="panel-body">
             <p>This distribution includes Camunda BPM as part of <strong>WildFly 10</strong></p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.7/camunda-bpm-wildfly10-7.7.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.7/camunda-bpm-wildfly10-7.7.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
           <div class="panel-footer">
@@ -112,7 +112,7 @@
     </p>
 
     <div class="alert alert-info" role="alert">
-      <strong>Enterprise Edition 7.7.4 is available (<a target="_blank" data-track="Download/Bugfixes" href="https://app.camunda.com/jira/browse/CAM-8187?jql=project%20%3D%20%22camunda%20BPM%22%20and%20type%20%3D%20%22Bug%20Report%22%20and%20(fixVersion%20%3D%207.7.1%20or%20fixVersion%20%3D%207.7.2%20or%20fixVersion%20%3D%207.7.3%20or%20fixVersion%20%3D%207.7.4)">43 Bugfixes since 7.7.0</a>)</strong>
+      <strong>Enterprise Edition is available</strong>
       <br>
       You are downloading a community distribution of Camunda BPM which may contain bugs and is not supported by any SLA (service level agreement).
       <br>
@@ -122,6 +122,8 @@
   </div>
 </div>
 
+<?php
+/*
 <div class="page-section">
   <div class="container">
     <h2 id="latest">Latest: 7.8.0-alpha6</h2>
@@ -199,6 +201,8 @@
     </div>
   </div>
 </div>
+*/
+?>
 
 <div class="page-section">
   <div class="container">
@@ -217,10 +221,10 @@
       </thead>
       <tbody>
         <tr>
-          <th>7.7.0</th>
-          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/tomcat/7.7/camunda-webapp-tomcat-standalone-7.7.0.war">war</a></td>
-          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.7/camunda-webapp-jboss-standalone-7.7.0.war">war</a></td>
-          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.7/camunda-webapp-jboss-standalone-7.7.0.war">war</a></td>
+          <th>7.8.0</th>
+          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-webapp-tomcat-standalone-7.8.0.war">war</a></td>
+          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-webapp-jboss-standalone-7.8.0.war">war</a></td>
+          <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-webapp-jboss-standalone-7.8.0.war">war</a></td>
         </tr>
       </tbody>
     </table>
diff --git a/index.php b/index.php
index 5f2d0be..8ed8b7a 100644
--- a/index.php
+++ b/index.php
@@ -18,7 +18,7 @@
     </p>
 
     <p class="version">
-      <small>Currently v7.7.0 &middot; Released in May 2017</small>
+      <small>Currently v7.8.0 &middot; Released in November 2017</small>
     </p>
   </div>
 </div>
```

#### 2. Push it on `master`
```
git commit -am ":beer:(download) 7.8.0 released"
git push origin master
```

#### 3. Check the result at http://stage.camunda.org/

#### 4. Cherry-pick your stuff from master to live

```
git checkout -b live origin/live
git cherry-pick master
git push origin live
```
Check the result at http://camunda.org/

## Release the Blog Post

1. Before you publish it ensure that the `camunda.org` [download page](https://camunda.org/download/) is up to date. Note: The title of the blogpost must be in the following format: Camunda 7.6.0 released.   
2. Publish the blog post by merging the branch with the master:

```
git checkout master
git merge 7.6.0
```

## Publish the release on Twitter

Let Darya know that a new release is available by sending her the following email (Please **CC Daniel, Roman**):

```
Hi Darya,

we have published a new minor release:

* The version is 7.6.0.
* The link to the blogpost is https://blog.camunda.org/post/2016/11/camunda-bpm-760-released
* The most noteworthy thing about this release is "Support for BPMN Conditional Events"
* We propose to include the following image (XX Link) in the tweet.

Best,
XX
```
(Also See: https://app.camunda.com/confluence/display/MAR/Internal+Social+Media+Posting+Process)

If you get an out of office reply, tweet yourself by logging into the Camunda BPM Twitter account.

## Send mailings

Talk to Michael or Jakob to send the mailings.

## Forum Announcement

Announce the release in https://forum.camunda.org by posting in the Announcements category linking to the blogpost (adapt elements in bold):

> Title: Camunda BPM **7.6.0** released   
> Category: Announcements   
> Text:   
> Hi all,
>   
> Camunda BPM **7.6.0** has been released today.   
> Read all about it on our blog: **https://blog.camunda.org/post/2016/11/camunda-bpm-760-released/**.


-----

# Phase 4

## Camunda BPM Platform code changes

### Update "old version" in maven

Update the `camunda.version.old` property in:
* camunda-bpm-platform:
  * [database pom][database-pom]
  * [qa/create new engine (here: `version.previous`)](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-db-rolling-update/create-new-engine/pom.xml)
  * [ qa/test-db-upgrade](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-db-upgrade/pom.xml)
* [camunda-engine-dmn][engine-dmn-pom]
* [camunda-bpmn-model][bpmn-model-pom]
* [camunda-cmmn-model][cmmn-model-pom]
* [camunda-dmn-model][dmn-model-pom]
* [camunda-xml-model][xml-model-pom]

to the previous minor version.

If the minor release includes a new commons release, update the `version.old` properties in [camunda/camunda-commons][typed-values-pom].  
If the minor release includes a new spin release, update the `spin.version.old` properties in [camunda/camunda-spin][spin-pom].  
If the minor release includes a new connect release, update the `connect.version.old` properties in [camunda/camunda-connect][connect-pom].

Update the `camunda.version` property in:

* camunda-bpm-platform:
  * [qa/test-db-rolling-update/create-old-engine](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-db-rolling-update/create-old-engine/pom.xml)
  * [qa/test-db-rolling-update/rolling-update-util](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-db-rolling-update/rolling-update-util/pom.xml)
  * [qa/test-db-rolling-update/test-old-engine](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-db-rolling-update/test-old-engine/pom.xml)
  * [ qa/test-old-engine/](https://github.com/camunda/camunda-bpm-platform/blob/master/qa/test-old-engine/pom.xml)


Update test fixture:
  * add ``qa/test-db-instance-migration/test-fixture-XX/pom.xml`` and replace ``XX`` with new version
  * add the new module to [qa/test-db-instance-migration/pom.xml](https://github.com/camunda/camunda-bpm-platform/blob/cb86cadd332cd97b486c9c8efe7420110000764c/qa/test-db-instance-migration/pom.xml):
```diff
     <module>test-fixture-76</module>
+    <module>test-fixture-77</module>
     <module>test-migration</module>
```

### Create upgrade scripts

In the [sql-scripts][sql-scripts] module of the [camunda/camunda-bpm-platform][camunda-bpm-platform], create an empty upgrade script for each supported database following the naming pattern ```${database}_engine_${previousVersion}_to_${currentVersion}```.

[camunda-bpm-platform]: https://github.com/camunda/camunda-bpm-platform/tree/master
[sql-scripts]: https://github.com/camunda/camunda-bpm-platform/tree/master/distro/sql-script/upgrade

### Add instance migration project

When the new version is 7.x, a new instance migration project that performs upgrade logic from 7.(x-1) to 7.(x) has to be added. Perform the following steps:

* In the [instance-migration project][instance-migration] and its most recent `test-fixture` project, set the property `camunda.version.current` to `7.(x-1).0`
* Add a new module called `test-fixture-7(x)`
* Configure the new module such that it executes patch scripts and upgrade scripts from `7.(x-1).0` to `7.(x).0-SNAPSHOT` (take a look at other `test-fixture` projects)
* Add the module to the [instance migration pom][instance-migration-pom]

[database-pom]: https://github.com/camunda/camunda-bpm-platform/blob/master/database/pom.xml
[typed-values-pom]: https://github.com/camunda/camunda-commons/blob/master/typed-values/pom.xml
[instance-migration]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration
[instance-migration-pom]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration/pom.xml
[engine-dmn-pom]: https://github.com/camunda/camunda-engine-dmn/blob/master/pom.xml
[bpmn-model-pom]: https://github.com/camunda/camunda-bpmn-model/blob/master/pom.xml
[cmmn-model-pom]: https://github.com/camunda/camunda-cmmn-model/blob/master/pom.xml
[dmn-model-pom]: https://github.com/camunda/camunda-dmn-model/blob/master/pom.xml
[xml-model-pom]: https://github.com/camunda/camunda-xml-model/blob/master/pom.xml
[spin-pom]: https://github.com/camunda/camunda-spin/blob/master/pom.xml
[connect-pom]: https://github.com/camunda/camunda-connect/blob/master/pom.xml

### Example commit for above code changes

See this [commit](https://github.com/camunda/camunda-bpm-platform/commit/df0df1688e7582eb89ade6a1fc004505501822b8) for [camunda-bpm-platform][camunda-bpm-platform] and [this one](https://github.com/camunda/camunda-commons/commit/1e4b32952eb01fa1e6108a766cd978cc3ed9571b) for [camunda-commons](https://github.com/camunda/camunda-commons/tree/master).

## CI tasks

To provide support for the new minor version, following steps have to be completed:

- [ ] Adjust [Job DSL Generator](#jobdslgenerator)
- [ ] Adjust [JobDSL](#jobdsl) for Jenkins

### [Job DSL Generator](https://github.com/camunda-ci/job-dsl-generator)

- Create the necessary maintenance configurations for the Job DSL Generator. This includes:
  - supported databases
  - supported servers

See [this commit](https://github.com/camunda-ci/job-dsl-generator/commit/1097f32106d6ba4bd425e8413e12195be860a63a) for 7.6 for example.

### [JobDSL](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs)

#### Create maintenance branch

- Branch _master_ and rename it to the new maintenance minor release version, e.g. 7.6.
- On _maintenance_ branch:
  - change the value of the property ```maintenance``` to ```true``` in file [jobdsl.config](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/7.6/src/main/resources/jobdsl.config).
  - remove all jobs not related to maintenance, that includes everything from:
    - jobs/master
    - jobs/hq
    - jobs/infrastructure
    - jobs/release/ -> everything except [test_release.dsl](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/7.6/jobs/release/test_release.dsl) and [maintenance_release.dsl](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/7.6/jobs/release/maintenance_release.dsl)
  - **Optional**: Adjust the _branchesForProject_ map in [RepositoryBranchResolver](https://github.com/camunda-ci/job-dsl-generator/blob/master/src/main/groovy/util/RepositoryBranchResolver.groovy) class.  
**HINT:** This must only be done when there are new branches created for the different projects like Spin, Connect, Commons.
**HINT:** Don't forget to copy the commit hash from job-dsl-generator to the jenkins-job-dsl-seed-jobs build.gradle.

#### Update master branch

- On _master_:
  - Increase versions in [jobdsl.config](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/master/src/main/resources/jobdsl.config) file.
    - current=current+1
    - previous=previous+1
  - add the new maintenance version to [Versions.groovy](https://github.com/camunda-ci/jenkins-job-dsl-seed-jobs/blob/master/src/main/groovy/version/Versions.groovy) if not already present.

#### [Camunda Nginx](https://github.com/camunda-ci/camunda-docker-nginx)
- Add URL for _maintenance branch_ Jenkins to [nginx.conf](https://github.com/camunda-ci/camunda-docker-nginx/blob/datacenter/etc/nginx/nginx.conf) on _datacenter_ branch
- Add URL for _maintenance branch_ Jenkins to [broken jobs](https://github.com/camunda-ci/camunda-docker-nginx/blob/master/html/broken.html#L117-L126) site
- Wait for Infrastructure Jenkins to build Nginx-Datacenter image and redeploy it

