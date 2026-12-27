---
title: "How to Live Stream a Kabaddi Match on YouTube with a Live Scoreboard Overlay"
excerpt: "Step-by-step setup guide for local tournament organizers and sports creators to broadcast live kabaddi matches on YouTube using OBS Studio and KabaddiOne's real-time browser overlay."
category: blog
image: "images/posts/kabaddione_overlay.webp"
tags: [live-streaming, obs-overlay, tournament-management, youtube-live]
author: KabaddiOne Team
read_time: "7 min"
featured: false
date: 2026-12-26
---

Local kabaddi tournaments across India draw tens of thousands of online viewers on YouTube and Facebook, yet many grassroots streams still suffer from static scoreboards or missing raid timers. Setting up a dynamic, broadcast-grade live score ticker no longer requires expensive television graphics hardware.

In this hands-on walkthrough, we show tournament organizers and local sports channels how to connect a mobile scoreboard directly to **OBS Studio** for real-time YouTube live streaming.

## What You Need Before Match Day

- **A Scoring Smartphone:** An Android device running the **KabaddiOne App** courtside to log raids, tackles, and timers.
- **A Streaming Laptop/PC:** Installed with **OBS Studio** (free, open-source broadcasting software) and connected to a stable 4G/5G hotspot or broadband connection (at least 10 Mbps upload speed recommended for 1080p streaming).
- **Camera Feed:** A DSLR, camcorder via HDMI capture card, or smartphone camera connected to OBS Studio.

## Step 1: Start Your Match & Generate an Overlay Link

1. Open **KabaddiOne** on the courtside scoring phone and configure your match settings (team names, jersey colors, half duration, and Starting 7 lineups).
2. Enable **Live Match Score / OBS Advance Overlay** inside the match setup screen.
3. Copy the unique **Browser Overlay URL** generated for your active match and send it to your streaming laptop via WhatsApp Web or email.

![Generating the live OBS scoreboard overlay URL inside the KabaddiOne mobile app](/images/posts/starting_seven.webp)

## Step 2: Add the Live Scoreboard Source in OBS Studio

1. Open **OBS Studio** on your streaming laptop and select your active match scene.
2. Under the **Sources** panel at the bottom, click the **+** icon and choose **Browser**.
3. Name the source `KabaddiOne Live Scoreboard` and click **OK**.
4. Paste your **Overlay URL** into the URL field.
5. Set **Width** to `1920` and **Height** to `1080` so the lower-third scoreboard bar aligns cleanly across a full HD stream.
6. Check **Refresh browser when scene becomes active** and click **OK**.

![Adding a 1920x1080 Browser Source in OBS Studio for live kabaddi scoreboard overlay](/images/posts/main_scoreboard.webp)

## Step 3: Sync Courtside Scoring with Your Stream

Once the browser source is active, every tap on the courtside phone updates your YouTube stream automatically:

- **Live Raid & Tackle Updates:** Points, team totals, and active player counts on the mat update instantaneously.
- **Automated Visual Alerts:** When a **Super Tackle**, **Do-or-Die Raid**, or **All Out** occurs on the mat, animated broadcast badges appear on screen automatically.
- **Active Raider Spotlight:** Fans watching online can see the active raider's name and jersey number highlighted during every raid.

## Pro Tips for Outdoor Kabaddi Broadcasts

- **Test Audio Levels:** Keep stadium microphone levels balanced so the crowd roar and referee whistle come through clearly without clipping.
- **Pre-Load Starting 7 Graphics:** Enter player names and jersey numbers 15 minutes before the coin toss so viewers see full squad lineups at kick-off.
- **Backup Power:** Always keep a power bank connected to both the courtside scoring phone and your Wi-Fi hotspot during multi-match tournament days.
