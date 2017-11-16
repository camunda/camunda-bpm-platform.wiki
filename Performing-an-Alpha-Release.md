Process:

<img src="https://raw.githubusercontent.com/wiki/camunda/camunda-bpm-platform/img/releases/alphaRelease.png" align="left" >


Steps:
- [ ] [Make calendar appointments](#make-calendar-appointments) (*)
- [ ] [Check Preconditions](#check-preconditions) (*)
- [ ] [Trigger the release build](#trigger-the-release-build) (*)
- [ ] [Update the Enterprise Download Page](#update-the-enterprise-download-page) (MS,*)
- [ ] [Test Release](#test-release) (MS,MB)
- [ ] [Release Maven Central](#release-maven-central) (*)
- [ ] [Release the documentation (manual)](#release-the-documentation-manual) (*)
- [ ] [Release Javadocs](#release-javadocs) (*)
- [ ] [Release Jira](#release-jira)
- [ ] [Update the Community Download Page](#update-the-community-download-page) (*)
- [ ] [Release Docker](#release-docker) (SM, *)
- [ ] [Write a Blogpost](#write-a-blogpost) (DM, TL, *)
- [ ] [Inform EE Customers (Mailchimp)](#inform-ee-customer-mailchimp) (MS, RG)
- [ ] [Twitter](#twitter) (*)
- [ ] [Forum Announcement](#forum) (*)
- [ ] [Celebrate the release](#celebrate-the-release) (*)

Steps marked with (*) are be performed by the "Release Manager".    
DM = Daniel Meyer   
MS = Michael Schöttes   
TL = Thorben Lindhauer   
MB = Matthijs Burke
SM = Sebastian Menski

# Make calendar appointments
## **Code Freeze camunda BPM 7.8.0-alpha2**
> 🕔  in the evening of the day before the build will take place until its end.  
> Audience: camundabpm@camunda.com 
## **Build camunda BPM 7.8.0-alpha2**
> 🕗  as the duration of the build lasts at least two hours, make sure to start it asap in the morning and keep in mind that it might fail.  
> Audience: camundabpm@camunda.com
## **Celebrate camunda BPM 7.8.0-alpha2**
> Please see [Celebrate The Release](https://github.com/camunda/camunda-bpm-platform/wiki/Performing-an-Alpha-Release#celebrate-the-release).

# Check Preconditions

- There are no Snapshot dependencies to secondary projects like Spin or Connect ([Release procedure](https://github.com/camunda/camunda-bpm-platform/wiki/Release-secondary-projects)). For that, check [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) for snapshot dependencies (All snapshot dependencies contain the word 'SNAPSHOT' in their name).
- There are no code problems ([check ci](https://hq2.camunda.com/broken.html) section "Master" and "Release")
- [Release Test Job](https://ci.camunda.com/jenkins/release/view/Release-Test/) passed successfully recently
- Send an email to camundabpm@camunda.com:
```
Hey,

please stop pushing to master since we are going to build the alpha release.
```

# Trigger the Release Build

Open the following URL in Jenkins:

https://ci.camunda.com/jenkins/release/view/Release-Master/

Click on the "Run" icon. Make sure to set the configuration to something like:

```
DEVELOPMENT_VERSION: 7.8.0-SNAPSHOT
RELEASE_VERSION:     7.8.0-alpha2
PUSH_REMOTE:         true
RELEASE_TYPE:        ALPHA
OVERRIDE_TAG:        false
SKIP_TESTS:          true
SKIP_DEPLOY:         false
BRANCH:              master
```

Click Build. 
Wait for the following jobs to turn green before continuing with the next step (check e.g. [here](https://ci.camunda.com/jenkins/release/view/Release-Master/builds)):


* 7.8/MASTER-RELEASE-upload-artifacts
* 7.8/MASTER-RELEASE-virus-scan-camunda-bpm-artifacts
* 7.8/MASTER-RELEASE-upload-artifacts-EE
* 7.8/MASTER-RELEASE-virus-scan-camunda-bpm-EE-artifacts

Please also check that there are no issues at the jenkins 'Release' build (see [here](https://nginx.service.consul/broken/)).

# Update the Enterprise Download Page

Add the latest release to the following page [`camunda-docs-static/enterprise/content/download.md`](https://github.com/camunda/camunda-docs-static/blob/master/enterprise/content/download.md).

All releases are handled as HUGO page variables in the document header. Add the release in the following format:

```
  branches:
  - branch: "7.8"
    releases:
    - number: "7.8.0-alpha2"
      note: "https://blog.camunda.org/post/2017/07/camunda-bpm-780-alpha2-released/"
      date: "2017.07.31"
```

# Release the Enterprise Page

Commit the changes and build the enterprise page:

```
git commit -m "chore(download): add 7.8.0-alpha2 to download page"

git push origin master
```

> Review your commit on http://stage.docs.camunda.org/enterprise/download/

> Make sure that the link to the release notes works as expected.


# Test Release

For each application server one developer should perform a test. Download the release artifacts from http://stage.docs.camunda.org/enterprise/download/

### Standard Regression Test
1. Download the release artifact from the enterprise download page
2. Combine the platform with a database of choice.
3. Start the platform  
3.1 Check the server log that no exceptions occur  
4. Open Admin  
4.1 Check if the dashboard and main menu contain the sections 'Users', 'Groups', 'Tenants', 'Authorizations', 'System'  
4.2 Add a license key to the platform  
5. Open Tasklist  
5.1 Start a new invoice process  
5.2 Walk through the invoice process step by step  
6. Open Cockpit  
6.1 Use the dashboard search plugin to find all finished invoice instances (There should be at least one)  
6.2 Go to the runtime instance view of the invoice showcase
6.2 Switch to the history view
6.3 Migrate all instances from the invoice process version 1 to version 2  
6.4 Use the dashboard search plugin to find all instances started after a certain date  
6.5 Cancel these instances by using the batch operations  
6.6 Select a process instance and go to the process instance view  
6.7 Perform a process instance modification  
6.8 Add a variable to the process instance  

### Release Specific Test
According to the implemented feature topics choose some of the new feature to to test them manually. 
If you don't know wich fixes are worth the effort use the following rule of thumb: 
* Prefer UI features as the test coverage is usually lower compared to backend features. Use different browser for the test.
* Prefer features related to customer support issues as our customers expect that these features are working correctly.

If you are satisfied with the release, send an email to camundabpm@camunda.com:

```
Hey,

the release test passed, you can commit to master again :)

```

# Release Maven Central

> Precondition release tests are passed.

We have several CI jobs which upload artifacts to Maven Central into their staging repository section. In order to make them publicly available, we need to manually close the staging repositories and release the artifacts.

1. Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts)
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Camunda staging repositories there.
4. Mark each repository you want to release.
    
    *For Example:*  

    >org.camunda.bpm.model:camunda-cmmn-model:7.8.0-alpha2  
    >org.camunda.bpm:camunda-bom:7.8.0-alpha2   
    >org.camunda.bpm.model:camunda-bpmn-model:7.8.0-alpha2   
    >org.camunda.bpm.model:camunda-dmn-model:7.8.0-alpha2  
    >org.camunda.bpm.dmn:camunda-engine-dmn-bom:7.8.0-alpha2  
    >org.camunda.bpm.model:camunda-xml-model:7.8.0-alpha2  
    >org.camunda.bpm.webapp:camunda-webapp:7.8.0-alpha2

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

Hint: It takes about two hours til the artifacts are searchable on Maven Central.


# Release the Documentation (Manual)

As part of an alpha release, the current `master` content needs to be released as `latest` at the [docs repository](https://github.com/camunda/camunda-docs-manual).

#### 1. Tag the docs

```
git checkout master
git pull
git tag -a 7.8.0-alpha2 # the comment should be '7.8.0-alpha2'
git push origin 7.8.0-alpha2
```

#### 2. Release the tag as latest

Set the branch `latest` to the tag

```
git checkout latest
git reset --hard 7.8.0-alpha2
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
     versionAlias: "7.5"
     versions:
       - "latest"
```

#### 3. Run `hugo` and check result

#### 4. Commit changes
```
git commit -a -m "chore(release): release master as latest"
```

#### 5. Force push to latest
```
git push -f origin latest
```

#### 6. Release Stage

* The content will be published to http://stage.docs.camunda.org/manual/latest/

* Make sure, that [this](https://cambpm.ci.camunda.cloud/job/camunda-docs/job/camunda-docs-manual-stage%20(latest,%20latest)/) build has already been triggered and successfully passed through.  

* Once the release is staged there, release it by triggering the following build:
[camunda docs release](https://cambpm.ci.camunda.cloud/job/camunda-docs/job/camunda-docs-release%20(manual-latest)/)   

* Now the new content is available in http://docs.camunda.org/manual/latest/

#### 7. Update redirects

**Only do this for alpha1 (ie. the first alpha after a minor release)**

In `camunda-docs-static`, edit the redirects

```diff
--- a/config/live/.htaccess
+++ b/config/live/.htaccess
@@ -12,7 +12,7 @@ RewriteRule ^latest/api-references/java/ /manual/7.3/reference/javadoc/
 
 # Javadoc
 RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5-SNAPSHOT [R=301,L]
-RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4 [R=301,L]
+RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5 [R=301,L]
 RewriteRule ^manual/([^/]+)/reference/javadoc/$ /javadoc/camunda-bpm-platform/$1 [R=301,L]
 
 # Manual without version
diff --git a/config/stage/.htaccess b/config/stage/.htaccess
index 972f0b6..e35ffde 100644
--- a/config/stage/.htaccess
+++ b/config/stage/.htaccess
@@ -7,7 +7,7 @@ RewriteRule ^latest/api-references/java/ /manual/7.3/reference/javadoc/
 
 # Javadoc
 RewriteRule ^manual/develop/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5-SNAPSHOT [R=301,L]
-RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.4 [R=301,L]
+RewriteRule ^manual/latest/reference/javadoc/$ /javadoc/camunda-bpm-platform/7.5 [R=301,L]
 RewriteRule ^manual/([^/]+)/reference/javadoc/$ /javadoc/camunda-bpm-platform/$1 [R=301,L]
 
 # Manual without version
```

Commit and push

```bash
git add -A
git commit -m "release 7.8.0-alpha1"
git push origin master
```

# Release Javadocs

The javadocs are staged automatically by the release build at http://stage.docs.camunda.org/javadoc/camunda-bpm-platform/7.8.

Verify that the correct javadocs are present.

After that, release the javadocs by triggering the following build:

https://cambpm.ci.camunda.cloud/job/camunda-docs/job/camunda-docs-release%20(javadoc-camunda-bpm-platform-7.8)/

# Release JIRA
The goal for releasing the JIRA is to add the version you would like to release to issues which have already been closed as well as bug report issues which won't be included in the release because its status is **not closed**. To achieve this, please make sure that the alpha version you would like to release [already exists](https://app.camunda.com/jira/browse/CAM/?selectedTab=com.atlassian.jira.jira-projects-plugin:versions-panel). If not, ask Michael or Matthijs to create this alpha version in JIRA.

To add the release version to the respective "fixVersion" field of all issues which have already been closed, go to the [issues page](https://app.camunda.com/jira/issues) and make sure that the advanced search is enabled. 

Put the following query in the search box:

```
project = CAM AND fixVersion = 7.8.0 AND fixVersion != 7.8.0-alpha2 AND status = Closed
```
Make sure that you have set the right minor version within the query.

1. Click on "Tools -> all .. issue(s)". 
2. Select all issues and click on "Next".
3. Select "Edit Issues" and click on "Next". 
4. Select "Change Fix Version/s" and make sure that "Add to existing" is selected in the dropdown.
5. Select the version you would like to release. 
6. Click on "Next". 
7. Click on "Confirm". 
8. After the completion of the bulk operation, click on "Acknowledge".

To add the release version to the respective "affectedVersion" field of all the issues which won't be included in the release, use the following query in the search box:

```
project = CAM AND fixVersion = 7.8.0 AND type = "Bug Report" AND status != closed
```

The further steps are the same as already mentioned.

If you have any questions feel free to approach Roman. If Roman is not available, you can ask Michael and/or Daniel.

# Publish the Enterprise Page

Release the Enterprise documentation by triggering the following build:
https://cambpm.ci.camunda.cloud/job/camunda-docs/job/camunda-docs-release%20(enterprise)/

# Update the Community Download Page

Sources are here: https://github.com/camunda/camunda.org-new

#### 1. Change the download hyperlinks in the download page (`download/index.php`):
```diff
--- a/download/index.php
+++ b/download/index.php
@@ -124,10 +124,10 @@
 
 <div class="page-section">
   <div class="container">
-    <h2 id="latest">Latest: 7.8.0-alpha1</h2>
+    <h2 id="latest">Latest: 7.8.0-alpha2</h2>
 
     <p>
-      Current alpha version, released on June 30, 2017 - <a target="_blank" href="http://blog.camunda.org/post/2017/06/camunda-bpm-780-alpha1-released/">Release Notes</a>
+      Current alpha version, released on July 31, 2017 - <a target="_blank" href="https://blog.camunda.org/post/2017/07/camunda-bpm-780-alpha2-released/">Release Notes</a>
     </p>
 
     <div class="row">
@@ -142,8 +142,8 @@
               This distribution includes Camunda BPM as part of <strong>Apache Tomcat 8</strong>
             </p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0-alpha1.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0-alpha1.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0-alpha2.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/tomcat/7.8/camunda-bpm-tomcat-7.8.0-alpha2.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
 
@@ -164,8 +164,8 @@
               This distribution includes Camunda BPM as part of <strong>JBoss AS 7</strong>
             </p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0-alpha1.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0-alpha1.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0-alpha2.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/jboss/7.8/camunda-bpm-jboss-7.8.0-alpha2.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
 
@@ -186,8 +186,8 @@
               This distribution includes Camunda BPM as part of <strong>WildFly 10</strong>
             </p>
             <div class="text-center">
-              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0-alpha1.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0-alpha1.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0-alpha2.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+              <a href="//camunda.org/release/camunda-bpm/wildfly10/7.8/camunda-bpm-wildfly10-7.8.0-alpha2.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
             </div>
           </div>
```

#### 2. Push it on `master`
```
git commit -am ":beer:(download) release version 7.8.0-alpha2"
git push origin master
```
#### 3. Cherry-pick on `live`
```
git checkout -b live origin/live
git cherry-pick master
git push origin live
```

# Release Docker

Please ask Sebastian Menski to release the docker image.

# Write a Blogpost

For the blogpost you will need the link to the release notes in JIRA. To generate it, go to [this page](https://app.camunda.com/jira/secure/ReleaseNote.jspa), select the version you would like to release, set the format to "html" and click on "Create".

#### 1. Update the 'master' and create a branch 7.8.0-alpha2 on the [blog repository](https://github.com/camunda/blog.camunda.org).

```
git checkout master
git pull origin master
git checkout -b 7.8.0-alpha2
```

#### 2. Create a file 'camunda-bpm-780-alpha2-released.md' at /content/post/2017/07/ and push it to the repo.

```
git add /content/post/2017/07/camunda-bpm-780-alpha2-released.md
git commit
git push origin 7.8.0-alpha2
```

#### 3. Ask everyone that created important features for that release to add to the blog post.

#### 4. Squash all the commits to one single commit

```
git rebase -i master
```

Replace all 'pick' words with 's' except the first one, e.g.:

```
pick fda59df commit 1
s x536897 commit 2
s c01a668 commit 3
```

#### 5. Before you publish it ensure that the camunda.org download page is up to date.   

Note: The title of the blogpost must be in the following format: Camunda 7.8.0-alpha2 Released.   

#### 6. Publish the blog post by merging the branch with the master:

```
git checkout master
git merge 7.8.0-alpha2
```

### 7. Check if everything worked out just fine at the [blog page](https://blog.camunda.org/).

# Inform EE Customer (Mailchimp)

Find a detailed instruction in confluence: https://app.camunda.com/confluence/display/camBPM/Publish+an+Enterprise+Release+Notification+on+Mailchimp

# Twitter

Let Darya know that a new release is available by sending her the following email (Please **CC Daniel**):

```
Hi Darya,

we have published a new alpha release:

* The version is 7.8.0-alpha2.
* The link to the blogpost is https://blog.camunda.org/post/2017/07/camunda-bpm-780-alpha2-released
* The most noteworthy thing about this release is "Support for BPMN Conditional Events"
* We propose to include the following image (XX Link) in the tweet.

Best,
XX
```
(Also See: https://app.camunda.com/confluence/display/MAR/Internal+Social+Media+Posting+Process)

If you get an out of office reply, tweet yourself by logging into the Camunda BPM Twitter account.


# Forum

Announce the release in https://forum.camunda.org by posting in the Announcements category linking to the blogpost (adapt elements in bold):

> Title: Camunda BPM **7.8.0-alpha2** released   
> Category: Announcements   
> Text:   
> Hi all,
>   
> Camunda BPM **7.8.0-alpha2** has been released today.   
> Read all about it on our blog: **https://blog.camunda.org/post/2017/07/camunda-bpm-780-alpha2-released/**.

# Celebrate the Release

Make an appointment for 'alle@' which takes place 'In Front of the TV' at 4:00 pm. The camunda BPM team shows to everyone what is inside the release.

## Requirements
* post the blog post till then
* have a laptop, to show the webapps and the blog post
* talk **before** with the guys, which can talk about the new features

> **Heads Up**! Before you treat your colleagues to a beer check the level of the fridge (at least two hours beforehand)!!!

# Adjust this wiki page for the next Release Manager

# Choose the next Release Manager

Should be chosen by round-robin of the candidate list:

* Yana
* Svetlana
