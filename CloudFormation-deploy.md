This project can be deployed automatically using [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html). For this, a `deploy.sh` script is included in the `aws_scripts` directory of this repository.

## Stack templates
The project is deployed using [nested stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html) for each resource. This makes CloudFormation templates easier to read and maintain as well as isolating changesets between services.
### Naming conventions and parameters
This project is meant to be managed using a classical `dev|test|prod` environment separation, so an `Environment` parameter is defined in the `root.yaml` template. This parameter is passed to each nested stack for naming purposes, so for example the DynamoDB stack will create a table called `"cam-data-${Environment}"` to keep items from one environment from appearing across other tables. `Environment` is usually used a suffix instead of a prefix.

The stack should be named something like `foo-<Environment>` (the `deploy.sh` scripts already does this for you) to help differentiate stacks in different environments and to prevent collisions with other projects already deployed. The stack name is passed as a `ParentStackName` parameter to stacks that need it. For example, the S3 stack will create a bucket called `"${ParentStackName}-${AWS::AccountId}-${AWS::Region}-camera-data"` and this name will include the environment since it's contained in `ParentStackName`.

### CloudFormation artifact bucket
A single bucket is used for CloudFormation bucket across all Environments in the `deploy.sh` script. This helps simplify the deploy process and bucket maintenance, but also means that packaging should be done with care to prevent overwriting another environment's previous package. Note that if deploys are done manually instead of through the script, artifact bucket separation is possible.

## The `deploy.sh` script
This script should be executed inside the `aws_scripts/cloudformation` directory. The simplest command syntax is:
```bash
$ ./deploy.sh foo dev
```
This will create a CloudFormation stack named `foo-dev` and pass the `Environment` parameter as `dev` for all nested stacks. Run the script without arguments to see the help dialogue and all possible options.