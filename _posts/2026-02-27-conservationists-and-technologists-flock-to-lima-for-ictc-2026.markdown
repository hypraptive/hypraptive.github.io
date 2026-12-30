---
layout: post
title: "Conservationists and Technologists Flock to Lima for ICTC 2026"
author: Ed
date: 2026-02-27 12:00:00
excerpt: "Recapping the first International Conservation Technology Conference in Lima, Peru: Edge AI workshops, the Trapper Keeper project, and Arm-powered field kits."
categories: ["BearID Project", "Field Work"]
tags: [peru, ampere, arm, trapper, camera-traps, ictc, wildlabs]
canonical_url: "https://www.linkedin.com/pulse/conservationist-technologists-flock-lima-ictc-2026-ed-miller-9jjlc/"
---
Conservationists and technologists from around the world flocked to Lima, Peru in February 2026 for the first ever International Conservation Technology Conference. The conference was organized by [WILDLABS Community](https://www.linkedin.com/company/wildlabs-community) and supported, by [Arm](https://www.linkedin.com/company/arm). It included 15+ workshops, more than 100 sessions across 5 different tracks, and dozens of booths showcasing conservation projects and technology platforms. I was fortunate enough to be part of the Arm delegation led by [Rosalie Tribe](https://www.linkedin.com/in/rosalie-tribe-b70b37b8), Sustainability and Social Impact, which included [Michelle Y.](https://www.linkedin.com/in/michelle-y-50a278a0), [Paweł Moll](https://www.linkedin.com/in/pawelmoll), [Telmo Soares](https://www.linkedin.com/in/telmo-soares-834356164), [Erik Lundell](https://www.linkedin.com/in/erik-lundell-5b61161bb) and myself.

I have been involved in conservation technology as a volunteer for nearly a decade. For the conference, I wore several hats. First and foremost, I represented Arm and the Arm ecosystem, educating attendees about Arm’s role in conservation. Second, I represented the [BearID Project](https://www.linkedin.com/company/bearid-project), which I co-founded and where I have been volunteering my time developing AI applications to identify individual brown bears. Finally, I was promoting [Trapper Keeper](https://wildlabs.net/discussion/wildlabs-awards-2025-trapper-keeper-scalable-and-energy-efficient-open-source-camera), a WILDLABS Awardee project (more below).

### Edge AI for Conservation Workshop

![Presenting at the Edge AI for Conservation workshop](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/01-presenting-at-the-edge-ai-for-conservati.jpg)
_Presenting at the Edge AI for Conservation workshop [photo by Michelle Yung]_

The week kicked off with 2 days of more than 15 workshops. On the first day, I participated in the Edge AI for Conservation Workshop organized by [Jenna Kline, PhD](https://www.linkedin.com/in/jenna-kline-phd-00937ab2), PhD Candidate at Ohio State University and [Youssef Bayouli](https://www.linkedin.com/in/youssef-bayouli), AI Agents Architect for Yazoul, who also run the Edge Computing group on WILDLABS. As part of this workshop, I gave a presentation about the BearID Project and our ambitions for using edge AI and connectivity to provide near real-time signals on bear movement and activities. Other presenters included [Dante Wasmuht](https://www.linkedin.com/in/dante-wasmuht-80336b208), [Rahul Dodhia](https://www.linkedin.com/in/rdodhia), and [Tanya Berger-Wolf](https://www.linkedin.com/in/tanyabw). My presentation included information about Arm technologies and activities that support these goals. I also participated in a panel with Dante, Rahul, and Tania where we discussed the state of edge AI in conservation and where it’s heading. I, for one, am hopeful that we will soon see more smart edge devices sensing across server modalities providing real-time, actionable environmental signals.

### Trapper Keeper Workshop

![Jakub presenting the TRAPPER stack at the Trapper Keeper Workshop](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/02-jakub-presenting-the-trapper-stack-at-th.jpg)
_Jakub presenting the TRAPPER stack at the Trapper Keeper Workshop_

On day two, I co-hosted a workshop on Trapper Keeper, along with [Jakub Bubnicki](https://www.linkedin.com/in/jakub-bubnicki-23445b205), CEO of [OPEN SCIENCE CONSERVATION FUND](https://www.linkedin.com/company/os-conservation) and [Kyra Swanson](https://www.linkedin.com/in/kyra-swanson-0a1924236), Research Coordinator at [San Diego Zoo Wildlife Alliance](https://www.linkedin.com/company/sandiegozoowildlifealliance). [TRAPPER](https://gitlab.com/trapper-project/trapper) is an open-source camera trap data management package. Trapper Keeper, a collaboration between the Open Science Conservation Fund, BearID Project, San Diego Zoo Wildlife Alliance (SDZWA) and [Universidad San Francisco de Quito](https://www.linkedin.com/school/usfq) (USFQ), aims to make TRAPPER more scalable and user friendly.

In the first half of the workshop, we presented various aspects of TRAPPER and Trapper Keeper:

* Jakub provided an overview of TRAPPER, including the usage as well as the architecture. He also talked about camptrap DP, which could serve as a much-needed standard for camera trap metadata.

* I talked about how I came to be involved with TRAPPER in support of the BearID Project’s collaboration with the Carnivore Lab at USFQ. I explained how, as part of the Trapper Keeper project, we are scaling TRAPPER across Arm-based platforms from the cloud to local servers to micro-servers based on Raspberry Pi. I included information about the Raspberry Pi AI HAT+. This AI accelerator is important for boosting the execution speed of AI models. I also introduced `trapper-setup`, a new module which provides scripts to make installation and setup easier.

* Kyra presented how an AI model is converted and optimized to work with accelerators like the AI HAT+. She also presented some results from [Alvaro Espinoza](https://www.linkedin.com/in/alvaro-espinoza-merida), who converted MegaDetector and some of the SDZWA species classifier models.

![Raspberry Pi 5 with AI HAT+ running TRAPPER](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/03-raspberry-pi-5-with-ai-hat-running-trapp.jpg)
_Raspberry Pi 5 with AI HAT+ running TRAPPER_

The second half of the workshop was a more hands-on experience. We had an [Ampere](https://www.linkedin.com/company/amperecomp) based Fly-away Kit from [NextComputing](https://www.linkedin.com/company/nextcomputing) running TRAPPER. We opened up the project we had previously setup to allow attendees to experience the platform and try some tests with their own data. A few attendees installed TRAPPER on their laptops and some experimented with the Raspberry Pi devices we had on hand.

### ICTC Expo

![Arm booth in the ICTC expo](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/04-arm-booth-in-the-ictc-expo.jpg)
_Arm booth in the ICTC expo_

The main conference started on day three. It included 5 different tracks and more than 300 sessions. The conference also included an expo where attendees could interact with various organizations involved with conservation technology. Arm’s booth provided a space for the Arm team to interact with attendees and talk about why Arm supports conservation technology through WILDLABS. In a nutshell, it is core to Arm's mission:

> Building the compute that the world runs on. For everyone. Everywhere.

![NextComputing Fly-Away Kit at San Francisco International Airport](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/05-nextcomputing-fly-away-kit-at-san-franci.jpg)
_NextComputing Fly-Away Kit at San Francisco International Airport_

Our central demo at the booth was the Ampere powered [Fly-away Kit](https://solutions.nextcomputing.com/products/fly-away-kits/) running TRAPPER. The Fly-away Kit from NextComputing can contain up to 768 Arm Neoverse cores, 8 TB of memory and 2 Petabytes of storage, all in an airline carry-on form-factor, enabled by the energy efficiency of Arm technology. I put it to the test by travelling from San Francisco to Lima with it (see above). For remote field operations you can add [srsRAN Project](https://www.linkedin.com/company/srsranproject) OCUDU and an antenna to create a private 5G network just about anywhere. This enables applications like TRAPPER to run wherever needed. For smaller teams, we also had the [Raspberry Pi](https://www.linkedin.com/company/raspberrypi) with AI HAT+ on hand to demonstrate the scalability of applications like TRAPPER on Arm-based platforms.

![ICTC attendees at the Arm booth](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/06-ictc-attendees-at-the-arm-booth.jpg)
_ICTC attendees at the Arm booth_

At the low-power end of the spectrum, we had a couple of efficient AI demos. The first showed vision applications like object detection running at <1W on [OpenMV LLC](https://www.linkedin.com/company/openmv-llc) AE3. This could be used, for example, as a second stage of a smart camera trap to eliminate false positives from the Passive Infra-Red (PIR) detector. It could then wake up a more powerful system if further AI processing were needed.

The final demo was a speech to text AI model running on an [Alif Semiconductor](https://www.linkedin.com/company/alif-semiconductor) Ensemble E8 development platform. The Ensemble series is a great choice for audio and vision conservation applications. The E4, E6 and E8 contain the latest Arm Ethos-U85 microNPU, which can run transformer and CNN networks at low power.

### WILDLABS Awards

![Rosalie announcing the 2026 WILDLABS Awards](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/07-rosalie-announcing-the-2026-wildlabs-awa.jpg)
_Rosalie announcing the 2026 WILDLABS Awards_

There was a great session Wednesday evening which talked about several funding initiatives WILDLABS has led. One of the biggest is the WILDLABS Awards, which Arm helps fund as well as providing engineering and technology support. This program has funded dozens of projects over the past couple of years. During this session, [2026 WILDLABS Awards](https://wildlabs.net/funding-opportunity/wildlabs-awards-2026-express-your-interest-now) was announced by our very own Rosalie Tribe.

### Arm Technology Session

![Pawel presenting about edge AI](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/08-pawel-presenting-about-edge-ai.jpg)
_Pawel presenting about edge AI_

On the final day of the conference, the Arm team led a session called “Running Conservation Technology Efficiently, from Edge to Cloud, on Arm.” Telmo kicked off with an introduction to Arm and the Arm ecosystem. I followed up with a section on Arm in the cloud and in local servers, and provided a few conservation examples, like my own [Bearcam Companion](https://dev.to/aws-builders/bearcam-companion-585i) web application on AWS. Pawel educated (and entertained) the audience about edge AI. Erik wrapped up the Arm portion of the session with a presentation on deploying edge AI on Arm platforms with [ExecuTorch](https://github.com/pytorch/executorch), on-device AI across mobile, embedded and edge for PyTorch.

![Erik introducing ExecuTorch](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/09-erik-introducing-executorch.jpg)
_Erik introducing ExecuTorch_

We ended the session with examples from two conservation technology practitioners:

* [Austin Kaburia](https://www.linkedin.com/in/austin-kaburia), a researcher from the Centre for Data Science and Artificial Intelligence (DSAIL) in Kenya talked about his learnings from working with camera traps and drones to monitor wildlife in Nairobi National Park.

* [Dante Wasmuht](https://www.linkedin.com/in/dante-wasmuht-80336b208), Head of AI/ML at [Conservation X Labs](https://www.linkedin.com/company/conservationxlabs), talked about transitioning to an Arm-based platform with the Arm Ethos-U65 neural accelerator for the next generation of Sentinel, an AI solution for wildlife conservation.

### Hasta Luego, Lima

![WILDLABS introducing ICTC supporters](/assets/conservationists-and-technologists-flock-to-lima-for-ictc-2026/10-wildlabs-introducing-ictc-supporters.jpg)
_WILDLABS introducing ICTC supporters_

As the week drew to a close, it was time to say “goodbye”, or at least, “see you later”. I am grateful to have been part of the Arm delegation at the conference. I was thrilled to finally meet, in person, so many people I have collaborated with over the years. I also met many new friends and potential collaborators.

WILDLABS did a great job putting ICTC 2026 together, and I’m sure the whole community is looking forward to the next one.
