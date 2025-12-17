This project is orchestrated using AWS IoT Core for MQTT messaging between AWS services and the cameras. The topics are organized as follows:

**Global topics:**
* `yx/cameras/hello`: Cameras publish useful information about them on boot.
* `yx/cameras/status`: Cameras publish their status once every few seconds.

**Per-camera topics:**
* `yx/recordings/<thingName>/start`: Publish a recording configuration message here to begin recording.
* `yx/recordings/<thingName>/<transactionId>/status`: Per-transaction topic, the camera publishes the recording status once every few seconds.
* `yx/recordings/<thingName>/<transactionId>/commands`: Per-transaction topic, publish commands here to control the recording process.

### "Hello" topic
Once the camera boots and connects to IoT Core, it will publish a message containing information about the device:
```JSON
{
   "thingName":"Test_e23f7c",
   "deviceTime":1765897733,
   "sdCardInfo":{
      "present":true,
      "sizeMB":15191,
      "freeMB":13189
   },
   "videoInfo":{
      "sensor":{
         "name":"OV5647",
         "currentFormat":{
            "resolution":[
               1920,
               1080
            ],
            "fps":30
         },
         "availableFormats":[
            {
               "name":"MIPI_2lane_24Minput_RAW8_800x1280_50fps",
               "resolution":[
                  800,
                  1280
               ],
               "fps":50
            }
         ]
      }
   },
   "firmwareVersion":"CA0.000"
}
```
This message is parsed by [[an IoT Rule|DynamoDB-architecture#info-rule]] and inserted into the DynamoDB table.