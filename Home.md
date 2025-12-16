Welcome to the YX_Camera wiki!

This project is heavily modularized in [ESP-IDF components](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/build-system.html#concepts), each meant to be as self-contained as possible in order to prevent internal dependencies and delivering a simpler debugging experience.

The components for this projects are:
* `ethernet_manager`
* `MQTT_worker`
* `recording_events`
* `SD_manager`
* `video_manager`
As a rule of the thumb (and not a strict standard), manager components will implement drivers and interfaces for other modules to interact with system resources, while worker components will respond to commands delivered by events components. For example, `MQTT_worker` and `video_manager` communicate with each other by publishing events in the event loop defined by `recording_events`. You can find more details about each component in it's own page.