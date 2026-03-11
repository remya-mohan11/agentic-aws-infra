Overview
================
This GitHub repository is created with the purpose of maintaining all `Infrastructure as Code (IaC)` artifacts for SOM resources from different AWS account at one place for easy access and to improve the maintainability of these critical files.

Cloud Formation Template and Terraform are recommended tools to use for IaC. Serverless.com framework related serverless.yml is the only exception artifact that can continue to stay with its related application code repository.

Currently, Cloud Formation Template is used by SOM team. When Terraform artifacts are to be committed, someone needs to revisit these instructions again.

File Organization 
------------
* Kindly follow the following folder structure that is easy to maintain with the clear seperation of AWS resources per region in the specific account.

```
  - aws account alias/account number
    - region
        - <artifact-name>
  - aws account alias/account number
    - region
        - <artifact-name>    
```

Example : Say you want to commit the cloud formation templates (CFT) `template1.yml`, `template2.yml` related to `us-east-2` region from `searshs-pci ` and templates `template3.yml`, `template4.yml` related to `us-east-1` region from `shs-platform-stage` accounts, they should be committed in location as shown below:

```
  - searshs-pci
    - us-east-2
        - template1.yml
        - template2.yml
  - shs-platform-stage
    - us-east-1
        - template3.yml
        - template4.yml
```

* If artifact committed represents Cloud Formation Template then name of artifact should follow Cloud Formation Stack name with the proper file extension. Example - CFT for `agentic-batch01-infra-stack` stack should be committed as `agentic-batch01-infra-stack.yml` if CFT is YAML/YML specification or `agentic-batch01-infra-stack.json` if CFT is JSON specification.

Cloud Formation Template Design Model
------------
* Refrain from setting default values in the CFT parameters. Often it leaks important information at the expense of convenience.
* Design the CFT in such a way that it should never require the changes to execute it in the different environment. Pass all changing configuration via CFT parameters.
* Do NOT commit the `cli-input` file in the GitHub (more on this later).
* Security should be top most priority of our resource. Most of the AWS services natively integrates with KMS for at rest encryption and we should leverage it whereever possible.

Cloud Formation Stack Implementation Model
------------
* Prepare the `<stack-name>-cli-input.json` file to feed into `--cli-input-json` option for creating the Cloud Formation Stack. You can generate the skeleton of this json file using `aws cloudformation create-stack --generate-cli-skeleton`. Using `--cli-input-json` is most conveniant, easy and less error-prone way to create Cloud formation stack.
* Once, you are logged-in to AWS Account and region where you want to create the CFT Stack, please go to CloudShell service.
* Clone the Git repository inside the home directory (usually /home/cloudshell-user/) of cloudshell-user of CloudShell environment.
* Upload the CFT Template to `s3://agentic-artifactory-<AccountNo>-<Region>/cloudformation-templates/` location, where `<AccountNo>` represent AWS Account No and `<Region>` represent AWS region such as `us-east-1` and `us-east-2` and copy the object URL of CFT template file uploaded to use with create-stack command.
* You can either use this object URL inside `cli-input-json` file for `TemplateURL` [Example 1] or you can pass it on `--template-url` option while creating stack [Example 2]
    - [Example 1] `aws cloudformation create-stack --stack-name <stack-name> --cli-input-json file:\\<stack-name>-cli-input.json`
    - [Example 2] `aws cloudformation create-stack --stack-name <stack-name> --template-url <Object URL> --cli-input-json file:\\<stack-name>-cli-input.json`
* When Cloud Formation Stack is created successfully, do NOT forget to commit the CFT and `cli-input-json` file under `s3://agentic-artifactory-<AccountNo>-<Region>/cloudformation-templates/`
* You can continue to modify and use `<stack-name>-cli-input.json` file for the subsequent stack update operation if required in the future.
