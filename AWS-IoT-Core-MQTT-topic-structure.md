This project is orchestrated using AWS IoT Core for MQTT messaging between AWS services and the cameras. The topics are organized as follows:

**Global topics:**
* `<StackName>/<Environment>/cameras/hello`: Cameras publish useful information about them on boot.
* `<StackName>/<Environment>/cameras/status`: Cameras publish their status once every few seconds.

**Per-camera topics:**
* `<StackName>/<Environment>/recordings/<thingName>/start`: Publish a recording configuration message here to begin recording.
* `<StackName>/<Environment>/recordings/<thingName>/<transactionId>/status`: Per-transaction topic, the camera publishes the recording status once every few seconds.
* `<StackName>/<Environment>/recordings/<thingName>/<transactionId>/commands`: Per-transaction topic, publish commands here to control the recording process.
* `<StackName>/<Environment>/uploads/<thingName>/start`: Publish a recording configuration message here to begin uploading a file.
* `<StackName>/<Environment>/uploads/<thingName>/<uploadId>/status`: Per-transaction topic, the camera publishes the upload status once every few seconds.
* `<StackName>/<Environment>/uploads/<thingName>/<uploadId>/commands`: Per-transaction topic, publish commands here to control the upload process.

*Note: `<StackName>` and `<Environment>` are parameters from the [[CloudFormation deploy|CloudFormation-deploy]].* 

### "Hello" topic
Once the camera boots and connects to IoT Core, it will publish a message containing information about the device:
```JSON
{
   "thingName":"VueltaCam_e23f7c",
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

### "Status" topic
Cameras will publish their current status in regular intervals. This will allow applications to query the DynamoDB table for up to date information about cameras, including if they're online, recording or uploading a video to S3. The message published to the topic looks like:
```JSON
{
  "thingName": "VueltaCamYX_dev_e1fc9c",
  "deviceTime": 1767989588,
  "sdCardInfo": {
    "present": true,
    "sizeMB": 15191,
    "freeMB": 10739
  },
  "isRecording": false,
  "isUploading": true
}
```
This message is parsed by [[an IoT Rule|DynamoDB-architecture#status-rule]] and inserted into the DynamoDB table.