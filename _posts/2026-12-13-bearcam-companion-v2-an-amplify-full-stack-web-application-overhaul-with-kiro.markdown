---
layout: post
title: "BearCam Companion v2: An Amplify full-stack web application overhaul with Kiro"
author: Ed
date: 2026-12-13 12:00:00
excerpt: "Refactoring our brown bear identification workflow with modern tools and agentic development."
categories: ["BearID Project", "BearCam Companion v2"]
tags: [aws-heroes, amplify, kiro]
canonical_url: "https://builder.aws.com/content/2r0WpWYUv1NyX61K5RwKNRpEPqZ/bearcam-companion-v2-an-amplify-full-stack-web-application-overhaul-with-kiro"
series: bearcam-companion-v2
series_order: 1
---
## Looking Back: The Original BearCam Companion

Back in 2022, I launched a [9-part blog series](/series/#bearcam-companion) documenting the development of the original [**BearCam Companion**](https://app.bearid.org/). The goal of the project was simple yet ambitious: help wildlife enthusiasts watching the [Explore.org](http://explore.org) webcams at Katmai National Park answer the most frequently asked question in the comments—*"Who is that bear?"*

In that initial series, we laid down the foundational architecture:

* **Web Frame Capture:** Grabbing live stream frames using AWS Lambda.
* **Bear Detection:** Using Amazon Rekognition object detection to find bears.
* **Web Application & Storage:** Building an AWS Amplify front-end paired with S3 and DynamoDB to enable users to draw and store bounding boxes and bear metadata.

![BearCam Companion v1 screenshot](/assets/bearcam-companion-v2/a1-01-bearcam-companion-v1-screenshot.webp "BearCam Companion v1")

While the v1 prototype successfully demonstrated how machine learning and community contributions could identify individual bears like 480 Otis or 128 Grazer, the tech ecosystem has evolved dramatically since then.

## Why Version 2? Why Now?

Building v1 was a fantastic learning experience, but it also highlighted areas that needed refining:

* **Developer Experience & Tooling:** Setting up full-stack Amplify apps and managing ML pipelines by hand required significant boilerplate code and manual configuration.
* **Architectural Efficiency:** AWS services and modern serverless paradigms have advanced, offering opportunities for lower latency and better sustainability metrics.
* **Agentic Workflows:** The emergence of AI-assisted coding tools allows developers to spec, build, and iterate on complex cloud applications far faster than in 2022.

It was clearly time for an upgrade, but I needed a structured framework to jumpstart the redesign.

## Enter the Kiro University Challenge

The catalyst for launching Version 2 came directly from participating in the [**Kiro University Challenge**](https://kiro.dev/2026/university/).

![Kiro University Challenge webpage screenshot](/assets/bearcam-companion-v2/a1-02-kiro-university-challenge.webp "Kiro University Challenge")

[**Kiro**](https://kiro.dev/) provides an innovative environment for spec-driven development and agentic coding workflows. The Kiro University Challenge was a one-week crash course for Kiro promoting the use of key features of the development environment. The final exam provided the opportunity to earn Kiro credits by demonstrating the use of these features.

By starting the v2 project within the Kiro framework as part of the Kiro University Challenge, I was able to transition from rough concepts to executable application specs with unprecedented speed while earning credits for further usage of Kiro. I wasn’t able to complete the entire application as part of the Challenge, but it was a good start. And now I have the additional credits to complete the project.

## What’s Next?

The next post will detail the work already done as part of the Kiro University Challenge. The ongoing work to fully implement BearCam Companion v2 will follow.

Stay tuned as we bring new technology to Katmai's brown bears! If you have suggestions or want to learn more about our broader work, check out the [BearID Project](https://bearid.org).

![BearID Project logo](/assets/bearcam-companion-v2/a1-03-bearid-project-logo.webp "BearID Project")
