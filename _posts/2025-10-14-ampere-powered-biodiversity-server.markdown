---
layout: post
title: "Ampere-powered Biodiversity Server"
author: Ed
date: 2025-10-14 12:00:00
excerpt: "A follow-up to the Ecuador sabbatical: the Ampere server at the Universidad San Francisco de Quito and the TRAPPER camera trap platform."
categories: ["BearID Project", "Field Work"]
tags: [ecuador, ampere, arm, trapper, camera-traps]
canonical_url: "https://www.linkedin.com/pulse/ampere-powered-biodiversity-server-ed-miller-bhewc/"
---

In 2024, I wrote about my experience of traveling to South America for my first sabbatical at [Arm](https://www.linkedin.com/company/arm): [Bringing BearID to Ecuador (a sabbatical story)](/2024/07/11/bringing-bearid-to-ecuador-a-sabbatical-story.html). My partner, Mary, and I chose Ecuador after starting a collaboration between the [BearID Project](https://www.linkedin.com/company/bearid-project) and [Universidad San Francisco de Quito](https://www.linkedin.com/school/usfq) (USFQ) focusing on Andean bears. During the time we spent working with Dr. [Becky Zug](https://www.linkedin.com/in/becky-zug-52b0a68a), Professor and Director of the Carnivore Lab at the USFQ, and traveling to different ecosystems around the country, we learned 2 key things:

1. Ecuador is one of the most biodiverse countries in the world. It is recognized as one of the 17 megadiverse countries by the United Nations Environment Programme (UNEP) and Conservation International.
2. While camera traps and bioacoustic monitors are quite popular, most of the data is reviewed by humans and managed with spreadsheets.

We kind of knew both of these points ahead of our trip, but seeing was believing. The variety of ecosystems and wildlife we experienced in a couple weeks of travel was beyond our expectation (we didn’t even make it to the Galapagos on this trip)! It was also inspiring to witness the passion of the faculty and students at USFQ, researchers at Tiputini Biodiversity Station and Mashpi Reserve, and the local guides we travelled with (some of which are researchers in their own right).

![Introducing AI to researchers at the Tiputini Biodiversity Station](/assets/ampere-powered-biodiversity-server/01-introducing-ai-to-researchers-at-the-tip.png)
_Introducing AI to researchers at the Tiputini Biodiversity Station_

We spent much of the trip doing whatever we could to bring technology and AI to bear (pun intended) on wildlife research. Most of this was in the form of writing scripts to help with managing video data and introducing researchers to tools like [AddaxAI](https://addaxdatascience.com/addaxai/). But the real goal was to help set up a platform at USFQ which could automatically annotate and manage camera trap data from researchers across the country: the biodiversity server.

At the core of this system is a 2U rack server fitted with 2 Ampere® Altra® Series Processors (that’s 160 cores)! Thanks to support from [Joe Speed](https://www.linkedin.com/in/joespeed) and [Sean Varley](https://www.linkedin.com/in/sean-lentz-varley), the server was donated by [Ampere](https://www.linkedin.com/company/amperecomp) to the BearID Project and re-donated to USFQ’s Carnivore Lab. While the server was quickly racked in the server room at USFQ by their IT team, it took several months for the Carnivore Lab to acquire a sufficient hard drive to use in the server (there are still 23 SSD bays for future expansion!).

![SSD installed into first drive bay of Ampere server](/assets/ampere-powered-biodiversity-server/02-ssd-installed-into-first-drive-bay-of-am.png)
_SSD installed into first drive bay of Ampere server_

A significant factor in the selection of the Ampere server (aside from the donation) is the company’s focus on delivering [high performance, energy efficient cloud native processors](https://amperecomputing.com/company/about-us). Ampere have several blogs on the subject:

* [Engineering AI’s Future: Democratizing Scalable and Sustainable Compute](https://amperecomputing.com/blogs/engineering-ai-future) (2025)
* [Powering AI Progress Without Costing the Planet](https://amperecomputing.com/blogs/powering-ai-progress) (2025)
* [The Data Center Dilemma: Balancing Growth, Efficiency & Environmental Impact](https://amperecomputing.com/blogs/data-center-dilemma) (2024)
* [How Can Data Centers be More Sustainable?](https://amperecomputing.com/blogs/how-can-data-centers-be-more-sustainable) (2023)

Having this powerful yet efficient server installed at USFQ enables Ecuadorean researchers to maintain sovereignty over their data. There’s no longer a need to upload all their data to web services in another country just to have access to sophisticated AI and data management. Data sovereignty combined with compute efficiency make Ampere a perfect fit for the brain of a local biodiversity server.

To harness the power of the cloud native processors from Ampere for a biodiversity server, we need a modern, cloud native software solution. We found the perfect solution in [TRAPPER](https://trapper-project.readthedocs.io/en/latest/). TRAPPER is a next-generation, open-source Django based web application revolutionizing camera trapping project management! It takes a modern approach to camera trap data management: full compliance with the emerging global Camtrap DP standard, cutting-edge AI processing pipelines, and deployment flexibility that scales from laptop research to enterprise cloud infrastructure.

![TRAPPER: How does it work?](/assets/ampere-powered-biodiversity-server/03-trapper-how-does-it-work.jpg)
_TRAPPER: How does it work?_

TRAPPER is an evolving ecosystem consisting of several synergistic modules:

* Trapper Expert — the core web application (TRAPPER), providing all essential system functionalities.
* Trapper Citizen Science — an innovative frontend application (UI) for TRAPPER, specifically designed for Citizen Science projects.
* Trapper AI — a module responsible for integrating and configuring AI models for object detection and species classification. This component includes the Trapper AI Manager web interface and Trapper AI Worker.
* Trapper Jupyter Hub (not yet released) — a module for sharing JupyterHub and Jupyter notebooks within TRAPPER, enabling users to explore and analyze data using Python or R scientific libraries.
* Trapper Tools — a Python CLI application for creating and uploading camera trap data packages compatible with the TRAPPER system.

TRAPPER is developed by the [OPEN SCIENCE CONSERVATION FUND](https://www.linkedin.com/company/os-conservation) (OSCF). We began collaborating with OSCF in 2024. They helped set up TRAPPER 2.0 Beta on the Biodiversity Server at USFQ. Importing data from the USFQ Carnivore Lab is underway.

![TRAPPER screenshot](/assets/ampere-powered-biodiversity-server/04-trapper-screenshot.jpg)
_TRAPPER screenshot_

Seeing the value of efficient Arm-based Ampere servers, OSCF set up an integration and test server in Germany utilizing Ampere Altra cloud computing from [Hetzner](https://www.linkedin.com/company/hetzner-online). TRAPPER 2.0 will come out of the box with native Arm64 support. To scale TRAPPER even further, a new collaboration is underway from OSCF, BearID Project, USFQ, and [San Diego Zoo Wildlife Alliance](https://www.linkedin.com/company/sandiegozoowildlifealliance) (SDZWA). With funding from a [WILDLABS Community](https://www.linkedin.com/company/wildlabs-community) Award, the team will simplify deployment, enhance workflows, and improve usability of the software while increasing accessibility by providing comprehensive support resources and low-cost, Arm-based server options, like [Raspberry Pi](https://www.linkedin.com/company/raspberrypi) and [NVIDIA](https://www.linkedin.com/company/nvidia) Jetson. The project, [Trapper Keeper](https://wildlabs.net/discussion/wildlabs-awards-2025-trapper-keeper-scalable-and-energy-efficient-open-source-camera), will conduct real-world usability testing with a set of diverse partners in early 2026.

More on that soon!
