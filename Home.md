Welcome to the YX_Camera wiki!

## Code structure
This project is heavily modularized in [ESP-IDF components](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/build-system.html#concepts), each meant to be as self-contained as possible in order to prevent internal dependencies and delivering a simpler debugging experience.

The components for this projects are:
* `ethernet_manager` ([[See more|The-ethernet_manager-component]])
* `MQTT_worker` ([[See more|The-MQTT_worker-component]])
* `recording_events` ([[See more|The-recording_events-component]])
* `SD_manager` ([[See more|The-SD_manager-component]])
* `NVS_manager` ([[See more|The-NVS_manager-component]])
* `video_manager` ([[See more|The-video_manager-component]])
* `OTA_manager` ([[See more|The-OTA_manager-component]])
* `OTA_events` ([[See more|The-OTA-events-component]])

As a rule of the thumb (and not a strict standard), `*_manager` components will implement drivers and interfaces for other modules to interact with system resources, while `*_worker` components will respond to commands delivered by `*_events` components and generate their own events when needed. For example, `MQTT_worker` and `video_manager` communicate with each other by publishing events in the event loop defined by `recording_events`. You can find more details about each component in it's own page.

## Cloud Architecture
All web infrastructure for this project is hosted in AWS:
<img alt="YX - Arquitectura(2)" src="https://github.com/user-attachments/assets/7b3d19e8-3239-49e6-979e-b09d995b5ff8" />
For deployment instructions check out the [[CloudFormation deploy|CloudFormation-deploy]] page.

