## Hierarchy
Currently every device inherits the `Instrument` class. There is a further branching of devices beyond simply Instruments. The `Instrument` class handles the aspect of storing and extracting data, along with connecting.

There are:
 * Oscilloscopes
 * Power Supplies
 * Data Acquirers 

Potentially each of these should inherit a class.

## Test Harness
Because everything is in python, we can use `unittest` to create tests for the devices. That way we can make changes to the code and test without being near the device itself.