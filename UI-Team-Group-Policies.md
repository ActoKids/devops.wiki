How to create a policy and attach it to the group:
To start creating a new policy (console)

Sign in to the AWS Management Console and open the IAM console at https://console.aws.amazon.com/iam/.

In the navigation pane on the left, choose Policies.

If this is your first time choosing Policies, the Welcome to Managed Policies page appears. Choose Get Started.

Choose Create policy.

Choose one of the following ways to create the policy. Then follow the steps in the corresponding procedure:

Importing Existing Managed Policies

Creating Policies with the Visual Editor

Creating Policies on the JSON Tab

An easy way to create a new policy is to import an existing managed policy within your account that has at least some of the permissions that you need. You can then customize the policy to match it to your new requirements.

**Preferable way of creating a new policy is to use visual editor.**
To use the visual editor to create a policy

Start the Create Policy wizard by following the steps in Creating IAM Policies (Console).

On the Visual editor tab, choose Choose a service. Then choose an AWS service to add to the policy. You can use the search box at the top to limit the results in the list of services. You can choose only one service within a visual editor permission block. To grant access to more than one service, add multiple permission blocks by choosing Add additional permissions.

Choose Select actions and then choose the actions to add to the policy. The visual editor shows the actions available in the service that you selected in the previous step.

You can choose actions in the following ways:

Use check boxes to select all actions for the service or all actions in one of the predefined Access level groups.

Expand each of the Access level groups to choose individual actions.

Choose add actions to type a specific action or use wildcards (*) to specify multiple actions.

By default, the policy that you are creating allows the actions that you choose. To deny the chosen actions instead, choose Switch to deny permissions. Because IAM denies by default, we recommend as a security best practice that you allow permissions to only those actions and resources that a user needs. This is sometimes called "whitelisting." You should create a JSON statement to deny permissions ("blacklisting") only if you want to override a permission separately allowed by another statement or policy. We recommend that you limit the number of deny permissions to a minimum because they can increase the difficulty of troubleshooting permissions.

If the selected service and the actions that you selected in the previous steps do not support choosing specific resources, then All resources is selected for you. In that case, you cannot edit this section.

If you chose one or more actions that support resource-level permissions, then the visual editor lists those resources. You can then choose Resources to specify resources for your policy.

You can choose resources in the following ways:

Choose Add ARN to provide the details about your resource. Instead of typing a value, you can also choose Any to provide permissions for any value for the specified setting. For example, if you selected the Amazon EC2 Read access level group, then the actions in your policy support the instance resource type. You must provide the Region, Account, and InstanceId values for your resource. If you provide your account ID but choose Any for the region and instance ID, then the policy grants permissions to any instance in your account.

Choose Add ARN to specify resources by their Amazon Resource Name (ARN). You can include a wildcard (*) in any field of the ARN (between each pair of colons). For more information, see IAM JSON Policy Elements: Resource.

Choose Any from the far right of the resource section to grant permissions to any resources of a particular type.

Choose All resources to choose all resources for that service.