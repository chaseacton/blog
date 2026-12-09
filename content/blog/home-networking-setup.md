+++
authors = ["Chase Acton"]
title = "My home networking rack"
date = "2026-07-12"
description = "A top-to-bottom tour of my UniFi rack: networking, Pi-hole and Home Assistant, Protect, Plex, and the power and cooling that keep it running."
tags = [
    "unifi",
    "networking",
    "homelab",
    "plex",
]
slug = "home-networking-setup"
featuredImage = "/images/home-rack.jpg"
+++

This rack is the spine of the house network. Routing and switching, DNS filtering, home automation, camera storage, media, and a little living-room gear that happens to live behind the gym wall. Below is what's in it, top to bottom, and why it's put together this way.

---

## Design Decisions

A few choices shape everything else in the rack.

I stayed in UniFi for the network and cameras. Gateway, switches, and Protect all talk to each other without a pile of vendor dashboards. The [Home Assistant post](/blog/home-assistant-automations/) covers how Protect and Hue fit into automations. This post is the hardware those pieces sit on.

Compute is split by job. Raspberry Pis run Pi-hole and Home Assistant. A Mac Mini runs Plex and Apple's content cache. Camera video stays on the UniFi NVR. Plex libraries and backups live on a QNAP. Nothing has to do every job at once.

Power and cooling got designed in from the start. Dual UPS units, a rack PDU, and an AC Infinity fan controller with a probe up top. If the rack is hot or dark, the clever software doesn't matter.

The gym TV stack lives in the rack on purpose. The Switch 2 dock and Samsung Frame media box serve a TV in the room behind this wall. Short HDMI and AV runs beat setting up a second entertainment cabinet.

---

## Networking Core

### UniFi Dream Machine Pro

At the top is the **UDM Pro**: WAN edge, routing, and the UniFi Network controller for the rest of the stack. Everything else in the house hangs off this box for policy and visibility.

### Patch Panel

Immediately under it is a **patch panel**. Front-of-rack patching keeps short, labeled jumps between the UDM, switches, and anything that needs a copper drop. Without it the rails turn into a cable nest pretty fast.

### USW-24 PoE

The **USW-24 PoE** is the workhorse access switch. Copper ports for wired clients, plus PoE for access points, cameras, and other powered devices. Most day-to-day traffic that isn't on fiber lands here.

### UniFi Aggregation Switch

Below that is the **UniFi Aggregation Switch**. SFP+ uplinks and fiber keep the backbone clean and leave the PoE switch free to stay an access layer. I don't want that box also acting as a congested everything-switch.

---

## Services and Cameras

### Raspberry Pis: Pi-hole and Home Assistant

A shelf holds **Raspberry Pis** running **Pi-hole** for DNS filtering and **Home Assistant** for automation. Keeping those on small, dedicated boards makes them easy to rebuild, and keeps them off the Mac Mini that is busy with media. Both use a PoE HAT, so each one only needs a single Ethernet cable from the USW-24 PoE. No separate wall wart in the rack for either.

Home Assistant's actual automations, Protect integrations, and Hue lighting live in [the Home Assistant write-up](/blog/home-assistant-automations/). Here they're just two Pis that need a PoE drop and not much else.

### UniFi Network Video Recorder

The **UniFi NVR** is dedicated camera storage for Protect. I keep NVR disks separate from the Plex and backup NAS so a full media library or a backup job doesn't fight camera retention for the same spindles. I run a fairly large Protect camera count, and that traffic and storage budget belongs on its own appliance.

---

## Storage and Media

### QNAP NAS

The **QNAP NAS** holds **Plex library storage** and **backups**. It's the bulk disk in the rack: big files, long retention, and the place copies go when something else fails.

### Switch 2 Dock and Samsung Frame Media Box

Mid-rack is the entertainment odd couple: a **Nintendo Switch 2 dock** and a **Samsung Frame TV media box**. Both feed the gym TV in the room behind this wall. Putting them in the rack keeps the gym side clean and puts the noisy, cable-heavy bits where the patch panel and power already are.

### Hue Bridge, Motionblinds, Mac Mini, and Fan Controller

Same shelf area:

- **Philips Hue Bridge**: lighting control that Home Assistant talks to ([details in the HA post](/blog/home-assistant-automations/)).
- **Motionblinds Matter Bridge CM-55**: bedroom blinds, automated through Home Assistant over Matter.
- **Mac Mini**: **Plex server** plus **Apple content cache**, so local Apple downloads and shared media don't all hammer the WAN.
- **AC Infinity fan controller**: tied to a temperature probe mounted toward the top of the rack so the fans respond to the hottest air up there.

Blank panels fill gaps for airflow, and so the front of the rack doesn't look like a missing-tooth smile.

---

## Power and Cooling

### AC Infinity Rack Power Strip

Near the bottom, an **AC Infinity rack-mounted power strip** is the tidy front-panel power distribution for the gear above it. Combined with the fan controller higher up, AC Infinity handles both cooling and a clean power strip. Beats a tangle of wall warts behind the rails.

### Dual Tripp Lite 1500VA UPS Units

At the base sit **two Tripp Lite 1500VA UPS** units. Splitting the load across two boxes gives more outlet budget and more runtime headroom than one oversized brick. A failure on one side also doesn't take the whole rack dark at once. Together they give me about **1.5 hours** of runtime.

Most PG&E outages I see are under an hour. If it stretches past that, I pull out the inverter generator and keep the rack and the fridge up. I'm on **Sonic fiber**, which keeps working in an outage as long as I can power the gear on my end. The UPS, and later the generator, are what actually keep the house online.

A little overkill for a closet, maybe. Still better than explaining why the cameras and Pi-hole died in a short outage.

---

## How It Fits Together

Rough role map:

```text
Internet
   → UDM Pro (edge / controller)
      → USW-24 PoE (access + PoE)
      → Aggregation switch (SFP+ backbone)
         → Pis (Pi-hole, Home Assistant)
         → UniFi NVR (Protect)
         → QNAP (Plex storage, backups)
         → Mac Mini (Plex + content cache)
         → Hue Bridge, Motionblinds bridge, gym TV gear
```

Copper and short patches handle day-to-day access. Aggregation carries the higher-speed links. Services sit mid-rack where they can reach both. Power and UPS live at the bottom where the weight belongs.

---

## What I Would Keep

Cable management is the part people notice. The patch panel and short fronts make the rack usable when something needs a swap at 11pm.

Separating Protect storage from Plex storage has been worth the rack units. Camera retention and movie libraries have different I/O and failure modes.

Dedicated small hosts for Pi-hole and Home Assistant are cheap to replace, easy to image, and don't compete with Plex transcodes on the Mac Mini.

Power and cooling belong in the design early. Dual UPS plus active rack fans with a top probe beat discovering thermal throttling after the fact.

It's fine if the rack is also an AV closet. The gym TV stack belongs here because the wall behind the TV is this wall.

---

This is still a home rack. A Nintendo dock sits a few U away from an aggregation switch, and that mix is kind of the point. The network stays UniFi-shaped, automation and DNS stay on Pis, media and backups have their own disks, and the UPS pair at the bottom is what lets me stop thinking about brief power blips.

If you want the automation side of the same house, start with [My home automation setup with Home Assistant](/blog/home-assistant-automations/).
