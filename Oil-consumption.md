# Common info

* in the databse "oil_consumption" is the absolute difference between a complete filled oil tank and the current amount of oil in the tank as positive value. 
* value will grow continuous as long as no fuel oil has been refilled (or the oil tank is empty :-))
* the oposit value (current amount of fuel oil in the tank) is stored in the database too

# Downsampling of long therm data 

* Downsampling is done for both values by the following task:

```
// Öltank aktueller Füllstand und Verbrauch gegen Füllstand auf einen Tag gemittelt.
option task = {name: "oil_downsampling", cron: "0 2 * * FRI"}

data =
    from(bucket: "home_assistant")
        |> range(start: -duration(v: "9d"))
        |> filter(fn: (r) => r["_measurement"] == "l")
        |> filter(fn: (r) => r["domain"] == "sensor")
        |> filter(fn: (r) => r["entity_id"] == "oil_tank" or r["entity_id"] == "oil_consumption")
        |> filter(fn: (r) => r["_field"] == "value")
        // Windows and aggregates the data in to 1d averages
        |> aggregateWindow(every: 1d, fn: mean, createEmpty: false)
data
    // Stores the aggregated data in a new bucket
    |> to(bucket: "home_assistant_downsampled", org: "home_assistant_org")

```
* So in the database are all values on a daily base 

# Visulize the data in Grafana

* If the real amount of used fuel could be measured, it would be easy to get a long therm statistic
* Problem is a refill of the oil tank. In the month of refill, the difference between 
* example:
> * January = 1000l            
> * Februaray = 900l          
> delta = 100l
> With 100l refill in February:
> * January =  1000l
> * February = 1900l
> delta = -900l 
* If the refill is substracted in February it will fit again


```
import "date"
import "dict"

// dictionary with date (time shall be always 00:00:00) and the amount of fuel which has been filled up
nachgetankt = [ 
                 time(v: "2023-12-01T00:00:00Z") : 0,
                 time(v: "2024-02-01T00:00:00Z") : 3000,
              ]

from(bucket: "home_assistant_downsampled")
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => r["_measurement"] == "l")
  |> filter(fn: (r) => r["domain"] == "sensor")
  |> filter(fn: (r) => r["entity_id"] == "oil_consumption")
  |> filter(fn: (r) => r["_field"] == "value")
  // aggregate data based on one month
  |> aggregateWindow(every: 1mo, fn: last, createEmpty: false)
  // calculate the difference between two onth
  |> difference()
  // for each month with a refill, correct the month by subtracting the refilled value
  // is only once becessary as afterwards the difference will work again. 
  |> map(fn: (r) => ({ r with newValue : if dict.get(dict: nachgetankt, key: r._time, default: -1) != -1  then r._value - float(v : dict.get(dict: nachgetankt, key: r._time, default: -1)) else r._value }))
  // eliminate all unneeded columns
  |> drop(columns: ["_field","_measurement","domain","entity_id","_value"])    
  |> yield(name: "Verbrauch")
```