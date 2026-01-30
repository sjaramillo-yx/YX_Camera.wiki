The `video_manager` drives the `sensor->CSI->ISP->H264->SD` pipeline to produce H.264 encoded video. 

# General component structure
## External dependencies
This component uses the following external libraries:
* [esp_h264](https://components.espressif.com/components/espressif/esp_h264)
* [esp_cam_sensor](https://components.espressif.com/components/espressif/esp_cam_sensor)

## Submodules
The following submodules are included in the component:
* `sensor_init`: Sensor utilities to initialize, configure and deinitialize the sensor (based on [espressif's `sensor_init`](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/camera/common_components/sensor_init)).

## Public interface
Inside the `video_manager` component folder there are three subdirectories:
* `include`: Contains the main component header.
* `private_include`: Contains submodule headers, to be included only by internal source files.
* `src`: Contains all source files for this component, including submodules.

The main header exposes only a few public functions that allow other libraries to initialize the component, start and stop recording and get information about the status of the `video_manager`:
* `vman_init`: Initializes the component and all submodules.
* `vman_start_recording`/`vman_stop_recording`: Control recordings.
* `vman_getJSON`: Populate a `cJSON` object with information about the `video_manager`.
* `vman_get_rec_json`: Populate a `cJSON` object with information about the current recording.
* `vman_is_recording`: A simple helper to check if the `video_manager` is currently recording.

## Example usage
```C
#include "video_manager.h"

// Initialize the Video Manager
esp_err_t vman_inited = vman_init();

// Get information about the Video Manager
cJSON *vmanJSON;
vman_getJSON(&vmanJSON);

// Start a recording
esp_err_t started = vman_start_recording(rec_filename);

// Wait 10 seconds and stop the recording
vTaskDelay(pdMS_TO_TICKS(10*1000));
esp_err_t stopped = vman_stop_recording();
```

# Recording flow
Once the `video_manager` is initialized, a recording can be started using `vman_start_recording`. This function will:
* Open a new file in the SD Card by using `sdman_open_file`.
* Configure and open the hardware h264 encoder by calling the `esp_h264_enc_hw_new` of the [`esp_h264` library](https://components.espressif.com/components/espressif/esp_h264)
* Start the camera controller by calling `esp_cam_ctrl_start`.
* Fill the buffer queues so the capturing task can fill the buffers and pass them
to the hardware encoder.

## Buffer queues
In order to keep the RAM footprint of the recorded within the ESP32-P4's
capabilities, buffers are filled in order, processed and written to a bigger
staging buffer and then sent back to the queue to be filled again. This means
that the `video_manager` component always uses the same amount of memory, 
regardless of the characteristics of the recording.

Three queues are used for this:
* `s_free_frame_q` is used by the CSI interface to receive frames from the sensor.
* `s_free_encoded_q` and `s_filled_encoded_q` are used by the hardware encoder to
pass incoming frames and hand out encoded NAL units.

The capturing task gets a buffer from the `s_free_frame_q`, passes it to the
CSI sensor to be filled and then checks if this frame should be encoded depending
on the configured FPS for this recording. If the frame is not encoded then the
frame is sent to the back of the `s_free_frame_q`. If the frame must be encoded,
then the task gets another buffer from the `s_free_encoded_q` and passes the
captured frame as input to the encoder and the newly obtained buffer as the
output. Once the encoder returns, the frame is sent back to the `s_free_frame_q`
to be filled again and the output of the encoder is sent to the 
`s_filled_encoded_q` so it can be written to the staging buffer.

Note that since every step depends on the previous one, the task is written in
a sequential manner, but because writes to the staging buffer are done 
asynchronously, the queues ensure the task always has buffers available.

Also, the queues don't contain the buffers themselves, since FreeRTOS passes
the objects to the queues by copies and this would result in a huge memory
footprint. The queues contain pointers to buffers preallocated in PSRAM.

## The staging buffer
In order to reach the required SD Card write speeds, writes must be aligned to
the filesystem's allocation unit size. To ensure this, two staging buffers are
allocated on component initialization; an active staging buffer that receives
the filled encoded buffers and an inactive staging buffer that will be used once
the first one is filled.

Once the active staging buffer crosses a predefined threshold of usage, the
necessary alignment is calculated and all the bytes past the aligned threshold
are copied to the inactive stage. Then, the inactive stage is marked as the
active one to continue receiving encoder buffers and the filled stage is
written to the SD Card. Stages should be big enough to keep receiving bytes
without crossing the threshold while the other stage is being written.

This dual stage strategy allows the camera to reach over 10 MB/s write speeds
over the SDMMC interface.