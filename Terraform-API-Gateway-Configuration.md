### Create a CNAME record in Route 53
You can do this by using Terraform to create a zip file of your Lambda's code.

data "archive_file" "lambda" { type = "zip" source_file = "index.js" output_path = "lambda.zip" }

resource "aws_lambda_function" "example_test_function" { filename = "${data.archive_file.lambda.output_path}" function_name = "example_test_function" role = "${aws_iam_role.example_api_role.arn}" handler = "index.handler" runtime = "nodejs4.3" source_code_hash = "${base64sha256(file("${data.archive_file.lambda.output_path}"))}" publish = true }

### Configure API GW to use the CNAME + SSL certificate

By using the source_code_hash property, Terraform can detect when the zip file has changed, and thus know whether to re-upload the function when you call terraform apply. We also need an IAM role for the function to run under.

resource "aws_iam_role" "example_api_role" { name = "example_api_role" assume_role_policy = "${file("policies/lambda-role.json")}" } { "Version": "2012-10-17", "Statement": [ { "Action": "sts:AssumeRole", "Principal": { "Service": [ "lambda.amazonaws.com", "apigateway.amazonaws.com" ] }, "Effect": "Allow", "Sid": "" } ] } 

Creating the Api Gateway We are going to create a simple api, with one endpoint (or resource, in AWS terminology).

First we need to define an api root:

resource "aws_api_gateway_rest_api" "example_api" { name = "ExampleAPI" description = "Example Rest Api" } And then a resource to represent the /messages endpoint, and a method to handle GET:

resource "aws_api_gateway_resource" "example_api_resource" { rest_api_id = "${aws_api_gateway_rest_api.example_api.id}" parent_id = "${aws_api_gateway_rest_api.example_api.root_resource_id}" path_part = "messages" }

resource "aws_api_gateway_method" "example_api_method" { rest_api_id = "${aws_api_gateway_rest_api.example_api.id}" resource_id = "${aws_api_gateway_resource.example_api_resource.id}" http_method = "POST" authorization = "NONE" } The aws_api_gateway_resource can be attached to other aws_api_gateway_resources rather than to the api root too, allowing for multi level routes. You can do this by changing the parent_id property to point to another aws_api_gateway_resource.id.

### Configure the API Gateway to point to Lambda

Integration between the api and lambda:

resource "aws_api_gateway_integration" "example_api_method-integration" { rest_api_id = "${aws_api_gateway_rest_api.example_api.id}" resource_id = "${aws_api_gateway_resource.example_api_resource.id}" http_method = "${aws_api_gateway_method.example_api_method.http_method}" type = "AWS_PROXY" uri = "arn:aws:apigateway:${var.region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${var.region}:${var.account_id}:function:${aws_lambda_function.example_test_function.function_name}/invocations" integration_http_method = "POST" } Finally a deployment stage, and an output variable for the PROD api’s url:

resource "aws_api_gateway_deployment" "example_deployment_prod" { depends_on = [ "aws_api_gateway_method.example_api_method", "aws_api_gateway_integration.example_api_method-integration" ] rest_api_id = "${aws_api_gateway_rest_api.example_api.id}" stage_name = "prod" }

output "prod_url" { value = "https://${aws_api_gateway_deployment.example_deployment_prod.rest_api_id}.execute-api.${var.region}.amazonaws.com/${aws_api_gateway_deployment.example_deployment_prod.stage_name}" } 

To run:

curl -X POST -H "Content-Type: application/json" "PROD_URL"