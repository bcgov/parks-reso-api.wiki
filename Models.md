# Reservations Object
This is an object that is created when a pass is booked. This object is used to retain capacity levels on a given day per facility.

The object is as follows:

```
{
    pk: reservations::{park name}::{facility name}
    sk: 2022-06-09
    capacities: {
        "AM":{
            "baseCapacity": 123,
            "capacityModifier": 20,
            "calculatedCapacity": 143
            "availablePasses": 143
        },
        "PM":{
            "baseCapacity": 123,
            "capacityModifier": 20,
            "calculatedCapacity: 143",
            "availablePasses": 50
        },
        "DAY":{
            "baseCapacity": 123,
            "capacityModifier": -20,
            "calculatedCapacity: 103",
            "availablePasses": 75
        },
        "FUTURE_TIMESLOT":{
            "baseCapacity": 123,
            "capacityModifier": -20,
            "calculatedCapacity: 103",
            "availablePasses": 10
        }
    }
}
```

"capacity" represents the base capacity that is found on the facility object. This attribute is to be used in conjunction with modifier.

ie. capacity: 123 with modifier: 20 means that the specific timeslot has 153 capacity for the given day.

- TODO: We need to change park name in the PK to use orcs instead.