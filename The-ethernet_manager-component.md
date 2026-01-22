This component serves as a wrapper library for all ethernet interface functions in ESP-IDF. 

Only one public function is implemented, called `ethman_init`, which in turn brings up all the needed infrastructure for an ethernet connection. Behind the scenes, `ethernet_manager`:
1. Initializes both MAC and PHY with default configurations.
2. Initializes the ethernet driver using `esp_eth_driver_install`.
3. Creates the network interface with `esp_netif_init` and the default event loop using `esp_event_loop_create_default`. 

This module is heavily based in ESP-IDF v5.5.1's [basic ethernet example](https://github.com/espressif/esp-idf/tree/v5.5.1/examples/ethernet/basic) and the code snippets shown in the [System Time reference](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32p4/api-reference/system/system_time.html) for ESP-IDF v5.5.1.

If waiting for the ethernet manager to obtain an IP address or for local time to be synchronized to SNTP is needed, the `ethman_wait_ip` and `ethman_wait_sntp` functions are available. A timeout in milliseconds can be passed to prevent the calling task to be blocked forever. If the passed timeout is 0 or negative, the function will block forever.

## Example usage
```C
#include "ethernet_manager.h"

// Initialize ethernet
esp_eth_handle_t eth_handle;
esp_err_t ethman_inited = ethman_init(&eth_handle);

// Wait for IP for a second and then ten seconds for SNTP
if (ethman_wait_ip(1000) == ESP_OK)
    ethman_wait_sntp(10000);
```