
# Update "old version" in maven

Update the `camunda.version.old` properties in [camunda-bpm-platform][database-pom].

If the minor release includes a new commons release, update the `version.old` properties in [camunda/camunda-commons][typed-values-pom].

[database-pom]: https://github.com/camunda/camunda-bpm-platform/blob/master/database/pom.xml
[typed-values-pom]: https://github.com/camunda/camunda-commons/blob/master/typed-values/pom.xml