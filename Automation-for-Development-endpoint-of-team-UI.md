Setting up automation using AWS CLI:

- Create or update an alias record set in Route53 for a domain alias www-dev.edusite.com.
- Connect the record www-dev.2edusite.com to development environment s3 bucket.

How to run it: Install a AWS CLI: Windows: Install the AWS CLI using the MSI installer 
Linux: https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html

Use s3-endpoint-dev-automation.sh if you are using Git Bash or Shell and run the command on terminal: 
`sh s3-endpoint-dev-automation.sh
 ./s3-endpoint-dev-automation.sh`
You will be prompted to enter your AWS credentials(access key id and security key), then script runs cli commands.

AWS credentials gets saved the first time so next runs you can leave it empty.

Link to the script: https://github.com/ActoKids/devops/blob/feature/betty-automation-ui-dev/scripts/ui-endpoints-automation-dev/s3-endpoint-dev-automation.sh

JSON configuration file: 
`{
            "Comment": "UPSERT a record for the hosted zone www-dev.2edusite.com",
            "Changes": [{
            "Action": "UPSERT",
                        "ResourceRecordSet": {
                                    "Name": "www-dev.2edusite.com",
                                    "Type": "A",
				    "AliasTarget":{
					    "HostedZoneId": "AX00000000",
					    "DNSName": "bucketname.com.s3-website.us-east-2.amazonaws.com",
					    "EvaluateTargetHealth": false
				    }
}
	    }]
}`