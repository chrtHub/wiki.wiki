# AWS CLI v2

* [User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
* [Install AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

## Start a Session (after setup has been done)
- Uses or starts a session in the browser - only use the "staging" environment account for CLI v2 sessions (ought to be the only profile set up in `~/.aws/config`)
```
aws sso login # to use the 'default' profile
aws sso login --profile aaron # to use a profile named 'aaron'
```
- Logout
```
aws sso logout
```

## View the AWS CLI SSO Configuration file
```sh
# find the CLI path
which aws
# find the CLI version
aws --version
# open the credentials file (ought to be empty - use SSO login only)
open ~/.aws/credentials
# open the config file - out to have SSO profile(s) information
open ~/.aws/config
```

## Set Up using IAM Identity Center (f/k/a SSO) ([Configure the AWS CLI to use AWS IAM Identity Center](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html))
0. Prerequisite: You'll need an AWS Account that (a) is in the Monjo organization, and (b) has appropriate permission to access the AWS Console
1. **Complete first for the "staging" account, then for the "prod" account. Then end result, viewable with `open ~/.aws/config`, will look similar to this:**
```
[sso-session aaron-staging]
sso_start_url = https://monjo.awsapps.com/start#
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile staging]
sso_session = aaron-staging
sso_account_id = 432143214321
sso_role_name = workload-a-staging_PowerUser
region = us-east-1
output = json

[sso-session aaron-prod]
sso_start_url = https://monjo.awsapps.com/start#
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile prod]
sso_session = aaron-prod
sso_account_id = 123412341234
sso_role_name = workload-a-prod_PowerUser
region = us-east-1
output = json
```
2. Browser: Login at [monjo.awsapps.com/start](https://monjo.awsapps.com/start#/)
3. Browser: Select the AWS Account you want to use to log in to AWS CLI v2 and click "Command line or programmatic access". This will display various types of credentials - we'll just use the first ones in the section named "AWS IAM Identity Center credentials (Recommended)"
4. CLI: run 
   ```
   aws configure sso
   ```
5. CLI: Use the information from your SSO account (displayed in the browser) to answer the CLI prompts (the SSO session name can be whatever)<br />
   a. See more: [SSO token provider configuration](https://docs.aws.amazon.com/cli/latest/userguide/sso-configure-profile-token.html)<br />
   b. Example:

   ```sh
   SSO session name (Recommended): aaron
   SSO start URL [None]: https://monjo.awsapps.com/start#
   SSO region [None]: us-east-1
   SSO registration scopes [sso:account:access]:
   Attempting to automatically open the SSO authorization page in your default browser.
   If the browser does not open or you wish to use a different device to authorize this request, open the following URL:

   https://device.sso.us-east-1.amazonaws.com/

   Then enter the code:

   TJCP-FRKZ
   ```
6. Browser: login using your username, password, and MFA TOTP
7. Browser: Agree to the prompt like: "Allow botocore-client-monjo-sso to access your data?"
8. CLI: Choose an account and enter appropriate responses
   ```sh
   There are 2 AWS accounts available to you.
   Using the account ID ##REDACTED##
   The only role available to you is: workload-a-prod_PowerUser
   Using the role name "workload-a-prod_PowerUser"
   ```
9. CLI: Set *"CLI default client Region"* to `us-east-1`, *"CLI default output format"* to `json`, and *"CLI profile name [...]"* to `default`
   ```sh
   CLI default client Region [None]: us-east-1
   CLI default output format [None]: json
   CLI profile name [AWSPowerUserAccess-##REDACTED##]: default
   ```
10. Test it out using a command like `aws sts get-caller-identity --profile xxx` or `aws s3 ls --profile xxx` (will return nothing if no S3 files exist in the account)

## Boto3 (Python SDK)

### Docs
- [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
  - Configure via [AWS IAM Identity Center](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html#aws-iam-identity-center)
- [PyPI](https://pypi.org/project/boto3/)

### Use
0. Set up AWS CLI v2 with SSO credentials as described above
1. Run a virtual environment via `pipenv shell` then run python shell via `python`
![pipenv and python shell](https://github.com/chrtHub/wiki/assets/59704103/f02081b7-565b-4e41-b1e7-4001787d96c2)
2. Type the following into the Python shell:
```
import boto3
s3 = boto3.resource('s3')
for bucket in s3.buckets.all():
  print(bucket.name)
```
3. If you have S3 buckets in your account, they ought to be printed out like: <br />
![boto3 s3](https://github.com/chrtHub/wiki/assets/59704103/4d8d45d2-afd8-4126-9346-aae851f436f2)

### Examples
```py
# todo
import boto3
s3 = boto3.resource("s3")
for bucket in s3.buckets.all():
    print(bucket.name)
```

### More
- [AWS Common Runtime (CRT) libraries](https://docs.aws.amazon.com/sdkref/latest/guide/common-runtime.html) - "a base library of the SDKs"
- [botocore](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) - "a low-level interface to a growing number of Amazon Web Services. Botocore serves as the foundation for the [AWS-CLI](https://github.com/aws/aws-cli/) command line utilities."
