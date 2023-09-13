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

## Accounts and Organizations

- [Organizing AWS Environment Using Multiple Accounts Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment) - 
- [Security Reference Architecture (AWS SRA)](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) - "a holistic set of guidelines for deploying the full complement of AWS security services in a multi-account environment"
- AWS Well-Architected Guidance: [Management and Governance Cloud Environment Guide](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide) - some guidance and lists of tools, e.g. [Control Services](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-guide/aws-controls-and-guardrails-services.html)
- [Best Practices for AWS Organizations Service Control Policies in a Multi-Account Environment](https://aws.amazon.com/blogs/industries/best-practices-for-aws-organizations-service-control-policies-in-a-multi-account-environment/) - blog post

### IAM 
- [User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Security best practice in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- ...


### IAM Identity Center
* [User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
* Permissions are assigned to Roles
* Roles also have a list of trusted principals that can be used to "assume" the role
* Principals can assume roles by authenticating with STS which grants tokens

### Organizations
- [User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- ...

## Sharing Dev, Test, and Prod Environment Resources

- [Development and Test on Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/development-and-test-on-aws/development-and-test-on-aws.html) - published June 29, 2021

### Resource Groups
- [User Guide](https://docs.aws.amazon.com/ARG/latest/userguide/resource-groups.html)
- ...

### Resource Access Manger 
- [User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- Share resources with OUs
- Visibility as if the service was in their account - different than resource-based policy which require explicit reference by ARN for visibility

## CloudTrail Monitoring
* [User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
  * [CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html)