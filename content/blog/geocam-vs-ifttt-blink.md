+++
date = 2026-06-19T05:00:00+00:00
lastmod = 2026-12-11T08:00:00+00:00
featureImage = "/images/portfolio/geocam-feature.png"
postImage = "/images/portfolio/geocam-feature.png"
title = "GeoCam vs IFTTT for Blink Geofencing"
description = "IFTTT's Blink service can arm and disarm when one phone leaves or arrives. Since October 2026 every run spends IFTTT credits. Compare it with GeoCam: credits, family logic, per-camera control and cost."
tags = ["smart-home", "blink", "geofencing", "ifttt"]
categories = "blog"
geocamCTA = true
+++

*Updated December 2026 for IFTTT's move to credits.*

IFTTT is the most common way people try to make Blink follow their location, and for good reason: it has a Blink service, and the two location applets "arm Blink when I leave" and "disarm Blink when I arrive" are among its most used Blink recipes. For one person living alone it can be enough. The limits show up as soon as there is a second person in the house, or you want more than "the whole system on or off". Since October 2026 there is a new one: every run spends credits from a monthly allowance.

## How IFTTT works with Blink in 2026

IFTTT has a Blink service with two actions, **Arm system** and **Disarm system**, plus a **Motion detected** trigger. To geofence Blink you combine those actions with IFTTT's Location service:

- **Applet 1:** when my phone leaves the home area, arm the Blink system.
- **Applet 2:** when my phone enters the home area, disarm the Blink system.

The location comes from the phone running the IFTTT app, which needs background location permission. IFTTT lists the location triggers as realtime, so they do not wait for the hourly check that slower triggers get on the free plan.

### What changed in October 2026: credits instead of applet limits

Since October 28, 2026 IFTTT no longer limits how many applets you can have, on any plan. Instead, according to IFTTT's [plans page](https://ifttt.ai/plans), applet runs, AI features and MCP usage all spend credits from a monthly allowance:

| IFTTT plan | Price | Credits per month |
| --- | --- | --- |
| Free | $0 | 1,000 |
| Starter | $4.99/month ($41.88/year) | 5,000 |
| Pro | $7.99/month ($65.88/year) | 20,000 |
| Pro+ | $19.99/month ($167.88/year) | from 100,000 |

The plans page does not say how many credits one applet run costs, so the only way to know whether your Blink applets fit the free allowance is to watch the credit usage in your IFTTT account for a few weeks. Every leave and every arrival is a run, and the Blink applets share the same allowance with anything else you automate on IFTTT.

## Where IFTTT falls short for a household

- **One phone decides.** Each location applet reacts to the phone it runs on. If you leave and your partner is still home, your applet arms the cameras anyway, and theirs disarms them when they come back. IFTTT has no built-in "arm only when everyone is out" logic.
- **Whole system only.** The Blink actions arm or disarm the system. There is no action to turn motion on or off for a single camera, so "outdoor cameras on, indoor cameras off when we are home" needs a second Sync Module or manual work.
- **Credits you have to watch.** More people, more locations and more rules mean more runs, all drawn from the same monthly credits. When the allowance is tight, the Blink applets compete with everything else you run on IFTTT.
- **Reliability depends on the IFTTT app.** Location applets rely on the IFTTT app staying allowed to run in the background. Blink users regularly report applets that stop firing after an app update, a permission change or battery optimisation, and the first sign is usually a camera that did not arm.

## How GeoCam handles the same job

GeoCam is built for one workflow: Blink arming driven by location. It connects to your Blink account directly from the app and registers the home area with the phone's own geofencing (Core Location on iPhone, the Geofencing API on Android), so it works even when you have not opened the app for days. There are no credits: arming and disarming are not counted.

- **Free on one phone:** arms when you leave and disarms when you come back, on one phone and one Blink network. No ads.
- **Pro, for the household:** every family phone runs GeoCam with the same Blink account, and the system arms only when the last person has left and disarms when the first one comes back. Pro also adds schedules and routines that turn single cameras on or off when you leave, arrive or at a set time. It costs €3.99 a month or €39.99 a year for the whole household, with a 7-day free trial on the yearly plan.

For the wider picture, see [how to arm Blink cameras automatically](/blog/how-to-arm-blink-cameras-automatically/).

## Side-by-side

| Aspect | GeoCam | IFTTT with Blink |
| --- | --- | --- |
| Arm on leave, disarm on arrive | Yes, free on one phone | Yes, two applets, each run spends credits |
| "Last person out" logic | Built in (Pro) | Not available |
| Single cameras on or off | Yes, on leave, arrive or at set times (Pro) | No, whole system only |
| Extra people or rules | Same subscription | More runs from the same monthly credits |
| Cost for a family | €3.99/month or €39.99/year per household | Free with 1,000 credits a month, then from $4.99/month per account |

## Best fit

**Choose IFTTT** if you live alone, already use IFTTT for other things and your monthly credits comfortably cover the extra runs.

**Choose GeoCam** if more than one person lives in the house, you want single cameras to follow you, or you want something built only for Blink that does not depend on a general automation app staying alive in the background or on a credit balance.

## FAQ

**Does IFTTT still work with Blink after the move to credits?**

Yes. The Blink service is still on IFTTT with the Arm system and Disarm system actions and the Motion detected trigger. What changed on October 28, 2026 is the billing: there is no applet limit any more, and every run spends credits from the monthly allowance (1,000 on the free plan).

**How many IFTTT applets do I need to geofence Blink?**

Two: one to arm when you leave and one to disarm when you arrive. The number of applets no longer matters, but each time one of them fires it spends credits.

**Is the IFTTT free plan enough for Blink geofencing?**

It depends on how many times a day your phones leave and arrive and on what else you run on IFTTT. IFTTT's plans page does not state the credit cost of a run, so check the usage in your account after a few weeks before relying on it.

**Can IFTTT arm Blink only when everyone has left?**

Not on its own. Each location applet reacts to a single phone. To arm only when the last person leaves you need presence logic across several phones, which GeoCam Pro has built in.

**Should I choose GeoCam or IFTTT for Blink geofencing?**

For one person with simple needs who already uses IFTTT, the free plan can work. For a family, per-camera control or fewer moving parts, GeoCam is the better fit.

### See also

- [How to Arm Blink Only When the Last Person Leaves](/blog/arm-blink-when-last-person-leaves/)
- [GeoCam vs Home Assistant](/blog/geocam-vs-home-assistant-blink/)
- [GeoCam vs Alexa](/blog/geocam-vs-alexa-blink/)
- [GeoCam vs Blink Schedules](/blog/geocam-vs-blink-schedules/)
- [How to arm Blink cameras automatically](/blog/how-to-arm-blink-cameras-automatically/)

[Try GeoCam](https://geocam.matteotomasini.com/#download): free on one phone, with Pro for the whole household.
