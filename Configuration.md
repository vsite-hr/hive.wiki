Configuration files are stored in `src/main/dist/conf/` as templates. During installation, they will be renamed, but during development it is up to developer to provide its own development versions.
Start with given templates and modify accordingly.

## hive.xml

Main app config.

## logback.xml

Logging.

## jdbc.properties

JDBC config. Not needed if not using SQL storage.

## jetty.xml

Jetty config. Not needed if not using Jetty (although, that is highly unlikely :) ).