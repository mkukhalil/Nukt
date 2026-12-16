---
title: "Should you let AI bots read your website? A plain guide"
description: "Which AI bots help ChatGPT, Claude and Google's AI answers find you, which only collect training data, and how to check your settings."
date: 2026-12-16
---

When someone asks ChatGPT or Claude to recommend a plumber, a dentist or a bakery nearby, the answer is built partly from websites those tools were able to read. If your website turns their bots away, you may be left out of those answers, and nobody will tell you.

You may also have heard that AI companies use websites to train their models, and that you can opt out. Both things are true. The catch is that they are usually handled by different bots, and blocking the wrong one can cost you visibility you wanted.

This guide explains which bots do what, how to check your own settings in about 10 minutes, and how to decide. You don't need to be technical to follow it.

## What crawlers and robots.txt are

A **crawler**, or bot, is a program that visits web pages and reads them. Google has crawlers, and so do OpenAI, Anthropic and many others.

**robots.txt** is a small text file at the root of your website, for example yoursite.com/robots.txt. Google's [introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro) describes it as a file that tells crawlers which pages on your site they may access. It names bots by their **user agent** (the name a bot uses to identify itself) and says what each one may read.

Two limits are worth knowing. Google says robots.txt cannot force a crawler to do anything: well-behaved bots follow it, but it is voluntary. And it is not a way to keep a page out of Google. A blocked page can still appear in search results, just without a description.

## The bots that matter, and what each one does

Most AI companies now run separate bots for separate jobs. Roughly, there are three: finding pages to show in AI search answers, fetching a page when a person asks about it, and collecting content to train future models.

**OpenAI (ChatGPT).** OpenAI's [crawler documentation](https://developers.openai.com/api/docs/bots) lists:

- **OAI-SearchBot**, used to show websites in ChatGPT's search features. OpenAI says sites that block it won't be shown in ChatGPT search answers, though they can still appear as plain navigational links.
- **GPTBot**, used to crawl content that may be used to train OpenAI's models. Blocking it tells OpenAI your content should not be used for training. OpenAI lists it separately from its search bot.
- **ChatGPT-User**, which visits a page when a ChatGPT user's request calls for it. OpenAI says it does not crawl the web automatically, and that robots.txt rules may not apply to it.

OpenAI also notes that a robots.txt change can take about 24 hours to affect ChatGPT search.

**Anthropic (Claude).** Anthropic's [help article on its crawlers](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) lists:

- **ClaudeBot**, which collects content for training. Blocking it signals that your future content should be left out of training data.
- **Claude-User**, which fetches pages when people ask Claude questions. Anthropic says blocking it may reduce your visibility when users search.
- **Claude-SearchBot**, which indexes content to improve search results. Anthropic says blocking it may also reduce your visibility in search results.

Anthropic says its bots follow robots.txt, and that blocking them by IP address may not work reliably.

**Google.** Google works differently. Two controls matter:

- **Google-Extended** is a name you can use in robots.txt. Google's [Google-Extended page](https://developers.google.com/crawling/docs/google-extended) says it controls whether content Google crawls is used to train its future AI models, and for some AI products outside Search. Google says it does not affect whether your site appears in Google Search, and it is not a ranking signal. It also does not control AI Overviews or AI Mode.
- For AI Overviews and AI Mode, Google offers a setting in Search Console, its free tool for site owners. Google's [help page for the Search generative AI control](https://support.google.com/webmasters/answer/16908024) says it was available to all websites worldwide by August 31, 2026. The default is to include your site. Google says excluded sites get no traffic or impressions from those features, and that the setting doesn't affect the rest of Search or AI training.

## Check what your site does today

1. Type your website address followed by /robots.txt into your browser, for example yoursite.com/robots.txt. If you get an error page, you may not have one, which means no bot is told to stay away.
2. Look for lines that start with "User-agent:" followed by a bot name, such as GPTBot, OAI-SearchBot, ClaudeBot, Claude-SearchBot or Google-Extended.
3. Under each name, a line reading "Disallow: /" tells that bot to stay away from the whole site. A section starting "User-agent: \*" applies to any bot that doesn't have its own section.
4. If your site uses Cloudflare, check there too. Cloudflare can block AI bots at its own network, which is a separate setting from your robots.txt. Its [documentation on AI crawler policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/) says the setting is under Security, then Settings, filtered by bot traffic. It has separate choices for search, agents and training. For new domains, all three are set to allow.
5. If you use Google Search Console, open Settings and look at the Search generative AI setting.

If anything looks off, write down what you found and send it to whoever manages your website.

## How to decide

There is no single right answer, but for most local businesses that want more customers, the reasoning is short.

- **If you want to be recommended in AI answers,** let the search and user bots in: OAI-SearchBot, ChatGPT-User, Claude-SearchBot and Claude-User. Leave Google's Search generative AI setting on its default.
- **If you don't want your content used for training,** you can block GPTBot, ClaudeBot and Google-Extended. Each company's documentation treats training as a separate switch from search, so you can make this choice without hiding from AI answers.
- **Don't block everything by accident.** A rule written for one bot, a security plugin or a firewall setting can shut out bots you wanted. Check again after a redesign, a new plugin or a move to a new host.

Should you block training bots? That depends on your site. A plumber's service pages are not much of a secret. A business that sells its own written guides or courses might feel differently. It's your call, and you can make it separately from the search decision.

## What to ask your web person

- Does our robots.txt block any AI bots? Which ones, and why?
- Does our hosting, Cloudflare or a security plugin block AI bots as well?
- Are we blocking any search bots we actually want, such as OAI-SearchBot or Claude-SearchBot?
- Who checks this after a redesign or a move to a new host?

## The short version

AI tools can only recommend what they can read. Search bots help people find you. Training bots collect content for future models. They are separate, and you can choose for each. Check your robots.txt and any firewall settings once, then again after every big website change.

If you'd rather have someone look for you, we offer a free AI visibility check, where we'll check if ChatGPT and Google mention your business. [Get your free AI visibility check](https://nukt.agency/services/seo-aeo?utm_source=blog&utm_medium=referral&utm_campaign=ai-crawlers-robots-txt-small-business-guide).

## Sources

- [Google Search Central: Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [OpenAI: Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)
- [Anthropic: Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- [Google Crawling Infrastructure: How the Google-Extended product token works](https://developers.google.com/crawling/docs/google-extended)
- [Search Console Help: Search generative AI control](https://support.google.com/webmasters/answer/16908024)
- [Cloudflare Docs: AI Crawler and Agent access policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/)
