1. Install [Java 8](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html#javasejdk) (JDK, not JRE)

1. Install [Gradle 2.8](http://gradle.org/) (beware: Ubuntu comes with too old one in default repo).

1. Install [Git](https://git-scm.com/) (possible alternative on Windows: [TortoiseGit](https://tortoisegit.org/))

1. `git clone git@github.com:vsite-hr/hive.git`

1. `cd hive`

1. `gradle installDist`

1. `cd build/install/hive/`

1. check configuration in `conf/`

1. run: `bin/hive`
