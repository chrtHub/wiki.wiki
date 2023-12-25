## Pre-req
- A frontend SPA that you want to deploy
- GitHub Repo
- AWS Account

## The Setup

- AWS Route 53 - Domain name, Hosted Zone, and DNS Records
  - ...
- CodePipeline
  - ...
- CloudFront CDN
  - ...

## End State

**User Experience**
- user requests your site, e.g. aaronmaxcarver.com
- DNS records for that domain point to the CloudFront CDN distribution
- CloudFront receives the request and returns the bundle to the user
  - if the cache is valid, the request comes from cache
  - otherwise, the local POP (point of presence) will make a request to the "origin", which is the S3 bucket
- this is testable by pinging your site from many locations on Earth via the service [geotraceroute](https://geotraceroute.com/)

**Dev Experience**
- You update your SPA, e.g. a React app using Vite build tooling
- You create a commit and a pull request
- Upon merging to the 'main' branch, GitHub notifies CodePipeline that there's been an update to your repo
- CodePipeline pulls the newest code in the main branch
- Pending any manual review or testing requirements, the build process uses the `buildspec.yml` file to build a new bundle
- The bundle is deployed by saving it to S3 and creating a cache invalidation for the CloudFront distribution

