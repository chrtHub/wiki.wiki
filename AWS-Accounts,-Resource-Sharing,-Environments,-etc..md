## Accessing Resources

### Sign In to the AWS Console:
- As a SSO User - [chrtsso.awsapps.com/start](https://chrtsso.awsapps.com/start)
- As an IAM User - [signin.aws.amazon.com](https://signin.aws.amazon.com/)

### Sign in to Apps via SSO:
* AWS - TODO
* GitHub - TODO
* Google Workspace - TODO
* Stripe - TODO
* Zoom - TODO
  * requires 10 paid users to use SSO and custom subdomain url

## Accounts and Resource Sharing

- [Organizing AWS Environment Using Multiple Accounts Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment) - published March 15, 2023
- [Management and Governance Cloud Environment Guide](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide) - some guidance and lists of tools, e.g. [Control Services](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide/aws-controls-and-guardrails-services.html)

### IAM 
- [User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- ...

### IAM Identity Center
* [User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
* Permissions are assigned to Roles
* Roles also have a list of trusted principals that can be used to "assume" the role
* Principals can assume roles by authenticating with STS which grants tokens

### Organizations
- [User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- ...

## Resources in Dev, Test, and Prod Environments

- [Development and Test on Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/development-and-test-on-aws/development-and-test-on-aws.html) - published June 29, 2021

### Resource Groups
- [User Guide](https://docs.aws.amazon.com/ARG/latest/userguide/resource-groups.html)
- ...

### Resource Access Manger 
- [User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- Share resources with OUs
- Visibility as if the service was in their account - different than resource-based policy which require explicit reference by ARN for visibility

## Security best practice in IAM
**[User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)** - updated July 14th, 2022
- Require human users to use federation with an identity provider to access AWS using temporary credentials
- Require workloads to use temporary credentials with IAM roles to access AWS
- Require multi-factor authentication (MFA)
- Rotate access keys regularly for use cases that require long-term credentials
- Safeguard your root user credentials and don't use them for everyday tasks
- Apply least-privilege permissions
- Get started with AWS managed policies and move toward least-privilege permissions
- Use IAM Access Analyzer to generate least-privilege policies based on access activity
- Regularly review and remove unused users, roles, permissions, policies, and credentials
- Use conditions in IAM policies to further restrict access
- Verify public and cross-account access to resources with IAM Access Analyzer
- Use IAM Access Analyzer to validate your IAM policies to ensure secure and functional permissions
- Establish permissions guardrails across multiple accounts
- Use permissions boundaries to delegate permissions management within an account

## Monitoring
* CloudTrail - [User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
  * [CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html)

## Policies and Permissions
* [Cedar](https://www.cedarpolicy.com/en) - "Cedar is a language for defining permissions as policies"
* [Using Open Source Cedar to Write and Enforce Custom Authorization Policies](https://aws.amazon.com/blogs/opensource/using-open-source-cedar-to-write-and-enforce-custom-authorization-policies/)
* [Amazon Verified Permissions](https://aws.amazon.com/verified-permissions/)