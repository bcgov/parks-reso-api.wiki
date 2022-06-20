# Lowering Capacities on facilities
There are two attributes associated with facilities that can be used to lower capacity: base capacity and modifiers.

## Base Capacity
Base capacity dictates the capacity for a facility for the current day and all days in the future. If one were to change this value, all reservation objects (https://github.com/bcgov/parks-reso-api/wiki/Models) will be be updated accordingly.

The following is an example of how facility stores its base capacity:
```
bookingTimes: {
    "AM": {
        "max": 20
    },
    "PM": {
        "max": 3
    }
}
```
"AM" and "PM" dictates the type of passes you can book. "max" is the base capacity set for the given pass type.

### Increase base capacity
Upon an edit that increases the base capacity, all reservation objects in the future are retrieved. We then iterate through and increase available passes by the increased difference.

For example:
If we had the following reservation object in the database:
```
{
    pk: reservations::{park name}::{facility name}
    sk: 2022-06-09
    capacities: {
        "AM":{
            "baseCapacity": 100,
            "capacityModifier": 0,
            "availablePasses": 50
        }
    }
}
```
If someone updated the facility to have AM base capacity as 120, the reservation object would be updated to the following:
```
{
    pk: reservations::{park name}::{facility name}
    sk: 2022-06-09
    capacities: {
        "AM":{
            "baseCapacity": 120,
            "capacityModifier": 0,
            "availablePasses": 70
        }
    }
}
```
We should be free to increase passes without any problems. Issues arise when decreasing capacity.

### Decrease base capacity


## Modifiers (TODO)