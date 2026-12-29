---
layout: post
title: "Amazon Rekognition Custom Labels for Bears"
author: Ed
date: 2023-07-25 12:00:00
excerpt: "In previous blogs about the Bearcam Companion application, I wrote about using Amazon Rekognition as..."
categories: ["BearID Project", "Models"]
tags: [aws, machinelearning, tech4wildlife, nocode]
canonical_url: "https://dev.to/aws-heroes/amazon-rekognition-custom-labels-1dj5"
---
{% raw %}
In previous blogs about the [Bearcam Companion](https://app.bearid.org/) application, I wrote about using [Amazon Rekognition as a bear detector](/2022/07/11/bearcam-companion-github-user-groups-and-rekognition.html) and [automating it with a Lambda function](/2022/08/23/bearcam-companion-my-first-lambda.html). Rekognition saved me a lot of time in getting the application running. It can detect bears (and nearly 300 other objects), but it may not be a perfect fit for your application.

![Bear image with bad labels](/assets/amazon-rekognition-custom-labels/01-bear-image-with-bad-labels.png)

As you can see in the image above, sometimes Rekognition mis-labels bears as dogs, kangaroos, people, etc. I expect “bears” are not a big portion of the training data, especially in all the various poses we see on the bearcam. These mislabels need to be fixed before users can identify the bears in the application. 

I don’t really want to spend so much time manually adjusting labels. For most machine learning, the next step would be to fine tune your model. You can essentially fine tune [Amazon Rekognition](https://aws.amazon.com/rekognition/) by using [Custom Labels](https://aws.amazon.com/rekognition/custom-labels-features/?nc=sn&loc=3&dn=4). You can do this to make it better at detecting specific objects (like bears) or train it to detect new objects like your product or logo. It really depends on your application needs.

## Custom Labels

![Amazon Rekognition Custom Labels diagram](/assets/amazon-rekognition-custom-labels/02-amazon-rekognition-custom-labels-diagram.png)

There are 6 steps for Amazon Rekognition Custom Labels:

1. Create project
2. Create dataset
3. Label images
4. Train model
5. Evaluate
6. Use model

### Step 1: Create project

You can create a Custom Labels project in the AWS console:

![Create project](/assets/amazon-rekognition-custom-labels/03-create-project.png)

### Step 2: Create dataset

Next, create a dataset. You can pre-split the dataset into train and test, or you can let Custom Labels do it for you.

![Create dataset](/assets/amazon-rekognition-custom-labels/04-create-dataset.png)

There are several ways to import the images, in my case I imported them as a manifest file. The manifest can come from SageMaker GroundTruth or you can create your own. Since I’ve been collecting and updating image labels in Bearcam Companion, I generated my own manifest using a python script to extract data from DynamoDB Object and Image tables with links to images on S3. I uploaded the manifest file to S3 and provided the link in the form:

![Dataset form](/assets/amazon-rekognition-custom-labels/05-dataset-form.png)

I had pre-split dataset: 80% for train and 20% for test. This resulted in 2486 training images and 605 test images. Many images have multiple bears, which increases the total number of labels. You can view these in the console:

![Training dataset](/assets/amazon-rekognition-custom-labels/06-training-dataset.png)

### Step 3: Label images

My manifest file already included labels from Bearcam Companion. If your data is not labeled, you can add labels directly in Custom Labels interface. You can also use GroundTruth for larger labeling jobs and farm them out to a broader workforce. I did find some errors in my dataset
like in the image below where the bear on the left is missing a bounding box. I adjusted labels in Custom Labels directly:

![Relabel data](/assets/amazon-rekognition-custom-labels/07-relabel-data.png)

### Step 4: Train model

When the dataset is ready, you can start training. This may take several hours. When completed, the model is ready to run. But first, let’s look at the model performance:

![Training completed](/assets/amazon-rekognition-custom-labels/08-training-completed.png)

### Step 5: Evaluate

Clicking on the model link will bring you to the evaluation page. Here you will find per label performance, such as F1, precision, recall and the assumed threshold used for evaluation. In my model, there’s only one label: bears, but you may have others.

![Model evaluation](/assets/amazon-rekognition-custom-labels/09-model-evaluation.png)

View the test results to see performance on each image in test set. You can quickly filter on errors to see where your model may need improvement.

![Test performance](/assets/amazon-rekognition-custom-labels/10-test-performance.png)

Here is a false negative example where the model missed one of the bears (correct in green; incorrect in red):

![False negative](/assets/amazon-rekognition-custom-labels/11-false-negative.png)

Here is a false positive example where the model labeled branches in the water as bear:

![False positive](/assets/amazon-rekognition-custom-labels/12-false-positive.png)

You may even find errors in the test set, like this image where the boxes in red should actually be correct. 

![Bad false positive](/assets/amazon-rekognition-custom-labels/13-bad-false-positive.png)

You can fix the labels and retrain the model

### Step 6: Use model

Once you are happy with the model, you can start (and stop) it in the console:

![Use model](/assets/amazon-rekognition-custom-labels/14-use-model.png)

Example code for the model is provided. You can choose how many instances of your model you need. This will increase the throughput. Keep in mind, you are charged by instance-hours, that is, how many instances you have running for how many hours.

## Conclusion

In this post, we learned how to create a specialized detector using Amazon Rekognition Custom Labels. We did this all in the console (other than creating our dataset). The process is simple and cost effective for many applications.

It turns out Custom Labels may not be good fit for Bearcam Companion. We only need 12 inference per hour, and I'm not sure if we can spin Custom Labels up and down frequently enough to keep the costs down. For our low usage, we prefer an on-demand model for bear detection. So one of the next projects is to train a bear detector using Amazon SageMaker.

![Bear detector with Amazon SageMaker](/assets/amazon-rekognition-custom-labels/15-bear-detector-with-amazon-sagemaker.png)

We'll save that for another time.

For more on Amazon Rekognition and Custom Labels, check out my [AWS ML Heroes in 15: Amazon Rekognition for Wildlife Conservation](https://www.linkedin.com/events/7078058962075471872/) talk on August 4, 2023.
{% endraw %}
