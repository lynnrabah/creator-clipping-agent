# Clipping Agent

A Python tool for clipping campaigns: it screens creator profiles against a campaign and contacts the matching ones from an Android phone, with stop rules and alerts.

**Status:** prototype with limited real use. Built December 2026 by Lynn Rabah, with AI assistance (Claude Code).

![Flow diagram](Diagram.png)

![Run in terminal](1.jpeg)

![Results](2.jpeg)

![Discord](3.jpeg)

[Demo video](Video.mp4)

## What it does
1. Reads the campaign message and leads from a web portal (Playwright).
2. Writes keywords for each campaign, then judges relevance from video thumbnails and video frames, with captions as the last resort.
3. Sends the message or a comment through the TikTok app (ADB, uiautomator2).
4. Records the result, takes screenshots and sends Discord alerts.

A person solves captchas.

## My role
Workflow design, setup, testing, screening and account rules, debugging reports. Most code was written with Claude Code.

## What I learned
- Test the riskiest assumption first.
- In one run the platform blocked the campaign message on every account that tried it: working code is not the same as a working product.
- Retrying a blocked message from other accounts spreads the risk. I would stop instead.

## Notes
Source code is not published: it is tied to private systems. Automating TikTok may break its terms of service.

Full write-up: [Project_Report.pdf](Project_Report.pdf)
