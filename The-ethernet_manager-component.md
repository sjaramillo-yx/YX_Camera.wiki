This component serves as a wrapper library for all network interface functions in ESP-IDF. 

Only one public function is implemented, called `ethman_init`, which in turn brings up all the needed infrastructure for an ethernet connection. Behind the scenes, `ethernet_manager`:
1. Initializes both MAC and PHY with default configurations.
2. Initializes the ethernet driver using `esp_eth_driver_install`.
3. Creates the network interface with `esp_netif_init` and the default event loop using `esp_event_loop_create_default`. 
4. Once this is done, `ethernet_manager` waits for an `IP_EVENT_ETH_GOT_IP`event and then synchronizes the system clock via SNTP using `esp_netif_sntp_sync_wait`. 

Only when an IP address and SNTP sync has been received will `ethman_init` return, so this should be the first function called in `app_main`.

This module is heavily based in ESP-IDF v5.5.1's [basic ethernet example](https://github.com/espressif/esp-idf/tree/v5.5.1/examples/ethernet/basic) and the code snippets shown in the [System Time reference](https://docs.espressif.com/projects/esp-idf/en/v5.5.1/esp32p4/api-reference/system/system_time.html) for ESP-IDF v5.5.1.

