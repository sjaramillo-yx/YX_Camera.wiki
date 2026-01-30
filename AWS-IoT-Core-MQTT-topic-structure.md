This project is orchestrated using AWS IoT Core for MQTT messaging between AWS services and the cameras. The topics are organized as follows.

# CloudFormation template

IoT Core resources (policies, provisioning template, roles) are created by the nested CloudFormation stack `aws_scripts/cloudformation/nested/IoTCore.yaml`.

The stack takes these inputs:

- `Environment`: `dev`, `test`, or `prod`
- `ParentStackName`
- `OtaArtifactsBucketName`: S3 bucket that stores OTA firmware artifacts (objects read by AWS IoT OTA)

The stack exports:

- `CameraPolicyName`
- `ProvisioningPolicyName`
- `ProvisioningTemplateName`
- `ProvisionerRoleArn`
- `OtaServiceRoleArn`
- `OtaServiceRoleName`

More information about CloudFormation deployment and nested stacks in
[[CloudFormation deploy|CloudFormation-deploy]].

# MQTT topic structure

## Global topics

* `<StackName>/<Environment>/cameras/hello`: Cameras publish useful information about them on boot. 
* `<StackName>/<Environment>/cameras/status`: Cameras publish their status once every few seconds. 

## Per-camera topics

* `<StackName>/<Environment>/recordings/<thingName>/start`: Publish a recording configuration message here to begin recording. 
* `<StackName>/<Environment>/recordings/<thingName>/<transactionId>/status`: Per-transaction topic, the camera publishes the recording status once every few seconds. 
* `<StackName>/<Environment>/recordings/<thingName>/<transactionId>/commands`: Per-transaction topic, publish commands here to control the recording process. 

* `<StackName>/<Environment>/uploads/<thingName>/start`: Publish a recording configuration message here to begin uploading a file. 
* `<StackName>/<Environment>/uploads/<thingName>/<uploadId>/status`: Per-transaction topic, the camera publishes the upload status once every few seconds. 
* `<StackName>/<Environment>/uploads/<thingName>/<uploadId>/commands`: Per-transaction topic, publish commands here to control the upload process. 

Additional per-camera topics are allowed under:

- `<StackName>/<Environment>/cameras/<thingName>/*`

This is covered by the camera IoT policy and can be used for camera-specific messaging without using the global `hello` and `status` topics.

*Note: `<StackName>` and `<Environment>` are parameters from the [[CloudFormation deploy|CloudFormation-deploy]].* 

# IoT policies

## Camera policy

The stack creates an IoT policy named:

- `${ParentStackName}-cameraPolicy-${Environment}`

This policy allows a camera to:

- Connect to IoT Core (`iot:Connect`)
- Publish to the global camera topics:
  - `<StackName>/<Environment>/cameras/hello`
  - `<StackName>/<Environment>/cameras/status`
- Publish/subscribe/receive on:
  - `$aws/things/<ThingName>/*`
  - `<StackName>/<Environment>/recordings/<ThingName>/*`
  - `<StackName>/<Environment>/uploads/<ThingName>/*`
  - `<StackName>/<Environment>/cameras/<ThingName>/*`

## Provisioning policy

The stack creates an IoT policy named:

- `${ParentStackName}-provisioningPolicy-${Environment}`

This policy is intended for fleet provisioning and allows:

- Connect (`iot:Connect`)
- Publish/receive on:
  - `$aws/certificates/create/json` (and `accepted` / `rejected`)
  - `$aws/provisioning-templates/<ProvisioningTemplateName>/provision/json` (and `accepted` / `rejected`)
- Subscribe to the `accepted` and `rejected` topics listed above.

# Fleet provisioning

The stack creates a fleet provisioning template named:

- `${ParentStackName}-cameraTemplate-${Environment}`

The provisioning template:

- Accepts a `SerialNumber` parameter
- Creates/activates a certificate (referenced by `AWS::IoT::Certificate::Id`)
- Creates an IoT Thing with name:
  - `${ParentStackName}_${Environment}_<SerialNumber>`
- References the camera policy by name (`${ParentStackName}-cameraPolicy-${Environment}`)

The stack also creates a provisioner role:

- `${ParentStackName}-IoT-provisioner-role-${Environment}`

This role is assumed by the IoT service and grants provisioning actions such as: `CreateThing`, `RegisterThing`, `AttachPolicy`, `CreateKeysAndCertificate`, and `UpdateCertificate`.

# OTA updates (IoT OTA)

The stack creates an OTA service role:

- `${ParentStackName}-IoT-ota-service-role-${Environment}`

It attaches the AWS-managed policy:

- `service-role/AmazonFreeRTOSOTAUpdate`

It also grants additional S3 permissions scoped to the configured artifacts bucket:

- Read unsigned artifacts from:
  - `s3://<OtaArtifactsBucketName>/firmware/*/unsigned/*`
- Write (and read) signed artifacts under:
  - `s3://<OtaArtifactsBucketName>/firmware/*/signed/*`
- Bucket-level read/list permissions on:
  - `arn:aws:s3:::<OtaArtifactsBucketName>`

# "Hello" topic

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

# "Status" topic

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