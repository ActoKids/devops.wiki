Automation Steps using AWS CLI:

1. Create a CloudFront distribution with a CNAME 2edusite.com and that targets the production bucket ak-ui-prod-s3 and bind a certificate to it.

2. Create endpoint/custom domains for 2edusite.com and www.2edusite.com:
* Create a record set for endpoint 2edusite.com and set an alias target to CloudFront distribution that has been created in step 1.
* Create a record set for endpoint www.2edusite.com and set an alias target to record set 2edusite.com.

How to run it:
Install a AWS CLI:
Windows: Install the AWS CLI using the MSI installer
Linux: https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html

Use ui-s3-prod-automation.sh if you are using Git Bash or Shell and run command on terminal:
./ui-s3-prod-automation.sh or sh ui-s3-prod-automation.sh
Use ui-s3-prod-automation.bat if you are using cmd and run command on cmd:
ui-s3-prod-automation.bat
You will be prompted to enter your AWS credentials(access key id and security key), then script runs cli commands.