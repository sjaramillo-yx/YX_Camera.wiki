The `NVS_manager` offers a simplified API to interface with the Non-Volatile
Storage in the ESP32-P4 chip.
# General component structure
Inside the `NVS_manager` component folder there are two subdirectories:
* `include`: Contains the main component header.
* `src`: Contains all source files for this component, including submodules.
## Public interface
The main header exposes only a few public functions that allow other libraries to 
initialize the component, save and retrieve certitficates and OTA update
records:
* `nvsman_init`: Initialize the NVS Manager.
* `nvsman_deinit`: Denitialize the NVS Manager and free resources.
* `nvsman_save_certs`: Save device certificates obtained during provisioning to 
the NVS partition.
* `nvsman_get_certs`: Retrieve the device certificates found in NVS during
initialization.
* `nvsman_save_ota_record`: Save an OTA update record to NVS, allowing the newly
written firmware to access necessary information to post status updates.
* `nvsman_get_ota_record`: Retrieve the last saved OTA record.

## Example usage
```C
#include "NVS_manager.h"

// Initialize NVS manager
nvsman_init();

// Retrieve the latest OTA Update record
ota_record_t *ota_rec = (ota_record_t *)calloc(1, sizeof(ota_record_t));
esp_err_t ota_rec_retrieved = nvsman_get_ota_record(ota_rec);

// Deinit the NVS Manager
nvsman_deinit();
```
# Building the NVS partitions
NVS is used for provisioning certificate storage. This certificates are not
included in the repository since they are specific to each AWS account and
CloudFormation stack. Once the certificates are downloaded to your local
machine and the paths are configured in `menuconfig` ([[more info|Provisioning-a-new-camera]]), a CMake automation will replace the placeholders in 
the partition definition file `certificates.csv` to build the binary image for
this partition. You can modifiy `certificates.csv` to change the blob keys
or namespace labels.