Sensors produces ticks - measurable data that is generated upon certain events or at specific time intervals. Hive supports following type of ticks:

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

##### Visualisations

* linear graph (more ticks on same graph?)
* gauge

##### Alarms

* value below threshold (and stayed as such for some time)
* value above threshold (and stayed as such for some time)
* value changed too mush (+/-)

##### Misc

* filter (e.g. ignore negatives and reset them to 0)

### Counter

Signals some event as it happens. Optionally can signal "reset" event to reset counting from 0.

* car/bicycle/pedestrian passed by (traffic counter)
* page printed

##### Visualisations

* stats for past hour/day/week/month

##### Alarms

* more than X in time period (hour/day/...)

##### Misc

* reset at specific time (e.g. 00:00, on mondays, ...)
* reset after X events
* reset on demand

### Toggle

Signals true/false when state changes.

* power on/off
* doors open/closed

##### Visualisations

* red/green

##### Alarms

* ON alarm
* OFF alarm
* ON/OFF alarm if event came in specific time (non-working hours)

### Geo

Signals coordinates. Optionally signals when satellite signal is lost.

* vehicle location

##### Visualisations

* map with current location
* map with path from last X hours

##### Alarms

* movement above threshold
* speed above threshold

### Log

Produces textual event.

* authorization (RFID, barcode, fingerprint, ...)

##### Visualisations

* (searchable/filterable) history
* grep/regexp counter

##### Alarms

* log matches pattern
* event outside working hours

##### Misc

* "clear"
* assign log pattern with some identifiers (RFID codes with names) to assist analytics

### Image

Produces image in fixed time perions or when external event happens (motion detection)

* video surveillance

##### Visualisations

* current image
* animated history

##### Alarms

* motion detection

Introducing new tick types should be backward compatible with existing ones.

Alarms may be send via email, SMS, by calling web service.