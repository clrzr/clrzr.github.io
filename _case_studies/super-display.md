---
layout: system
title: "Super Display"
headline: "Super Display"
subtitle: "How to design a physical hardware enclosure when the wall backing, part dimensions, workshop budget, and shipping plan all change mid-build."
eyebrow: "Mechanical Design"
permalink: /engineering/mechanical-design/super-display/
pills:
  - label: "Mechanical Design"
    live: true
  - label: "Aluminum Frame"
  - label: "3D-Printed Fasteners"
  - label: "Modular Enclosure"
  - label: "Open Source"
---

> The final team build—schematics, BOM, firmware, and assembly steps—is documented openly on [hardwarethings.org/super-display](https://hardwarethings.org/super-display){:target="_blank" rel="noopener noreferrer"}. This page focuses on the **mechanical design decisions** I made, why they changed three times, and the constraints behind them.

---

## 1. The Stakes: Shipping Hardware When Every Constraint Moves

On paper, designing an enclosure looks linear: pick a material, model the frame, mount the electronics, and bolt it to the wall. In a real build with tight funding, almost nothing stays still—the wall turns out not to be concrete, local workshops price out your first material, parts arrive slightly off from the manufacturer's datasheet, and you suddenly have to transport the finished unit across states without a freight budget.

Getting **Super Display**—an open-source airport display greeting travelers in Nigerian languages—built and mounted meant **stacking five practical decisions as reality shifted**:
1. **Pair visuals with audio from day one** — airports serve visually impaired travelers too, so accessibility shaped the physical housing early.
2. **Pivot from iron to aluminum** — once site photos revealed a lightweight fiberglass wall backing and local iron/CNC quotes blew the budget.
3. **Cut mounted weight with 3D-printed fasteners & an external battery box** — keeping heavy cells off the wall while using sponsored 3D printing instead of metal brackets.
4. **Bend a perforated 90° aluminum frame for single-fan airflow** — venting heat from the LED panels and power converters without extra fans.
5. **Break the frame into a modular kit** — so the entire enclosure could pack into a bag in Kwara State and reassemble cleanly in Lagos.

---

## 2. Starting Point: Winning the Competition

Super Display started as an entry for the **Welcome To Nigeria Challenge**: a physical display for Nigeria's busiest international airports that greets arriving travelers with *"Welcome"* in Nigerian languages.

The competition was judged on **practicality and feasibility**—specifically, whether the product could actually be built using locally available parts—and on **UX design**. As the only person on the team with a product design background, I brought accessibility constraints into the physical spec early: an airport serves every kind of traveler, including people with visual impairments, so the unit needed to pair high-visibility LEDs with audio greetings rather than relying on visuals alone.

For the initial pitch, we spec'd the frame in **iron**. At that stage, we didn't yet have confirmation on the exact airport wall or how the final unit would be hung, and iron was the straightforward structural default.

---

## 3. Three Major Enclosure Redesigns

Once we won and moved into building the physical unit, new constraints kept arriving. By the time the product was ready for submission, the enclosure had gone through **three complete physical redesigns**.

```mermaid
flowchart LR
    V1["v1: Iron Frame\n(Competition Pitch)"] -->|"Non-concrete wall backing +\nlocal fabricator pricing"| V2["v2: Bent Aluminum + 3D Mounts\n(Weight & Airflow Respec)"]
    V2 -->|"External battery relocation +\nperforated 90° vent profile"| V2b["v2.1: Component Repositioning\n(Split Power Enclosure)"]
    V2b -->|"Fabricated in Kwara State,\nshipped to Lagos in a bag"| V3["v3: Modular Breakdown\n(Disassemble & Reassemble)"]
```

### 3.1 Material Pivot: Iron → Aluminum

After the win, we received photos and details of the actual installation spot in the airport. The area was already crowded with LED signage, so our unit had to sit further along—on a wall backing that was **not concrete** (fiberglass / lightweight cladding). An iron frame was immediately too heavy for the wall to support safely.

At the same time, local fabrication reality killed our backup options:
- We explored iron and even CNC-based alternatives, but the quotes from fabricators came back far above our budget.
- **Aluminum** was the material local fabricators could actually work with reliably at our price point.

Switching from iron to aluminum meant throwing out the original mechanical spec and redesigning the entire enclosure from top to bottom.

### 3.2 Weight Budget, 3D Printing & Internal Layout

With a lightweight wall backing, every gram mattered. Two decisions drove the second major revision:

1. **3D-Printed Fasteners & Mounts:**
   One of our sponsors was a 3D printing partner, giving us printing capacity within budget. Replacing what would have been heavy metal fasteners and brackets with 3D-printed parts cut both **cost** and **weight** significantly.
2. **Moving the Battery Out of the Enclosure:**
   Keeping the battery pack inside the display housing pushed the mounted weight too high. We moved the batteries into a **separate external enclosure**, routing only the power lines into the display housing so the wall-mounted unit stayed light.
3. **Bent Aluminum Airflow:**
   Heat buildup from the LED matrix and power electronics was a real concern. We built the main square frame from an aluminum panel bent **90 degrees** to form two sides, and added **perforations** along the bent profile. That gave us clean intake/exhaust vents so a **single cooling fan** was enough to push air across the entire enclosure.

### 3.3 Datasheet Tolerances vs. Physical Reality

We had to design the 3D-printed joiners and mounts **before the LED panels physically arrived**, working strictly off the manufacturer's published dimensions.

When the panels finally arrived and we assembled the frame, the real panels were slightly off from the datasheet:
- On the center joiner piece (which bridges two sections with four inner screws and two outer screws at the extreme top and bottom), **the outer top and bottom screw holes did not align**.
- Fortunately, the discrepancy was on the exterior edge rather than the interior—the **four inner screws aligned cleanly** and carried the full structural load on their own.

It was a stroke of luck that saved us from reprinting and re-drilling the frame under a tight deadline, and a sharp lesson in trusting hardware datasheets over physical parts in hand.

### 3.4 Solving Logistics With Modularity (Kwara → Lagos)

Late in the build, a new constraint surfaced: the enclosure was being fabricated in **Kwara State**, while the final submission and deployment were in **Lagos State**.

We didn't have the logistics budget to crate and ship a rigid, assembled display frame across states—**design had to solve a finance problem**. So I reworked the enclosure a third time to make it **modular**:
- The frame and panels could be broken down completely, packed into a bag in Kwara State, transported to Lagos, and reassembled on site.

---

## 4. What I'd Do Differently

Looking back at the build, four upfront changes would have eliminated most of the late-stage rework:

1. **Get the LED panels in hand first** before locking any mounting or joiner CAD tolerances.
2. **Run a site survey before designing**—knowing the wall backing material, mounting surface, and surrounding visual clutter changes the structural spec on day one.
3. **Design for local fabrication from the start**—knowing what local workshops can bend, cut, and weld at budget avoids an iron-to-aluminum rewrite.
4. **Plan transport and modularity together with rigidity**—had we known fabrication and deployment were in different states, I would have spent more time balancing modular breakdown with structural rigidity rather than retrofitting modularity at the end.
