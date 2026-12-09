---
title: "Schneider — OrangeHub"
description: "A freight-tracking app for Schneider's shippers: a map, a load list and filters that lead a manager to the few loads that need them."
date: 2019-01-01
client: "Schneider National"
role: "Product design, design system, and front-end development"
category: "UI/UX"
what: "OrangeHub freight-tracking app"
tools: ["React"]
thumbnail: "/images/projects/schneider-orangehub.png"
images:
  - "/images/projects/schneider-orangehub.png"
  - "/images/projects/schneider-orangehub-load-detail.webp"
---

## The Challenge

Schneider moves freight for some of the largest shippers in the country, including Walmart, Coca-Cola and Harley-Davidson. A shipper's logistics manager might have five loads on the road, or five thousand. Each load is a pickup, a delivery, a schedule, loading events, and a steady stream of data from the truck.

None of that information was missing. The hard part was finding the three late loads among the other two thousand. OrangeHub had to work for a small business watching a handful of shipments and for an enterprise running a national network.

## Start With What Needs Attention

A manager shouldn't have to watch every load. OrangeHub brings forward the loads and conditions that need a person and lets the rest stay quiet.

There are two ways in:

- **A map** of shipments and routes, for the shape of the whole network.
- **A searchable list** of loads, for the details of one.

Both share the same tools: color-coded filters that combine several conditions at once, on-time and loading status, and exceptions flagged from the truck data. A manager can start at the map and end at a single load without losing their place.

Experienced logistics people depend on depth. The aim was to make that depth easy to move through, not to hide it.

## The Interface and Its System

I designed the UI and the design system under it. The system takes Schneider's orange and black from a brand into a working interface. Color carries meaning, not just identity: status, urgency, which filters are on. Dense screens hold together through clear hierarchy, a small set of modular parts, status markers, and controls that appear where they're needed.

Desktop is where the work happens. The mobile version is a compact way to check on loads away from the desk.

## An Interface That Adapts

Different companies, and different managers inside them, watch for different things. Instead of one fixed view, OrangeHub used machine learning to adjust to each person's habits, so the loads and filters they cared about came forward the more they used it.

## Designed and Built by the Same Hands

I also built the front end of the React MVP. Building what I'd designed meant working in components, data states and interactions from the start, not a set of static screens handed to someone else.
