## Steps to Automate Cloudwatch Dashboards

* Create CloudWatch logs that monitor the resource
* Then create an IAM role to initiate execution (if you're using a lambda function)
* Next, you'll need to generate an IAM policy document in JSON format
* You will use the policy created in the previous step to provide an IAM policy and attach it to the role created previously, too.
* Create a Lambda permission to allow external sources invoking the Lambda function (e.g. CloudWatch Event Rule, SNS or S3).
* Provide a CloudWatch Logs subscription filter resource in order for Cloudwatch to know what resource to monitor