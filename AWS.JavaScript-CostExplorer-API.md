# Requirements
* Node.js
* AWS SDK
* Access key
* Secret Access Key

# Calling getCostAndUsage operation
![](http://stakada.icoolshow.net/wiki.png)
### Parameters
* **TimePeriod** — (map) Sets the start and end dates for retrieving AWS costs. 
* **Granularity** — (String) Sets the AWS cost granularity to MONTHLY or DAILY. If Granularity isn't set, the response object doesn't include the Granularity, either MONTHLY or DAILY.
* **Metrics** — (Array<String>) Valid values are AmortizedCost, BlendedCost, NetAmortizedCost, NetUnblendedCost, NormalizedUsageAmount, UnblendedCost, and UsageQuantity.
* **GroupBy** — (Array<map>)

**For More Info** https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/CostExplorer.html#getCostAndUsage-property

# Download code
**Assume you have the keys and got Node.js downloaded**
 https://github.com/ActoKids/devops/tree/dev/billing


