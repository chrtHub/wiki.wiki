## Secrets Manager
```js
import {
  SecretsManagerClient,
  GetSecretValueCommand,
} from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({
  region: "us-east-1",
});
let response;

const secret_name = "/chrt/journal/prod/rds-postgres/password";

try {
  response = await client.send(
    new GetSecretValueCommand({
      SecretId: secret_name,
      VersionStage: "AWSCURRENT", // VersionStage defaults to AWSCURRENT if unspecified
    })
  );
} catch (error) {
  // For a list of exceptions thrown, see
  // https://docs.aws.amazon.com/secretsmanager/latest/apireference/API_GetSecretValue.html
  throw error;
}

const secret = response.SecretString;

// Your code goes here
```

## Parameter Store
* Store parameters using hierarchical structure with option for plaintext or encrypted values
* Using values in server code
```js
// TODO - example
```
* Retrieving values via CLI
```sh
aws ssm get-parameters-by-path --path /chrt --recursive
```
```sh
aws ssm get-parameters-by-path --path /chrt --recursive --with-decryption
```
```sh
aws ssm get-parameters-by-path --path /chrt/journal/prod/rds-postgres
```
```sh
aws ssm get-parameters-by-path --path /chrt/journal/prod/rds-postgres --with-decryption
```