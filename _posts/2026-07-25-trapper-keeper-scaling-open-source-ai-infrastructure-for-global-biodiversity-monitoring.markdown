---
layout: post
title: "Trapper Keeper: Scaling Open-Source AI Infrastructure for Global Biodiversity Monitoring"
author: Ed
date: 2026-07-25 12:00:00
excerpt: "A recap of the Trapper Keeper project: refactoring TRAPPER into a scalable, deployable ecosystem for camera trap data, from Raspberry Pi mini-servers to the global stage at ICTC and MWC Barcelona."
categories: ["BearID Project", "Trapper"]
tags: [ampere, arm, trapper, camera-traps, wildlabs, oscf, usfq, sdzwa]
canonical_url: "https://www.linkedin.com/pulse/trapper-keeper-scaling-open-source-ai-infrastructure-global-ed-miller-mqhoc/"
---
## Introduction: Closing the Biodiversity Data Gap

Imagine you are a researcher in the Andes or the coastal forests of British Columbia. You are collecting tens of thousands of camera trap images monthly, but in these remote locations, your internet is unstable, and uploading terabytes of raw data to the cloud is impossible. Furthermore, sensitive data—including images of threatened species or human recordings—requires the security of local management.

![The BearID Project Team, Dr. Melanie Clapham, Mary Nguyen, and Ed Miller, with a camera trap in British Columbia, Canada](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/01-the-bearid-project-team-dr-melanie-claph.png)
_The BearID Project Team, Dr. Melanie Clapham, Mary Nguyen, and Ed Miller, with a camera trap in British Columbia, Canada_

The Trapper Keeper project was born to address this “data bottleneck”. Supported by the [WILDLABS](https://wildlabs.net/) Awards and [Arm](https://www.arm.com/), our mission is to provide the "connective tissue" for biodiversity monitoring: an open-source, AI-powered infrastructure that manages the entire lifecycle of camera trap data—from the remote edge to institutional servers.

## Our Journey: Building for the Real World

With a career spent in the high-tech sector, I often took technology for granted—until I began applying it to wildlife. A decade ago, while experimenting with machine learning to identify individual brown bears at Brooks Falls, I discovered a major hurdle: most conservationists were still drowning in manual data classification. As a co-founder of the [BearID Project](https://bearresearch.org/), it became clear that we didn't just need better models; we needed a scalable, end-to-end open-source infrastructure to bridge the gap between raw field images and meaningful conservation action.

The conservation technology landscape is often fragmented, with many disconnected, stagnant software projects. We chose not to reinvent the wheel, but to build upon [TRAPPER](https://gitlab.com/trapper-project/trapper), an open-source platform under development for a decade.

During the grant period, our team—a global consortium including the [Open Science Conservation Fund](https://os-conservation.org/) (OSCF, Poland), [BearID Project](https://bearresearch.org/) (US, Canada), [San Diego Zoo Wildlife Alliance](https://sandiegozoowildlifealliance.org/) (SDZWA, US), and [Universidad San Francisco de Quito](https://www.usfq.edu.ec/) (USFQ, Ecuador), worked to transition TRAPPER into a robust, professional-grade ecosystem. Our goal was to ensure this technology could survive and thrive in the most challenging field conditions while remaining energy-efficient on Arm-based hardware.

## Key Technical Milestones & Achievements

We have successfully turned TRAPPER into a scalable, easily deployable ecosystem. Trapper 2.0 is currently in alpha, with the official release planned for autumn 2026. Key achievements include:

* The Refactored AI Worker: We delivered a sophisticated AI Worker that automatically detects available hardware—whether a standard CPU, NVIDIA GPU, or Raspberry Pi with AI HAT+—and launches the appropriate runtime for efficient processing.
* Edge-Based AI Power: We optimized our stack for portable mini-servers using the Raspberry Pi 5 and NVIDIA Jetson. By converting world-class species classifiers from SDZWA (covering the Amazon, Andes, Southwest USA, and African Savanna) into Hailo-compatible formats, we brought automated species identification directly to the field.

![Raspberry Pi 5 with AI HAT+ Trapper Keeper mini-server](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/02-raspberry-pi-5-with-ai-hat-trapper-keepe.jpg)
_Raspberry Pi 5 with AI HAT+ Trapper Keeper mini-server_

* Data Standardization: We integrated the Camtrap DP standard, enabling a 1-click export to the GBIF IPT network. This ensures that data collected in remote regions is FAIR (Findable, Accessible, Interoperable, and Reusable) and can be rapidly transformed into global conservation knowledge.
* Advanced Video Support: We moved beyond simple image processing, refactoring our data models to handle complex video workflows, including frame-level annotations and animal tracking using tools like ByteTrack.

![TRAPPER 2.0 simplifies the journey from raw field data to standardized biodiversity information](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/03-trapper-2-0-simplifies-the-journey-from-.png)
_TRAPPER 2.0 simplifies the journey from raw field data to standardized biodiversity information_

## Outcomes: From Lima to Barcelona

### This year, we took Trapper Keeper to the global stage to ensure our tools are interoperable and relevant across sectors:

* International Conservation Technology Conference (ICTC) 2026 (Lima, Peru): We hosted a hands-on workshop for over 30 practitioners, demonstrating the full TRAPPER stack on everything from laptops to Ampere-powered "Fly-away Kits". [Read our ICTC reflections here.](https://www.linkedin.com/pulse/conservationist-technologists-flock-lima-ictc-2026-ed-miller-9jjlc)

![Kamil Morawski and Ed Miller show off Trapper Keeper in the Arm booth at ICTC 2026](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/04-kamil-morawski-and-ed-miller-show-off-tr.png)
_Kamil Morawski and Ed Miller show off Trapper Keeper in the Arm booth at ICTC 2026_

* Mobile World Congress (MWC) Barcelona (Spain): In the Canonical booth, we showcased Trapper running on a portable AI 5G hotspot to thousands of visitors, demonstrating how telecom-grade infrastructure can be applied to wildlife conservation. [See our update from MWC Barcelona here](https://www.linkedin.com/feed/update/urn:li:activity:7436911698600488961).

![Karolina Kuczkowska and Izabela Stachowicz share the Trapper Keeper vision in the Canonical booth at MWC Barcelona](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/05-karolina-kuczkowska-and-izabela-stachowi.png)
_Karolina Kuczkowska and Izabela Stachowicz share the Trapper Keeper vision in the Canonical booth at MWC Barcelona_

* WILDLABS Variety Hour (Online): We presented a speed talk on TRAPPER as a scalable, open-source camera trap infrastructure to the global WILDLABS community. [Watch the WILDLABS Variety Hour episode here](https://youtu.be/itmCgHLQZ5o?si=rQtGOJIbEZjanIAb).

## Global Collaborations & Impact

A tool is only as good as its community. We are validating TRAPPER 2.0 through usability testing with a diverse network of partners:

* Indigenous-led conservation: Partnering with the Nanwakolas Council to track bears in Canada.
* Biodiversity hotspots: Monitoring pumas and Andean bears with USFQ in Ecuador.
* Scientific Networks: Aligning with the Mammal Research Institute Polish Academy of Sciences to monitor wildlife in the Białowieża Forest.

Integrated AI models impact over 200 species, including red-listed animals like the Andean bear, jaguar, and lowland tapir.

## Looking Ahead: Join the Network

The Trapper Keeper project has moved conservation technology toward a reusable, open infrastructure that organizations can own and run themselves.

Beyond testing and releasing TRAPPER 2.0 later this year, our next steps include extending the AI pipeline toward individual identification (led by BearID) and continuing development through the BIG\_PICTURE project. We invite the WILDLABS community to explore our resources and join us in democratizing wildlife monitoring.

* Explore the Code: [https://gitlab.com/trapper-project/trapper](https://gitlab.com/trapper-project/trapper)
* Read the Docs: [https://trapper-project.readthedocs.io/en/latest/](https://trapper-project.readthedocs.io/en/latest/)
* Get in Touch: Find us on the [WILDLABS.net](http://WILDLABS.net) forums!

![Whether you're working in a research center or a remote field station, TRAPPER 2.0 scales to your needs. Designed to operate with unreliable internet and different power constraints, it brings advanced AI-powered camera trap workflows wherever needed](/assets/trapper-keeper-scaling-open-source-ai-infrastructure-for-global-biodiversity-monitoring/06-whether-you-re-working-in-a-research-cen.png)
_Whether you're working in a research center or a remote field station, TRAPPER 2.0 scales to your needs. Designed to operate with unreliable internet and different power constraints, it brings advanced AI-powered camera trap workflows wherever needed_

## Acknowledgments

This transformative work was made possible through the WILDLABS Awards. We extend our deepest gratitude to Arm for their generous funding and technical expertise, and to [Ampere Computing](https://amperecomputing.com/), [Canonical](https://canonical.com/) and [NextComputing](https://solutions.nextcomputing.com/) for their support in global demonstrations.

[You can also find this [article on WILDLABS](https://wildlabs.net/en/article/trapper-keeper-scaling-open-source-ai-infrastructure-global-biodiversity-monitoring).]
