The `MQTT_worker` component is a collection of modules meant to interface the
camera with AWS IoT Core.
# General component structure
Inside the `MQTT_worker` component folder there are three subdirectories:
* `include`: Contains the main component header.
* `private_include`: Contains submodule headers, to be included only by internal source files.
* `src`: Contains all source files for this component, including submodules.
## Submodules
The following submodules are included in the component:
* `command_worker`: Controls the passing of received commands from AWS IoT Core to the camera and publishes results back to AWS IoT Core.
* `configuration_worker`: Controls the passing of received configurations from AWS IoT Core to the camera and publishes results back to AWS IoT Core.
* `handler_types`: Defines common data structures and types for event handlers in this component.
* `http_helpers`: HTTP wrapper functions used during S3 uploads.
* `provision_claimer`: Controls the provisioning flow for the camera.
* `recording_worker`: Parses recording commands and handles recording events.
* `s3_uploader`: Controls the S3 upload flow by passing coordination messages between the camera and AWS IoT Core.

## Public interface
The main header exposes only a few public functions that allow other libraries to 
initialize the component, start and stop the worker, configure certain parameters 
and publish messages to AWS IoT throught this component:
* `mqttworker_init`: Initialize the worker.
* `mqttworker_begin`: Connect the worker to AWS IoT Core.
* `mqttworker_stop`: Stop the MQTT worker event loop.
* `mqttworker_deinit`: Deinitialize the worker and free resources.
* `mqttworker_publish_initial_state`: Publish the camera's initial state to AWS IoT Core ("hello" message).
* `mqttworker_publish_current_state`: Publish the camera's current state to AWS IoT Core ("status" message).
* `mqttworker_get_thingname`: Return the AWS IoT ThingName associated to this device.
* `mqttworker_check_for_jobs`: Check for pending AWS IoT Jobs for this device and 
coordinate the OTA firmware downloads.
* `mqttworker_configure_tcp_keep_alive`: Reconfigure the TCP keep alive parameters for the MQTT client.

## Internal description
This component is largely based around event loops. This allows the MQTT worker
to signal other components without needing task handles or shared queues, only a 
common event loop. The use of an event loop makes most interactions "fire and 
forget", meaning the MQTT worker doesn't need to know if the signaled component
actually received the message.

Submodules define their own event handlers and the main source file (`MQTT_worker.c`) 
registers those handlers for their specific events.

## Example usage
```C
#include "MQTT_worker.h"
#include "SD_manager.h"
#include "video_manager.h"

// Initialize the MQTT worker with OTA chunk queue handles
esp_err_t mqtt_w_inited = mqttworker_init(free_chunk_queue, filled_chunk_queue);

// Connect to AWS IoT Core (and provision if necessary)
int connection_timeout_ms = 10000;
esp_err_t mqtt_w_connected = mqttworker_begin(connection_timeout_ms);

// Get information about the SD Card
sdman_getJSON(&sdJSON);
/// Get information about the Video Manager
vman_getJSON(&vmanJSON);
// Publish initial state
esp_err_t hello_published = mqttworker_publish_initial_state(sdJSON, vmanJSON);
```

# Provisioning flow in `MQTT_worker`
Cameras are provisioned [by claim](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html#claim-based), which means that all cameras 
initially share the exact same certificate that they can use to provision themselves 
in AWS. The `provision_claimer` submodule uses the certificate stored in NVS to
obtain a device-specific certificate it can use to publish messages to AWS IoT Core.

This is controlled by a simple state machine defined in `provision_claimer.h`. The
MQTT client will connect and disconnect various times during the provisioning flow
and depending on the current state it will subscribe to the corresponding topics
and publish the necessary messages to advance.

When all necessary certificates have been received a FreeRTOS binary semaphore is
passed to the `provision_begin` function so it can return.

# S3 upload flow in `MQTT_worker`
S3 uploads are coordinated by an AWS lambda function deployed with the `IoTCore`
stack in CloudFormation ([[more info|CloudFormation-deploy]]). The `s3_uploader`
submodule in the `MQTT_worker` component will respond to messages sent from
the coordinator lambda and use the received presigned URLs to upload each part.
All uploads are multipart uploads (even if they only have one part), so for
each part the `s3_uploader` uses a different presigned URL. If any error occurs
during the upload, the camera will publish a JSON containing the error code and
timestamp for easier debugging.

# OTA flow in `MQTT_worker`
OTA updates are controlled from the `jobs_manager` submodule of the `MQTT_worker`
component. This submodule will check for pending 
[AWS IoT Jobs](https://docs.aws.amazon.com/iot/latest/developerguide/iot-jobs.html) 
on boot and also receive notifications from AWS when a new Job is assigned to the 
camera. If the received [Job Document](https://docs.aws.amazon.com/iot/latest/developerguide/key-concepts-jobs.html)
describes an OTA Update Job, the associated [file stream](https://docs.aws.amazon.com/iot/latest/developerguide/mqtt-based-file-delivery-what-is.html)
is used to download the firmware image in chunks. This chunks are sent to the
`OTA_manager` component to be written to the destination partition in flash memory.

The OTA Update-related functions inside the `jobs_manager` submodule are called
`file_x` to distinguish them from AWS IoT Jobs-specific functions. 

After the last chunk of the file stream has been received, the OTA codesign public
key stored in NVS is used to verify the signature of the downloaded firmware. Only
if this verification is successful the `OTA_manager` will be signaled to complete
the update. This verification is achieved by hashing each chunk using the `mbedtls`
library included in ESP-IDF.
