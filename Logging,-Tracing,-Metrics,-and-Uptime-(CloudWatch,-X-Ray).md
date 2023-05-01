### Concepts
* __Logging (logs)__ - recording information about an individual event when the event occurs
  * TODO - Example
* __Tracing (traces)__ - recording end-to-end and per-service performance for a task carried out by an application. Often used to debug an application or increase its performance because traces measure performance of each service used for a task.
  * Traces consist of "segments" (actions of a service) and "subsegments" (a service calling an external service or performing processing steps)
  * TODO - Example
* __Metrics__ - quantitative measures calculated by aggregating log data
  * TODO - Example

## Logging - CloudWatch
* [User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
* [CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html) - send "synthetic" requests through one's web services stack to monitor performance
* [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
* [CloudWatch ServiceLens](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ServiceLens.html)
* [CloudWatch RUM (Real User Monitoring)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-RUM.html)
* Route 53 - [Public DNS Query logging](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/query-logs.html)

## Tracing - AWS X-Ray
* [Developer Guide](https://docs.aws.amazon.com/xray/latest/devguide/aws-xray.html)
  * [X-Ray SDK for Node.js](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-nodejs.html)

## Metrics
* TODO 

## Uptime
* TODO

