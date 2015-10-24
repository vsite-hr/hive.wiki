Most of the functionalities in Hive are implemented as isolated services that may or may not be started, depending on the needs of specific installation.

## Jetty

Jetty is a servlet container that provides HTTP services. By default it listens on all available interfaces on port 1800, but that, together with many other options, can be configured in `jetty.xml` file.

Provided HTTP services re:

### Web interface

<http://localhost:1800/>

### REST services

All services are under `/api` path. E.g. `/status` service is by default available at URL <http://localhost:1800/api/status>

##### /status

Gives status report of running Hive.

##### /ping

Answers with test `pong`.

##### /ip

Answers with senders IP address.