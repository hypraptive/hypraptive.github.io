---
layout: post
title: "BearCam Companion: Amplify and React"
author: Ed
date: 2022-05-31 12:00:00
excerpt: "In my last post, I set up the backend for the Bearcam Companion app using AWS Amplify Studio. This..."
categories: ["BearID Project", "BearCam Companion"]
tags: [aws, beginners, react, tech4good]
canonical_url: "https://dev.to/aws-builders/bearcam-companion-amplify-and-react-ok3"
series: bearcam-companion
series_order: 3
---
{% raw %}
In my [last post](/2022/05/23/bearcam-companion-amplify-studio.html), I set up the backend for the Bearcam Companion app using [AWS Amplify Studio](https://aws.amazon.com/amplify/studio/). This time I'll write about the frontend code and connecting it to the backend using the [Amplify CLI](https://docs.amplify.aws/cli/).

There are a variety of frontend frameworks to chooses from. Since I am building a web app using AWS Amplify and I am familiar with JavaScript, I was able to narrow things down considerably. In the end, I decided on [React](https://reactjs.org/) (mainly because I found most of the AWS Amplify examples use React). 

Check out [Amplify Getting Started for React](https://docs.amplify.aws/start/q/integration/react/) to learn the basics.

## Setup

I started off with an empty React app (you can change the name from `myapp` to whatever you want to call your app):

```sh
npx create-react-app@latest myapp
cd myapp
```
I already had the Amplify CLI installed from a previous [tutorial](https://docs.amplify.aws/start/getting-started/installation/q/integration/react/), so I just need to pull my project. I got the appropriate command from Amplify Studio by clicking the **Local setup instruction** link near the top-right of the Studio page. The command will look something like this:

```sh
amplify pull --appId <app-ID> --envName <environment>
```
The `<app-ID>` will be filled in for you, and you can select between your `<environments>` (I only have a `staging` environment so far). 

## App

I followed various tutorials to connect my React frontend with the Amplify backend. Once I had a basic setup, I edited App.js (under `src/App.js`) to add a `FrameView`. This will be the main view for the Bearcam Companion app. I need to import it to App.js and add the JSX in the function's `return()`:

```jsx
import FrameView from './FrameView';

function App() {
  return (
    <div className="App">
      <h2>Bearcam Companion</h2>
      <FrameView/>
    </div>
  );
}

export default App;
```

## Frame View

In `FrameView` I want to use the `FrameCollection` I built in Amplify Studio, to show the recent video frames in my _Images_ table. I already connected the `FrameCollection` component to the data model using Amplify Studio. The code was pulled down when I did the `amplify pull`. In fact, all the components from the original Figma examples plus the ones I created appear under `src/ui-components`. Here's my initial `FrameView` code, including the `FrameCollection` component:

```jsx
import { FrameCollection } from './ui-components'

export default function FrameView () {

    return(
      <div>
        <FrameCollection width={"100vw"} itemsPerPage={4} />
      </div>
    )
}
```
_Note: `itemsPerPage` provides and easy way to [override](https://docs.amplify.aws/console/uibuilder/override/) how many images you want to include in the collection._

## View in the Browser

At this point I can start npm:

```sh
npm start
```
Now I can view my app in a browser (I'm using Chrome) at `http://localhost:3000/`. So far it looks like this:

![Frame Collection](/assets/bearcam-companion/bearcam-companion-amplify-and-react/01-frame-collection.png)

The main point of `FrameView` is to display a frame (`FrameCollection` will be used to select which frame). I also want to be able to draw the bounding boxes from the _Objects_ data model on the frame. First, I'll work on displaying and selecting a frame.

## Add the Frame Image

I added an `<img>` into the `FrameView`, initially hardcoding the image source to one of the images from my Amplify Content set. Now the app is starting to take shape:

![Basic Image View](/assets/bearcam-companion/bearcam-companion-amplify-and-react/02-basic-image-view.png)

### Select a Frame from the FrameCollection

I added an `onClick` event to the `FrameCollection` using the following code in FrameView.js (see [this page](https://docs.amplify.aws/console/uibuilder/override/) for more info):

```jsx
  <FrameCollection width={"100vw"} itemsPerPage={4}
   overrideItems={({ item, index }) => 
                  ({onClick: () => {updateFrame(item)}
  })} />
```
Then I created `updateFrame` which updates the image source:

```js
  function updateFrame(item) {
    document.getElementById("refImage").src = item.url
  }
```
Now when I click on an image in the `FrameCollection`, my main frame view updates to that image.

## Draw the Bounding Boxes

I still need to add the bounding boxes on the image. My first thought was to use the [HTML Canvas element](https://www.w3schools.com/html/html5_canvas.asp). I added a `<canvas>` where I had the `<img>` element and hid the `<img>`. Since the browser already took care of loading the `<img>`, I didn't need to worry about loading logic. I could reference it with a `document.getElementById` and draw it on the canvas. I used the `image.id` to look up all the bounding boxes for that image in _Objects_ with a line like this:

```js
const boxes = await DataStore.query(Objects, c => c.imagesID("eq", imageID));
```
Now I iterated through `boxes` and drew each onto the `<canvas>`. I ended up with something like this:

![Image with Boxes using Canvas](/assets/bearcam-companion/bearcam-companion-amplify-and-react/03-image-with-boxes-using-canvas.png)

I wan't happy with this solution, for 2 main reasons:

1. It's really had to make this look good.
2. I can't easily handle hover or click actions for the boxes, which will be important when I want additional information or click to edit.

## There Must Be a Better Way

For inspiration, I looked back at the demo for [Amazon Rekognition](https://aws.amazon.com/rekognition/) (which I used to get bounding boxes for my test content). The Rekognition demo uses a relatively positioned `<div>` with styled boarders for each box. This looks much better (and can be changed with CSS) and should make it easier to handle user actions. 

I will dive into this next time...
{% endraw %}
