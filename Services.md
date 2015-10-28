Most of the functionalities in Hive are implemented as isolated services that may or may not be started, depending on the needs of specific installation.

## Jetty

Jetty is a servlet container that provides HTTP services. By default it listens on all available interfaces on port 1800, but that, together with many other options, can be configured in `jetty.xml` file.

Provided HTTP services are:

### Web interface

<http://localhost:1800/>

### REST services

All services are under path `/api/<version>` (currently, only version 1 is supported). E.g. `/status` service is by default available at URL <http://localhost:1800/api/1/status>

Many REST services return XML or JSON objects. Type of response (XML or JSON) is determined according to  `Accept` header in HTTP request. To receive XML set `Accept: application/xml` or to receive JSON set `Accept: application/json`.

For testing REST services any browser can be used, although Chrome extension [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) is of great help.

##### GET /status

Gives status report of running Hive.

Example: HTTP GET <http://localhost:1800/api/1/status>

Response:
```json
{
    "version": "0.1.0-pre"
}
```

##### GET /ip

Answers with senders IP address.

Example: HTTP GET <http://127.0.0.1:1800/api/1/ip>

Response:
```
127.0.0.1
```

##### GET /sensor (optional params are _name_, _count_, _offset_)

Lists registered sensors. 

Example: HTTP GET <http://localhost:1800/api/1/sensor?name=sensor>

Response:
```json
[
    {
        "id": "3f07ffec-7cd2-11e5-8be1-64315096cc59",
        "deviceId": "first",
        "name": "Test sensor #1"
    },
    {
        "id": "cc605906-7cd3-11e5-8be1-64315096cc59",
        "deviceId": "second",
        "name": "Test sensor #2"
    },
    {
        "id": "d2a1a22a-7cd3-11e5-8be1-64315096cc59",
        "deviceId": "third",
        "name": "Test sensor #3"
    }
]```

##### PUT /tick/value (params are _device_id_ and _value_)

Creates new tick of type `Value`. Registers new device if necessary.

Example: <http://localhost:1800/api/1/tick/value?device_id=foo&value=42>

Response:
```json
{
    "id": "4ba31caa-7d0e-11e5-8be1-64315096cc59",
    "receivedTime": "2015-10-28T00:53:25.665+0000",
    "sensor": {
        "id": "918ba870-7d06-11e5-8be1-64315096cc59",
        "deviceId": "asdf"
    },
    "type": "Value",
    "value": 13
}
```