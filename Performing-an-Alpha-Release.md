Steps:
- [ ] [Check Preconditions](#check-preconditions) (*)
- [ ] [Trigger the release build](#trigger-the-release-build) (*)
- [ ] Test Release (MS,MB)
- [ ] [Release Maven Central](#release-maven-central) (*)
- [ ] [Release the documentation (manual)](#release-the-documentation-manual) (*)
- [ ] [Release Javadocs](#release-javadocs) (*)
- [ ] [Release Jira](#release-jira) (RG,*)
- [ ] [Write a Blogpost](#write-a-blogpost) (*)
- [ ] [Update the Enterprise Download Page](#update-the-enterprise-download-page) (MS,*)
- [ ] [Update the Community Download Page](#update-the-community-download-page) (*)
- [ ] [Inform EE Customers (Mailchimp)](#inform-ee-customer-mailchimp) (MS, RG)
- [ ] [Make Noise (Twitter)](#make-noise) (*)
- [ ] [Drink Beer](#drink-beer) (*)

Steps marked with (*) are be performed by the "Release Steward".

# Check Preconditions

- There are no Snapshot dependencies to secondary projects like Spin Connect (check [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) for snapshot dependencies)
- There are no code problems ([check ci](https://hq2.camunda.com/broken.html) section "master")
- [Release Test Job](https://ci.camunda.com/jenkins/release/view/Release-Test/) passed successfully recently

# Trigger the Release Build

Open the following URL in Jenkins:

https://ci.camunda.com/jenkins/release/view/Release-Master/

Click on the "Run" icon.

# Test Release

Test the release. If you are satisfied with the release, send an email to camundabpm@camunda.com:

```
Hey,

the release test passed, you can commit to master again :)

```

# Release Maven Central

We have several CI jobs which upload artifacts to Maven Central into their staging repository section. In order to make them publicly available, we need to manually close the staging repositories and release the artifacts.

1. Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts)
2. On the left side, click on the 'Staging Repositories' link.
3. After it has been loaded, scroll down to the bottom of the list. You should find the relevant Camunda staging repositories there.
4. Mark each repository you want to release.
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

# Write a Blogpost

Title of the blogpost must be in the following format: Camunda 7.4.0-Alpha2 released

Before you publish it ensure that the camunda.org download page is up to date.

# Inform EE Customer (Mailchimp)

Therefor use our Mailchimp account and follow the steps below  
1. Create a new _regular_ campaign  
2. Select the EE-Customer list and send the campaign to the entire list  
3. Enter the following data:  
Name of the campaign is: **[ee-customer] ALPHA release notes 7.X.X-alphaX**  
Email Subject is: **Camunda BPM 7.X.X-alphaX - Check out and give feedback**  
From Name: Camunda BPM  
From Email: info@camunda.com  
4. Select a saved template out of the EE-Customer folder. The template is _ee-customer camunda BPM ALPHA release notification_  
5. Use the correct version in the first paragraph  
6. Adjust all links in the text:  
Download button --> http://camunda.org/enterprise-release/camunda-bpm/tomcat/7.X/7.X.X/camunda-bpm-ee-tomcat-7.X.X-ee.zip
platform release notes --> URL of the blog post  
JIRA ticket overview --> https://app.camunda.com/jira/browse/CAM/?selectedTab=com.atlassian.jira.jira-projects-plugin:versions-panel --> select the corresponding version and open the release notes. Copy the URL.  
known issues --> create a JIRA filter with the release version as affectedVersion --> _project = "camunda BPM" and affectedVersion = 7.5.0-alpha2_ --> you can share the search and copy the url.  
6. Enter preview mode and double check the links, the layout and your wording.  
7. Send a test mail to a colleague and ask for feedback.  
8. At least publish the mail.  

# Make Noise

# Drink Beer

**Heaps Up** before you treat your colleagues to a beer check the level of the fridge!!!