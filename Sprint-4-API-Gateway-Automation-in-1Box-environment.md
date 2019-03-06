## Task Description 
1. Create CNAME in Route 53
2. Configure API GW with SSL and CNAME
3. Point API GW to Lambda function

## Repo
- https://github.com/ActoKids/devops/tree/dev/scripts/api-gw-1box

## SOURCES
- https://www.terraform.io/docs/providers/aws/r/route53_record.html
- https://www.terraform.io/docs/providers/aws/r/api_gateway_integration.html
- https://dev.to/frosnerd/deploying-an-http-api-on-aws-using-lambda-and-api-gateway-g61

**Estimated Hours** - 7hours

**Actual Hours** - 8hours

## Terraform resources
- aws_route_53_record 
- aws_api_gateway_domain_name
- aws_api_gateway_rest_api
- aws_api_gateway_resource
- aws_api_gateway_method
- aws_api_gateway_integration
- aws_api_gateway_deployment
- aws_lambda_permission
- aws_lambda_function
- aws_iam_role

## Running the terraform file
Assume you already have ...
• AWS CLI
• AWS configured
• Terraform
• Zone ID for hosted zone

```$ terraform init ```

```$ terraform plan ```

<img width="1440" alt="screen shot 2019-03-06 at 8 52 04 am" src="https://user-images.githubusercontent.com/34498187/53909326-50238f80-4006-11e9-85d7-66d7f549599d.png">
<img width="1440" alt="screen shot 2019-03-06 at 8 52 13 am" src="https://user-images.githubusercontent.com/34498187/53909336-531e8000-4006-11e9-8ac5-9030ad94965e.png">


## Bugs I got 


## Tested ny teammates
- https://github.com/ActoKids/devops/pull/41 
