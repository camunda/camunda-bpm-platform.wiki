
# Update "old version" in maven

Update the `camunda.version.old` properties in [camunda-bpm-platform][database-pom].

If the minor release includes a new commons release, update the `version.old` properties in [camunda/camunda-commons][typed-values-pom].

# Add instance migration project

When the new version is 7.x, a new instance migration project that performs upgrade logic from 7.(x-2) to 7.(x-1) has to be added. Perform the following steps:

* In the [instance-migration project][instance-migration] and its most recent `test-fixture` project, set the property `camunda.version.current` to `7.(x-1).0`
* Add a new module called `test-fixture-7(x)`
* Configure the new module such that it executes patch scripts and upgrade scripts from 7.(x-1).0 to 7.(x).0-SNAPSHOT (take a look at other `test-fixture` projects)
* Add the module to the [instance migration pom][instance-migration-pom]

[database-pom]: https://github.com/camunda/camunda-bpm-platform/blob/master/database/pom.xml
[typed-values-pom]: https://github.com/camunda/camunda-commons/blob/master/typed-values/pom.xml
[instance-migration]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration
[instance-migration-pom]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration/pom.xml
[instance-migration-test-pom]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration/test-migration/pom.xml