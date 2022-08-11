# Capacities on facilities
There are two attributes associated with facilities that can be used to lower capacity: base capacity and modifiers.

## Base Capacity
Base capacity dictates the capacity for a facility for the current day and all days in the future. If one were to change this value, all reservation objects (https://github.com/bcgov/parks-reso-api/wiki/Models#reservations-object) will be be updated accordingly.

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
When decreasing capacities, we have a chance to set our base capacity under the number of passes already distributed. There are specific business rules to account for this.

Consider the following reservation object:
```
{
    pk: reservations::{park name}::{facility name}
    sk: 2022-06-09
    capacities: {
        "AM":{
            "baseCapacity": 100,
            "capacityModifier": 0,
            "availablePasses": 0
        }
    }
}
```
If one were to lower base capacity for AM, the reservation object would look as follows:
```
{
    pk: reservations::{park name}::{facility name}
    sk: 2022-06-09
    capacities: {
        "AM":{
            "baseCapacity": 80,
            "capacityModifier": 0,
            "availablePasses": 0 (-20)
        }
    }
}
```
A negative available pass count will not happen. If the availablePasses attribute is determined to go into the negatives, the value will remain 0.
To account for this change there are two things that must happen:

1. The most recent 20 passes must be put into an "overbooked" state (set by the park operators)
2. These passes are then must be retrieved and manually set to cancelled.

Also, there is a chance that the last few passes to set to "overbooked" is part of a group. In this case, the whole group will be cancelled. The implication of this is that by cancelling those passes, could open spots up for others to book.

## Modifiers (TODO)