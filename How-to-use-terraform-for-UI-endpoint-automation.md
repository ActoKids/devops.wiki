a. Register a domain name

b. Host the website using a S3 Bucket

c. Generate an SSL certification

d. Set up DNS using Route53

e. Integration of CloudFront for hosting

The terraform code provides the required steps to fulfill the steps described above. It creates a S3 bucket matching the domain name. Then, it establishes an SSL certification. Once the certification is set, the AWS CloudFront and Route53 are used to host the website using the newly created SSL certification.

Here are the steps to run the terraform code:

1. Install Terraform  - Link: https://www.hashicorp.com/products/terraform)
2. Install AWS Cli    - Link: https://aws.amazon.com/cli/
3. Clone the script - 1box.tf
4. Run these commands:
    -   aws configure        #enter your aws credentials (AWS Access Key and ID)
    -   terraform -version   #check installation
    -   terraform -init
    -   terraform -plan (If you would like to test if the code is working without creating the function)
              or
    -   terraform -apply (If you would like to create the function in AWS)

5. Check for "Apply complete!" message

The command can be used:
terraform plan -var region=us-east-2 -var access_key=[enter your access key] -var secret_key=[enter your secret code]