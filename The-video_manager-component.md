The `video_manager` drives the `sensor->CSI->ISP->H264->SD` pipeline to produce H.264 encoded video. This component uses the following external libraries:
* [esp_h264](https://components.espressif.com/components/espressif/esp_h264)
* [esp_cam_sensor](https://components.espressif.com/components/espressif/esp_cam_sensor)

The following submodules are included in the component:
* `sensor_init`: Sensor utilities to initialize, configure and deinitialize the sensor (based on [espressif's `sensor_init`](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/camera/common_components/sensor_init)).

# General component structure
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
