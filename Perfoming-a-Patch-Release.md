# Patch Release Procedure

The release procedure has 2 phases:

## Phase 1: Prepare the Release

- [ ] [Close the branch](#send-do-not-commit-notification)
- [ ] [Trigger the release build](#trigger-the-release-build)
- [ ] [Update the Enterprise Download Page](#update-enterprise-download-page)
- [ ] [Update the Community Download Page](#update-community-download-page)
- [ ] [Test the Release Build](#patch-release-test)
- [ ] [Unblock the Branch](#send-testing-done-notification)
- [ ] [Release Javadocs](https://github.com/camunda/camunda-bpm-platform/wiki/Performing-an-Alpha-Release#release-javadocs)

## Phase 2: Publish the Release

- [ ] [Release the Patch Version in JIRA](#release-version-in-jira)
- [ ] [Release the Enterprise Download Page](#release-the-enterprise-download-page)
- [ ] [Inform EE Customer (Mailchimp)](#inform-enterprise-customer)
- [ ] [Close JIRA Tickets in Backlog](#close-jira-tickets-in-backlog)

# Trigger the Release Build

Open the following URL in Jenkins:

https://ci.camunda.com/jenkins/release/view/RELEASE-7.5/

Click on the "Run" icon. Make sure to set the configuration to something like:

```
BRANCH:              7.5
DEVELOPMENT_VERSION: 7.5.6-SNAPSHOT
RELEASE_VERSION:     7.5.5
PUSH_REMOTE:         true
SKIP_TESTS:          true
SKIP_DEPLOY:         false
OVERRIDE_TAG:        false
```

Click Build. 
Wait for the following jobs to turn green before continuing with the next step:
* 7.5/7.5-RELEASE-upload-artifacts
* 7.5/7.5-RELEASE-virus-scan-camunda-bpm-artifacts

# Update Community Download Page

The section mentioning that Enterprise edition is available may be updated with the new patch release version and link to JIRA listing fixed bugs.
E.g.: 
```
<strong>Enterprise Edition 7.6.4 is available (<a target="_blank" data-track="Download/Bugfixes" href="https://app.camunda.com/jira/browse/CAM-7479?jql=project%20%3D%20%22camunda%20BPM%22%20and%20type%20%3D%20%22Bug%20Report%22%20and%20(fixVersion%20%3D%207.6.1%20or%20fixVersion%20%3D%207.6.2%20or%20fixVersion%20%3D%207.6.3%20or%20fixVersion%20%3D%207.6.4)">32 Bugfixes since 7.6.0</a>)</strong>
```