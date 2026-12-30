---
layout: post
title: "Bringing BearID to Ecuador (a sabbatical story)"
author: Ed
date: 2024-07-11 12:00:00
excerpt: "A four-week sabbatical in Ecuador, working with the Universidad San Francisco de Quito on Andean bears, camera traps and a biodiversity server."
categories: ["BearID Project", "Field Work"]
tags: [ecuador, sabbatical, camera-traps, arm, ampere]
canonical_url: "https://www.linkedin.com/pulse/bringing-bearid-ecuador-sabbatical-story-ed-miller-tkh5c/"
---
![An Andean bear at a camera trap, with a box around its face labeled "Who am I?"](/assets/bringing-bearid-to-ecuador/00-cover-andean-bear-who-am-i.jpg)

One of the many perks of working at [Arm](https://www.linkedin.com/company/arm) is the sabbatical program. This is described on the [Life at Arm page](https://careers.arm.com/life-at-arm) as:

> After four years of working with us, you can take an extended paid four-week sabbatical to really hit pause or pursue a passion project.

If you are connected to me, you are likely aware of me and my partner Mary’s involvement with the [BearID Project](https://www.linkedin.com/company/bearid-project). My first sabbatical seemed like a good time for us to try something new, yet related to bears! 🐻

One of our key collaborators is Dr. [Russ Van Horn](https://www.linkedin.com/in/russ-van-horn-0780b2234), Scientist at the [San Diego Zoo Wildlife Alliance](https://www.linkedin.com/company/sandiegozoowildlifealliance). Russ is a super-connector in the world of bear researchers. When we asked him for advice on how we could work with new bear species combined with interesting travel, he simply asked: what species do you want to work with and where do you want to go? Since we had collaborated on a paper, [Multispecies facial detection for individual identification of wildlife: a case study across ursids](https://link.springer.com/article/10.1007/s42991-021-00168-5), which included a section on Andean bear identification, we decided on that species. South America was the destination, but we left the specifics up to Russ’ suggestion for a collaborator.

![From: Multispecies facial detection for individual identification of wildlife: a case study across ursids](/assets/bringing-bearid-to-ecuador/01-from-multispecies-facial-detection-for-i.png)
_From: Multispecies facial detection for individual identification of wildlife: a case study across ursids_

In September of 2023, Russ introduced us to Dr. [Becky Zug](https://www.linkedin.com/in/becky-zug-52b0a68a), Professor and Director of the Carnivore Lab at the [Universidad San Francisco de Quito](https://www.linkedin.com/school/usfq) (USFQ). We hit it off with Becky from the start and we were excited to see how we could help. Not only is she studying Andean bears in Ecuador, she is involved with multiple camera trapping projects in various ecosystems, all relying on manual analysis. In addition to helping with Andean bear identification, could we provide tools to help with analyzing all the camera trap data, and maybe even look into identifying individuals of other keystone species, like pumas? This was sounding like a valuable way to spend a sabbatical in 2024!

![Laboratorio de carnívoros USFQ logo](/assets/bringing-bearid-to-ecuador/02-laboratorio-de-carn-voros-usfq-logo.jpg)

Over the next months we planned a four-week itinerary of collaboration at USFQ combined with exploration of Ecuador. We settled on early June to early July of 2024 to take advantage of the quieter summer period at the university. Counting weekends and 2 holidays, we had 32 days in total. Our final itinerary included:

* 8 days working on the USFQ campus with Becky
* 8 days visiting affiliated research sites
* 13 days exploring Quito and the surrounding sites
* 3 travel days

## Biodiversity Server

As we were preparing for the collaboration aspect of the trip, one thing became apparent, Becky (and the university in general) could really use a centralized repository for all their camera data! Representing the extensive biodiversity of Ecuador, researchers were barely scratching the surface of this data gold mine. From a software perspective, I had been looking into [TRAPPER](https://os-conservation.org/projects/trapper) (from [OPEN SCIENCE CONSERVATION FUND](https://www.linkedin.com/company/os-conservation)) , which seems to have all the major functionality and AI expandability we would need. However, Becky and her team were mainly using outdated PCs and laptops. A performant and scalable yet sustainable server is needed.

![Classifying images in TRAPPER](/assets/bringing-bearid-to-ecuador/03-classifying-images-in-trapper.jpg)
_Classifying images in TRAPPER_

To this end, I reached out to [Joe Speed](https://www.linkedin.com/in/joespeed), Head of Edge at [Ampere](https://www.linkedin.com/company/amperecomp) less than a month before our trip. As an Arm partner, I knew Ampere-based servers would be a perfect fit for a USFQ-wide biodiversity server. Joe loved the idea and got straight to work on securing hardware. The week before our trip, the BearID Project received an important donation, in the form of an Ampere Computing Mt Collins 2U server fitted with 2 Ampere® Altra® Series Processors (that’s 160 cores)! With 24 SSD bays, room for 8TB of SDRAM, dual 1GbE networking, and multiple PCIe risers, this beast can easily scale to meet USFQs needs. After “owning” this server for a couple days of quick testing, we (re)donated it to the USFQ Carnivore Lab and shipped it to the university’s importer in Miami. We expected to meet again in Quito!

![Ampere server on my kitchen counter](/assets/bringing-bearid-to-ecuador/04-ampere-server-on-my-kitchen-counter.jpg)
_Ampere server on my kitchen counter_

## On the Ground in Ecuador

One of the first things we did after arriving in Quito was to visit the US Embassy. Thanks to the great connections of my Arm colleague, [Stephen Ozoigbo](https://www.linkedin.com/in/stephenozoigbo), we had arranged a meeting with the Environment, Science, Technology, and Health Officer and some members of the local USAID team. We introduced them to the BearID Project and filled them in on the collaborations with USFQ and Ampere. Both teams expressed interest in what we were working towards. Hopefully we can build on this relationship in the future.

![Mary and Ed and the US Embassy in Quito](/assets/bringing-bearid-to-ecuador/05-mary-and-ed-and-the-us-embassy-in-quito.jpg)
_Mary and Ed and the US Embassy in Quito_

It was fantastic meeting Becky in person. For our first week together, since the server was still in transit, we focused on helping with basic analysis. Mary focused on creating scripts to automate laborious tasks like creating CSV files from lists of video content and fixing the date on videos from malfunctioning cameras. I set up and demonstrated how to use [EcoAssist](https://addaxdatascience.com/ecoassist/) (from [Addax Data Science](https://www.linkedin.com/company/addax-data-science))  to sort videos and images into blanks, animals, humans and videos.

![Mary and Ed at the USFQ Carnivore Lab](/assets/bringing-bearid-to-ecuador/06-mary-and-ed-at-the-usfq-carnivore-lab.jpg)
_Mary and Ed at the USFQ Carnivore Lab_

EcoAssist can be run on a laptop, reducing the amount of time spent manually analyzing videos, especially the blanks. I reached out to the developer, [Peter van Lunteren](https://www.linkedin.com/in/peter-van-lunteren), about adding in species classifiers relevant to Ecuadoran ecosystems. I connected Peter with [Kyra Swanson](https://www.linkedin.com/in/kyra-swanson-0a1924236), Research Coordinator at SDZWA, who has been working on models for similar ecosystems in Peru. By the end of our trip, an Amazon model from SDZWA was fully integrated and work was starting on one for the Andes.

![EcoAssist with Peruvian Amazon species model from SDZWA](/assets/bringing-bearid-to-ecuador/07-ecoassist-with-peruvian-amazon-species-m.png)
_EcoAssist with Peruvian Amazon species model from SDZWA_

To really take full advantage of the Ampere Server, we wanted to establish a relationship with the Computer Science department at USFQ. Becky set up a meeting with Daniel Riofrio, Coordinator of Computer Science Engineering. Daniel’s department had collaborated with the biology department in the past and was interested in doing so again. He was excited to hear about the Ampere Server, and thought his department could help expand its capabilities and work to develop undergraduate projects to support the biodiversity server concept.

One of the puma projects Becky is working on is in collaboration with the [Mashpi Lodge](https://www.linkedin.com/company/mashpilodge), situated in the Mashpi Reserve at the transition from the lower montane rainforest and the cloud forest. Through the relationship and thanks to Research & Biology Director, [Mateo Roldán R.](https://www.linkedin.com/in/mateoroldan), we were able to visit the reserve and connect with the team there. In addition to the puma project with USFQ, researchers are still discovering new species, such as the Mashpi Glass Frog (discovered in 2014).

![Photos of the Mashpi glass frog](/assets/bringing-bearid-to-ecuador/08-photos-of-the-mashpi-glass-frog.png)
_Photos of the Mashpi glass frog_

Through the university we also visited the [Tiputini Biodiversity Station](https://www.tiputini.com/) (TBS), a research facility in Amazonian Ecuador affiliated with USFQ. In addition to experiencing the Amazon, we could learn about camera trapping projects there as well. Before our trip, we had a video conference call with Becky and TBS Director Gonzalo Rivas-Torres. Gonzalo was excited about the biodiversity server heading to USFQ, and wanted the station to participate. He and Ciara Wirth, Investigation Coordinator, hinted at decades of valuable camera trap data and many ongoing and future projects. We managed to visit the station for 5 days. Between climbing the canopy tower, guided walks in the rainforest and night floats on the Tiputini River to see caiman, we managed to introduce EcoAssist and the Amazon model to Santiago Arroyo, Field Supervisor, who immediately downloaded and started working with the application.

![Night float on the Tiputini River](/assets/bringing-bearid-to-ecuador/09-night-float-on-the-tiputini-river.jpg)
_Night float on the Tiputini River_

By the time we returned to USFQ for our final week, the Ampere server had arrived and been racked in their server room. Working with the USFQ IT team, we got the server set up and connected to the university system. Once we have VPN access to the server, we can start setting it up and start planning projects with Becky, Daniel and the others.

![Ampere server in the rack at USFQ](/assets/bringing-bearid-to-ecuador/10-ampere-server-in-the-rack-at-usfq.jpg)
_Ampere server in the rack at USFQ_

In the meantime, we continued to develop helper scripts and made sure we had all the data we need for Andean bear identification. We also copied some data to help test the species model for the Andes ecosystem. We’re hoping this will also work well for the cloud forests in the lower elevations.

![Becky, Mary, and Ed at the USFQ Carnivore Lab](/assets/bringing-bearid-to-ecuador/11-becky-mary-and-ed-at-the-usfq-carnivore-.jpg)
_Becky, Mary, and Ed at the USFQ Carnivore Lab_

## Hasta la vista, Ecuador

I’m sitting at the airport in Quito waiting for our flight back as I work on these final words. Earlier today I received the credentials for the USFQ VPN, so we can get started on setting up the server once we’re back State-side.

Here’s what we’ve got planned for the coming months:

* Install a large SSD on the Ampere server for the core data
* Install and configure TRAPPER on the Ampere server
* Integrate the relevant species models into TRAPPER-AI (Andes, Amazon, etc.)
* Discuss how USFQ CS department can get involved with the server
* Work on Andean bear identification!

We better get on it, there’s only 2 years, 3 months until I’m eligible for my next sabbatical - and a whole new adventure.

Keep an eye on this space for updates.

## Prologue

The highlight of our trip happened while we were on a trip across the Andes with our guide, [Santiago Molina](https://www.linkedin.com/in/santiago-molina-20981a205). Santi is a bear expert and has collaborated with Becky on numerous projects. He took us near an area where they had done an Andean bear camera trap survey years before. Having heard there had been a bear in the area a few days earlier, Santi was pointing out signs of recent feedings (torn up bromeliads). Amazingly, we found the bear and experienced an incredible 1.5 hours taking photos and videos while she was eating.

{% include embed/youtube.html id='kxjE531aDjg' %}

Even more incredible, we were later able to identify the individual (using manual methods) as one of the bears from the earlier survey! See Oso\_14\_A (bottom row, second from left):

![Poster of bears identified in the survey](/assets/bringing-bearid-to-ecuador/12-poster-of-bears-identified-in-the-survey.jpg)
_Poster of bears identified in the survey_

We hope our efforts will enable more data connections like this, across distance and time!
