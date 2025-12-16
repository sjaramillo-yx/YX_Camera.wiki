Camera status and recording details are stored in a DynamoDB table. Data is denormalized for optimized access speed, meaning everything about a camera is stored as [Item Collection](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItemCollections.html).

When a camera boots and connects to AWS, a "hello" message is published to the `yx/cameras/hello` MQTT topic, containing information about the camera firmware, SD card capacity and sensor capabilities (amongst other details), which in turn is parsed by IoT rules and inserted into the corresponding DynamoDB table.

### Info rule
This rule extracts general information about the camera and inserts it under the sorting key "info" for the camera:
| PK                    | SK     | firmwareVersion | sensor | updatedAt     |
|-----------------------|--------|-----------------|--------|---------------|
| Camera#Example_e23f7c | Status | CA1.020         | OV5647 | 1765897733066 |
The corresponding SQL statement is
```SQL
SELECT
    concat('Camera#', cast(thingName as String)) AS PK, 
    'info' AS SK, 
    firmwareVersion, 
    videoInfo.sensor.name as sensor, 
    timestamp() AS updatedAt 
FROM 
    'yx/cameras/hello' 
WHERE
    thingName = clientid() 
```