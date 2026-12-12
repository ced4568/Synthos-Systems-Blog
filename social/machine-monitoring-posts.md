# Social and newsletter copy: the two newest Synthos posts

Status: SCHEDULED, all 9:30 am Central, every channel on the same day. Post A: Mon 2026-12-14. Post B: Tue 2026-12-15. Listmonk campaigns 5 and 6. X threads are Postiz drafts.

Voice: first person, a former maintenance tech talking to shop owners. No buzzwords. No em dashes.
Rules: LinkedIn link goes in the first comment. X threads are saved as Postiz drafts and posted by hand.
Neither post has a featured image, so these go out as text unless an image is made.

---

# Post A: Can You Monitor a 20-Year-Old CNC? Yes. Here Is How.

URL: https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. LinkedIn, Chase personal

The first question I get from shop owners is almost always the same.

"Half my machines are older than my operators. Do I have to replace them to do this?"

No.

There are really only three ways to get data out of a machine:

1. MTConnect. A lot of newer Haas, Mazak and Okuma controls already have it. It is read-only by design.
2. OPC-UA. Common on Siemens controls and most modern PLCs. I set it up read-only and it stays that way.
3. A current sensor. A small clamp around a power lead. It works on anything that draws power, and it never touches the control.

That third one is the answer for old iron. Heavy current means it is cutting. A little means it is sitting. None means it is off.

Running, idle, down. The same three states you get from a brand-new machine.

What you give up: a clamp on a wire will not tell you the program name or the alarm code. I would rather tell you that now than after install.

The age of your machines is not what decides whether monitoring is worth it. What decides it is whether you would run the shop differently if you knew the real numbers.

Link in the comments.

#manufacturing #machining #cnc #machinemonitoring #maintenance

**First comment:** https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. LinkedIn, Synthos Systems page

"Do I have to replace my older machines to monitor them?"

No. You do not need new machines, and you do not need new controls.

Newer CNC with an Ethernet port: probably MTConnect.
Siemens control or PLC-driven equipment: probably OPC-UA.
Anything else: a current sensor clamped on a power lead.

All of it read-only. Nothing changes on your controls.

An older machine with a sensor gives you running, idle and down. That is enough to answer the question that matters most: how much did it run, and why did it stop?

I wrote up all three options, including what you give up on older iron.

Link in the comments.

#manufacturing #cnc #machinemonitoring

**First comment:** https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. Facebook, Synthos Systems page

"Half my machines are older than my operators. Do I have to replace them to monitor them?"

No. A small current sensor clamps around a power lead and tells you if the machine is cutting, sitting or off. It works on anything that draws power, and it never touches the control.

Newer machines can give you more through MTConnect or OPC-UA. Older ones give you the basics. They all show up on the same floor board.

Here is how each option works, and what you give up on older iron:
https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. Bluesky

Can you monitor a 20-year-old CNC? Yes.

A current sensor on a power lead tells you running, idle or down. It works on anything that draws power and never touches the control.

The three ways to get data out of a machine:
https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. Google Business profile

You do not need new machines to know what your shop floor is doing. Newer CNCs connect through MTConnect or OPC-UA. Older ones get a simple current sensor that never touches the control. All of it is read-only. Want to know what it would take on your floor? Book a 30 minute shop walkthrough or call 662-202-7154.

https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. X thread (Postiz draft)

**1/**
"Half my machines are older than my operators. Do I have to replace them to monitor them?"

No. Here are the only three ways to get data out of a machine. 🧵

**2/**
1. MTConnect.

An open standard a lot of newer Haas, Mazak and Okuma controls already have.

It is read-only by design. It reports data out. It cannot send a command back.

**3/**
2. OPC-UA.

Comes from the automation world. Siemens controls, most modern PLCs.

Not everything on your floor is a CNC. Robot cells, washers, ovens and presses usually talk this way.

**4/**
3. A current sensor.

A small clamp around a power lead. No Ethernet port needed. It never touches the control.

Heavy current: cutting.
A little: sitting.
None: off.

**5/**
What you give up on old iron:

A clamp on a wire does not know the program name or the alarm code.

It does answer "how much did it run?" Your operator answers "why did it stop?" with one tap.

**6/**
You can mix them. MTConnect on the newer machines, sensors on the older ones. Same floor board.

The age of your machines does not decide if monitoring is worth it.

**7/**
Full write up:
https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

## A. Newsletter, Synthos Systems list

**Subject:** Can you monitor a 20-year-old CNC? Yes.

**Body:**

The first question I get from shop owners is almost always the same.

"Half my machines are older than my operators. Do I have to replace them to do this?"

No. You don't need new machines, and you don't need new controls. There are really only three ways to get data out of a machine, and one of them works on anything that draws power.

- **MTConnect.** A lot of newer controls already have it. It is read-only by design.
- **OPC-UA.** Common on Siemens controls and PLC-driven equipment like robot cells, ovens and presses.
- **A current sensor.** A small clamp around a power lead. It tells you running, idle or down, and it never touches the control.

On older machines you give up some detail. A clamp on a wire won't tell you the program name or the alarm code. I'd rather tell you that now than after install.

**Read the full post:** https://blog.synthossystems.com/posts/monitoring-older-cnc-machines/

Want to know what it would take on your floor? That's what the walkthrough is for. Thirty minutes, in person or on a call. Reply to this email or call me at 662-202-7154.

Chase
Synthos Systems

---

# Post B: Your Machines Run Less Than You Think. Here Is How to Find Out.

URL: https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. LinkedIn, Chase personal

Ask a shop owner how busy their machines are and you get a confident answer.

"We're slammed." "That mill never stops."

Ask how many hours that mill actually spent cutting last week and the answer gets quiet.

Your gut remembers the big events. The spindle that was down for two days. It does not remember the small stuff, because nobody sees it:

- The machine that sat forty minutes waiting on material from the saw
- The setup that ran long because the fixture was not where it should be
- The first article sitting in the inspection queue
- The operator running two machines who can only stand at one

None of that feels like downtime. The machine is on. Somebody is nearby.

Add it up over a week and it is usually bigger than the breakdowns.

You do not need a complicated model to see it. Running, idle, down. Then one tap from the operator on why it stopped.

After two weeks you have a ranked list. Not "we have downtime" but "we lost the most hours waiting on material in Cell 2, mostly on second shift."

That is a problem you can go fix on Monday.

Link in the comments.

#manufacturing #machining #cnc #machinemonitoring #leanmanufacturing

**First comment:** https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. LinkedIn, Synthos Systems page

How many hours did your busiest machine actually spend cutting last week?

Most shops know the breakdowns. Few know the small stops: waiting on material, long setups, parts sitting in the inspection queue.

Those usually add up to more than the breakdowns.

Three states are enough to start: running, idle, down. Add a one tap reason from the operator and in two weeks you have a ranked list of where the hours went.

Then you fix the biggest cause first, not the loudest one.

Link in the comments.

#manufacturing #cnc #machinemonitoring

**First comment:** https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. Facebook, Synthos Systems page

"That mill never stops."

Maybe. How many hours did it actually spend cutting last week?

The breakdowns are easy to remember. The forty minutes waiting on material, the setup that ran long, the part sitting in inspection are not. Over a week those usually add up to more than the breakdowns.

Here is how to find your real number, starting with just three to five machines:
https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. Bluesky

"That mill never stops."

How many hours did it actually cut last week?

Waiting on material, long setups and the inspection queue usually cost more than the breakdowns. Nobody sees them.

How to find your real number:
https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. Google Business profile

Your machines probably run less than you think. Not because of breakdowns, but because of the small stops nobody sees: waiting on material, long setups, parts sitting in inspection. A 2-week pilot on 3 to 5 of your machines shows where the hours really go. One fixed price, and you keep the report either way. Call 662-202-7154.

https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. X thread (Postiz draft)

**1/**
Ask a shop owner how busy their machines are: "We're slammed."

Ask how many hours that mill actually cut last week and it gets quiet.

Here is why the gut number is wrong. 🧵

**2/**
Your gut remembers the big events. The spindle that was down two days.

It forgets the small stuff:
- 40 minutes waiting on material
- a setup that ran long
- a first article stuck in inspection

**3/**
None of that feels like downtime. The machine is on. Somebody is nearby.

Add it up over a week and it is usually bigger than the breakdowns.

**4/**
You only need three states to start.

Running: in cycle, making parts.
Idle: on and ready, not in cycle.
Down: faulted, or off when it should be on.

**5/**
The reason matters more than the number.

When a machine stops, the operator taps one button: material, setup, inspection, tooling, no operator, maintenance.

One tap. If it takes longer, nobody does it.

**6/**
After two weeks you have a ranked list.

Not "we have downtime."

"We lost the most hours waiting on material in Cell 2, mostly on second shift."

You can fix that on Monday.

**7/**
Full write up, and how to try it on 3 to 5 machines:
https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

## B. Newsletter, Synthos Systems list

**Subject:** Your machines run less than you think

**Body:**

Ask a shop owner how busy their machines are and you'll get a confident answer. "We're slammed." "That mill never stops."

Ask how many hours that mill actually spent cutting last week and the answer gets quiet.

Your gut remembers the big events. It doesn't remember the small stuff, because nobody sees it: the machine waiting on material from the saw, the setup that ran long, the first article sitting in the inspection queue.

None of those feel like downtime. Add them up over a week and they are usually bigger than the breakdowns.

Three things change once you have real numbers:

1. **You fix the biggest cause first.** Not the loudest one.
2. **You quote from capacity, not hope.**
3. **You make better calls on equipment.** Sometimes the cheaper fix is a material cart and a second fixture.

**Read the full post:** https://blog.synthossystems.com/posts/what-your-machines-are-actually-doing/

You don't need to wire the whole building. The 2-week pilot connects three to five machines, read-only, and you keep the report either way. Reply to this email or call me at 662-202-7154.

Chase
Synthos Systems

---

# Posts C, D and E

Status: SCHEDULED, all 9:30 am Central. Post C: Wed 2026-12-16. Post D: Thu 2026-12-17. Post E: Mon 2026-12-21. Listmonk campaigns 7, 8 and 9. X threads are Postiz drafts.

---

# Post C: Is Machine Monitoring Worth It for a Small Shop? An Honest Answer.

URL: https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. LinkedIn, Chase personal

I sell machine monitoring. So take this with whatever salt you like.

The honest answer to "is it worth it for a shop my size?" is: sometimes no.

It is probably not worth it if:

- You have one or two machines and you run them yourself. You are the monitoring system.
- Your machines are not the constraint. If you are waiting on sales or a customer's drawings, spindle hours will not move anything.
- Nobody will look at it. Then it is a screen on the wall.

It usually is worth it if:

- You can't see the whole floor anymore, especially with a second shift.
- You quote lead times on gut feel.
- You are about to buy a machine on a hunch that you are out of capacity.
- The same problems come up in every production meeting and never get fixed.

The whole test is one question. Would you run the shop differently if you knew the real numbers?

If I walk your floor and don't think it will pay off, I'll say so. I would rather lose a pilot than install wallpaper.

Link in the comments.

#manufacturing #machining #cnc #machinemonitoring #smallbusiness

**First comment:** https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. LinkedIn, Synthos Systems page

Is machine monitoring worth it for a small shop? Sometimes no.

Monitoring does not fix anything by itself. It tells you where the hours went. The payoff comes from what you change after.

So the test is simple: would you run the shop differently if you knew the real numbers?

If you run one or two machines yourself, probably not. If you quote lead times on gut feel, or you are about to buy a machine because you think you are out of capacity, probably yes.

I wrote up when it pays off, when it doesn't, and what it costs to find out.

Link in the comments.

#manufacturing #cnc #machinemonitoring

**First comment:** https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. Facebook, Synthos Systems page

Is machine monitoring worth it for a small shop?

I sell it, and my honest answer is: sometimes no.

If you run one or two machines yourself, you already know when they are cutting. Save your money.

If you can't see the whole floor anymore, quote lead times on gut feel, or are about to buy a machine on a hunch, two weeks of real data is cheap by comparison.

Here is how to tell which shop you are:
https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. Bluesky

Is machine monitoring worth it for a small shop?

I sell it. Sometimes the answer is no.

One test: would you run the shop differently if you knew the real numbers?

When it pays off and when it doesn't:
https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. Google Business profile

Is machine monitoring worth it for a small shop? Sometimes no. If you run one or two machines yourself, you already know the answer. If you quote lead times on gut feel or are about to buy another machine, two weeks of real data can change the decision. I'll walk your floor and tell you honestly which one you are. Call 662-202-7154.

https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. X thread (Postiz draft)

**1/**
I sell machine monitoring.

The honest answer to "is it worth it for a shop my size?" is: sometimes no.

Here is how I'd think about it if it were my money. 🧵

**2/**
One question decides it.

Would you run the shop differently if you knew the real numbers?

Monitoring fixes nothing by itself. It shows where the hours went. The payoff is what you change after.

**3/**
Probably not worth it:

- One or two machines and you run them yourself
- Your machines are not the constraint
- Nobody has the time or authority to act on the data

**4/**
Usually worth it:

- You can't see the whole floor anymore
- You quote lead times on gut feel
- You are about to buy a machine on a hunch
- The same problems come up every production meeting

**5/**
What I'd push back on if I were you: most monitoring is sold as a contract and a rollout. You commit before you see anything on your own floor.

I don't sell it that way.

**6/**
Two weeks. Three to five of your machines. Real production. Fixed price.

You keep the report whether you continue or not.

**7/**
And if I walk your floor and don't think it will pay off, I'll say so.

Full write up:
https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

## C. Newsletter, Synthos Systems list

**Subject:** Is machine monitoring worth it for a small shop?

**Body:**

I sell machine monitoring, so take this with whatever salt you like. But the honest answer to "is it worth it for a shop my size?" is: sometimes no.

The whole test is one question. Would you run the shop differently if you knew the real numbers?

**It's probably not worth it if:**

- You have one or two machines and you run them yourself.
- Your machines aren't the constraint. If the shop is waiting on sales or on a customer's drawings, spindle hours won't move anything.
- Nobody will look at it.

**It usually is if:**

- You can't see the whole floor anymore, especially with a second shift.
- You quote lead times on gut feel.
- You're about to buy a machine on a hunch that you're out of capacity.
- The same problems come up in every production meeting and never get fixed.

The post also covers what it costs to find out, with real numbers.

**Read the full post:** https://blog.synthossystems.com/posts/is-machine-monitoring-worth-it-small-shop/

If I walk your floor and don't think monitoring will pay off for you, I'll say so. Reply to this email or call me at 662-202-7154.

Chase
Synthos Systems

---

# Post D: What to Put on a Shop Floor TV (and What to Leave Off)

URL: https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. LinkedIn, Chase personal

I've seen shop floor TVs crammed with gauges, trend lines and percentages to two decimal places.

Nobody looks at them. After a month they are wallpaper.

A floor board has one job. Somebody walking past should know in a couple of seconds whether anything needs them.

Here is the test I use. Stand thirty feet from the screen. Can you tell which machines are running and which aren't?

If not, it's too busy.

What earns a spot:

1. Each machine, by the name your people use. "The big Mazak," not an asset number.
2. Its state, in color. Running, idle, down.
3. How long it has been in that state. "Idle" means nothing. "Idle 47 minutes" means go find out why.
4. The reason, if someone logged one.

What stays off: anything that needs a legend, plant-wide scores nobody can act on, and anything that ranks people.

That last one matters. The fastest way to make operators hate monitoring is to turn it into a scoreboard with their names on it.

Link in the comments.

#manufacturing #machining #cnc #machinemonitoring #leanmanufacturing

**First comment:** https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. LinkedIn, Synthos Systems page

Most shop floor TVs fail the thirty-foot test.

Stand thirty feet from the screen. Can you tell which machines are running and which aren't? If not, it's too busy.

A floor board needs four things: the machine's name, its state in color, how long it has been in that state, and the reason if someone logged one.

Trend charts, efficiency scores and anything that ranks people belong somewhere else, or nowhere.

I wrote up what earns a spot on the screen and what is just decoration.

Link in the comments.

#manufacturing #cnc #machinemonitoring

**First comment:** https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. Facebook, Synthos Systems page

Got a TV on the shop floor that nobody looks at?

Try this. Stand thirty feet away. Can you tell which machines are running and which aren't?

If not, it's too busy. A floor board only needs the machine's name, a color for running, idle or down, and how long it has been that way. "Idle 47 minutes" tells somebody to go find out why.

Here is what earns a spot on the screen and what to leave off:
https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. Bluesky

The thirty-foot test for a shop floor TV:

Stand thirty feet back. Can you tell which machines are running and which aren't?

If not, it's too busy. Nobody reads gauges while walking past.

What earns a spot on the screen:
https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. Google Business profile

A shop floor TV has one job: let somebody walking past know in two seconds whether a machine needs them. That means machine names your people use, three colors for running, idle and down, and how long each has been that way. No gauges, no scoreboards. Want to see one running on your own machines? Call 662-202-7154.

https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. X thread (Postiz draft)

**1/**
I've seen shop floor TVs crammed with gauges and percentages to two decimal places.

Nobody looks at them. After a month they are wallpaper.

Here is what actually belongs on the screen. 🧵

**2/**
The thirty-foot test.

Stand thirty feet from the screen. Can you tell which machines are running and which aren't?

If not, it's too busy.

**3/**
What earns a spot:

- The machine, by the name your people use
- Its state, in color: running, idle, down
- How long it has been in that state
- The reason, if someone logged one

**4/**
"Idle" means nothing.

"Idle 47 minutes, waiting on material" tells the supervisor where to walk. It also tells them where not to walk, because somebody already knows.

**5/**
What to leave off:

- Anything that needs a legend
- Plant-wide scores nobody can act on
- Historical charts
- Anything that ranks people

**6/**
The TV is for the floor. The owner is not standing in front of it at 6:40 on second shift.

So pick the two or three machines that set your lead times and send a text when one stays down.

**7/**
Full write up, including where to hang it:
https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

## D. Newsletter, Synthos Systems list

**Subject:** What to put on a shop floor TV

**Body:**

A TV on the shop floor is the most visible part of any monitoring setup. It's also the easiest part to get wrong.

I've seen floor screens crammed with gauges, trend lines and percentages to two decimal places. Nobody looks at them. After a month they're wallpaper.

Here's the test I use. Stand thirty feet from the screen. Can you tell which machines are running and which aren't? If not, it's too busy.

**What earns a spot:**

- Each machine, by the name your people use
- Its state, in color: running, idle, down
- How long it's been in that state
- The reason, if someone logged one

**What to leave off:** anything that needs explaining, scores people can't act on, historical charts, and anything that ranks people.

The post also covers the two pieces that aren't on the TV at all: the text alert and the weekly report.

**Read the full post:** https://blog.synthossystems.com/posts/what-to-put-on-a-shop-floor-tv/

Want to see a board running on your own machines before you commit to anything? Reply to this email or call me at 662-202-7154.

Chase
Synthos Systems

---

# Post E: Your PM Schedule Lives on a Whiteboard. Here Is Why That Fails.

URL: https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. LinkedIn, Chase personal

I started as a maintenance tech. I've done PMs off a clipboard, a spreadsheet, a whiteboard and one guy's memory.

They all work fine until the week they don't.

Nobody decides to skip a PM. What happens is simpler.

A hot job lands. The machine can't come down today. The PM slides to tomorrow. Tomorrow has its own hot job. Nobody wrote down that it slid, so nobody knows it is now two weeks late.

Then the machine picks its own time to come down, and it's never a good one.

The problem was never effort. A skipped PM is invisible.

Forget software for a second. Four things have to be true for PMs to get done:

1. The tech can see what's due at the machine, without walking to the office.
2. Closing it out takes seconds.
3. A late PM is visible to somebody, at the top of a list in red.
4. The history sticks to the machine.

Any system that does those four will work. Miss one and it drifts back to the whiteboard.

Link in the comments.

#manufacturing #maintenance #preventivemaintenance #machining #cnc

**First comment:** https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. LinkedIn, Synthos Systems page

Preventive maintenance rarely gets skipped because people are lazy.

It gets skipped because a hot job lands, the PM slides a day, and nobody writes down that it slid. Two weeks later the machine picks its own time to come down.

The whiteboard has no history. The spreadsheet lives forty feet from the work. The one guy who knows every machine takes vacations.

I wrote up the four things that have to be true for PMs to actually get done, and how to start with just the machines that hurt.

Link in the comments.

#manufacturing #maintenance #preventivemaintenance

**First comment:** https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. Facebook, Synthos Systems page

Is your PM schedule on a whiteboard?

It works great for today. But once it's erased, there is no record of what was done, by who, or what they found.

PMs don't get skipped on purpose. A hot job lands, the PM slides a day, and nobody writes it down. Two weeks later the machine picks its own time to come down.

I started as a maintenance tech. Here is what I'd fix first:
https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. Bluesky

Nobody skips a PM on purpose.

A hot job lands. The PM slides a day. Nobody writes it down. Two weeks later the machine picks its own time to come down.

A skipped PM is invisible. That is the real problem.

https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. Google Business profile

If your PM schedule lives on a whiteboard, a skipped PM is invisible until the machine goes down. Synthos Systems tracks maintenance so the tech sees what's due at the machine, a late PM shows up in red, and the history stays with the machine. Start with the handful of machines that stop the shop when they stop. Call 662-202-7154.

https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. X thread (Postiz draft)

**1/**
I started as a maintenance tech. I've done PMs off a clipboard, a spreadsheet, a whiteboard and one guy's memory.

They all work fine until the week they don't. 🧵

**2/**
Nobody skips a PM on purpose.

A hot job lands. The machine can't come down today. The PM slides to tomorrow. Tomorrow has its own hot job.

Nobody wrote down that it slid.

**3/**
Then the machine picks its own time to come down, and it's never a good one.

The problem was never effort. A skipped PM is invisible.

**4/**
Where each method breaks:

Whiteboard: no history.
Spreadsheet: lives in the office, updated from memory on Friday.
The one guy: takes vacations, and will retire one day.

**5/**
Four things have to be true:

1. The tech sees what's due at the machine
2. Closing it out takes seconds
3. A late PM is visible to somebody
4. The history sticks to the machine

**6/**
Don't load every asset on day one. That's how these projects die.

Pick the handful of machines that stop the shop when they stop. Run that for a month. Then add the next group.

**7/**
Full write up, including the parts problem:
https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

## E. Newsletter, Synthos Systems list

**Subject:** Your PM schedule lives on a whiteboard

**Body:**

I started as a maintenance tech. I've done PMs off a clipboard, off a spreadsheet, off a whiteboard, and off one guy's memory. They all work fine until the week they don't.

Nobody decides to skip a PM. A hot job lands, the machine can't come down today, and the PM slides to tomorrow. Tomorrow has its own hot job. Nobody wrote down that it slid, so nobody knows it's now two weeks late.

The problem was never effort. The problem is that a skipped PM is invisible.

For PMs to get done, four things have to be true:

1. **The tech can see what's due without walking to the office.**
2. **Closing it out takes seconds.**
3. **A late PM is visible to somebody.**
4. **The history sticks to the machine.**

Any system that does those four things will work. Any system that misses one will drift back to the whiteboard.

**Read the full post:** https://blog.synthossystems.com/posts/pm-schedule-off-the-whiteboard/

You don't need every asset loaded on day one. Start with the machines that stop the shop when they stop. Reply to this email or call me at 662-202-7154.

Chase
Synthos Systems
