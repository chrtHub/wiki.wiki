* [REST API as an Amazon S3 proxy](https://docs.aws.amazon.com/apigateway/latest/developerguide/integrating-api-with-aws-services-s3.html)
* [API Gateway Proxy for S3 with subdirectories](https://stackoverflow.com/questions/50600893/api-gateway-proxy-for-s3-with-subdirectories)
* [Enabling binary support for API Gateway APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-payload-encodings-configure-with-console.html)
* [Upload files that are blocked by AWS WAF](https://aws.amazon.com/premiumsupport/knowledge-center/waf-upload-blocked-files/)

### chrtS3 API 
* Make requests to a URL like `https://chrts3.chrt.com/${s3_bucket_name}/${file_name_url_encoded}`
  * Url encode filenames by using “%2F” for “/” 
* Within the chrtS3 API, must create a resource for `s3_bucket_name` with methods such as PUT, GET, and DELETE
  * Use a path override like {bucket}/{object}
  * For each method's integration request, add mappings for URL Path Parameters 'bucket' and 'object'
    * bucket is mapped from a static value of the bucket name (e.g. ‘chrt-user-trading-data-files’)
    * object is mapped from `method.request.path.object` 
    * (see chrt-user-trading-data-files method integration requests for a working example)
```
https://chrts3.chrt.com/chrt-user-trading-data-files/${cognito_sub}%2F${brokerage}%2F${filename}
```
```
https://chrts3.chrt.com/chrt-user-trading-data-files/23cff1c0-adf9-4da9-84af-6fc98aa4ad37%2Ftd_ameritrade%2FTD_Ameritrade_Tyler_Hervey_2021-07-22.csv
```

#### Lambda Authorizer
* <<>>

### S3 object metadata and resource paths
* [System-defined object metadata](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html)
  * `Last-Modified`
  * `Content-Length`
  * `Content-Type`
  * `x-amz-checksum-sha256` - this has to be [enabled](https://aws.amazon.com/blogs/aws/new-additional-checksum-algorithms-for-amazon-s3/), not sure what the default algo is, maybe MD5?
* Custom metadata values to set for each object upon upload
  * key: `x-amz-meta-brokerage`, value: brokerage name from mapping listed below
  * key: `x-amz-meta-brokerage-verified`, value: `true` or `false`
* Brokerage name mapping
  * TD Ameritrade - `td_ameritrade`
  * TradeZero - `tradezero`
  * WeBull - `webull`
* Resource paths
  * `COGNITO_SUB/BROKERAGE_NAME/FILE_NAME`
  * e.g. `23cff1c0-adf9-4da9-84af-6fc98aa4ad37/td_ameritrade/TD_Ameritrade_Tyler_Hervey_2021-07-22.csv`


