* Install Terraform - Hashicorp (https://www.hashicorp.com/products/terraform)

* Install Aws Cli (If not installed already) - (https://aws.amazon.com/cli/)

* Clone the script (infra.tf & variables.tf) and in your favorite terminal navigate to the dir with the .tf files
(example .tf file: https://github.com/ActoKids/devops/tree/dev/scripts/s3terraform)

* Run these commands:

`aws configure #enter your aws credentials (key and Id)`

`terraform -version #check installation`

`terraform -init`

`terraform -apply`

`Check for "Apply complete!" message`

`A s3 bucket called "s3terraform.test.com.s3.amazonaws.com" is now created in your (us-west-1) region AWS acccount`