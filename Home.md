Welcome to the YX_Camera wiki!

This project was developed by Simón Jaramillo Haddad 
([sjaramillo5@uc.cl](mailto:sjaramillo5@uc.cl)) between August 2025 and January 2026 for
YX Wireless S.A. Some features have not been fully implemented, so you can check the page
for [[Future work|Future-work]] to plan future updates or fixes.

# Repository structure
This repository is divided into two projects:
 * `aws_scripts` for AWS deployment scripts.
 * `camara_vuelta` for ESP-IDF firmware.

Care has been taken to keep both projects as independent as possible and prevent interdependencies,
but there are some things that must match for the firmware to correctly communicate with the
AWS stack, so it's adviced that you read at least the general descriptions of both projects before
working on either one.

## Firmware code structure
This project is heavily modularized in [ESP-IDF components](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-guides/build-system.html#concepts), each meant to be as self-contained as possible in order to prevent internal dependencies and delivering a simpler debugging experience.

The components for this project are:
* `ethernet_manager` ([[See more|The-ethernet_manager-component]])
* `MQTT_worker` ([[See more|The-MQTT_worker-component]])
* `recording_events`
* `SD_manager` ([[See more|The-SD_manager-component]])
* `NVS_manager` ([[See more|The-NVS_manager-component]])
* `video_manager` ([[See more|The-video_manager-component]])
* `OTA_manager` ([[See more|The-OTA_manager-component]])
* `OTA_events`
* `command_events`
* `configuration_events`

As a rule of the thumb (and not a strict standard), `*_manager` components will implement drivers and interfaces for other modules to interact with system resources, while `*_worker` components will respond to commands delivered by `*_events` components and generate their own events when needed. For example, `MQTT_worker` and `video_manager` communicate with each other by publishing events in the event loop defined by `recording_events`. You can find more details about some components by clickin the "See more" link.

The main file (`main.c`) inside the `main` directory includes the headers for all components and
makes the necessary connections when needed.

### Other files from this project
Since an NVS partition is used for certificates and private keys, a CMake automation has been 
integrated into the project to generate the corresponding binary image. You can modify the script 
that does this in the `CMakeLists.txt` file in the root of the firmware project. The structure of 
the partition is defined in the `certificates.csv` file also in the root directory of this 
project.

A `partitions.csv` file is included in the project to build a custom partition table for the
flash, so if you need to modify the partition table you can do so directly in this CSV.

Both `.clang-format` and `.clangd` files are present in this project to control autoformatting of
C code. This keeps the whole project well formatted and allows you to write the code without
focusing on extra rules, the editor will correct formatting on save.

## AWS scripts directory structure
This project is a collection of bash scripts meant to ease the AWS deployment flow and keep
everything in one place.

Inside the folder for this project you will find:
* `create_certs.sh` A script to create and retrieve all necessary certificates for the fimware.
* `cloudformation/` A directory with all the files for the CloudFormation deploy.
    * `IAM/` The directory containing the AWS IAM policies and roles, as well as a specific 
    script to create this resources in AWS.
    * `nested/` A folder that contains the CloudFormation templates for the nested stacks.
    * `root.yaml` The template for the root stack.
    * `deploy.sh` A script to deploy all CloudFormation stacks and resources.

If you need to make changes to IoT Rules, lambda functions, the AppSync schema, etc. you
can do so inside the templates and the re-run the `deploy.sh` script to let CloudFormation
detected the changes and update your already deployed stack.

More information about AWS deployment in the [[CloudFormation deploy|CloudFormation-deploy]] page.

### Cloud Architecture
The AWS architecture is shown bellow:
<img alt="YX - Arquitectura" src="https://github.com/user-attachments/assets/7b3d19e8-3239-49e6-979e-b09d995b5ff8" />

# References and resources
This project is built using official ESP-IDF example apps as a starting point. A lot of
code in the components started as direct copies of the examples and evolved during development
depending on project-specific requirements.

It may be helpful to try out some of the example apps before diving into the code, so
bellow is a list of suggested references to get familiar with ESP-IDF code.
### ESP-IDF documentation pages
* [OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html)
* [NVS](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_flash.html)
* [HTTP](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/protocols/esp_http_client.html)
* [Camera Controller](https://docs.espressif.com/projects/esp-idf/en/v5.5.2/esp32p4/api-reference/peripherals/camera_driver.html)
* [PSRAM](https://docs.espressif.com/projects/esp-idf/en/v5.5.2/esp32p4/api-guides/external-ram.html)

### Example apps
* [mqtt/ssl_mutual_auth](https://github.com/espressif/esp-idf/tree/v5.5.2/examples/protocols/mqtt/ssl_mutual_auth) (MQTT over SSL with device certificates).
* [ethernet/basic](https://github.com/espressif/esp-idf/tree/v5.5.2/examples/ethernet/basic)
* [camera/mipi_isp_dsi](https://github.com/espressif/esp-idf/tree/v5.5.2/examples/peripherals/camera/mipi_isp_dsi) (MIPI CSI initialization. Please note this example has some problems 
addressed in [this issue](https://github.com/espressif/esp-idf/issues/16779)).
* [system/esp_event/user_event_loops](https://github.com/espressif/esp-idf/tree/master/examples/system/esp_event/user_event_loops) (Custom event loops and handlers).
* [storage/sd_card/sdmmc](https://github.com/espressif/esp-idf/tree/v5.5.2/examples/storage/sd_card/sdmmc) (SD Card via SDMMC interface).


### FreeRTOS documentation pages
**FreeRTOS resources:**
* [RTOS-fundamentals](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/01-RTOS-fundamentals)
* [Tasks and Co-routines](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/01-Tasks-and-co-routines/00-Tasks-and-co-routines)
* [Task notifications](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/03-Direct-to-task-notifications/01-Task-notifications)
* [Queues](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/01-Queues)
* [Binary semaphores](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores/02-Binary-semaphores)
* [Software timers](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/05-Software-timers/01-Software-timers)

**API documentation:**
* [xTaskCreate](https://www.freertos.org/Documentation/02-Kernel/04-API-references/01-Task-creation/01-xTaskCreate)
* [xTaskNotifyGive](https://www.freertos.org/Documentation/02-Kernel/04-API-references/05-Direct-to-task-notifications/01-xTaskNotifyGive)
* [ulTaskNotifyTake](https://www.freertos.org/Documentation/02-Kernel/04-API-references/05-Direct-to-task-notifications/03-ulTaskNotifyTake)
* [xQueueCreate](https://www.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/01-xQueueCreate)
* [xQueueSendToBack](https://www.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/05-xQueueSendToBack)
* [xQueueReceive](https://www.freertos.org/Documentation/02-Kernel/04-API-references/06-Queues/09-xQueueReceive)
* [xSemaphoreCreateBinary](https://www.freertos.org/Documentation/02-Kernel/04-API-references/10-Semaphore-and-Mutexes/01-xSemaphoreCreateBinary)
* [xSemaphoreGive](https://www.freertos.org/Documentation/02-Kernel/04-API-references/10-Semaphore-and-Mutexes/15-xSemaphoreGive)
* [xSemaphoreTake](https://www.freertos.org/Documentation/02-Kernel/04-API-references/10-Semaphore-and-Mutexes/12-xSemaphoreTake)
* [xTimerCreate](https://www.freertos.org/Documentation/02-Kernel/04-API-references/11-Software-timers/01-xTimerCreate)
* [xTimerChangePeriod](https://www.freertos.org/Documentation/02-Kernel/04-API-references/11-Software-timers/06-xTimerChangePeriod)