
* Fact tables have a granularity
* Measures exist only at the granularity of the fact table
* Having different measures at the same point in the measure space is not allowed.

### so what?

* If a measure (e.g. CMRR) can change multiple times within the grain of the fact table (e.g. a day), then it must be specified how to select the measure which will go into the fact table at that grain.

For example, we could decide that the last CMRR value of the day will be used.

* Details below the level of the grain of the fact table are lost/invisible in a dimensional model.