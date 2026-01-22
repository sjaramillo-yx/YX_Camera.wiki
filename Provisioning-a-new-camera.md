This page describes the full process of provisioning a new camera. For this, it's assumed you already have:
* Configured your AWS CLI with the necessary permissions.
* Deployed the CloudFormation stack.

## Creating the IoT Core provisioning certificate
Cameras are provisioned [by claim](https://docs.aws.amazon.com/iot/latest/developerguide/provision-wo-cert.html#claim-based), which means that all cameras initially share the exact same certificate that they can use to provision themselves in AWS. For this, the certificate must have the `<StackName>-provisioningPolicy-<Environment>`*.

*Note: `<StackName>` and `<Environment>` are parameters from the [[CloudFormation deploy|CloudFormation-deploy]].* 

This certificate can be created in AWS CLI by using the `aws iot create-keys-and-certificate` command. To generate a new certificate and
attach the corresponding policy, the following script can be used:
```bash
OUT="path/to/output/directory"
mkdir -p "$OUT"

CERT_ARN="$(
  aws iot create-keys-and-certificate \
    --set-as-active \
    --certificate-pem-outfile "$OUT/device.cert.pem" \
    --private-key-outfile     "$OUT/device.private.key" \
    --public-key-outfile      "$OUT/device.public.key" \
    --query 'certificateArn' \
    --output text
)"

curl -o "${OUT}/AmazonRootCA1.pem" https://www.amazontrust.com/repository/AmazonRootCA1.pem

aws iot attach-policy \
  --policy-name "${StackName}-provisioningPolicy-${Environment}" \
  --target "$CERT_ARN"
```
It is recommended to use an output directory outside the git repository to prevent accidental commit of the private key.

Now this certificate can be used in the camera firmware to connect to AWS IoT Core and create a device certificate specific to the new camera.

## Including the certificate in the camera firmware
Thanks to ESP-IDF's [NVS Partition Generator Utility](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/storage/nvs_flash.html#nvs-partition-generator-utility), the certificates can be written to an NVS partition using `idf.py certs-flash`. This partition is kept untouched by OTA updates and can be later modified if certificates change.

Calling the NVS Partition Generator Utility is done directly by CMake on build. For this, a `certificates.csv` file is included in the root folder of the ESP IDF project. For CMake to replace the placeholder paths in `certificates.csv`, the correct paths should be configured in `menuconfig->VueltaCam configuration->AWS IoT Certificates`. It's recommended to use absolute paths for this options.

The full flow for a new camera is:
1. Create the certificate in IoT Core and attach the provisioning policy.
2. Configure the certificate paths via `menuconfig`.
3. Build using `idf.py build`.
4. Flash the app using `idf.py flash`.
5. Flash the NVS certificates partition using `idf.py certs-flash`.