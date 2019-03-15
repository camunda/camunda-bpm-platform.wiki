Secondary projects
* camunda-connect
* camunda-commons
* camunda-spin

This process is valid for the sideprojects as well:
* camunda-bpm-spring-boot-starter
* camunda-bpm-wildfly-swarm
* camunda-external-task-client-java
* camunda-bpm-assert

The following example is for camunda-spin project.

## Minor release

### Adjust platform version
When releasing minor version of side project, we should always include the latest minor version of Camunda BPM available at this moment. For this, check the camunda.version property in pom.xml of corresponded project.

### Run the build job
Example: last release 1.3.1, new release 1.4.0

1. Trigger the build of the Jenkins job for the [master](https://ci.cambpm.camunda.cloud/view/Sideprojects/job/camunda-github-org/job/camunda-spin/job/master/)

    * Click on 'Build with Parameters'
    * Check 'Release' checkbox
    * Adjust RELEASE_VERSION to new release 1.4.0.
    * Adjust DEVELOPMENT_VERSION to next release version 1.5.0-SNAPSHOT
    * Leave the other fields as they are and click on 'Build' button.

<img src="https://raw.githubusercontent.com/wiki/camunda/camunda-bpm-platform/img/releases/spin-minor-release.PNG" align="left" >


2. [Applies only for secondary projects] After the successful build adjust the [spin.version.old](https://github.com/camunda/camunda-spin/blob/1cf619b0fac23adfb40ea9a9be7c8c4225853898/pom.xml#L27) in the [pom.xml](https://github.com/camunda/camunda-spin/blob/master/pom.xml) to 1.4.0

3. [Applies only for secondary projects] Adjust camunda-bpm-platform [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) file with the new spin [1.4.0 version](https://github.com/camunda/camunda-bpm-platform/commit/cbf0f2e8d397b5df9a58d273d00f930705797787#diff-75a56b1fc9bfafc36e14133db750da8b)

### Test the build [for sideproject]
Run the examples if there are any.

### Release Maven Central

Note: Do this after the platform artifacts are released or together with them

We have several CI jobs which upload artifacts to Maven Central into their staging repository section. In order to make them publicly available, we need to manually close the staging repositories and release the artifacts.

* Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts)
* On the left side, click on the 'Staging Repositories' link.
* After it has been loaded, scroll down to the bottom of the list. You should find the relevant Camunda staging repositories there.

*For Example:*  

>org.camunda.bpm.model:camunda-spin:1.4.0  

* Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
* Done.

Hint: It takes about two hours til the artifacts are searchable on Maven Central.

## Patch release 

Example: last release 1.4.0, new release 1.4.1

1. Create [1.4 branch](https://github.com/camunda/camunda-spin/tree/1.4) on spin project. This will automatically create a new Jenkins job - [1.4](https://ci.cambpm.camunda.cloud/view/Sideprojects/job/camunda-github-org/job/camunda-spin/job/1.4/)
For sideprojects, a version adjustment must be performed, example: https://github.com/camunda/camunda-bpm-spring-boot-starter/commit/46974bb6e14732b21b4471ae91a34fecd6ce7dd8
2. Trigger the build of the Jenkins job for the [1.4](https://ci.cambpm.camunda.cloud/view/Sideprojects/job/camunda-github-org/job/camunda-spin/job/1.4/)
    * Click on 'Build with Parameters'
    * Check 'Release' checkbox
    * Adjust RELEASE_VERSION to new release 1.4.1.
    * Adjust DEVELOPMENT_VERSION to next release version 1.4.2-SNAPSHOT
    * Leave the other fields as they are and click on 'Build' button.

3. After the successful build adjust the [spin.version.old](https://github.com/camunda/camunda-spin/blob/1cf619b0fac23adfb40ea9a9be7c8c4225853898/pom.xml#L27) in the [pom.xml](https://github.com/camunda/camunda-spin/blob/1.4/pom.xml) to 1.4.1
4.  Adjust camunda-bpm-platform [bom](https://github.com/camunda/camunda-bpm-platform/blob/master/bom/pom.xml) file with the new spin [1.4.1 version](https://github.com/camunda/camunda-bpm-platform/commit/282a79ec000216e22af07fb86442340ad7b891e2)
5. Release Maven Central - We have several CI jobs which upload artifacts to Maven Central into their staging repository section. In order to make them publicly available, we need to manually close the staging repositories and release the artifacts.
    * Go to [Maven Central](https://oss.sonatype.org/) and login using the credentials found in our [Confluence](https://app.camunda.com/confluence/display/camBPM/Accounts)
    * On the left side, click on the 'Staging Repositories' link.
    * After it has been loaded, scroll down to the bottom of the list. You should find the relevant Camunda staging repositories there.
    *For Example:*  

    >org.camunda.bpm.model:camunda-spin:1.4.1 

    * Click on 'Release' at the menu on top of the list. A window will pop up were you can enter a description but it is not necessary. Activate 'Drop repository after release automatically'. Then proceed.
    * Done.

Hint: It takes about two hours til the artifacts are searchable on Maven Central.

