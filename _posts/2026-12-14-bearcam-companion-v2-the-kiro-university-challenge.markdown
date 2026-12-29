---
layout: post
title: "BearCam Companion v2: The Kiro University Challenge"
author: Ed
date: 2026-12-14 12:00:00
excerpt: "Leveraging the Kiro University Challenge to kickstart the modernization of the BearCam Companion app."
categories: ["BearID Project", "BearCam Companion v2"]
tags: [aws-heroes, amplify, kiro]
canonical_url: "https://builder.aws.com/content/3NS09KfVI1hF27qFlD3kFXnT8Vo/bearcam-companion-v2-the-kiro-university-challenge"
series: bearcam-companion-v2
series_order: 2
---
As mentioned in the [initial post of this series](/2026/12/13/bearcam-companion-v2-an-amplify-full-stack-web-application-overhaul-with-kiro.html), the [Kiro University Challenge](https://kiro.dev/2026/university/) sparked me to start on a much needed overhaul of the [BearCam Companion web app](https://app.bearid.org/) using Kiro for agentic development. The motivation was earning Kiro credits from the challenge, which could be used later to expand the application once updated. The challenge listed 7 Kiro features to be used in a new project, each worth a defined number of Kiro credits:

1. Spec-driven development: 250 credits
2. Steering documents: 250 credits
3. Hooks: 250 credits
4. Property-based testing: 500 credits
5. Powers: 500 credits
6. Model Context Protocol (MCP): 1000 credits
7. Custom agents: 1000 credits
8. Complete all 7 lessons: 1000 credits

There were an additional two bonus lessons (250 credits each) which I didn’t get to.

To begin the BearCam Companion transformation, I started a discussion with Kiro with the following:

> *I have a web application built on Amplify gen 1. I want to build a new version using Amplify gen 2. Where should I start?*

One of the first decisions was a choice between migrating the app using Amplify tools or starting a greenfield project to rebuild from scratch. Since I wanted to take advantage of the latest tools and services, I decided on a full rebuild to create BearCam Companion v2. Guided by Kiro, we decided to move from Create React App and Amplify Gen 1 to Next.js App Router and Amplify Gen 2. It also replaces DataStore with direct AppSync queries and enforces authorization at the API level.

To bring Kiro up to speed, I pointed to the original [BearCam Companion repo](https://github.com/hypraptive/bearcam-companion) to quickly learn the required functionality. I also mentioned potential changes which should be considered during design, including the potential of replacing Amazon Rekognition with custom models, structure the data to make it easy to generate datasets for training an identification model, and allow for changing the frequency of pulling images from [Explore.org](http://explore.org). Once Kiro had the concept, we were ready to start.

## Kiro features in the challenge

![Kiro IDE showing the bearcam-companion-v2 project, the merge-reviewer agent file and a chat summary](/assets/bearcam-companion-v2/a2-01.webp)

### Steering docs: write the project down once

The first Kiro feature I took advantage of was steering documents. Steering docs tell Kiro how to behave, so its output consistently follows your established patterns, libraries, and standards without you having to repeat yourself. We developed a set of steering files in `.kiro/steering/`:

* `stack.md` covers the tech choices and what we are not using (no DataStore, no AWS SDK v2).
* `project.md` covers the goals, camera feeds, user roles, and the v1 migration plan.
* `data-model.md` holds the Amplify schema, the denormalized-field rules, and a v1-to-v2 field mapping.
* `conventions.md` covers naming, Server Components by default, and "never call the Amplify client from a component."
* `backend.md` covers the Lambda designs.

Because these load into every session, the agent started each task already knowing the rules. One example is that `bearCount`, `bearList`, and the consensus fields are only written by the `compute-bear-list` Lambda, never by the frontend. We also used the docs to record open decisions, such as the three Cognito user-migration options. A later commit, "Specify API Gateway for ingest-image to support external callers," shows the docs being updated when a design decision changed.

### Specs: requirements, then design, then tasks

Next we decided on the spec workflow as follows:

* Requirements — what the feature must do, written as user stories / acceptance criteria
* Design — how it will be built (components, data flow, API calls, etc.)
* Tasks — a concrete checklist of implementation steps Kiro works through one by one

For BearCam Companion v2, Kiro suggested breaking the project into a few focused specs rather than one giant one:

* `project-setup` — scaffold Next.js + Amplify Gen 2, configure auth, deploy a skeleton to Amplify Hosting
* `image-gallery` — the public browsable gallery (list view, filters, image detail page with bounding boxes)
* `bear-identification` — the authenticated identification flow (dropdown, voting, bear registry)
* `image-ingestion` — the admin ingestion pipeline (`ingest-image` Lambda, admin UI trigger, `detect-objects` Lambda)
* `admin-tools` — bounding box editor, detection review, bear registry management

We also discussed how to set up the project to use data already collected by BCCv1. Kiro provided 3 options:

* Option A: Start fresh, keep the S3 images
* Option B: Full migration — DynamoDB + S3
* Option C: Share the existing S3 bucket and DynamoDB tables

I went with the recommended Option B using a one-time script and developing a data migration spec to make sure BCCv2 is ready to receive migrated data.

### Hooks: automate the workflow around tasks

Run a command or agent prompt automatically when specific events happen in your session - the agent modifies a file, invokes a tool, or completes an action. Hooks are great for automating a trigger and corresponding action, so Kiro can handle the execution.

Hooks allow for running a command or agent prompt automatically when a specific event happens. Think of these as a trigger and action. We created three hooks for the project which live in `.kiro/hooks/`:

* **Create Feature Branch on Task Start** is a hook to ensure all new development happens on a feature branch. Before a new task is started (trigger: `PreTaskExec`), it creates or switches to a `feature/<slug>` branch following the project's naming convention. It refuses to run if the working tree is dirty.
* **Commit Code on Task Complete** tells the agent to commit on completion of a task (trigger: `PostTaskExec`) with the task title as the message. Early versions produced poor commit messages due to pulling commit messages from the wrong task fields. This took some effort to resolve.
* **Lint on save** runs `eslint --fix` on `.ts` and `.tsx` files when they are saved (trigger: `PostFileSave`).

### Property-based testing: correctness properties in the design

The specs created by Kiro included optional tasks to write property-based and unit tests. I included all optional tests. As an example, there are 5 supported camera feeds from [Explore.org](http://explore.org). The following test was created to validate any lookup in `CAM_FEEDS` returns a non-empty string.

`constants.cam-feeds.test.ts`:

```typescript
import { describe, expect, it } from 'vitest';
import fc from 'fast-check';

import { CAM_FEEDS, type CamFeed } from './constants';

describe('CAM_FEEDS', () => {
  // Feature: project-setup, Property 4: CAM_FEEDS key completeness
  // Validates: Requirements 7.1, 7.3
  //
  // For any value of type CamFeed ("BF" | "RF" | "BFL" | "KRV" | "RW"),
  // looking it up in CAM_FEEDS always returns a non-empty string — no CamFeed
  // value maps to undefined or an empty string.
  it('Property 4: maps every CamFeed key to a non-empty string', () => {
    fc.assert(
      fc.property(
        fc.constantFrom<CamFeed>('BF', 'RF', 'BFL', 'KRV', 'RW'),
        (key) => {
          const slug = CAM_FEEDS[key];
          expect(typeof slug).toBe('string');
          expect(slug.length).toBeGreaterThan(0);
        },
      ),
      { numRuns: 5 },
    );
  });
});
```

### Powers and MCP: Amplify Gen 2 knowledge and AWS access

We added the AWS MCP server (`aws-mcp`) in workspace settings, running through `uvx` with `mcp-proxy-for-aws-cli`. We also installed the AWS Amplify power, which brings in its own MCP entry and version-specific guidance for Gen 2 auth, data, storage, and deployment. A "Full path for uvx" commit fixed a launch problem, because GUI-launched processes didn't inherit the shell PATH.

These matter because Amplify Gen 2 syntax changes often. The power provides current patterns for `defineAuth`, `defineData`, and `defineStorage`, and the MCP server gives access to AWS documentation and APIs.

### Custom agent: merge-reviewer

The most recent addition is `merge-reviewer.json`. It is a read-only reviewer for the full stack to be run on feature branches before merging:

* It diffs the feature branch against the target and judges the changes against the steering docs.
* It checks the project's hard rules: AppSync `@auth` enforcement, no frontend writes to denormalized fields, SDK v3 only, and the invocation-agnostic `ingestImage` shape.
* It runs lint, build, typecheck, and tests, and reports exactly what it ran.
* It returns findings grouped as Blocker, Should-fix, or Nit, followed by a verdict.
* Permission rules deny all file writes and destructive git or shell commands. They allow only read-only git, grep, and lint, build, and test commands.

This reviewer caught real issues during development.

## The Build

By the time I got started, there was only about a week until the Kiro University Challenge final was due. I focused on the first two tasks, which were enough to showcase all the Kiro features I was planning to use.

I started out using the 50 credits on a free Kiro Plan. I had to upgrade to Kiro Pro (1,000 credits / month) to complete the desired tasks.

### Project Setup

The `project-setup` task has 25 sub-tasks. It covers bootstrapping Next.js 14, Amplify Gen 2 stubs, shadcn/ui with Tailwind v4, the Cognito auth resource, a test suite, and an Amplify hosting build spec.

![AWS Amplify console bootstrapping a new app, 11 of 14 steps completed](/assets/bearcam-companion-v2/a2-02.webp)

Most of the setup and code happened in tasks 1-19. Task 20 updated the `.gitignore` while 21 performed a checkpoint to verify TypeScript and build pass locally. Task 22 deployed the backend to a sandbox. This initially failed due to a permissions issue which Kiro was able to resolve.

All the property-based and unit tests were developed as part of task 23 while 24 ensured all tests passed. The final task 25 connected the repository to Amplify Hosting and verified deployment. After fixing some minor `package-lock.json` file issues, deployment was successful.

On completion, the merge-reviewer agent reviewed the feature branch and eventually merged it to main.

### Image Gallery

The `image-gallery` task has 18 sub-tasks. It covers the browsable gallery and image detail pages with filters, search, pagination, bounding-box overlays, and URL-backed query state. Task 1 created the gallery module structure and shared types. Tasks 2-13 implemented modules and tests. Task 14 ensured all tests passed. Tasks 15-17 wired in the app pages and states. The final checkpoint in task 18 ensured all tests were passing.

Since there was no data in the system yet, Kiro created a script, `seed-gallery.ts`, to add test images to the local build (test images were sourced from the internet and have nothing to do with bears or the [Explore.org](http://explore.org) web cams). The gallery initially rendered blank because Amplify wasn't configured for SSR and a root page shadowed the gallery route. This was subsequently fixed by Kiro.

![BearCam Companion v2 gallery running locally, with search, filters and test images](/assets/bearcam-companion-v2/a2-03.webp)

On completion, the merge-reviewer agent reviewed the feature branch and eventually merged it to main. The deployed version has no test images as I did not want to pollute the databases.

### Image Ingestion

The `image-ingestion` task has 14 sub-tasks. Its design uses API Gateway REST with a Cognito authorizer for the admin UI and API keys with a usage plan for external callers. The core `ingestImage()` is a pure function behind a thin event adapter.

Due to time constraints, this task was not executed.

## How did it go?

The [bearcam-companion-v2 repo](https://github.com/hypraptive/bearcam-companion-v2) has about 80 commits. Two specs are finished (`project-setup` and `image-gallery`). A third (`image-ingestion`) has its requirements, design, and tasks written, with 14 tasks still open.

I used about 400 credits running Kiro on Auto mode to get this far. After the Kiro University Challenge team confirmed my work, I was listed in the [graduating class](https://kiro.dev/2026/university/winners/) and awarded 4,750 bonus credits.

You can see my video submission for the final here:

{% include embed/youtube.html id='5dusIoVGTcs' %}

### What worked well

The steering docs held the project rules. Specs turned features into small, verifiable tasks. Hooks removed git bookkeeping. Property tests covered the logic that is easy to get subtly wrong. The Amplify power and AWS MCP server kept Gen 2 code current. The merge reviewer gave a final pass before merging. Next up is `image-ingestion`, then the data migration spec.

### What didn’t go as well

Not everything went smoothly:

* The gallery initially rendered blank because Amplify wasn't configured for SSR and a root page shadowed the gallery route. This issue was fixed.
* `package-lock.json` drifted twice and broke `npm ci` on Amplify hosting. Both times we synced it.
* The commit-message hook needed several iterations.

## What’s next

There’s a lot of functionality left to implement bccv2. I will stick mostly to the existing development plan. However, since I started the project, AWS announced a [new version of AWS Amplify](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) during AWS re:Invent. So the next step is to revisit all the specs with Kiro to see what needs to change for this latest version.

Once we rebase the specs we can continue building out the application. Hopefully I can get it done using the credits I received from the Kiro University Challenge (and before they expire). If nothing else, at least I have a great foundation built from the Kiro features I utilized in the challenge.

*Note: Kiro helped write this blog by responding to the prompt:*

> *Summarize the work we have done so far on BearCam Companion v2 in blog form. Focus on how we used various Kiro features to achieve the work, especially steering docs, specs, hooks, property-based testing, powers, MCP and customer agents.*
