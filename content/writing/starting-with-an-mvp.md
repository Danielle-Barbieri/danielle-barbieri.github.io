+++
title = 'What I Learned About Starting With an MVP'
date = 2026-12-28T13:00:00-05:00
draft = false
# Shows this article on the home page
featured = true
# Keeps the old web address working
aliases = ["/tech/starting-with-an-mvp/"]
description = "I once built a tool with so many features that it was too hard to use. Here's what I'm doing differently with HeyAxol."
+++
A few years ago, I built a robust Excel sheet to replace an EMR (electronic medical record). I started with too many features at once, and I kept adding bells and whistles until the sheet was too difficult to use in the simplest way possible.

One feature calculated insurance reimbursements for every service: occupational therapy (OT), physical therapy (PT), and speech-language pathology (SLP). The team was "eventually" going to need all of them, so I built for all of them. It calculated the whole year at different rates, like group and individual. I used fancy formulas like SUMIFS, XLOOKUP, and VSTACK, and there were many, many tabs.

But they were only receiving OT at the time, and I only needed to calculate one rate. That is where I should have started: just OT, with simple month-to-month calculations.

Was the functionality great? Yes. Did it meet the users where they were? No. They ended up creating a different homemade tool.

## Trying again with HeyAxol

Fast forward a few years and a few jobs in tech, and I'm now working on HeyAxol, a platform that helps families of children with sensory and physical support needs discover everyday places, events, and services where they can feel comfortable, included, and have fun.

It was still tempting to go big. We wanted to launch with an app that had several features, because Claude makes it so easy to envision all of the bells and whistles early. We created a beautiful prototype with a lot in it: community, feeds, and matched places.

Then I spoke with over 150 people about what matters to them, and I took a step back. Devonne, my cofounder, and I listened to parents and cut it down to the part that mattered most: places that fit their child. We also decided to start with a web app, and to focus on building community and trust with our customers.

Now we're adding real-life events, because families want more opportunities to get out.

Shoutout to open source repositories, too. They help us get where we need to go more quickly, and they give us time back to learn from our customers.

## Learning before building

Starting with places and events is our bet, and we don't know yet if it's right. So before we add more bells and whistles, or rework how families find places, we'll watch what they use and keep talking to them. Which events do they show up for? Which places do they go back to? What we build next comes from those answers.

With the Excel sheet, I learned what users wanted and added it all at once, instead of finding out what they actually needed. With HeyAxol, I want to understand what people need first, and leave us room to bloom into things we haven't thought of yet.

## About to build your first MVP?

Mapping things out with Claude is easy. You can create a prototype in minutes with just a few ideas. But if you want to create something that customers will use, spend that time learning from them. Start small, then build.
