This project can be deployed automatically using [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html). For this, a `deploy.sh` script is included in the `aws_scripts` directory of this repository.

# General information
CloudFormation is the IaC (Infrastructure-as-Code) platform for AWS. It's based around
YAML or JSON templates that describe all the AWS services that will be deployed for a
stack. Deployment in CloudFormation can be cumbersome, that's why helper scripts
`create.sh` and `deploy.sh` are provided in this repository, but you can also deploy
the templates yourself if you prefer to do so.

## Stack templates
The project is deployed using [nested stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-nested-stacks.html) for each resource. This makes CloudFormation templates easier to read and maintain as well as isolating changesets between services.
### Naming conventions and parameters
This project is meant to be managed using a classical `dev|test|prod` environment 
separation, so an `Environment` parameter is defined in the `root.yaml` template. This 
parameter is passed to each nested stack for naming purposes, so for example the DynamoDB 
stack will create a table called `"${ParentStackName}-cam-data-${Environment}"` to keep 
items from one environment from appearing across other tables. `Environment` is usually used 
a suffix instead of a prefix.

The stack will be named something like `foo-<Environment>` (the `deploy.sh` scripts already 
does this for you) to help differentiate stacks in different environments and to prevent 
collisions with other projects already deployed. The stack name is passed as a 
`ParentStackName` parameter to stacks that need it. For example, the S3 stack will create a 
bucket called `"${ParentStackName}-${AWS::AccountId}-${AWS::Region}-camera-data"` and this 
name will include the environment since it's contained in `ParentStackName`.

### CloudFormation artifact bucket
A single bucket is used as the CloudFormation artifacts bucket across all Environments in 
the `deploy.sh` script. This helps simplify the deploy process and bucket maintenance, but 
also means that packaging should be done with care to prevent overwriting another 
environment's previous package. Note that if deploys are done manually instead of through 
the script, artifact bucket separation is possible.

# Getting started
In order to deploy a CloudFormation stack, you need a user or role with the necessary
permissions. Since the templates in this project include many different services, IAM
policies can become difficult to mantain. To make this process easier, inside the `IAM`
folder of the `aws_scripts` project in the repo, you will find `policies` and `roles`
directories with templates for IAM resources. 

Also, the `create.sh` script will use this templates to create users and roles that can 
deploy stacks depending on the environment. This script is meant to be executed by an
admin since it will require access to IAM and S3 resource creation.

## Running the `create.sh` script
This script will create a role and attach the necessary permissions for the environment
that you choose. There are two options for the environment:
 * `devtest`: Allows deploying `dev` and `test` stacks.
 * `prod`: Allows deploying `prod` stacks.
 
This script should be executed inside the `aws_scripts/cloudformation/IAM` directory. Run
it with:
```
$ ./create.sh <stack-base> --region <aws region> --dev-user <IAM user for devtest>  --pm-user <IAM user for prod>
```
Some other options include:
* Skip creating AWS CLI access keys for this users with `--no-access-keys`.
* Reset AWS console login credentials for the users with `--reset-console-login`.

You can see all available options by running the script without arguments. Please note
that `<stack-base>` is the name of the stack that the users will be able to deploy after
this script is executed, the `-dev|test|prod` suffix will be added later by the 
CloudFormation templates.

## Running the `deploy.sh` script
This script should be executed by developers or product managers depending on the 
environment. Make sure you have assumed the deployer role `yx-deployer-devtest`/
`yx-deployer-prod` for the environment that you want to deploy. Instructions to assume
a certain role in the AWS CLI are included in the `README.md` file in the root of
this repository.

This script should be executed inside the `aws_scripts/cloudformation` directory. Run
it with:
```bash
$ ./deploy.sh foo dev
```
This will create a CloudFormation stack named `foo-dev` and pass the `Environment` parameter 
as `dev` for all nested stacks. Run the script without arguments to see the help dialogue and all possible options.

If you make any changes to the templates, you can update your stack by running the same
script. Only the changed resources will be affected. You can monitor the stack update
progress in the AWS console.