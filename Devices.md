GUID - the device's globally unique ID.

D - the device ID, unique within a manufacturer's devices.

V - the vendor ID of the device, unique to the manufacturer.

G - a number corresponding to the port that the device is attached to.

Sensor:

    Id
    Name
    Description
    GPS-position
    CurrentValue
        Value
        Time
    LastValue
        Value
        Time
    MaxValue
        Value
        Time
    MinValue
        Value
        Time
    State [string]("connected"|"disconnected")
    SampleDelay (ms)
    Hardware
        Id
        VendorId
        Port
    ValueTransformation [string]("=i*0.5")
    ValueType [string]("number"|"string")
    SmallPresentation: [string]("text"|"gauge"|...)
    MediumPresentation: [string]("text"|"gauge"|...)
    LargePresentation: [string]("text"|"gauge"|...)


s_<sensorId>_2014-11-27:

    Time
    Value


EventLog

    Type
    Timestamp
    Source
    Event


Build Stevenson screen:
http://aaybee.com.au/StevensonScreen.html
http://www.weatherforschools.me.uk/html/moresettingup.html