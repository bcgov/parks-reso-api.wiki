# Reservations Object
This is an object that is created when a pass is booked. This object is used to retain capacity levels on a given day per facility.

The object is as follows:

```
{
    pk: reservations::{park name}::{facility name}
    sk: 20220609 (the date but in year month day form. This is a number so we can do maths on it)
    capacities: {
        "AM":{
            "capacity": 123,
            "modifier": 20,
            "passes": 50
        },
        "PM":{
            "capacity": 123,
            "modifier": 20,
            "passes": 50
        },
        "DAY":{
            "capacity": 123,
            "modifier": -20,
            "passes": 50
        },
        "FUTURE_TIMESLOT":{
            "capacity": 123,
            "modifier": -20,
            "passes": 50
        }
    }
}
```

"capacity" represents the base capacity that is found on the facility object. This attribute is to be used in conjunction with modifier.

ie. capacity: 123 with modifier: 20 means that the specific timeslot has 153 capacity for the given day.

- TODO: We need to change park name in the PK to use orcs instead.
- TODO: update reservationsObject.capacities[type].modifier when we implement modifiers.