draft - Aug 30, 2022, 8:03PM

## IAM ABAC for subscription-only access to (1) web services via AWS-SDK-JS-V3 and (2) resources via API Gateway

* **IAM policy:** EventBridge cron job —> Lambda → Update IAM policy daily at 12:01AM CT (to use unix_timestamp_for_today_12:01AM_CT)
* **CUP attribute:** Stripe subscription change event —> Stripe webhook —> EventBridge —> Lambda?? —> update CUP attribute “custom:journalSubscription” to unix timestamp for following month, 3rd day, 11:59PM CT
* **ABAC via SDK:** IAM policy with Condition: {“DateGreaterThan": {"aws:PrincipalTag/journalSubscription”: “unix_timestamp_for_today_12:01AM_CT”}}
  * checks that the journalSubscription expiration timestamp is greater than today at 12:01AM Central Time 
* **ABAC via APIGW:** Lambda authorizer validates custom attributes of CUP JWT
```js
customJwtCheck: async ({ header, payload, jwk }) => {
  if (parseInt(payload["custom:dataSubscription”]) < unix_timestamp_for_today_12:01AM_CT) {
    throw new Error(
      "data subscription expired or perhaps null”
    );
  }
}
```
* **CUP “Users” attributes**
  * add an attribute called “stripeID”
* **Stripe “customer” attributes**
  * email : Cognito email value
  * customer name: Cognito name value
  * internal customer id: Cognito “sub” value

#### TODO 
* Cognito trigger to have users accept ToS and Privacy Statement? How to keep records??
* Create a new Stripe customer when a CUP User is created (and sync attributes)
  * Cognito Post confirmation Lambda trigger —> EventBridge event(?) —> create Stripe customer and synchronize attributes between Cognito and Stripe 
    * pass Cognito “sub” attribute to Stripe to be stored as Stripe “metadata.cognitoSub”(?)
    * then get the Stripe “customer . id” and store it as the Cognito “custom:stripeCustomerID” attribute
  * Cognito Post confirmation Lambda trigger resources
    * Docs - https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-post-confirmation.html 
    * Tutorial - https://youtu.be/xCFhQKD8DJM?t=785
* Stripe webhook —> Lambda fURL for EventBridge —> Lambda to update CUP User custom attribute subscription timestamps, e.g. “custom:journalSubscription”: “1661835660”
  * think through event list:
    * need any event that results in a change to a subscription timestamp
    * what else?
```
customer.created
customer.subscription.created
customer.subscription.trial_will_end
customer.subscription.updated
invoice.created
invoice.finalization_failed
invoice.finalized
invoice.paid
invoice.payment_action_required
invoice.payment_failed
invoice.upcoming
invoice.updated
payment_intent.created
payment_intent.succeeded
```
* Create cron job for EventBridge to update IAM policy daily at 12:01AM CT
  * how to monitor this? Daily report, with alert on the 4th of the month? 
* Email notifications - payment upcoming, payment success, payment failures, etc.
  * Leverage Stripe where possible

## Questions
* what about storing data such as all payments made by a stripe customer? How to store, where to store??

