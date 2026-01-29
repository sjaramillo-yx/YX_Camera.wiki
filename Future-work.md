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