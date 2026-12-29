---
layout: post
title: "BearCam Companion: My First Lambda"
author: Ed
date: 2022-08-23 12:00:00
excerpt: "I have been making progress on the Bearcam Companion web application. I have implemented most of the..."
categories: ["BearID Project", "BearCam Companion"]
tags: [amplify, serverless, machinelearning]
canonical_url: "https://dev.to/aws-builders/bearcam-companion-my-first-lambda-5931"
series: bearcam-companion
series_order: 7
---
{% raw %}
I have been making progress on the Bearcam Companion web application. I have implemented most of the main React frontend components with the associated Amplify backends. However, some of the functionality which I had implemented in the UI should really be automated. This calls for one of the staples of serverless, [AWS Lambda](https://aws.amazon.com/lambda/).

## AWS Lambda
What is AWS Lambda? Here's what the [AWS Lambda page](https://aws.amazon.com/lambda/) says:
> AWS Lambda is a serverless, event-driven compute service that lets you run code for virtually any type of application or backend service without provisioning or managing servers. You can trigger Lambda from over 200 AWS services and software as a service (SaaS) applications, and only pay for what you use.

### Creating a Lambda with Amplify CLI
The first thing I wanted to automate was running the object detection machine learning models on every new image. In a [previous post](/2022/07/11/bearcam-companion-github-user-groups-and-rekognition.html), I described how I accomplished this using [Amazon Rekognition](https://aws.amazon.com/rekognition/) from the UI. In my [most recent post](/2022/07/31/bearcam-companion-amplify-storage.html), I described how I upload images to S3 and update the **Images** table. Now I want to use the **Images** table update to trigger a Lambda to run Rekognition on the image and save the object detection results to the **Objects** table.

I created the Lambda using the [Amplify CLI to add a function](https://docs.amplify.aws/cli/function/):

```console
amplify add function
```
There are numerous options for setting up the Lambda, so read the documentation carefully. For my needs, here are some key settings:

- Function Name: bcOnImagesFindObjects
- Runtime: NodeJS
- Function template: CRUD function for Amazon DynamoDB, since I will be reading from the **Images** table and saving the Rekognition results in the **Objects** table
- Resource access: GraphQL endpoints for **Images** and **Objects**
- Trigger: [DynamoDB Lambda Trigger](https://docs.amplify.aws/cli/usage/lambda-triggers/#dynamodb-lambda-triggers) for **Images**

### Developing the Lambda
After creation, the function template appears in your project under:
```
amplify/backend/function/<function-name>/src/index.js
```
The template provides a basic structure from which to build. The trigger data comes in an event stream (multiple events can be batched for efficiency). The first thing I did was to parse the event records. I only care about INSERT events. From those I pull out the S3 information for the image. Here's my `parseRecords()` function:
```javascript
function parseRecords (records) {
  var inserts = [];
  records.forEach(record => {
    if (record.eventName === "INSERT")
    {
      // get image info
      const imageS3obj = record.dynamodb.NewImage.file.M
      const insert = {
        imageID: record.dynamodb.NewImage.id.S,
        Bucket: imageS3obj.bucket.S,
        Region: imageS3obj.region.S,
        Key: "public/" + imageS3obj.key.S
      }
    }
  });
  return (inserts);
}
```
Next I loop through the images, calling `processLabel()` which sends the image to Rekognition for object detection using `rekognition.detectLabels`:

```javascript
async function processImage(imageInfo) {
  const params = {
    Image: {
      S3Object: {
        Bucket: imageInfo.Bucket,
        Name: imageInfo.Key
      },
    },
    MinConfidence: MinimumConfidence
  }
  return await rekognition.detectLabels(params).promise();
}
```
For each result, I call `parseDetections()` to pull out the relevant bounding box information from the JSON response:
```javascript
function parseDetections(detections) {
  var boxes = [];
  const labels = detections.Labels;
  labels.forEach(object => {
    object.Instances.forEach(instance => {
      var bb = instance.BoundingBox;
      const box = {
        Name: object.Name,
        Confidence: instance.Confidence,
        Width: bb.Width,
        Height: bb.Height,
        Left: bb.Left,
        Top: bb.Top
      }
      boxes.push(box);
    })
  })
  return (boxes);
}
```
Finally, I save each box to the **Objects** table by using `fetch()` to POST the data to the appropriate GraphQL endpoint. The main handler looks like this:
```javascript
exports.handler = async function(event, context, callback) {
  try { // Parse DynamoDB Images Records
    const inserts = parseRecords(event.Records);
    for (insert of inserts) {
      // Call Rekognition on every new image
      let detections = await processImage(insert);
      const boxes = parseDetections(detections);
      for (box of boxes) {
        // Save each bounding box to Objects
        const options = getFetchOptions(box, insert.imageID);
        response = await fetch(GRAPHQL_ENDPOINT, options);
        body = await response.json();
        if (body.errors) {
          console.log("GraphQL error", body);
        } else {
          console.log("GraphQL success")
        }
      }
    }
  } catch (err) {
    callback(err.message);
  }
  return { status: "complete" };
}
```
Once complete, you can deploy the Lambda with `amplify push`. Of course it didn't work at first!

### Testing the Lambda Locally

There are multiple ways to debug Lambdas. You can start testing locally, using `amplify mock function`. The mock capability will run the Lambda locally and feed it with event data from a JSON file. I was able to capture a DynamoDB stream event from CloudWatch, which I used as my test JSON. 

One of my main problems, and not for the first time, had to do with asynchronous functions. I still don't have I still have some problems with awaits and promises, etc. I am mainly using `await` inside of `async` functions, but sometimes I find no data is coming back because I have somehow returned from the function before the data arrived.

Another problem I encountered was writing data directly to DynamoDB. This works, but it doesn't fill in all the automatic fields that Amplify had created. Instead, use the GraphQL endpoints to write through AppSync.

### Testing the Lambda in the Console

One of the first problems I ran into when I did an `amplify push` to deploy the Lambda was a missing module. The following line was failing:

```javascript
const fetch = require('node-fetch');
```

Not surprisingly, node-fetch is not part of the standard NodeJS runtime. Somehow I needed to include this package. I could either go to the src directory of the Lambda function and install the package there, or I could use a [Lambda Layer](https://docs.amplify.aws/cli/function/layers/). I chose the latter. More on that in a bit.

Once the Lambda is loading properly, you can test and modify code in the Lambda console:

![Lambda Code Panel](/assets/bearcam-companion/bearcam-companion-my-first-lambda/01-lambda-code-panel.png)

You can test with pre-defined event JSON files, much as you can with `amplify mock`:

![Lambda Test Panel](/assets/bearcam-companion/bearcam-companion-my-first-lambda/02-lambda-test-panel.png)

From this console, you can also access various monitor logs:

![Lambda Monitor Panel](/assets/bearcam-companion/bearcam-companion-my-first-lambda/03-lambda-monitor-panel.png)

From the monitors logs you can jump to the CloudWatch LogStream:

![CoudWatch Log](/assets/bearcam-companion/bearcam-companion-my-first-lambda/04-coudwatch-log.png)

## Lambda Layers

Lambda Layers provide a means to share common libraries across multiple Lambdas. Here's a diagram from the [Amplify docs on layers](https://docs.amplify.aws/cli/function/layers/).

![CloudWatch Log](https://docs.amplify.aws/images/layers-architecture.gif)

With amplify, you add a Lambda Layer much like you add a Lambda
```
amplify add function
```
Once I have the layer, I can add packages with the appropriate package manager, in my case, npm for NodeJS:
```
npm i node-fetch
```
When I'm done setting up the Lambda Layer, I need to update the Lambda function to have it use the layer:
```
amplify update function
```
When I am done with everything, I can deploy the updates function and new layer with `amplify push`.

I still had an error related to JavaScript versions. I had to downgrade node-fetch from 3.x to 2.x. Once I did, I redeployed the Lambda Layer and updated the Lambda function to use the new version. I can see the trigger and layer information in the Lambda function overview:

![Image description](/assets/bearcam-companion/bearcam-companion-my-first-lambda/05-image-description.png)

## Conclusion

In this post I described

* Creating a Lambda function triggered by a change in a DynamoDB table
* Testing the Lambda function locally and in the console
* Implementing a Lambda Layer for common libraries

Overall, Amplify continues to impress by making it easy to deploy backend functionality. I was able to deploy a serverless function using a Lambda written in the same language as my frontend code. I still have some challenges with asynchronous functions, but that's more to do with my own inexperience with NodeJS/JavaScript.

Next time I will write about publishing my shiny new website. Follow along here and on Twitter ([bluevalhalla](https://twitter.com/bluevalhalla)).
{% endraw %}
