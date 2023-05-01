## CodePipeline
* `aws codepipeline get-pipeline --name PIPELINE_NAME` (replace PIPELINE_NAME)
* `aws codepipeline update-pipeline --cli-input-json file://FILENAME.json` (replace FILENAME)
  * note - remove entire metatdata object retrieved in json file from `get-pipeline` command because it cannot be updated with this command and will fail the `update-pipeline` command execution
* `aws codepipeline start-pipeline-execution --name PIPELINE_NAME` (replace PIPELINE_NAME)

### EC2
* Install CodeDeploy agent onto EC2 instances - use in EC2 wizard --> "3. Configure Instance Details" --> "Advanced Details" --> "User data"<br>
`#!/bin/bash`<br>
`yum -y update`<br>
`yum install -y ruby`<br>
`yum install -y aws-cli`<br>
`cd /home/ec2-user`<br>
`wget https://aws-codedeploy-us-east-1.s3.us-east-1.amazonaws.com/latest/install`<br>
`chmod +x ./install`<br>
`./install auto`<br>

## Build Specification (buildspec.yml)
* [AWS buildspec.yml reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
* [JSON to YAML converter ](https://www.json2yaml.com/)
* [YAML Zero to Master](https://www.udemy.com/course/yaml-zero-to-master) - Udemy course to learn YAML

## CodeArtifact
**Connecting to CodeArtifact from a CodePipeline via buildspec.yml:**
* In 'phases', 'install', 'commands' include (replacing 'my-domain' and 'my-repo' and '897621100871') - <br>`      - aws codeartifact login --tool npm --domain my-domain --domain-owner 897621100871 --repository my-repo`

**Connecting to CodeArtifact from the AWS CLI:**
* Connect to CodeArtifact repo (and through upstream repos including npm) - <br>`aws codeartifact login --tool npm --domain my-domain --domain-owner 897621100871 --repository my-repo`<br>
* Check npm registry connection - `npm -d ping`<br>
* Reset npm registry connection - `npm config set registry https://registry.npmjs.com/`<br>
* Check again :) - `npm -d ping`<br>



## SRC Stack (S3 Bucket + React App + CloudFront CDN)
* Deployment Video - [Automated CICD pipeline for simple app (SPA with no server/API/DB)](https://www.youtube.com/watch?v=DFCNV77__w4)
* **S3 Bucket** 
  * I/O
    * receives files from CodePipeline
    * serves files via HTTP to CloudFront CDN
  * Details
    * S3 stores files in 3+ availability zones, strong read-after-write consistency for PUT (and DELETE) requests, and atomic updates
    * versioned bucket allows reverting to any previous version of any object stored in the bucket 
* **React App**
  * I/O
    * receives onClick event from uses, changes from dark theme to light theme
    * sends no HTTP requests to server (or serverless functions) or database
  * Details 
    * created with `npx create-react-app app-name`
    * Material UI components
* **CloudFront CDN**
  * I/O
    * receives files from S3 Bucket
    * serves files in response to web traffic hitting an API Gateway endpoint for the hosted zone(?)
  * Details
    * ~100 edge locations in US
    * ~300 edge locations worldwide

## Browser, CICD, DNS

* **Browser** 
  * JavaScript, running in browser's JavaScript engine, renders HTML page and runs SPA scripts in the client
  * No server or database, thus this site is very limited as-is

* **CICD** 
  * CodePipeline
    * CodePipeline used as CICD coordination service
    * Node.js environment + Docker container + Linux Virtual Machine provisioned by CodePipeline
  * Source Stage
    * All changes to the GitHub repo's `main` branch trigger an execution of CodePipeline
    * Source code is stored in CodePipeline S3 bucket for source artifacts
    * npm packages have been stored in CodeArtifact and are installed, pulling from npm if missing
  * Build Stage
    * Jest unit testing - `junit.xml` for test reports and `coverage/clover.xml` for coverage reports
    * Build - outputs build artifacts to CodePipeline S3 Bucket for build artifacts
    * CloudFront cache invalidation

  * Deploy Stage
    * Build artifacts are sent to versioned S3 bucket associated with CloudFront distribution

* **DNS Hosted Zone**
  * Using a Route 53 DNS alias record from root domain and any alternate domains to `distribution domain name` provisioned by CloudFront
    * SSL/TLS certificate required for primary domain and any alternate domain that redirects to distribution domain name
  * Edge locations serve site

## CloudFront
* [Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
* TODO - passing path parameters to an SPA (such as a React app using React Router)