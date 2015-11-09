Steps:

- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] Test Release
- [ ] [Release Maven Central](#release-maven-central)
- [ ] [Release the documentation (manual)](#release-the-documentation-manual)
- [ ] [Release Javadocs](#release-javadocs)
- [ ] [Release Jira](#release-jira)
- [ ] [Write a Blogpost](#write-a-blogpost)
- [ ] [Update the Enterprise Download Page](#update-the-enterprise-download-page)
- [ ] [Update the Community Download Page](#update-the-community-download-page)
- [ ] [Inform EE Customers (Mailchimp)](#inform-ee-customer-mailchimp)
- [ ] [Make Noise (Twitter)](#make-noise)
- [ ] [Drink Beer](#drink-beer)


# Trigger the Release Build

Open the following URL in Jenkins:

https://ci.camunda.com/jenkins/release/view/Release-Master/

Click on the "Run" icon.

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

#### 1. Merge `camunda-docs-manual` `master` branch into `latest` branch (hard)
```
git checkout master
git pull
git checkout latest
git reset --hard master
```

#### 2. Edit `baseurl` and `params: section: version` `config.yaml`:
```
---
baseurl: "/manual/develop/"       <==== CHANGE TO "/manual/latest/"
languageCode: "en-us"
title: "Camunda BPM documentation"
theme: "camunda"

blackfriday:
  plainIdAnchors: true

params:
  sections:
    - id: "get-started"
      name: "Get Started"
      url: "/get-started"
    - id: "manual"
      name: "Manual"
      url: "/manual"
    - id: "enterprise"
      name: "Enterprise"
      url: "/enterprise"
  section:
    id: "manual"
    version: "develop"   <== CHANGE TO "latest"
    versionAlias: "7.4"
    versions:
      - "latest"
      - "7.3"
      - "7.2"
      - "7.1"
      - "7.0"
      - "develop"
  github:
    repositoryName: "camunda/camunda-docs-manual"
    branch: "master"
...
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

# Test Release

Test the release. If you are satisfied with the release, send an email to camundabpm@camunda.com:

```
Hey,

the release test passed, you can commit to master again :)

```

# Release Javadocs

First you need to stage a version of the javadocs. To do this, trigger the following build with the correct parameters:

https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-javadoc-stage/

Example for correct parameters:

* VERSION: `7.4`
* BRANCH_OR_TAG: `7.4.0-alpha2`

Once the build is done, the javadocs are staged:

http://stage.docs.camunda.org/javadoc/camunda-bpm-platform/

Verify that the folder where the name is the version you provided as parameter to the build contains the correct javadocs.

After that, release the javadocs by triggering the following build:

https://app.camunda.com/jenkins/view/camunda%20docs/job/camunda-docs-release%20(javadoc-camunda-bpm-platform-7.4)/

# Release Jira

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

* The version is 7.4.0-alpha2.
* The link to the blogpost will be http://blog.camunda.org/2015/10/camunda-740-alpha2-released.html

Could you please update the community download page accordingly?

Thank you,
XX
```

# Write a Blogpost

Title of the blogpost must be in the following format: Camunda 7.4.0-Alpha2 released


# Inform EE Customer (Mailchimp)

Copy an existing alpha release notes campaign (select campaign and click 'replicate'). Have a look at the EE-Customer folder in the campaigns overview.

Adjust the version information. Check all links and adjust the urls.

Finaly enter the Preview & Test mode and double-check all links. 

At least publish the mail.


# Make Noise

# Drink Beer

**Heaps Up** before you treat your colleagues to a beer check the level of the fridge!!!