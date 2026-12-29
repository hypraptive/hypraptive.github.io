---
layout: post
title:  "Moving the Blog to Chirpy with Kiro"
author: Ed
date:   2026-12-28 12:00:00
excerpt: "How I used Kiro to compare options for updating this blog, settle on Chirpy and Jekyll on GitHub Pages, and port 32 posts."
categories: ["Blog"]
tags: [jekyll, kiro, chirpy, github]
---
I started a technical blog at [www.hypraptive.com](https://www.hypraptive.com/) in 2017 on [Jekyll](https://jekyllrb.com/) and [GitHub Pages](https://pages.github.com/) with the default Minima theme, and it has barely changed since. I wanted a better look and some features for technical writing, and I wanted to know if this was the time to move to something on AWS. I used [Kiro](https://kiro.dev/) to work through the options and then to do the move. This post covers how that went.

![The old hypraptive blog on the Minima theme](/assets/moving-to-chirpy/old-blog-minima.png)
_The old blog on the Minima theme_

### Exploring the options
I started with a broad question: should I update to a newer theme like [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy), or build a new blog on [AWS Amplify](https://aws.amazon.com/amplify/)? Kiro compared the two for a blog that is mostly static technical content. Its recommendation was to stay on Jekyll and GitHub Pages and change the theme. Chirpy already has code blocks with copy buttons, a table of contents, search, categories and tags. Amplify is built for apps that need accounts, data and APIs, and a blog needs very little of that.

The conversation then widened, and Kiro adjusted the plan each time:

* **Two blogs.** I also have a personal blog on Blogspot and two custom domains. We looked at merging everything into one site with sections. Because I want separate technical and personal blogs, we settled on two sites, one per domain. We only worked on the technical blog.
* **AWS hosting.** Since I write about AWS, I asked how to host the blog there. Kiro described Amplify Hosting, and S3 with CloudFront.
* **Amplify Gen 3.** I mentioned a newer generation of Amplify. Kiro had not heard of it, so it searched the web, found that it had just become generally available, and read some of the early write-ups. Its summary was that Gen 3 is aimed at full-stack apps, and that I could not confirm from those articles that it handled a Jekyll site with two custom domains. I filed that away for later.
* **Hugo and Astro.** I asked about them as well. Both are good, but moving the existing posts would be more work, so we stayed with Jekyll.

I ended up with Chirpy on Jekyll, hosted on GitHub Pages at `www.hypraptive.com`, with DNS on Cloudflare. It is the simplest option, it costs nothing, and the existing URLs keep working.

### Porting the blog
![The new hypraptive blog on the Chirpy theme](/assets/moving-to-chirpy/new-blog-chirpy.png)
_The new blog on Chirpy_

Kiro did the port on a new branch so the live site stayed untouched. It started from the Chirpy starter template and made these changes:

* Kept the old post URLs, such as `/2017/01/03/deep-learning.html`, so existing links still work.
* Moved the About and BearID Project pages into Chirpy's sidebar tabs.
* Added a way to mark posts as a series, using `series` and `series_order` in the front matter. Each post in a series shows a list of its parts with links to the previous and next ones. I have since used it for the BearCam Companion posts.
* Added a disclaimer to the right sidebar, replaced the Twitter link with LinkedIn, and made favicons from the hypraptive logo.
* Added categories to all 32 posts, and tags to some of them.
* Removed Disqus, which had mostly brought junk comments. Comments are off for now.

Kiro ran the same link check that the deploy workflow runs, and I looked at the result in a local preview.

### What went wrong
Two problems showed up in the preview, and neither one was caught by the link check.

1. **Missing sidebars on posts.** I had a post layout override with a comment placed above its front matter. That made Jekyll ignore the front matter, so posts were rendered without the theme layout. All the links still worked, so the check passed. After this, Kiro also checked that every post page contained the sidebar.
2. **Images that did not line up.** My old posts position images with `align="left"` and `align="right"`. Chirpy wraps images in a link element, so that attribute stopped working. This affected 24 images in 9 posts. Kiro converted them to Chirpy's `.left` and `.right` classes, and checked the About page and one image-heavy post with screenshots from a headless Chrome.

The lesson for me was to ask for a look at the result, not only for a passing test.

### Going live
I pushed the branch, switched the Pages source to GitHub Actions, and Kiro merged it. The deploy workflow built and published the site. The last steps were the custom domain and the DNS records in Cloudflare, plus the HTTPS certificate that GitHub issues after the domain check.

### Importing my other posts
{% raw %}
With the new site live, I wanted my other writing here too. I had 19 posts on dev.to, most of them about BearCam Companion, and two new articles on AWS Builder Center. I asked Kiro to import all of them except one dev.to post that I chose to leave out. That made 20 imported posts.

#### dev.to
dev.to has a public API, so Kiro wrote a script that fetched each post's Markdown and wrote a Jekyll post with the original date, title, description and tags. It also downloaded more than 100 images into the repository, so the posts no longer depend on dev.to's servers. A few things needed special handling:

* Jekyll runs anything inside `{{ }}` or `{% %}`. My React code samples and dev.to's own `{% embed %}` and `{% twitter %}` tags would have broken the build. Kiro wrapped each post body in a `{% raw %}` block, turned the YouTube embeds into Chirpy's video include, and turned the tweets into links.
* Links between my posts now point to the copies on this blog.
* The nine original BearCam Companion posts became a series, using the feature from the port. Other posts got categories such as Talks and Interviews and Generative AI.
* I first planned to make this blog the canonical home of the BearCam Companion posts, then changed my mind. Each imported post now has a `canonical_url` pointing to the original on dev.to. Three posts that started on Medium point to Medium.

#### AWS Builder Center
The two BearCam Companion v2 articles live on Builder Center. Its article list is built with JavaScript, so Kiro could not list my posts from the profile page, and I gave it the two article URLs. It could read the articles, but the text came back without headings, links or code. It found that the page HTML kept the structure and started on a converter. Then I offered to paste the Markdown from the editor, which was simpler. The paste had its own flaws: blank lines between every line of the code block, and stray spaces. Kiro rebuilt the code block from the page HTML and compared it with the original line by line. For these two posts, the Builder Center articles are the canonical copies, so each post here has a `canonical_url` pointing to its Builder Center original.

Checking turned up a few mistakes along the way. Kiro first told me the BearCam Companion series had 11 posts, and it has 9. Converting the dev.to timestamps to Pacific time moved some dates back a day, so I used the dates dev.to shows. The Llama on Graviton post mentioned a banner image that I had not imported, so I added the banner with a caption.
{% endraw %}

### How it went with Kiro
I made the decisions: which theme, which hosting, what to keep, what the pages should look like, and later which copy of each imported post is the canonical one. Kiro did the comparison, the research, the porting, the importing and the checking, and it told me when it was unsure, for example about Amplify Gen 3. It also needed corrections, as the problems above show, and it miscounted a series by two posts.

Three things stood out from the importing. Each import was a script, so the 20 posts and more than 100 images were converted the same way. Checks that looked at the result, such as screenshots, page counts and a line-by-line comparison of a code block, found problems that the link check missed. And Kiro was weakest at pulling clean content out of a web page. When I pasted the Markdown myself, the result was better than the conversion it was building.

The whole job, the move and the imports, took one long conversation, and the work is saved as ordinary commits in the repository.

If you have a Jekyll blog that is due for an update, Chirpy is worth a look and Kiro can do the work!
