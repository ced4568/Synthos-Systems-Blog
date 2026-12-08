---
title: "Can You Monitor a 20-Year-Old CNC? Yes. Here Is How."
date: 2026-12-03
draft: false
description: "You do not need new machines or new controls to see what your shop floor is doing. A plain-English guide to MTConnect, OPC-UA and the simple sensor that covers everything else."
tags: ["machine monitoring", "MTConnect", "OPC-UA", "CNC", "legacy equipment"]
categories: ["Machine Monitoring"]
---

The first question I get from shop owners is almost always the same.

"Half my machines are older than my operators. Do I have to replace them to do this?"

No. You don't need new machines, and you don't need new controls. There are really only three ways to get data out of a machine, and one of them works on anything that draws power.

## Option 1: MTConnect

MTConnect is an open standard that lets a machine publish what it's doing in a common format. Any software that speaks MTConnect can read it.

Two things about it matter to a shop owner.

**It's read-only by design.** MTConnect reports data out of the machine. It has no way to send commands back. Monitoring software on the other end can't start a cycle, change an offset or load a program.

**A lot of machines already have it.** Many newer controls from builders like Mazak, Okuma and Haas either ship with MTConnect or have it available as an option. Fanuc controls usually get there through an adapter that reads the control over Ethernet and translates.

If your machine has an Ethernet port and was built in roughly the last fifteen years, there's a good chance this is your answer. Sometimes it's a setting. Sometimes it's a software option from the builder. The walkthrough is where we find out which.

## Option 2: OPC-UA

OPC-UA does a similar job and comes from the automation world. You see it on Siemens controls and on most modern PLCs.

It matters because not everything on your floor is a CNC. If you have a robot cell, a washer, an oven or a press run by a PLC, OPC-UA is usually how that equipment talks.

Unlike MTConnect, OPC-UA can be set up to write as well as read. So the rule on my installs is simple: the connection is configured read-only, on its own network, and it stays that way.

## Option 3: A current sensor

Now for the old iron. The machine with no Ethernet port, a control nobody supports anymore, or no control at all.

A current sensor is a small clamp that goes around a power lead, usually the spindle motor or the main feed. It doesn't cut into anything and it doesn't touch the control. It just measures how much current is flowing.

That's enough to tell three states apart:

- Drawing heavy current: the machine is cutting
- Drawing a little: it's powered on and sitting
- Drawing nothing: it's off

Running, idle, down. Those are the same three states you get from a brand-new machine.

## What you give up on older machines

I'd rather tell you this now than after install.

A current sensor knows the machine is working. It doesn't know what it's working on. You won't get the program name, the alarm code or the feed override from a clamp on a wire.

In practice that matters less than you'd think, for two reasons.

First, the most valuable question is "how much did it run, and why did it stop?" The sensor answers the first half. Your operator answers the second half with one tap on a tablet.

Second, you can mix methods. Connect the newer machines through MTConnect and get the rich data. Put sensors on the older ones and get the basics. They all show up on the same floor board.

## What about my network?

Fair question, and the right one to ask.

Data collection runs on its own isolated network. It's separate from your office computers and from the internet unless you decide otherwise. It only reads. If you want every bit of data to stay on a server inside your building, it can.

## The short version

- Newer CNC with Ethernet: probably MTConnect
- Siemens control or PLC-driven equipment: probably OPC-UA
- Anything else: a current sensor
- All of it: read-only

The age of your machines isn't what decides whether monitoring is worth it. What decides it is whether you'd run the shop differently if you knew the real numbers.

If you want to know what it would take on your floor, that's what the walkthrough is for. Thirty minutes, in person or on a call. I'll look at your machines and controls and tell you which of the three each one needs.

**[Book a shop walkthrough →](mailto:info@synthossystems.com)** or call 662-202-7154.
