The `SD_manager` offers a simplified API to interface with the FAT filesystem
in an SD Card. It also ensures that this SD Card always has enough free space
to write new video files.

# General component structure
Inside the `SD_manager` component folder there are two subdirectories:
* `include`: Contains the main component header.
* `src`: Contains all source files for this component.
## Public interface
The main header exposes only a few public functions that allow other libraries to initialize the component, open files, get information about the SD Card and
configure the minimum free space to keep available:
* `sdman_mount`: Initialize the component, configure and mount the FAT FS in the SD Card.
* `sdman_umount`: Unmount the FAT FS in the SD Card and free resources.
* `sdman_open_file`: Wrapper function to open a file in the SD card filesystem.
* `sdman_stat_file`: Check if file exists in SD card filesystem.
* `sdman_getJSON`: Write SD card information to a cJSON object.
* `sdman_notify_oldest_video_scan_task`: Notify the oldest video scan task to run. 
Used to ensure enough free space is available after the scan.
* `sdman_set_free_space_target`: Set the target free space for the SD Card.
* `sdman_format_sdcard`: Format the SD card and recreate required directories.

## Example usage
```C
#include "SD_manager.h"

// Mount the SD Card
esp_err_t sd_mounted = sdman_mount();

// Get information about the SD Card
cJSON *sdJSON;
sdman_getJSON(&sdJSON);

// Format the SD Card
esp_err_t err = sdman_format_sdcard();

// Unmount the SD Card
err = sdman_umount();
```

# Ensuring enough free space is available
In order to mantain the minimum free space available, the `SD_manager` uses
the `sdman_scan_oldest_videos` FreeRTOS Task to scan the `videos/` directory
of the SD Card's filesystem and sort the video files by creation time. During
the scan, the task also aggregates filesizes to determine the minimum amount
of oldest videos to delete in order to recover enough space in the SD Card to
comply with the defined required free space.

To keep memory usage low, a linked list of descriptor data structures is
built during the scan and candidates are compared with the new files as they
are scanned to determine the minimum amount of files to be deleted.