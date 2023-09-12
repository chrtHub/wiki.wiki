## AWS CLI v2

### Resources
* [User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
* [Install AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

### Session (after setup has been done)
```
aws sso login --profile aaron
```
```
aws sso logout
```

### Setup using SSO

0. Prerequisite: You'll need an AWS Account that (a) is in the Monjo organization, and (b) has appropriate permission to access the AWS Console
1. Browser: Login at [chrtsso.awsapps.com/start](https://chrtsso.awsapps.com/start#/)
2. Browser: Select the AWS Account you want to use to log in to AWS CLI v2 and click "Command line or programmatic access". This will display various types of credentials - we'll just use the first ones in the section named "AWS IAM Identity Center credentials (Recommended)"
3. CLI: run 
   ```
   aws configure sso
   ```
4. CLI: Use the information from your SSO account (displayed in the browser) to answer the CLI prompts (the SSO session name can be whatever)<br />
   a. See more: [SSO token provider configuration](https://docs.aws.amazon.com/cli/latest/userguide/sso-configure-profile-token.html)<br />
   b. Example:

   ```sh
   SSO session name (Recommended): aaron-session
   SSO start URL [None]: https://chrtsso.awsapps.com/start#
   SSO region [None]: us-east-1
   SSO registration scopes [sso:account:access]:
   Attempting to automatically open the SSO authorization page in your default browser.
   If the browser does not open or you wish to use a different device to authorize this request, open the following URL:

   https://device.sso.us-east-1.amazonaws.com/

   Then enter the code:

   TJCP-FRKZ
   ```
5. Browser: login using your username, password, and MFA TOTP
6. Browser: Agree to the prompt like: "Allow botocore-client-monjo-sso to access your data?"
7. CLI: Specify a "default client Region" and "default output format"
   ```sh
   The only AWS account available to you is: ##REDACTED##
   Using the account ID ##REDACTED##
   The only role available to you is: AWSPowerUserAccess
   Using the role name "AWSPowerUserAccess"
   CLI default client Region [None]: us-east-1
   CLI default output format [None]: json
   CLI profile name [AWSPowerUserAccess-##REDACTED##]: aaron
   ```
8. Test it out using a command like `aws s3 ls --profile aaron`
9. Note - a profile in `~/.aws/config` such as `[profile aaron]` can be renamed to `[default]` to prevent needing to type `--profile aaron`

### Configuration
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

## Boto3 (Python SDK)

### Docs
- [Docs](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [PyPI](https://pypi.org/project/boto3/)

### Configuration & Credentials
- Configuration 
 - ...
- Credentials via AWS IAM Identity Center - [docs](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html#aws-iam-identity-center)
  - [GitHub issue](https://github.com/aws/aws-cli/issues/6316)

### Examples
```py
todo
```
- `client` vs. `resource`?

### More
- [AWS Common Runtime (CRT) libraries](https://docs.aws.amazon.com/sdkref/latest/guide/common-runtime.html) - "a base library of the SDKs"
- [botocore](https://botocore.amazonaws.com/v1/documentation/api/latest/index.html) - "a low-level interface to a growing number of Amazon Web Services. Botocore serves as the foundation for the [AWS-CLI](https://github.com/aws/aws-cli/) command line utilities."
