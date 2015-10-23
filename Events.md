Every sensor produces events of some supported type:

### Value

One numerical value in fixed time intervals.

* temperature
* voltage
* humidity
* battery charge
* RPM
* speed
* angle (sattelite dish, solar panel, ...)
* proximity
* luminance
* acceleration
* heart rate
* Geiger counter :)

### Counter

Signals some event as it happens. Optionally can signal "reset" event to reset counting from 0.

* car/bicycle/pedestrian passed by (traffic counter)
* page printed

### Toggle

Signals true/false when state changes.

* power on/off
* doors open/closed

### Geo

Signals coordinates. Optionally signals when satellite signal is lost.

* vehicle location

### Log

Produces textual event.

* authorization (RFID, barcode, fingerprint, ...)

### Image

Produces image in fixed time perions or when external event happens (motion detection)

* video surveillance

Introducing new event types should be backward compatible with existing ones.