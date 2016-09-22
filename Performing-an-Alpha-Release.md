Steps:
- [ ] [Check Preconditions](#check-preconditions) (*)
- [ ] [Trigger the release build](#trigger-the-release-build) (*)
- [ ] Test Release (MS,MB)
- [ ] [Release Maven Central](#release-maven-central) (*)
- [ ] [Release the documentation (manual)](#release-the-documentation-manual) (*)
- [ ] [Release Javadocs](#release-javadocs) (*)
- [ ] [Release Jira](#release-jira) (RG,*)
- [ ] [Update the Enterprise Download Page](#update-the-enterprise-download-page) (MS,*)
- [ ] [Update the Community Download Page](#update-the-community-download-page) (*)
- [ ] [Write a Blogpost](#write-a-blogpost) (DM, TL, *)
- [ ] [Inform EE Customers (Mailchimp)](#inform-ee-customer-mailchimp) (MS, RG)
- [ ] [Twitter](#twitter) (*)
- [ ] [Forum Announcement](#forum) (*)
- [ ] [Celebrate the release](#celebrate-the-release) (*)

Steps marked with (*) are be performed by the "Release Manager".    
DM = Daniel Meyer   
MS = Michael Schöttes   
RG = Robert Gimbel   

# Check Preconditions

- There are no Snapshot dependencies to secondary projects like Spin or Connect. For that, check [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) for snapshot dependencies (All snapshot dependencies contain the word 'SNAPSHOT' in their name).
- There are no code problems ([check ci](https://hq2.camunda.com/broken.html) section "Master HQ")
- [Release Test Job](https://ci.camunda.com/jenkins/release/view/Release-Test/) passed successfully recently
- There are no code tickets in review or test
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
DEVELOPMENT_VERSION: 7.6.0-SNAPSHOT
RELEASE_VERSION:     7.6.0-alpha3
PUSH_REMOTE:         true
RELEASE_TYPE:        ALPHA
OVERRIDE_TAG:        false
SKIP_TESTS:          true
SKIP_DEPLOY:         false
BRANCH:              master
```

Click Build. 
Wait for the following jobs to turn green before continuing with the next step (check e.g. [here](https://ci.camunda.com/jenkins/release/view/Release-Master/builds)):


* 7.6/MASTER-RELEASE-upload-artifacts
* 7.6/MASTER-RELEASE-virus-scan-camunda-bpm-artifacts
* 7.6/MASTER-RELEASE-upload-artifacts-EE
* 7.6/MASTER-RELEASE-virus-scan-camunda-bpm-EE-artifacts

Please also check that there are no issues at the jenkins 'Release' build(see [here](https://hq2.camunda.com/broken.html).

# Test Release

Test the release. If you are satisfied with the release, send an email to camundabpm@camunda.com:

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

    >org.camunda.bpm.model:camunda-cmmn-model:7.6.0-alpha3  
    >org.camunda.bpm:camunda-bom:7.6.0-alpha3  
    >org.camunda.bpm.model:camunda-bpmn-model:7.6.0-alpha3  
    >org.camunda.bpm.model:camunda-dmn-model:7.6.0-alpha3  
    >org.camunda.bpm.dmn:camunda-engine-dmn-bom:7.6.0-alpha3  
    >org.camunda.bpm.model:camunda-xml-model:7.6.0-alpha3  
    >org.camunda.bpm.webapp:camunda-webapp:7.6.0-alpha3

5. Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
6. Done.

Hint: It takes about two hours til the artifacts are searchable on Maven Central.


# Release the Documentation (Manual)

As part of an alpha release, the current `master` content needs to be released as `latest`.

#### 1. Tag the docs

```
git checkout master
git pull
git tag -a 7.5.0-alpha1
git push origin 7.5.0-alpha1
```

#### 2. Release the tag as latest

Set the branch `latest` to the tag

```
git checkout latest
git reset --hard 7.5.0-alpha1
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

The content will be published to http://stage.docs.camunda.org/manual/latest/

Once it is staged there, release it by triggering the following build:
https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(manual-latest)/

Now the new content is available in http://docs.camunda.org/manual/latest/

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
git commit -m "release 7.5.0-alpha1"
git push origin master
```

# Release Javadocs

The javadocs are staged automatically by the release build at http://stage.docs.camunda.org/javadoc/camunda-bpm-platform/%MINOR_VERSION%.

Verify that the correct javadocs are present.

After that, release the javadocs by triggering the following build:

https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(javadoc-camunda-bpm-platform-7.4)/

# Release Jira

Make sure Robert releases the Jira. If Robert is not available, coordinate with Michael and/or Daniel.

# Update the Enterprise Download Page

Add the latest release to the following page `camunda-docs-static/enterprise/content/download.md`.

All releases are handled as HUGO page variables in the document header. Add the release in the following format:

```
  branches:
  - branch: "X.Y"
    releases:
    - number: "X.Y.0-alphaZ"
      note: "http://url-to-release-note.html"
      date: "2015.09.30"
```

## Release the Enterprise Page

Commit the changes and build the enterprise page:

```
git commit -m "chore(download): add 7.4.0-alpha2 to download page"

git push origin master
```

Review your commit on http://stage.docs.camunda.org/enterprise/download/

Once it is staged there, release it by triggering the following build:
https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(enterprise)/

# Update the Community Download Page

Send Email to Neville:

```
Hi Neville,

we have staged a new Community Alpha release.

* The version is 7.5.0-alpha1.
* The link to the blogpost will be http://blog.camunda.org/post/2016/01/camunda-bpm-750-alpha1-released/

Could you please update the community download page accordingly?

Thank you,
XX
```

---

## If Neville is not available

#### 1. Change the download hyperlinks in the download page (`download/index.php`):
```diff
--- a/download/index.php
+++ b/download/index.php
@@ -118,22 +118,22 @@
        </div>
 
 <hr class="half-rule">
-       <h2 id="latest">Latest: 7.5.0-alpha3</h2>
+       <h2 id="latest">Latest: 7.5.0-alpha4</h2>
        <p>
-               Current alpha version, released on March 31, 2016 - <a target="_blank" href="http://blog.camunda.org/post/2016/03/camunda-bpm-750-alpha3-released/">Release Notes</a>
+               Current alpha version, released on April 29, 2016 - <a target="_blank" href="http://blog.camunda.org/post/2016/04/camunda-bpm-750-alpha4-released/">Release Notes</a>
        </p>
        <div class="row">
-               <div class="col-md-3">
+               <div class="col-md-4">
                        <div class="panel panel-default">
                                <div class="panel-heading">
                                        Download Tomcat Distribution
                                </div>
                                <div class="panel-body">
                                        <p>
                                                This distribution includes Camunda BPM as part of <strong>Apache Tomcat 8</strong>
                                        </p>
-                                       <a href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha3.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-                                       <a href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha3.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+                                       <a href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha4.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+                                       <a href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha4.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
                                </div>
                                <div class="panel-footer">
                                        Alternative: <a href="http://docs.camunda.org/latest/guides/installation-guide/tomcat/">Install in Vanilla Tomcat</a>
@@ -142,7 +142,7 @@
                        </div>
                </div>
 
-               <div class="col-md-3">
+               <div class="col-md-4">
                        <div class="panel panel-default">
                                <div class="panel-heading">
                                        Download JBoss AS 7 Distribution
@@ -151,8 +151,8 @@
                                        <p>
                                                This distribution includes Camunda BPM as part of <strong>JBoss AS 7</strong>
                                        </p>
-                                       <a href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha3.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-                                       <a href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha3.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+                                       <a href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha4.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+                                       <a href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha4.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
                                </div>
                                <div class="panel-footer">
                                        Alternative: <a href="http://docs.camunda.org/latest/guides/installation-guide/jboss/">Install in Vanilla JBoss 7</a>
@@ -161,17 +161,17 @@
                        </div>
                </div>
 
-               <div class="col-md-3">
+               <div class="col-md-4">
                        <div class="panel panel-default">
                                <div class="panel-heading">
                                        Download WildFly Distribution
                                </div>
                                <div class="panel-body">
                                        <p>
                                                This distribution includes Camunda BPM as part of <strong>WildFly 10</strong>
                                        </p>
-                                       <a href="//camunda.org/release/camunda-bpm/wildfly/7.5/camunda-bpm-wildfly-7.5.0-alpha3.zip" class="download-bpm btn btn-default btn-lg">zip</a>
-                                       <a href="//camunda.org/release/camunda-bpm/wildfly/7.5/camunda-bpm-wildfly-7.5.0-alpha3.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
+                                       <a href="//camunda.org/release/camunda-bpm/wildfly10/7.5/camunda-bpm-wildfly-7.5.0-alpha4.zip" class="download-bpm btn btn-default btn-lg">zip</a>
+                                       <a href="//camunda.org/release/camunda-bpm/wildfly10/7.5/camunda-bpm-wildfly-7.5.0-alpha4.tar.gz" class="download-bpm btn btn-default btn-lg">tar.gz</a>
                                </div>
                                <div class="panel-footer">
                                        Alternative: <a href="http://docs.camunda.org/latest/guides/installation-guide/jboss/">Install in Vanilla WildFly</a>

@@ -221,11 +204,11 @@
                        <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/glassfish/7.4/camunda-webapp-glassfish-standalone-7.4.0.war">war</a></td>
                </tr>
                <tr>
-                       <td>7.5.0-alpha3</td>
-                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-webapp-tomcat-standalone-7.5.0-alpha3.war">war</a></td>
-                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-webapp-jboss-standalone-7.5.0-alpha3.war">war</a></td>
-                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-webapp-jboss-standalone-7.5.0-alpha3.war">war</a></td>
-                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/glassfish/7.5/camunda-webapp-glassfish-standalone-7.5.0-alpha3.war">war</a></td>
+                       <td>7.5.0-alpha4</td>
+                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/tomcat/7.5/camunda-webapp-tomcat-standalone-7.5.0-alpha4.war">war</a></td>
+                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-webapp-jboss-standalone-7.5.0-alpha4.war">war</a></td>
+                       <td class="text-center"><a class="download-standalone btn btn-default btn-sm" href="//camunda.org/release/camunda-bpm/jboss/7.5/camunda-webapp-jboss-standalone-7.5.0-alpha4.war">war</a></td>
+                       <td class="text-center">-</td>
                </tr>
        </table>
```

#### 2. Change the previous download page (`download/previous/index.php`):

```diff
--- a/download/previous/index.php
+++ b/download/previous/index.php
@@ -22,14 +22,23 @@ include ('../../inc/header.php');
                                <th> Version </th>
                                <th> License* </th>
                                <th> Release Date </th>
                                <th class="text-center">Apache Tomcat 8</th>
                                <th class="text-center">JBoss AS 7</th>
                                <th class="text-center">WildFly 8</th>
                                <th class="text-center">GlassFish 3.1.x</th>
                        </tr>
                </thead>
                <tbody>
                        <tr>
+                               <td>7.5.0-alpha3 (<a target="_blank" href="http://blog.camunda.org/post/2016/03/camunda-bpm-750-alpha3-released/">Release Notes</a>)</td>
+                               <td><a href="http://www.apache.org/licenses/LICENSE-2.0" target="_blank">Apache License 2.0</a></td>
+                               <td>31.03.2016</td>
+                               <td class="text-center"><a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha3.zip">zip</a>&nbsp; <a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/tomcat/7.5/camunda-bpm-tomcat-7.5.0-alpha3.tar.gz">tar.gz</a></td>
+                               <td class="text-center"><a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha3.zip">zip</a>&nbsp; <a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/jboss/7.5/camunda-bpm-jboss-7.5.0-alpha3.tar.gz">tar.gz</a></td>
+                               <td class="text-center"><a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/wildfly/7.5/camunda-bpm-wildfly-7.5.0-alpha3.zip">zip</a>&nbsp; <a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/wildfly/7.5/camunda-bpm-wildfly-7.5.0-alpha3.tar.gz">tar.gz</a></td>
+                               <td class="text-center"><a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/glassfish/7.5/camunda-bpm-glassfish-7.5.0-alpha3.zip">zip</a>&nbsp; <a class="btn btn-sm btn-default download-bpm" href="http://www.camunda.org/release/camunda-bpm/glassfish/7.5/camunda-bpm-glassfish-7.5.0-alpha3.tar.gz">tar.gz</a></td>
+                       </tr>
+                       <tr>
                                <td>7.5.0-alpha2 (<a target="_blank" href="http://blog.camunda.org/post/2016/02/camunda-bpm-750-alpha2-released/">Release Notes</a>)</td>
                                <td><a href="http://www.apache.org/licenses/LICENSE-2.0" target="_blank">Apache License 2.0</a></td>
                                <td>25.02.2016</td>
```

#### 3. Push it on `master`
```
git commit -am ":beer:(download) release version 7.5.0-alpha4"
git push origin master
```
#### 4. Cherry-pick on `live`
```
git checkout -b live origin/live
git cherry-pick master
git push origin live
```

# Write a Blogpost

Title of the blogpost must be in the following format: Camunda 7.4.0-Alpha2 released

Before you publish it ensure that the camunda.org download page is up to date.

# Inform EE Customer (Mailchimp)

Find a detailed instruction in confluence: https://app.camunda.com/confluence/display/camBPM/Publish+an+Enterprise+Release+Notification+on+Mailchimp

# Twitter

Annonce the release on twitter linking to the blogpost.
Either use your own twitter account or use the camunda bpm twitter account

# Forum

Announce the release in https://forum.camunda.org by posting in the Announcements category linking to the blogpost:

```
Title: Camunda BPM 7.5.0-alpha4 released
Category: Announcements
Text:
Hi all,

Camunda BPM 7.5.0-alpha4 has been released today.
Read all about it on our blog: http://blog.camunda.org/post/2016/01/camunda-bpm-750-alpha1-released/.
```

# Celebrate the Release

Make an appointment for 'alle@' which takes place 'In Front of the TV' at 10:15 am.
The product team shows to everyone what is inside the release.

**Requirements:**

 * post the blog post till then
 * have an laptop, to show the cockpit and the blog post
 * talk **before** with the guys, which can talk about the new features


If you want you can also create an appointment for 4 pm to drink a beer.
**Heaps Up** before you treat your colleagues to a beer check the level of the fridge!!!