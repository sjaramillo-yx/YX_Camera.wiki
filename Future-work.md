Some functionalities of the camera have not been developed yet or need further changes to
work as intended. This page describes the remaining work and gives some pointers on how
to implement most of them. Note that the current state of the firmware project is good
enough for small scale deployment, so none of this is 100% necessary but it is recommended
to ensure the project scales well.

# Remote NVS certificate partition modification
Currently the only way to change the provisioning certificate and OTA codesign public
key on a camera is to re-flash it. This means that if the provisioning certificate changes
or the OTA codesign public key is no longer valid, the camera will effectively be stuck
in it's current firmware version and if the device certificates are lost it will no longer
be able to re-provision itself.

Modifying strings stored in NVS is not difficult and is already implemented for device
certificates (the ones the camera receives after provisioning), but a rollback strategy
should be put in place in case the received certificates are corrupted or invalid.

Delivering new provisioning certificates to the camera could be done via MQTT in a similar 
manner as the device certificates are sent after provisioning, but it should be noted that
any agent that can subscribe to the relevant topics could also receive the certificates.
This shouldn't be a problem since the cameras don't access any sensible information and
the policies are quite tight, but it might be a better idea to store the provisioning
certificates in an S3 bucket and assign an AWS IoT Job to the camera that includes a
presigned URL to download them via MQTT file delivery (as is done in the OTA flow).

### Checklist for this feature
- [ ] Decide on the certificate delivery strategy.
- [ ] Write `NVS_manager` functions to modify the existing certificates.
- [ ] Implement rollback feature to prevent loosing connection.
- [ ] Implement command to ask a camera about it's currently stored certificates.

### Useful resources
* [Non-Volatile Storage Library](https://docs.espressif.com/projects/esp-idf/en/v5.5.2/esp32p4/api-reference/storage/nvs_flash.html)

# More camera commands
Currently only two MQTT commands are supported by the cameras:
* `reboot`: Reboots the camera.
* `format_sd`: Attempts to format the SD card.

More commands such as reverting to factory firmware or discard the device certificates
could be useful for debugging. Also, the configuration topic could be replaced by commands
with an `args` field to reduce the ammount of topics the camera is subscribed to.

## Suggested `revert_to_factory` command implementation
When flashing the camera firmware, the binary image is written to the `factory` partition
of the ESP32's flash memory. After updating the camera via OTA, this partition is left
untouched and the camera boots to `ota_0` or `ota_1` partitions, so it's possible to
revert to factory fimrware by marking the `factory` partition as the boot partition.

The `esp_ota_set_boot_partition` function can be used to mark the partition used for
the next boot ([documentation link](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/system/ota.html#_CPPv426esp_ota_set_boot_partitionPK15esp_partition_t)),
so simply passing the `factory` partition to this function would be enough to revert all
OTA updates.

## Suggested `discard_provisioning` command implementation
During the provisioning step, the camera will download and store it's device certificates
to NVS. If for some reason this certificates should be forgotten, a `discard_provisioning`
command could be useful. This command should erase the stored certificates in NVS and
disconnect (or reboot) so the camera can start the provisioning flow again.

# Logging to SD Card
Right now the only way to access the logs is to capture them by monitoring the UART
interface of the camera. Since the camera has an SD Card, it would be smart to route the
console output to a file inside it. For this, a `logs/` directory already exists in the
filesystem.

Capturing console output is not trivial in ESP-IDF. Right now the only reliable way to do
this is to short the `TX` and `RX` pins in the board and have a FreeRTOS task listen to
the UART and write the received bytes to a file. Another option would be trying to capture 
UART driver interrupts, but no documented way of doing this exists right now.

To prevent filling the SD Card with log files, a circular buffer approach is suggested. This
means mantaining a fixed amount of log files and filling them sequentially until all of them
have been written. Once the last log file has been filled up to a predefined amount of bytes,
the first file can be used as the next file, overwritting old logs. This logging system
is the same as the one Wireshark uses for capture buffers ([more information here](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFiles.html)).

Logs should be uploaded to S3 on demand, so a specialized command or MQTT topic must be
defined for this. The `s3_uploader` submodule inside the `MQTT_worker` component can be
adapted to upload any type of file, reducing the amount of code that needs to be
written for this feature.

### Checklist for this feature
- [ ] Decide on the console output capture strategy.
- [ ] Write logs in a circular buffer manner.
- [ ] Upload logs to S3.
- [ ] Control logging level through MQTT messages.

# Firmware update from SD Card
If a camera no longer can be updated OTA, bringing it back to the factory and reflashing it
can be way too time consuming and costly, so inserting an SD Card with the required
binary image and signaling the camera to use that firmware to update itself could be
a good solution. For this, the `SD_manager` component can be extended to send `ota_chunk_t`
data structures just like the `jobs_manager` submodule of the `MQTT_worker` component to
the `OTA_manager` component. That way, no modification of `OTA_manager` is needed.

### Checklist for this feature
- [ ] Extend `SD_manager` to read the firmware file and send `ota_chunk_t` data structures 
to `OTA_manager`.
- [ ] Define the signaling strategy to trigger firmware updates from SD Card (auto binary discovery or MQTT command).


# UDP communication with other boards
The original application for this project assumes the camera will be part of a smart vending
machine equipped with scales to detect product selection. Recording the readings of the
scales during a recording would allow to relate video with product selection and a better
evaluation of anomalous events. For this, UDP multicast was proposed as
a way of delivering scale readings to the camera without the need of the IP address of
either the camera or the scale controller to be shared. This also allows for multiple
cameras in the same vending machine to receive the same scale readings without interfering
with each other.

### Useful resources
* [Official ESP-IDF UDP Multicast example](https://github.com/espressif/esp-idf/blob/master/examples/protocols/sockets/udp_multicast/README.md)
* [A UDP Multicast example for Particle boards](https://community.particle.io/t/multicast-udp-tutorial/19900)