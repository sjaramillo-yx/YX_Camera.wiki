The `OTA_manager` writes new firmware to flash memory and offers a simple API
to verify partitions after booting.
# General component structure
Inside the `OTA_manager` component folder there are three subdirectories:
* `include`: Contains the main component header.
* `src`: Contains all source files for this component, including submodules.
## Public interface
The main header exposes only a few public functions that allow other libraries to initialize the component, start and stop OTA updates and check new firmware for
errors:
* `otaman_init`: Initalize the OTA Manager.
* `otaman_deinit`: Deinitalize the OTA Manager and free resources.
* `otaman_run_test`: Run a component test. If the test fails, this function will 
write the resulting error message to NVS before rolling back to previous valid 
partition.
* `otaman_can_start`: Check if OTA Manager can start a new OTA update process.
* `otaman_start_update`: Begin the OTA Update process.
* `otaman_cancel_update`: Cancel an ongoing OTA Update process.

Firmware OTA updates are usually coordinated by using the `OTA_events` component
to send and receive OTA events.

## Example usage
```C
#include "OTA_manager.h"
#include "NVS_manager.h"

// Define a custom fimware test
static esp_err_t main_test(char out_msg[128]) {
  if (CONFIG_AWS_ENDPOINT[0] == '\0') {
    strlcpy(out_msg, "AWS IoTCore Endpoint is empty", 128);
    return ESP_ERR_NOT_FOUND;
  }
  return ESP_OK;
}

// Initialize OTAManager
QueueHandle_t free_chunk_queue, filled_chunk_queue;
otaman_init(&free_chunk_queue, &filled_chunk_queue);

// Initialize NVS manager
nvsman_init();
ota_record_t *ota_rec = (ota_record_t *)calloc(1, sizeof(ota_record_t));
esp_err_t ota_rec_retrieved     = nvsman_get_ota_record(ota_rec);

// Test the current partition
esp_err_t part_test = otaman_run_test(main_test, ota_rec);
```

# Sending firmware chunks to the OTA Manager
Currently only the [[MQTT Worker component|The-MQTT_worker-component]] uses
the chunk queues to send firmware to the `OTA_manager`, but theoretically any
code can trigger the OTA events and send chunks to write firmware to flash.

To send chunks, a `ota_chunk_t` structure is needed (defined in `OTA_events.h`).
Receive an empty chunk from the `free_chunk_queue` and fill it's `data` buffer  
with firmware data before sending the chunk to the `filled_chunk_queue`. The 
chunks must be sent in sequential order and the last chunk should have it's `last` 
member flag set to `true` to signal the OTA Manager to end the write process. 