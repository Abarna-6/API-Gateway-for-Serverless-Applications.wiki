#   Major Ideology behind using of Amazon API Gateway for Serverless Application
For serverless Applications, I prefer usage of Amazon Gateway Applications because of the following reasons,
> Design
> * Designing APIs
> * Managing Access to your APIs

> Build and Maintain
> * Building and Deploying APIs 
> * Monitoring and Troubleshooting your APIs
> * Data Mapping and Request Validation

> API Management Challenges
> * Handling API calls in a serverless application
> * Working with multiple API versions and environments
> * Controlling access and authorization
> * Managing traffic spikes
> * Monitoring third-party access

Amazon API Gateway Simplifies API Management for Serverless Applications

> API Gateway is a  fully managed API service that allows you to define, deploy, and manage APIs that scale without having to manage your own underlying infrastructure. API Gateway provides:
> * RESTful application programming interfaces (APIs)
> * Tight integration with AWS Lambda
> * Out-of-the-box monitoring and logging that is integrated with Amazon CloudWatch
> * Support for tracking the cost of calls made to your APIs
> * Pricing based on calls made to your APIs (plus standard transfer out rates)
![](https://s3.amazonaws.com/CAPS-SSE/soju/e261/29dab3dd-781a-4964-ad91-60d62230c02d/SOJU_IMAGE?versionId=vaQFN3fFpq8x7rCk.DtytaVHqrDzPVg5&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T024405Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=9c6f976c17f7e4001343982283741c92b34872f460d4c23925c44726df850dd5)

**API clients**
API clients might be mobile applications, web applications, or third-party services that need to talk to your API.

Once the request hits API Gateway, your API’s integration configuration determines how to send the request to the backend.

> For serverless applications,  an API Gateway endpoint typically triggers an AWS Lambda function.
> You can also use API Gateway in front of server products, as a proxy to public http endpoints, and for hybrid use cases where you want to invoke applications on-premises.

> **CloudWatch Metrics and Logs**
> Once the backend has processed the request, the API call metrics are logged in Amazon CloudWatch, and the requested content is returned to the client. 

# **API Gateway Endpoint**
Before you start writing your APIs, you'll need to decide the type of endpoint that makes sense for the traffic and usage patterns you anticipate. 

**Edge-optimized Endpoint**
Designed to help you reduce client latency from anywhere on the internet:

If you choose an edge-optimized endpoint, API Gateway will automatically configure a CloudFront distribution that’s fully managed to provide lower latency access to your API.
This setup reduces your first hit latency.
The other benefit of using a managed CloudFront distribution is that you don’t have to pay for or manage it separately from API Gateway.

***
# **Configure Caching per API stage**
Stages are covered in the Build and Deploy APIs Section, but a stage is a named reference to a specific API deployment.  Configuration choices include:
**Provision between 0.5GB and 237GB of cache**
When you enable caching, you can configure the size of the cache anywhere from half a gig to 237 gigabytes, and you can also configure and customize the maximum TTL for each cache entry. 
**Set Time to Live (TTL) in seconds**
The default TTL value for API caching is 300 seconds. The maximum TTL value is 3600 seconds. When you set TTL=0, caching becomes disabled within API Gateway.
**Enable encryption of cache data**
* You can also encrypt the cached data if you need to. 
**Only GET methods will be cached**
* When you enable caching in a stage's cache settings, only GET methods are cached. We recommend that you don’t cache other types of calls unless you have very specific reasons. 
* Configure per Method
* You can override stage-level settings for individual methods.  Enable or disable caching for specific methods, increase or decrease the TTL, or turn encryption on or off for cached responses.
* You can also use parameters in the method to form cache keys so that API Gateway caches the method's responses depending on the parameter values used.
**# Managing the API Gateway Cache**
Caching is charged at an hourly rate
* Keep in mind that data caching is charged at an hourly rate that is dependent on the cache size you select, regardless of the number of API calls being cached. So be thoughtful in choosing the cache size, and consider the amount of data you intend to cache. 
# **Two ways to verify caching**

CloudWatch metrics: CacheHitCount and CacheMissCount
Create aTimestamp and include it in your API Response
# **Anatomy of the API call**
**The Base API Invoke URL Follows a Pattern**
When you deploy your API, you deploy to a stage. At that point, a base URI is generated and displayed on the API stage editor. That base URI is called the Invoke URL, and it will look like this example.
![](https://s3.amazonaws.com/CAPS-SSE/soju/a666/3e0ae73c-5351-4e31-9c04-8026f6348eee/SOJU_IMAGE?versionId=4D2k8MAt1d60jPSIzCsD53nBucUyEL7w&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025920Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=a06eba0dd0fe3f1ebb15f5de7418ebaa09d68f7beaa47e9859dd03df1f9fb793)

# 1 Unique ID 
The URL starts with a unique ID generated by AWS
# **2 AWS Region**
The URL includes the AWS region where the API is deployed. 
# **3 Stage**
The URL includes the deployment stage of the API
# **4 Resource**
The last part of the URL may include a resource and a resource path. 
# **Steps to Build an API with API Gateway**
The basic steps for creating an API from the API Gateway console can be mapped directly to the API breakdown of the invoke URL:
**Create the API**
![](https://s3.amazonaws.com/CAPS-SSE/soju/3696/e241286d-f1ef-4421-a11f-10df7b0e82f6/SOJU_IMAGE?versionId=Qxm43EyKx6qeUqSLIpchGjlWD1jbS_S6&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025939Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=8e14f4d1a46d30b60185340277cf1330a86fe197a13eae6ec92f86fcf1742340)
**Create and name API**
Choose the Create API option from the console. The other key selection you must make to save your API is the Endpoint type. 
When you save your API, AWS generates a unique ID for that API name, which becomes part of the hostname in the invoke URL.
![](https://s3.amazonaws.com/CAPS-SSE/soju/1a26/219f4d61-c8e6-43d8-8072-1a3c9d0fd789/SOJU_IMAGE?versionId=G3nPs_urAR2J5pEd9OOHT4GGp29XKEc6&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025939Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=79babb5720ed9d729ad810bdcb958d8e236a565e43b34f1a1dccd45b30db6951)
**Add Resources**
Use the Actions/Create Resource option to create a resource. 
You can create parent-child relationships among your resources for an API, and you can specify path parameters using curly brackets.
![](https://s3.amazonaws.com/CAPS-SSE/soju/2522/9c51eae6-5434-4ff5-ac8a-7b8fef29e615/SOJU_IMAGE?versionId=Wi2qBrdgFoC4Fcw6w4tZA9aeEUkn77f4&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025940Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=be1d3107c3c2aea4af92f4aea03f8e6bcf023c825b1ffb3ac778def99f5ff0c0)
**Configure Resource as Proxy**
If you choose this option,  it will automatically create a special HTTP method called “Any.” A proxy resource is expressed by a special resource path parameter of {proxy+}, often referred to as a greedy path parameter. The + sign indicates whichever child resources are appended to it.
![](https://s3.amazonaws.com/CAPS-SSE/soju/8107/6c710458-83e4-43ba-8c3c-ebebf5a97c33/SOJU_IMAGE?versionId=uhAWph2oqpmbFuzmNJDWbRGePm36FpVz&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025940Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=f7382d066f5822bc1bf37f7bf778f93de1f956a302aaefad4191ded81799c4dd)
**Create Method**
Select Create Method from the Action menu, you’ll be prompted to choose an HTTP verb. Once that’s done, you’ll be prompted to complete the other setup items, including timeout and integration type. 
Depending on the integration type you select, you’ll have to provide different details. Let’s take a brief sidebar to talk about the integration options. 
# **API Gateway Integration Types**
As part of creating the method you must choose an integration type.
**Lambda function**
When you choose an integration type, that determines how method request data is passed to the backend. 
1. When you are using API Gateway as the gateway to a Lambda function, you’ll use Lambda integration. 
1. The proxy option is highly recommended for integration with a Lambda function.
1. This will result in requests being proxied to Lambda with request details available to your function handler in the event parameter, supporting a streamlined integration setup.
1. The setup can evolve with the backend without requiring you to tear down the existing setup. 
1. For integrations with Lambda functions, you will need to set an IAM role with required permissions for API Gateway to call the backend on your behalf.
* Use when Lambda function is the backend
* Proxy integration recommended 
Set IAM role for API Gateway
Provide region and function name
**HTTP endpoint**
* HTTP integration endpoints make sense for public web applications where you want people to interact with the endpoint. 
* This type of integration lets an API expose HTTP endpoints in the backend. 
* When proxy is not configured, you’ll need to configure both the integration request and the integration response, and set up necessary data mappings between the method request/response and the integration request/response. 
* If the proxy option is used, you don’t set the integration request or the integration response. 
* API Gateway passes the incoming request from the client to the HTTP endpoint, and passes the outgoing response from the HTTP endpoint to the client.
**Use for public endpoints**
* Specify the HTTP endpoint URL
* Can configure as proxy
# **AWS service**
AWS Service as an integration type lets an API expose AWS service actions -for example you might drop a message directly into an SQS queue.
* Use to directly interact with AWS service
* Specify region and service
* Set IAM role for API Gateway
# **Mock**
1. MOCK lets API Gateway return a response without sending the request further to the backend. 
1. This is a good idea for a Health check endpoint to test your API. 
1. Any time you want a hardcoded response to your API call, use a MOCK integration.
1. Use to test your API without a backend
1. Any hard-coded response
**VPC Link**
* VPC Link allows you to poke into a Network Load Balancer to get something in your private VPC. 
* Take an endpoint on your EC2 instance that’s not public - API Gateway can’t access it unless you use the VPC link and you have to have a Network Load Balancer on your backend. 
* For an API developer, a VPC Link is functionally equivalent to an integration endpoint.
* Use to expose VPC resources outside your VPC
* Need Network Load Balancer configured
# **Response Logs**
Test results include simulated CloudWatch logs. No data is actually written to CloudWatch when testing. 
The Logs entry of the output shows the state changes from the method request to the integration request, and from the integration response to the method response. 
This can be useful for troubleshooting any mapping errors that cause the request to fail. In this example, no mapping transformations were applied.
![](https://s3.amazonaws.com/CAPS-SSE/soju/6937/f1df63a2-519b-4d33-a114-a6da4b20588d/SOJU_IMAGE?versionId=ZUsCqzAJP50LvOHuvdOC3cMg1_qkMQcI&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025920Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=25a3cd9a8e6bb449228a09cbda718c59350b4b5e1cfbc3c576750dee8eabcf3b)
# **Canary Deployments**
Canary deployments allow you to send a percentage of traffic to your “canary” while leaving the bulk of your traffic on a known good version of your * API until the new version has been verified.
* It makes available a base version and updated versions of the API on the same stage, allowing you to introduce new features in the same environment for the base version.
* To set up a canary deployment via the console, select a stage, and then select the Canary tab for that stage.
![](https://s3.amazonaws.com/CAPS-SSE/soju/6322/c1da37d0-6f9a-4330-988c-eabab6e26260/SOJU_IMAGE?versionId=RPf8LzyhrjRnMM8OSWCx6ao_eOkTfku6&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025940Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=01ae5df7dfaa032e4a7896cf30ca57d7798104216a6f16d2be9fe52cad3f64e9)
# **SAM as an extension of Amazon CloudFormation**
![](https://s3.amazonaws.com/CAPS-SSE/soju/5f40/a2aa9886-2035-4954-bcab-6a0e20c26f26/SOJU_IMAGE?versionId=A57_wYsQftaR9d3zAYvVPgBHpJDGuh5a&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025920Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=132b351d6cd52ab43541ad332e43ed9d31c36592ccbfbfd18c309ebac99214ca)
**1 SAM is an extension of CloudFormation**
All AWS CloudFormation options are still available within SAM. SAM just makes it easier to set up the resources that are commonly needed for serverless applications.
**2 SAM Template is Transformed**
You provide SAM with simplified instructions for your environment, and SAM transforms that information into the fully detailed AWS CloudFormation template that can be used to build your stack in to any account.
**3 SAM**
SAM is an application framework that simplifies creation and deployment of your serverless applications. 
It’s actually an extension of AWS CloudFormation, and it allows you to build CloudFormation templates using a streamlined set of commands and a less verbose format. 
# **Implemented SAM template**
![](https://s3.amazonaws.com/CAPS-SSE/soju/7e8c/4bb6c9db-4ab5-484c-b295-b846d87a5763/SOJU_IMAGE?versionId=tjSIqBXg2.E5LAak.mqJmSyPEmN_6gkZ&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025920Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=df9a20248a12ea17474e052fb05d9dbbb517a59e6f8489182d81067fa81ea11d)
## **I Used Swagger for More Complex APIs**
Swagger is an industry-standard way to document and design your APIs. With SAM, you can document your API in the external Swagger file, and then reference that in a SAM template.
![](https://s3.amazonaws.com/CAPS-SSE/soju/9f8d/5601ec03-472e-42ed-adc7-68aceff30d06/SOJU_IMAGE?versionId=nCOQvMv5jjvBtpW4bNanUsTXD.WIvK8t&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20221111T025920Z&X-Amz-SignedHeaders=host&X-Amz-Expires=7200&X-Amz-Credential=AKIAWBV6LQ4QGAVVTZ74%2F20221111%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Signature=e9846dcdf3cecfb148d4722045e9975db9a6920157785a10ff7bc13db7d21e0b)




