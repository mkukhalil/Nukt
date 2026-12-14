---
title: "Schema markup for small businesses: what it does and doesn't do"
description: "A plain guide to schema markup: what it tells Google, which types a local business needs, how to check your site and what it won't do."
date: 2026-12-14
---

If you have talked to anyone about SEO lately, you may have heard "you need schema." Some people make it sound like a secret switch for Google and AI search. It isn't one. But it is useful, it is cheap to get right, and it is easy to get wrong without noticing.

This guide explains what schema markup is in plain terms, which kinds a local business actually needs, how to check your own website in about 10 minutes, and what schema will not do for you. You do not need to be technical to follow it.

## What schema markup is

Schema markup is a short block of code on a web page that describes the page in a fixed format, so search engines can read your key facts without guessing. Google calls it **structured data**. Your visitors never see it. It sits in the page's code and states your business type, name, address, phone number and opening hours.

Google's [introduction to structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) describes it as a standard way to give information about a page and classify what is on it. The words it uses come from schema.org, a shared vocabulary that search engines understand.

There are three ways to write it. Google recommends one called **JSON-LD**: a block of code kept apart from your visible text, which makes it the easiest kind to add and update. If someone else manages your website, that is the word to use with them.

## What it can do for you

Structured data can make a page eligible for **rich results**: search listings with extra details, such as star ratings, prices or event dates. Google keeps a [gallery of the markup it supports](https://developers.google.com/search/docs/appearance/structured-data/search-gallery), and that list changes over time.

For most small businesses, two types matter.

**LocalBusiness.** Google's [local business guide](https://developers.google.com/search/docs/appearance/structured-data/local-business) says this markup can tell Google details such as your business hours. Only two details are required: your business name and your address. Google also recommends adding your phone number, website address, opening hours, map coordinates and price range, plus your menu and cuisine if you run a restaurant.

The same guide asks you to use the most specific type that fits. A plumber should be marked up as a Plumber and an electrician as an Electrician, not just as a generic local business. If you do several trades, Google's example shows that you can list more than one.

**Organization.** Google's [organization guide](https://developers.google.com/search/docs/appearance/structured-data/organization) says this markup on your home page helps Google understand your organization's details and tell it apart from others with similar names. It can also affect which logo Google shows for you. Nothing is strictly required, but Google recommends your name, logo, website address, physical address, phone number and links to your official profiles elsewhere.

## What schema won't do

- **It does not guarantee anything.** Google's [general structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) state that it does not guarantee your structured data will appear in search results. Correct markup makes you eligible. Google still decides what to show.
- **It is not a requirement for Google's AI answers.** Google's [guide to its AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) says structured data is not required to appear in AI Overviews or AI Mode, and that there is no special markup to add for them. The same guide still suggests using structured data as part of normal SEO, because it helps pages qualify for rich results. If someone sells you special "AI schema" as the key to Google's AI answers, ask which Google page says so.
- **It does not replace what is on the page.** Google's guidelines say not to mark up content that visitors cannot see. If your hours are in the markup, they should be printed on the page too, and the two should match.
- **Not every rich result lasts.** Google's gallery no longer lists FAQ rich results, for example. A page answering common customer questions is still worth having for the people who read it. Just don't expect a special search listing from it.

## Common mistakes to avoid

1. **Hours that no longer match.** You change your hours on the front door and your Google Business Profile, but the markup still has last year's times. Google's local business guide shows how to mark seasonal hours with start and end dates, such as a closure over the winter holidays.
2. **Star ratings about yourself.** Google's local business guide says review and rating markup is meant for sites that collect reviews of other local businesses. Its guidelines also warn against marking up misleading content such as fake reviews. Adding your own five-star rating to your own site is a mistake.
3. **A generic type.** "LocalBusiness" alone works, but the most specific type that fits tells Google more.
4. **Missing required details.** Google's guidelines say items missing required properties are not eligible for rich results. For a local business, that means your name and address.
5. **Blocking the page.** Google's guidelines say pages with structured data should not be blocked from Google, for example by robots.txt (the file that tells crawlers what they may read) or by a "noindex" tag (a note asking Google not to list the page).

## Check your site in 10 minutes

1. Open Google's [Rich Results Test](https://search.google.com/test/rich-results) and paste in your home page address. It tests a public page and shows which rich results its structured data can support.
2. Look at the items it found. If you see LocalBusiness, a specific type like Plumber or Electrician, or Organization, open it and read the name, address, phone and hours.
3. If it found nothing, your site may have no structured data that Google can use for rich results. That is worth raising with whoever manages your website.
4. Compare every detail with what is printed on your page and on your Google Business Profile. Note anything that doesn't match.
5. Check for errors and warnings. Errors usually mean a required detail is missing. Warnings usually mean a recommended detail is missing.
6. If you have several locations, repeat the test on each location page.

## What to ask your web person

These four questions cover it:

- Do we have LocalBusiness markup, using the most specific type for what we do?
- Is it written in JSON-LD, the format Google recommends?
- When our hours or phone number change, does the markup change with them, or does someone have to remember to update it separately?
- Does our home page pass Google's Rich Results Test without errors?

The third question matters most. The safest setup keeps your business details in one place on the website, so the visible page and the markup always say the same thing.

## The short version

Schema markup helps Google read your basic facts without guessing. It is worth setting up once, carefully, and checking whenever your details change. It is not a ranking trick, and it is not a shortcut into AI answers. Clear pages, accurate details and the same information everywhere do most of the work.

If you would rather have someone look for you, we offer a free AI visibility check, where we'll check if ChatGPT and Google mention your business. [Get your free AI visibility check](https://nukt.agency/services/seo-aeo?utm_source=blog&utm_medium=referral&utm_campaign=schema-markup-small-business-guide).

## Sources

- [Google Search Central: Introduction to structured data markup in Google Search](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Google Search Central: Structured data markup that Google Search supports](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)
- [Google Search Central: Local business (LocalBusiness) structured data](https://developers.google.com/search/docs/appearance/structured-data/local-business)
- [Google Search Central: Organization (Organization) structured data](https://developers.google.com/search/docs/appearance/structured-data/organization)
- [Google Search Central: General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Google Search Central: Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Google Search Console: Rich Results Test](https://search.google.com/test/rich-results)
