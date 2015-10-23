Sensors is any device capable of producing an event. Even Hive can be sensor itself, periodically polling some data from local devices (disk, memory, GPIO, ...).

Sensors may be very simple and with limited capabilities. Most of them won't be able to keep track of time (which is the reason events should support ordering by (resettable) counter, besides time).

Sensors may be full duplex.

Keepalive.