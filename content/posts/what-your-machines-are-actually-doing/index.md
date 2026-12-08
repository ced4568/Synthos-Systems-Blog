---
title: "Your Machines Run Less Than You Think. Here Is How to Find Out."
date: 2026-12-02
draft: false
description: "Most shop owners can tell you which machine broke last month. Almost none can tell you how many hours it actually cut parts. Here is why the gut number is wrong and what two weeks of real data shows."
tags: ["machine monitoring", "utilization", "downtime", "CNC"]
categories: ["Machine Monitoring"]
---

Ask a shop owner how busy their machines are and you'll get a confident answer. "We're slammed." "That mill never stops."

Ask how many hours that mill actually spent cutting last week and the answer gets quiet.

That gap is the whole reason machine monitoring exists. It isn't about dashboards. It's about replacing a feeling with a number.

## Why the gut number is wrong

Your gut remembers the big events. The spindle that went down for two days. The Friday a job shipped late.

It doesn't remember the small stuff, because nobody sees it:

- The machine that sat for forty minutes waiting on material from the saw
- The setup that ran long because the fixture wasn't where it should be
- The first article sitting in the inspection queue while the machine waits for a sign-off
- The operator running two machines who can only be standing at one of them
- The program being proved out one block at a time

None of those feel like downtime. The machine is powered on. Somebody is nearby. It looks like work is happening.

Add them up over a week and they are usually bigger than the breakdowns.

## Three states are enough to start

You don't need a complicated model. A machine is in one of three states:

- **Running.** It's in cycle, making parts.
- **Idle.** It's powered on and ready, but not in cycle.
- **Down.** It's faulted, or off when it's supposed to be on.

Running time divided by the time you planned to run is your utilization. That's it.

The number by itself isn't the useful part. The useful part is the idle and down time, broken out by reason.

## The reason matters more than the number

A control can tell you a machine is idle. It can't tell you why.

That's where the operator comes in. When a machine stops, they tap one button on a tablet: waiting on material, setup, waiting on inspection, tooling, no operator, maintenance.

One tap. No typing. If logging a reason takes longer than that, nobody does it, and I don't blame them.

After two weeks you have a ranked list. Not "we have downtime," but "we lost the most hours to waiting on material in Cell 2, mostly on second shift."

That is a problem you can go fix on Monday.

## What you do with it

Three things change once you have real numbers.

**You fix the biggest cause first.** Not the loudest one. Every shop has a machine everyone complains about. The data often points somewhere else.

**You quote from capacity, not hope.** If you know a machine really cuts a certain number of hours a week, you know what you can promise a customer. If you don't, you're guessing and padding.

**You make better calls on equipment.** Before you buy another machine because you're out of capacity, it's worth knowing whether the ones you have are full. Sometimes they are. Sometimes the cheaper fix is a material cart and a second fixture.

## What I won't tell you

I'm not going to quote you an industry average for utilization. Averages from other people's shops don't help you run yours. A job shop running one-off parts and a production shop running the same part all year should not have the same number.

Your number is the one that matters, and you get it by measuring.

## How to find out

You don't need to wire the whole building. Pick the three to five machines that matter most, the ones that set your lead times. Connect them read-only, so nothing changes on the control. Run for two weeks of normal production. Then sit down and look at what happened.

That is exactly what the Synthos 2-week pilot is. One fixed price, and you keep the report either way.

**[See how the pilot works →](https://synthossystems.com/#pilot)**

Or call me at 662-202-7154 and I'll tell you honestly whether monitoring is worth it for your shop.
