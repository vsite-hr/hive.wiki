1. `git clone git@github.com:vsite-hr/hive.git`

1. Rename `gradle.template.properties` to `gradle.properties` and adjust content.

1. Install Gradle 2.8 (beware: Ubuntu comes with too old one in default repo).

1. `gradle installDist`

1. `cd build/install/hive/`

1. check configuration in `conf/`

1. run: `bin/hive`
