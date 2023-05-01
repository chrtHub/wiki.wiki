## AWS IAM
* [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
* Root user - Aaron Carver
* IAM Administrator - Aaron Carver
* [AWS Policy Simulator](https://policysim.aws.amazon.com/)
* [Actions, resources, and condition keys for AWS services](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_actions-resources-contextkeys.html)
  * [Controlling access during AWS requests](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_tags.html#access_tags_control-requests)
  * [`aws:RequestTag/tag-key` as condition key](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-requesttag)

## AWS SSO
* [AWS SSO User Guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)

### Federated Apps/Sites
* AWS - TODO
* GitHub - TODO
  * waiting to see if I can get the organization github.com/chrt to set up users, repos, payments, and SSO there
* Stripe - TODO
* Zoom - TODO
  * admin - aaron@chrt.com
  * requires 10 paid users to use SSO and chrt.zoom.com login page
* Slack - TODO
* Google Workspace - TODO
* Intercom - ???
* Crunchbase - 

__Maybe services to use in the future:__
* Plaid

## AWS Control Tower
* [Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide)
* Configuration - TODO
* Process for adding accounts or attaching roles to accounts (??) TODO
* [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
* Some services that can be used in an organization: 
  * __Amazon GuardDuty__ - _threat detection service that continuously monitors for malicious activity and unauthorized behavior to protect your Amazon Web Services accounts, workloads, and data stored in Amazon S3_
  * __Amazon Macie__ - _data security and data privacy service that uses machine learning and pattern matching to discover and protect your sensitive data in AWS_
  * __IAM Access Analyzer__ - _helps you identify the resources in your organization and accounts, such as Amazon S3 buckets or IAM roles, shared with an external entity_
  * __AWS Firewall Manager__ - _security management service which allows you to centrally configure and manage firewall rules across your accounts and applications in AWS Organizations_
  * __AWS Config__ - _assess, audit, and evaluate the configurations of your AWS resources_

## AWS CloudTrail
* CloudTrail - [User Guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
  * [CloudTrail Insights](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-insights-events-with-cloudtrail.html)
