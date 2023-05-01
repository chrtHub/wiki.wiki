## Endpoints
* [Hosted Sign-In Page](https://auth.chrt.com/login?response_type=code&client_id=7j7co4p1u35vbf31ahl09ihfut&redirect_uri=https%3A%2F%2Fchrt.com%2Fcallback
)
```url
https://auth.chrt.com/login
?response_type=code // authorization code grant
&client_id=7j7co4p1u35vbf31ahl09ihfut // User Pools App Client Id
&redirect_uri=https%3A%2F%2Fchrt.com%2Fcallback // URL-encoded callback uri
```
* Cognito Token Endpoint (requires `POST` request)
  * [AWS Docs](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html)
```url
https://auth.chrt.com/oauth2/token
```

## Flow
* Upon sign up, users can choose to authenticate 
  * with a username and password
  * with a Facebook or Google account via OAuth 2.0 flow
* Regardless of authentication method, all users get stored in Cognito User Pools (CUP) user database. It's just that some will have a password while others will leverage a Facebook or Google account and an OAuth 2.0 flow. 
* Since all users are stored in the CUP user database, it's easy to add information to their account, such as what subscription(s) they are currently paying for or perhaps other info such as their zip code. 


#### Authenticated Role
```js
import { fromCognitoIdentityPool } from "@aws-sdk/credential-providers";

import { Polly } from "@aws-sdk/client-polly";
import { getSynthesizeSpeechUrl } from "@aws-sdk/polly-request-presigner";

const REGION = "us-east-1";
const USER_POOL_ID = "us-east-1_nGMFSXaES";
const ID_TOKEN =
  "eyJraWQiOiJ1T1NCV2tnQ0N2S2V1cnhzN2ZzbHExaXo1dFpma0FWZCtMWE5vS3BIcWhRPSIsImFsZyI6IlJTMjU2In0.eyJhdF9oYXNoIjoiMnBsVk9hOXZ1MnVyd1NvcGlOSXdPUSIsInN1YiI6ImMwMTZjNWFlLTY5YTYtNDk2MS1iYWE5LTA3ODM4NjVkMTBkMSIsImlzcyI6Imh0dHBzOlwvXC9jb2duaXRvLWlkcC51cy1lYXN0LTEuYW1hem9uYXdzLmNvbVwvdXMtZWFzdC0xX25HTUZTWGFFUyIsImNvZ25pdG86dXNlcm5hbWUiOiJjMDE2YzVhZS02OWE2LTQ5NjEtYmFhOS0wNzgzODY1ZDEwZDEiLCJvcmlnaW5fanRpIjoiYThjN2ZiYjQtZGQxYi00NWI2LTlkODUtNzlmMTcwOGIwZTIzIiwiYXVkIjoiN2o3Y280cDF1MzV2YmYzMWFobDA5aWhmdXQiLCJldmVudF9pZCI6ImIwYjIwMWYzLTkzNDktNGNhZi1hZGE4LWQxMGI2MmYwMWVlMyIsInRva2VuX3VzZSI6ImlkIiwiYXV0aF90aW1lIjoxNjU5ODk4MzI5LCJleHAiOjE2NTk5MDE5MjksImlhdCI6MTY1OTg5ODMyOSwianRpIjoiOWNmNWM0MmEtZDc3Yi00YzkwLWIyM2UtMTkzOTZiOTRiNDcxIiwiZW1haWwiOiJhYXJvbmNhcnZlcm1haWxAZ21haWwuY29tIn0.B6cWMPzlVjY9_FWYeOlFKkCaF0YrsmVB1C3kJGU-8Xhqb6yocnz4REeZuZXA_4oF3tBPCAG-_SEvXb9NhCFUO_8ic0CJEz7_tabYzR3E8a6qV4vnQOGMLyC3zfTVKlezQ751riYlynk8udRE_AzkIOUh7vgBFgCi0Tnu2F9za3hNxrLKJ4VXfb8OuFYNnvATlvLRZHnSSjaGtOlZ7a8Sj4ydTJw0TNsrecUVspAl_QNLsZiRTkwbK37ISVDboG6qy4yK5tvtSYvYVrIROhSg0Lznl-470jKgVdWlqWHezCwjnIPj6csiqDajz1azoI2S5kb27ApuispeVSOLXQqWgQ";

const client = new Polly({
  region: REGION,
  credentials: fromCognitoIdentityPool({
    clientConfig: { region: REGION }, //-- for CognitoIdentityClient --//
    identityPoolId: "us-east-1:4d74b742-ede3-4fcc-a691-f49ea4bddac0",
    logins: {
      [`cognito-idp.${REGION}.amazonaws.com/${USER_POOL_ID}`]: ID_TOKEN,
    },
  }),
});
```

#### Unauthenticated Role

```js
import { fromCognitoIdentityPool } from "@aws-sdk/credential-providers";

import { Polly } from "@aws-sdk/client-polly";
import { getSynthesizeSpeechUrl } from "@aws-sdk/polly-request-presigner";

let idToken = ""; // TODO - get ID token from URL somehow...

const client = new Polly({
  region: "us-east-1",
  credentials: fromCognitoIdentityPool({
    clientConfig: { region: "us-east-1" }, //-- for CognitoIdentityClient --//
    identityPoolId: "us-east-1:4d74b742-ede3-4fcc-a691-f49ea4bddac0",
    // logins: {
    //   "cognito-idp.us-east-1.amazonaws.com/us-east-1_nGMFSXaES": idToken,
    // }, //-- USER_POOL_ID = us-east-1_nGMFSXaES --//
  }),
});
```

## Cognito ABAC (Attribute-Based Access Control) via IAM and STS

### ABAC for Subscriptions
* Data Subscription Resources - `“DataSubscriptionBoolean”:"true"`
  * API Gateway - polygonStocksAPI_proxy (policy - chrt_polygonStocksAPI_proxy_GET)
* Journal Subscription Resources - `“JournalSubscriptionBoolean”:"true"`
  * Lambda function(s) for retrieving a user's trades from their brokerage
  * DynamoDB table for user trades (with row-based security?)
* Scanner Subscription Resources - `“ScannerSubscriptionBoolean”:"true"`
  * whatever is serving data from kinesis
  * perhaps some API Gateway endpoints with AI models

### One-liner
* Users and resources have a tag key-value pair such as `"dataSubscriptionBoolean":"true"` that are used to determine if a user's temporary credentials (granted by Cognito Identity Pools) will allow a user to perform a given action on a given resource (such as executing a GET request on a particular API Gateway API)

__Attribute__ --(pass via identity provider mapping)--> __Principal Tag__ --(compare for equality of value string)--> __Resource Tag__

### Overview
* All authenticated users to assume the same role: `Cognito_chrtidentitypool20220724Auth_Role`
* Users to have boolean value for the three subscription boolean tags in their User Pool profile
  * somehow synchronized with their current payment information?
* Resources are tagged with key-value pairs such as someSubscriptionBoolean: true
* User attributes and resource tags are compared at the “assume role” runtime to determine what access a user’s temporary credentials will allow
* This setup allows for always checking for a single matching tag between a resource and a user, enabling nested and non-nested configurations of resources and subscriptions

### "Assume role" runtime
* User profiles have information which get included as key-value pair claims in the CUP JWT
* AWS resources have tags
* During the "assume role" step executed by Cognito Identity Pools, "attributes" are used to determine the temporary credentials that the user's session will have
  * The corresponding value for the given "attribute name" key in the user's CUP Id token (JWT format) (not access token?) is used as the corresponding value of the "tag key for principal" key for the "assume role" runtime comparison (determined via the pre-set mapping between "tag key for principal" and "attribute name" for a given identity provider in an identity pool)

## ABAC for AWS Services
* [Using tags to control access to API Gateway resources](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-tagging-iam-policy.html)

### ABAC attributes
* Setting attributes on user accounts which can be mapped to "tag key for principal" field and resolved and as variables in IAM conditions, e.g. `"${aws:PrincipalTag/sub}"` or `"${aws:PrincipalTag/journalSubscription}"`

## Cognito Packages (which to use??)
* `@aws-sdk/client-cognito-identity-provider`
  * __use:__ Amazon Cognito User Pools
  * __description:__ 
  * __example:__  
* `amazon-cognito-identity-js`

## Cognito in the React bundle
* TODO - walk thru implementation

## Federated Identity Providers
* Cognito User Pools - TODO
* Google - TODO add dev account and app name, OAuth redirect URI
* Facebook - TODO add dev account and app name, OAuth redirect URI

## Enabling SSO for users (registration with various SSO application catalogs)
* DUO - TODO
* Okta / Auth0 - TODO

## Diagrams

### Authentication --> IAM Role and temporary credentials --> AWS SDK
![cognito flow diagram](https://user-images.githubusercontent.com/59704103/182394561-b7fbe901-cc69-43b5-907c-a5cad7037e9c.png)

## OAuth 2.0
__Example:__ User is Aaron, OAuth 2.0 service is provided by Google, and Yelp is trying to access Aaron's Google Contacts
  * __Resource Owner__ - Aaron because the contacts belong to Aaron
  * __Client__ - Yelp because it's the "client" of the OAuth service which is being provided by Google
  * __Authorization server__ - the server reached at the URL accounts.google.com which is where Aaron (1) is logged in or logs in, and (2) provides consent to Yelp to access Aaron's Google Contacts - this is done via a "consent" screen provided by Google
  * __Resource server__ - API or system that stores the Google Contacts
  * __Authorization grant__ - thing that proves that the user Aaron granted authorization to Yelp to access Google Contacts
  * __Redirect URI__ - the location that the OAuth server sends the authorization grant if it's consented to by Aaron
  * __Access token__ - key used to access resource server

### JWT as tamper-proof information (DRAFT)
By means of being digitally signed and sent as an encrypted string that can be decoded by anyone, but if any character in the string changes, the encrypted version hashes to a totally new value. It's too hard to create a forged token by means of starting with the hashed value and going backwards. So when a JWT is received, it's digital signature and hashed nature let's the receiver know it's not been tampered with. 

So a service can send a user a token and the user can send it to another service and that service knows it has not been tampered with. 

### OAuth 2.0 Resources
* [AWS Web Identity Federation Playground](https://web-identity-federation-playground.s3.amazonaws.com/index.html)
* [Understanding Amazon Cognito user pool OAuth 2.0 grants](https://aws.amazon.com/blogs/mobile/understanding-amazon-cognito-user-pool-oauth-2-0-grants/)
* [OAuth 2.0 and OpenID Connect (in plain English)](https://youtu.be/996OiexHze0)
* [OAuth 2.0 course (Udemy)](https://www.udemy.com/course/oauth-2-simplified)