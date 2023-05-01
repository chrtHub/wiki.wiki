# AWS-SDK-JS-V3

## Docs and Dev Guide
* [AWS-SDK-JS-v3 Documentation](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/index.html)
* [AWS-SDK-JS-V3 Dev Guide](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html)
* [AWS-SDK-JS-V3 Calling Services](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/working-with-services.html)

## Using Clients
* Note - AWS-SDK-JS-V3 has no global client config - must config each client (have not confirmed this)

### Pattern: async-await + client-send-command
```js
try {
  const data = await client.send(command);
  // process data.
} catch (error) {
  // error handling.
} finally {
  // finally.
}
```

### DyanamoDB CreateTableCommmand example (have not tested this) TODO - update to React
```js
import { DynamoDB, CreateTableCommand } from "@aws-sdk/client-dynamodb";
const dynamodb = new DynamoDB({ region: "us-east-1" });

let tableParams = {
  Table: "TABLE_NAME",
};

(async function () {
  try {
    const data = await dynamodb.send(new CreateTableCommand(tableParams));
    console.log("Success", data);
  } catch (err) {
    console.log("Error", err);
  }
})();

```

### DynamoDB ListTablesCommand example (have not tested this) TODO - update to React
```js
const { DynamoDBClient, ListTablesCommand } = require("@aws-sdk/client-dynamodb");

(async () => {
  const client = new DynamoDBClient({ region: "us-west-2" });
  const command = new ListTablesCommand({});
  try {
    const results = await client.send(command);
    console.log(results.TableNames.join("\n"));
  } catch (err) {
    console.error(err);
  }
})();
```

### S3 example
```js
// TODO
```

## npm package and code samples
* [aws-sdk - npm](https://www.npmjs.com/package/aws-sdk)
* [AWS-SDK-JS-V3 Code Samples](https://docs.aws.amazon.com/code-samples/latest/catalog/code-catalog-javascriptv3.html)
* [AWS-SDK-JS-V3 Code Samples GitHub](https://github.com/awsdocs/aws-doc-sdk-examples/tree/main/javascriptv3/example_code)

## Tools used by the SDK
* [Smithy](https://awslabs.github.io/smithy/) - "A language for defining services and SDKs"
* [Typedoc](https://typedoc.org/) - "A documentation generator for TypeScript projects"

## Relevant tutorials
* [WornOffKeys AWS Tutorials](https://www.youtube.com/playlist?list=PLaxxQQak6D_fPPkcKP1e75LvYEPipBNlw)
* [WornOffKeys Software Company Tutorials](https://www.youtube.com/playlist?list=PLaxxQQak6D_d5lL4zJ2D1fFK_U_24KY6E)
* [WornOffKeys Cognito Tutorials](https://www.youtube.com/playlist?list=PLaxxQQak6D_eARpHp6JdMq3rvD5A-WU9N)

# AWS CLI
* [User Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
* [Installing latest version of CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
  * `which aws` - show path location of aws-cli
  * `aws --version` - show aws-cli semver version
* [SDK / CLI setup](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html)
  * Use `aws configure` to input SDK-required __Access Key ID__ + __Secret Key__ (and sometimes a Session ID) gotten from AWS IAM
* View credentials and config file: 
  * `open ~/.aws/credentials`
  * `open ~/.aws/config`