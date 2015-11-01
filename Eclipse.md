## Prerequisites

[Eclipse](http://www.eclipse.org/)

[Buildship](https://projects.eclipse.org/projects/tools.buildship)

## Setup

File -> Import -> Gradle -> Gradle Project

Output folder: `hive/bin` (different than Gradle's `build`!)

Source folders:
* `/hive/src/main/dist`
* `/hive/src/main/java`
* `/hive/src/main/resources`
* `/hive/src/test/java`

Debug configuration:
* choose main class `hr.vsite.hive.HiveCmd`
* add `conf` folder to classpath (or define `HIVE_CONF` env)
* Working directory: `${workspace_loc:hive/src/main/dist}`

To access JavaFx in Java8 with Eclipse:

Go to Build Path/ JRE/ Access rules/ Edit/ Add/ Accessible: javafx/**