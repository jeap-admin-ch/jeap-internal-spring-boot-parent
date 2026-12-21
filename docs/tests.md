# Tests and how to skip them

Unit tests (`*Test`) run in Surefire during `test`. Integration tests (`*IT`) run in Failsafe
during `verify`; `test` runs none of them.

The parent binds the skip parameters to its own properties `skip.surefire.tests` and
`skip.failsafe.tests`, which the jEAP build pipelines set. They default to the standard Maven
properties, so the usual flags work as well:

| To skip                  | Use                                                   |
|--------------------------|-------------------------------------------------------|
| Unit tests               | `-DskipTests` or `-Dskip.surefire.tests`              |
| Integration tests        | `-DskipITs` or `-Dskip.failsafe.tests`                |
| Both                     | `-DskipTests -DskipITs`                               |
| Both, without compiling  | `-Dmaven.test.skip=true`                              |

`-DskipTests` does not skip the integration tests: since Failsafe 3.6, Failsafe's `skipTests`
is no longer bound to the `skipTests` property.
