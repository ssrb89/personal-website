---
title: "How I Built and Launched My Personal Website: "
description: "A Step-by-Step Guide for Beginners"
pubDate: 2026-11-15
tags:
  - personalwebsite
  - astro
  - cloudflare
---

# How I Built and Launched My Personal Website: A Step-by-Step Guide for Beginners

## Introduction

Have you ever wanted to create your own website but felt that it was too complicated or required extensive programming knowledge?

I had the same thought.

As someone working in the DevOps and technology space, I wanted to create my own personal website where I could share my technical knowledge, document my learning journey, publish blogs, and build my online presence.

Rather than choosing a complicated approach, I decided to use modern tools that make website creation and deployment relatively simple.

In this blog, I'll walk you through how I built and launched my personal website, the technologies I selected, why I chose them, and how everything works together.

The interesting part is that you don't need to purchase a server, configure a complicated hosting environment, or spend a lot of money to get started.

Let's go through the process.

## 1. Understanding What We Need

Before starting, let's understand the basic components required to make a website available on the internet.

Think of creating a website like opening a physical shop.

- **Website:** Your actual shop, where visitors can see your products and information.
- **Domain name:** Your shop's address, such as `smrutibehera.com`.
- **Hosting:** The physical location where your shop exists.
- **DNS:** The system that helps visitors find your shop using its address.
- **SSL certificate:** The security mechanism that protects communication between visitors and your website.

We need all these components to make our website accessible to everyone.

## 2. Choosing the Technologies

I wanted a solution that was simple, reliable, fast, and affordable.

After exploring different options, I selected the following technologies.

| Technology | Purpose |
|---|---|
| Astro | Website generation |
| Minrock | Website template |
| GitHub | Store and manage website code |
| Cloudflare Pages | Host and deploy the website |
| Namecheap | Purchase the domain |
| Cloudflare DNS | Manage domain DNS and connect it to hosting |

Let's understand each one.

### 2.1 Astro – Building the Website

Astro is a modern website framework that helps developers build fast websites.

Instead of building everything from scratch, Astro provides the foundation for creating websites.

Why did I choose Astro?

- It generates lightweight, fast-loading websites.
- It is particularly suitable for personal websites, portfolios, and blogs.
- It supports modern web technologies.
- It can generate static websites, which don't require a server running continuously to serve every visitor request.

For a personal portfolio and technical blog, Astro was a good fit.

Website: https://astro.build/

### 2.2 Minrock – A Ready-Made Website Template

Building a website from scratch can take considerable time, especially when you need to design the layout and user experience.

I used Minrock, an Astro-based website template.

A template provides a ready-made starting point with an existing design and layout.

Why use a template?

- Saves development time.
- Provides a professional-looking design.
- Reduces the amount of work required to get started.
- Allows you to focus on your website rather than designing everything from zero.

Website: https://astro.build/themes/

### 2.3 GitHub – Storing the Website

Once the website was ready, I needed a place to store its code.

I used GitHub.

GitHub is an online platform where developers store and manage their code.

Think of it as Google Drive for software development, with additional capabilities to track changes and maintain different versions of your work.

Why GitHub?

- Keeps the website code safely stored online.
- Tracks changes made to the project.
- Makes it easy to collaborate with others.
- Integrates with deployment platforms such as Cloudflare Pages.

I created a repository for my personal website and pushed my website project to it.

Website: https://github.com/

### 2.4 Cloudflare Pages – Hosting the Website

Now comes an important part: making the website available on the internet.

For this, I selected Cloudflare Pages.

Cloudflare Pages is a hosting platform designed for websites, particularly static websites.

One of its biggest advantages is that you don't need to manage a traditional web server.

Why Cloudflare Pages?

- Offers a free tier suitable for many personal websites.
- Supports automatic deployment from GitHub.
- Provides a global content delivery network.
- Offers HTTPS support.
- Removes the need to maintain a traditional hosting server.

Another useful feature is automatic deployment.

Whenever I push changes to my GitHub repository, Cloudflare Pages automatically detects those changes, builds the website, and publishes the updated version.

I don't need to manually upload website files every time.

Website: https://pages.cloudflare.com/

### 2.5 Namecheap – Purchasing the Domain

A website needs an address so people can visit it.

I purchased my domain, `smrutibehera.com`, from Namecheap.

A domain name is simply the human-readable address of your website.

For example:

- Without a domain: Visitors would need to remember a hosting URL.
- With a domain: Visitors can simply type `smrutibehera.com`.

Why Namecheap?

- Simple domain registration process.
- Easy domain management.
- Competitive domain registration pricing.

One important thing to understand: purchasing a domain does not automatically mean your website is hosted there.

The domain and hosting are two separate services.

Website: https://www.namecheap.com/

### 2.6 Cloudflare DNS – Connecting Everything

I purchased my domain from Namecheap but hosted my website on Cloudflare Pages.

So, how does someone visiting my domain reach the website hosted on Cloudflare?

That's where DNS comes in.

DNS stands for Domain Name System.

Think of DNS as the internet's phonebook. It translates a domain name into the information needed to locate the website.

I configured Cloudflare as my DNS provider by updating the nameservers in Namecheap with the nameservers provided by Cloudflare.

After the DNS configuration was complete, Cloudflare could manage the DNS records for my domain and connect it to my Cloudflare Pages website.

This is what allows visitors to access my website using my own domain name.

## 3. Building and Deploying the Website – Step by Step

Now that we understand the technologies, let's look at the actual process.

### Step 1: Create a GitHub Account

First, create an account on GitHub if you don't already have one.

GitHub will be used to store your website project.

Visit https://github.com/ and sign up.

### Step 2: Get a Website Template

Instead of developing a website from scratch, I selected an Astro-based template called Minrock.

This gave me a ready-made foundation for my personal website.

You can explore available Astro templates at https://astro.build/themes/.

### Step 3: Store the Project on GitHub

I created a GitHub repository named `personal-website` and pushed the website project to it.

My repository:
https://github.com/ssrb89/personal-website

At this point, the website project was safely available online.

However, it wasn't yet publicly accessible through my own domain.

### Step 4: Create a Cloudflare Account

Next, I created an account on Cloudflare.

Cloudflare provides several services, including website hosting, DNS management, security, and performance optimization.

I used Cloudflare Pages to host my website.

Visit https://dash.cloudflare.com/ and create an account.

### Step 5: Connect GitHub with Cloudflare Pages

This is where things become interesting.

Instead of manually uploading website files to a hosting server, I connected my GitHub repository directly to Cloudflare Pages.

The process involved:

1. Opening Cloudflare Pages.
2. Creating a new project.
3. Connecting my GitHub account.
4. Selecting my personal website repository.
5. Configuring the build settings.

Cloudflare needs to know how to build the website.

For my Astro project, I used the following settings:

- Build command: `npm run build`
- Build output directory: `dist`

Once the configuration was complete, I started the deployment.

Cloudflare automatically downloaded the project from GitHub, built the website, and published it.

After successful deployment, Cloudflare provided a temporary website URL.

My website was now live!

### Step 6: Purchase a Custom Domain

The next step was to purchase my own domain.

I purchased `smrutibehera.com` from Namecheap.

After completing the purchase, I had my own domain name.

However, the domain still needed to be connected to Cloudflare Pages.

### Step 7: Configure DNS Using Cloudflare

I added my custom domain to my Cloudflare Pages project.

Cloudflare provided two nameservers for my domain.

I went to Namecheap and replaced its default nameservers with the two nameservers provided by Cloudflare.

This tells the internet that Cloudflare will manage the DNS configuration for my domain.

DNS changes can take some time to propagate across the internet.

Once the configuration was active, Cloudflare could manage the domain's DNS records.

### Step 8: Enable HTTPS and SSL

Security is another important part of launching a website.

You might have noticed that some websites start with `http://` while others start with `https://`.

HTTPS provides an encrypted connection between the visitor's browser and the website.

This is enabled using an SSL/TLS certificate.

One thing I liked about Cloudflare Pages is that it provides HTTPS support and automatically provisions SSL/TLS certificates for custom domains.

I didn't need to purchase a separate SSL certificate.

After the certificate was provisioned, my website was accessible securely using:

https://smrutibehera.com/

### Step 9: Verify the Website

Finally, I tested the website.

I checked:

- Whether the custom domain was accessible.
- Whether HTTPS was working.
- Whether the website loaded correctly.
- Whether the website was accessible from different devices.

And that's it!

My personal website was officially live.

## 4. How Does Everything Work Together?

Now let's understand what happens when someone visits my website.

Imagine someone types `https://smrutibehera.com` into their browser.

Here is what happens behind the scenes:

1. The browser looks up the domain using DNS.
2. Cloudflare DNS provides the information needed to locate the website.
3. The visitor's browser connects securely to Cloudflare.
4. Cloudflare delivers the website content.
5. The visitor can now browse the website.

There is also another important process that happens whenever I update my website.

When I push new changes to GitHub:

1. GitHub stores the updated code.
2. Cloudflare Pages detects the new commit.
3. Cloudflare downloads the latest code.
4. It builds the website.
5. The updated website is automatically published.

This means I don't need to manually deploy my website every time I make a change.

## 5. My Website Architecture

Here is a simple representation of how all the components are connected.

**Website creation and deployment:**

GitHub Repository → Cloudflare Pages → Live Website

**Domain resolution:**

Visitor → Domain Name → Cloudflare DNS → Cloudflare Pages → Website

The overall architecture looks like this:

[Include a simple architecture diagram showing GitHub connected to Cloudflare Pages, Namecheap connected to Cloudflare DNS, and visitors accessing the website through the custom domain.]

## 6. How Much Did It Cost?

One of my goals was to launch the website without spending too much money.

I used the free hosting capabilities of Cloudflare Pages and purchased only the domain.

Here is the general cost breakdown:

| Component | Cost |
|---|---|
| Astro | Free |
| Minrock template | Depends on template licensing |
| GitHub | Free for my usage |
| Cloudflare Pages | Free tier |
| Cloudflare DNS | Free tier |
| Domain registration | Paid annually |

The primary recurring expense is the domain registration and renewal.

Always check the latest pricing and usage limits before selecting a service.

For a personal portfolio website, this is a very affordable approach compared with renting and maintaining a traditional server.

## 7. Final Thoughts

Building my personal website was a good learning experience.

What I particularly liked was how different platforms work together to simplify the entire process.

Astro helped me build the website, GitHub provided a place to manage the project, Cloudflare Pages handled hosting and deployment, Namecheap provided my domain, and Cloudflare DNS connected everything.

The entire process demonstrates that creating and hosting a personal website doesn't have to be complicated or expensive.

If you've been thinking about creating your own website, I would encourage you to give it a try.

You don't need to know everything before starting. Pick a simple project, explore the available tools, and learn along the way.

For me, this is just the beginning. I plan to use this website to share my experiences, technical learnings, and practical knowledge from my journey in DevOps and technology.

**My website:** https://smrutibehera.com/

Thanks for reading!
