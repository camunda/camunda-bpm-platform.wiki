
# Update "old version" in maven

Update the `camunda.version.old` properties in [camunda-bpm-platform][database-pom].

If the minor release includes a new commons release, update the `version.old` properties in [camunda/camunda-commons][typed-values-pom].

# Add instance migration project

When the new version is 7.x, a new instance migration project that performs upgrade logic from 7.(x-2) to 7.(x-1) has to be added. Perform the following steps:

* In the [instance-migration project][instance-migration], add a new module called `test-fixture-7(x-1)`
* Configure the module such that it executes patch scripts and upgrade scripts from 7.(x-2).0 to 7.(x-1).0 (take a look at other `test-fixture` projects and the SQL script execution configured in the `test-migration` project)
* Add the module to the [instance migration pom][instance-migration-pom]
* In the [instance migration test pom][instance-migration-test-pom], set the property `camunda.version.previous` to 7.(x-1).0. Clear the sections that execute upgrade SQL scripts

[database-pom]: https://github.com/camunda/camunda-bpm-platform/blob/master/database/pom.xml
[typed-values-pom]: https://github.com/camunda/camunda-commons/blob/master/typed-values/pom.xml
[instance-migration]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration
[instance-migration-pom]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration/pom.xml
[instance-migration-test-pom]: https://github.com/camunda/camunda-bpm-platform/tree/master/qa/test-db-instance-migration/test-migration/pom.xml