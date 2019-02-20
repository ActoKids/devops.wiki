
How to create a policy and attach it to the group:
To start creating a new policy (console)

- Sign in to the AWS Management Console and open the IAM console at https://console.aws.amazon.com/iam/.

- In the navigation pane on the left, choose Policies.

- If this is your first time choosing Policies, the Welcome to Managed Policies page appears. Choose Get Started.

- Choose Create policy.

Choose one of the following ways to create the policy. Then follow the steps in the corresponding procedure:

- Importing Existing Managed Policies

- Creating Policies with the Visual Editor

- Creating Policies on the JSON Tab

An easy way to create a new policy is to import an existing managed policy within your account that has at least some of the permissions that you need. You can then customize the policy to match it to your new requirements.

**Preferable way of creating a new policy is to use visual editor.**

Link for creation of policies in AWS:
https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create.html

To attach a policy to a group (console):

1. In the navigation pane, select Policies.

2. In the list of policies, select the check box next to the name of the policy to attach. You can use the Filter menu and the search box to filter the list of policies.

3. Click Policy actions, then click Attach.

4. For Filter, choose All Types, then click Groups.

5. Select the check box next to the name of the group to attach the policy to, then click Attach policy.

A way to test out the group policies is to use IAM Policy Simulator.
To test out with policy simulator go to the group in IAM, select the group, click the Permission and select the  Simulate Policy in Actions.
Image of IAM Policy Simulator:
![](https://github.com/bmenaz/test/blob/master/UIpolicyCMTest.png)
