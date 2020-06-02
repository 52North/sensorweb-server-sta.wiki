## `/Observations`

##### Parameters:
* Feature of Interest e.g. Passauna
* Observed Property: e.g. Black Carbon
* Timestamp: Start and Endtime as ISO8601-Timestamp (yyyy-mm-ddThh:mm:ss+hh:mm)

##### Request:

`/Observations?$filter=FeatureOfInterest/id eq 'Passauna' and Datastream/ObservedProperty/id eq 'Black Carbon' and phenomenonTime gt 2020-05-01T02:00:00.000Z and phenomenonTime lt 2020-05-01T07:00:00.000Z`