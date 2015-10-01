Preconditions:
All tests run successfully in CI.

Steps:

- [ ] Trigger the release build
- [ ] Test Release
- [ ] Release the documentation (manual)
- [ ] Release Jira
- [ ] Write a Blogpost 
- [ ] Update the Enterprise Download Page
- [ ] Update the Community Download Page
- [ ] Inform EE Customers (Mailchimp)
- [ ] Make Noise (Twitter)
- [ ] Drink Beer


# Trigger the Release Build

Open the following URL in Jenkins:

https://app.camunda.com/jenkins-release/view/Release-Master/

Click on the "Run" icon.

# Release the Documentation (Manual)

As part of an alpha release, the current `master` content needs to be released as `latest`.

## 1. Merge `camunda-docs-manual` `master` branch into `latest` branch (hard)
```
git checkout master
git pull
git checkout latest
git reset --hard master
```

## 2. Edit `baseurl` and `params: section: version` `config.yaml`:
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

## 3. Run `hugo` and check result

## 4. Commit changes
```
git commit -a -m "chore(release): release master as latest"
```

## 5. Force push to latest
```
git push -f origin latest
```

# Test Release

Test the release. If you are satisfied with the release, send an email to camundabpm@camunda.com:

```
Hey,

the release test passed, you can commit to master again :)

```

# Release Jira

# Update the Enterprise Download Page

Send Email to Neville:

```
Hi Neville,

we have staged a new Community Alpha release. The version is 7.4.0-alpha2.
Could you please update the community download page accordingly?

Thank you,
XX
```

# Update the Community Download Page

# Write a Blogpost

Title of the blogpost must be in the following format: Camunda 7.4.0-Alpha2 released


# Make Noise