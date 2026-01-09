The camera recording flow is orchestrated via MQTT. 
### Starting a new recording
When a camera receives a message in `<StackName/<Environment>/recordings/<ThingName>/start` with the following structure:
```json
{
  "version": 1,
  "transactionId": "asf33rf0",
  "QPs": [25, 30],
  "resolution": [1280, 960],
  "targetBitrate": 20000,
  "timeout": 3000,
  "fps": 45
}
```
it will start a recording using this parameters and publish a message in `<StackName/<Environment>/recordings/<ThingName>/<transactionId>/status` indicating that the recording successfully started:
```json
{
  "QPs":[25, 30],
  "resolution":[1280, 960],
  "status": "STARTED",
  "transactionId": "asf33rf0",
  "targetFps": 45,
  "targetBitrate": 20000,
  "timeout": 3000
}
```
and an error message (in the same topic) if not:
```json
{
  "status": "ERROR",
  "thingName": "VueltaCamYX_dev_e1fc9c",
  "errorCode": "ESP_ERR_INVALID_ARG",
  "errorMessage": "Failed to configure resolution to 300x960 (ESP_ERR_INVALID_ARG)",
  "errorOrigin": "Video Manager",
  "timestamp": 1767990566
}
```
### Ongoing recordings