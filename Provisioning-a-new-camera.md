This page describes the full process of provisioning a new camera. For this, it's assumed you already have:
* Configured your AWS CLI with the necessary permissions.
* Deployed the CloudFormation stack.

## Creating the IoT Core provisioning certificate
Cameras are provisioned [by claim](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html#claim-based), which means that all cameras initially share the exact same certificate that they can use to provision themselves in AWS. For this, the certificate must have the `<StackName>-provisioningPolicy-<Environment>`* policy attached.

*Note: `<StackName>` and `<Environment>` are parameters from the [[CloudFormation deploy|CloudFormation-deploy]].* 

This certificate can be created by running the `create_certs.sh` script inside the
`aws_automations` folder. To run this script you must have the necessary permissions,
so if you created the IAM resources using the `create.sh` script, you can assume the
`yx-deployer-devtest|prod` role to run this script.

The `create_certs.sh` script will output all the necessary certificates and keys for
the NVS certificates partitions. You will find them under the `.certs` folder in
the directory where you ran the script.

## Configuring the endpoint and environment
Running the `create_certs.sh` will also write an `iot_endpoint.txt` file under `.certs`.
Inside you will find the IoT Core endpoint for the specified region. It's important
that this endpoint is configured into the firmware by setting the `AWS_ENDPOINT`
configuration in `menuconfig->VueltaCam configuration`.

In the same `menuconfig->VueltaCam configuration` menu, the environment must be set.
Choose between `dev`, `test` and `prod` before builidng so the camera publishes to the
correct MQTT topics. Note that the `Selected environment (derived)` option not always
works as intended so be sure to double check it's value after modifying the 
`Build environment` option.

## Including the certificate in the camera firmware
Thanks to ESP-IDF's [NVS Partition Generator Utility](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_flash.html#nvs-partition-generator-utility), the certificates can be written to an NVS partition using `idf.py certs-flash`. This partition is kept untouched by OTA updates and can be later modified if certificates change.

Calling the NVS Partition Generator Utility is done directly by CMake on build. For this, a `certificates.csv` file is included in the root folder of the ESP IDF project. For CMake to replace the placeholder paths in `certificates.csv`, the correct paths should be configured in `menuconfig->VueltaCam configuration->AWS IoT Certificates`. It's recommended to use absolute paths for this options.

The full flow for a new camera is:
1. Create the certificate in IoT Core and attach the provisioning policy.
2. Configure the certificate paths via `menuconfig`.
3. Build using `idf.py build`.
4. Flash the app using `idf.py flash`.
5. Flash the NVS certificates partition using `idf.py certs-flash`.