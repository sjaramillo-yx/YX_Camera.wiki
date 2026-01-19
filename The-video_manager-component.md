The `video_manager` drives the `sensor->CSI->ISP->H264->SD` pipeline to produce H.264 encoded video. This component uses the following external libraries:
* [esp_h264](https://components.espressif.com/components/espressif/esp_h264)
* [esp_cam_sensor](https://components.espressif.com/components/espressif/esp_cam_sensor)
The following submodules are included in the component:
* `sensor_init`: Sensor utilities to initialize, configure and deinitialize the sensor.