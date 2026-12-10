---
layout: project
title: StepWise Smart Insole for Parkinson's Gait Tracking
description: Sensor-embedded shoe insert that continuously tracks Parkinsonian gait between clinic visits, with a full design history, FDA pathway and go-to-market plan
featured: true

---
## Design Objectives

Parkinson's Disease (PD) affects more than 11.7 million people worldwide, and gait deterioration is one of its most measurable and dangerous motor symptoms. Clinicians usually measure gait only during short clinic visits, and those visits can land in a medication ON or OFF period at random, so the data doesn't reflect how a patient actually walks day to day. Our team (ParkinSync) designed StepWise, an insole that slips into any shoe and records gait all day so doctors get continuous, objective data between visits.

I was Chief Marketing Officer on a five-person team, responsible for the **regulatory strategy, sales/marketing strategy and exit strategy**.

Parameter: Specification
```
Form factor: Memory foam insole, fits the patient's existing shoes
Sensing: 8 force sensors (5 forefoot, 3 heel) + IMU (accelerometer + gyroscope)
Wireless: Bluetooth Low Energy to a phone app (patient + clinician views)
Power: CR2450 coin cell (3.0 V, 620 mAh), user-replaceable, no recharging
Battery life: >= 24 h continuous use (target 36-48 h)
User burden: <= 10 min initial setup, <= 2 min per day
Price: $500 per pair + $10/month app subscription
```

## Ideation

We first looked at treatment: a patch that would deliver levodopa on the doctor's schedule. We dropped it because levodopa comes in many forms (pills, inhaled powder, etc.), the molecule is too large to diffuse through skin, and a needle-based patch added risk and invasiveness. We pivoted to non-invasive progression tracking.

Next was an all-in-one handheld device that measures several symptoms on demand. Symptoms like bradykinesia only show up over long periods of natural movement, and folding many metrics into one would hurt accuracy, so we narrowed to one wearable and one metric: **gait**.

The standard PD wearable is a wrist or ankle band with an IMU. Those are visible, can conflict with a watch, and only see one side of the body. An insole is hidden, works with shoes the patient already owns, and measures both feet.

## System Architecture

To save power on the insole, all data processing runs on the phone. The insole only collects readings and sends them over Bluetooth. A 3 V coin cell powers the force sensors, IMU and BLE module on a shared rail, and the sensors and IMU send their data to the BLE module over I2C.

The BLE module (Raytac MDBT42Q) runs C firmware that reads the force sensors and IMU and streams the data to the phone. The app (Swift for iOS, Kotlin for Android) converts sensor readings to Newtons, tracks which part of the foot is loaded at each moment, and uses the IMU to get foot angle and step time.

## Sensor Placement

Five of the eight sensors sit in the forefoot because the toes do most of the active balance work: they press down and widen ground contact so the body can make small corrections. The heel mostly takes the initial impact, so three sensors are enough to detect weight acceptance and flag reduced forefoot use or a tendency to fall backward. The IMU confirms side-to-side tipping that the perimeter sensors pick up as pressure rolling across the foot.

A normal gait shows a strong heel strike, even loading in midstance and a strong toe-off. A Parkinsonian gait shows a weaker heel strike and toe-off with longer midstance loading, and that difference is what the sensors are placed to catch.

## Materials and Components
```
Insole: Medical-grade memory foam (viscoelastic, conforms to the foot)
Electronics box: ABS plastic (stiff, light, cheap, 3D-printable or injection-moldable)
Force sensors: Tekscan FlexiForce A201, 9.53 mm sensing area, rated to 1000 lb
Battery: CR2450 lithium coin cell, 24.5 mm dia x 5 mm, Keystone 1053 holder
BLE module: Raytac MDBT42Q, 10 x 16 mm, 2.4 GHz radio + onboard CPU
IMU: 3-axis accelerometer + gyroscope on the flexible PCB
```

We chose a replaceable coin cell over a rechargeable battery to keep the insole simple. The user just removes a hatch and swaps the cell.

## CAD

We modeled the assembly in Onshape: the memory foam insert, eight force sensors, the ABS electronics box, a flexible PCB, the CR2450 cell and its holder. The insole is 278.9 mm long and 94.3 mm wide. It is 23.1 mm thick at the arch, where the electronics need room, and 11.9 mm at its thinnest. The battery hatch on the electronics box is held by two M3 screws, and slots on each side route the sensor wires to the PCB.

## App Interface

The app is built for older users: large fonts, high contrast and plain language. It shows battery life, connection status and trend graphs, and sends a reminder when the battery is low. It does **not** make diagnoses or treatment recommendations. It points patients to their clinician for that, which also matters for FDA classification (see below).

**Safety:** The 3 V supply is too low to harm skin, so no kill switch is needed. The main risk is a crushed battery causing a chemical burn, which the rigid ABS box guards against by carrying the load and keeping the cell away from the foot.

## Validation Plan

We could not build or test a prototype in this course, so we wrote the test plan a real program would follow.

**Pre-clinical (under FDA Good Laboratory Practices):**
1. Sensor calibration: apply known loads from zero to maximum body weight in a fixture, fit calibration curves, check linearity, repeatability and hysteresis.
2. Durability: thousands of simulated gait cycles over the equivalent of several weeks, logging sensor drift, battery performance, temperature, humidity and seal integrity.
3. Comfort trial: a small group of healthy volunteers wears the insole during daily life and reports pressure points, bulk and gait interference.

**Clinical:**
```
Phase I   (10-20 people): safety and basic performance, healthy + PD participants
Phase II  (20-30 people): accuracy vs instrumented walkways / motion capture,
                          UPDRS, Timed Up and Go and 10 m walk test
Phase III (hundreds):     multi-site randomized trial vs standard care
Phase IV  (thousands):    post-market surveillance for rare adverse events
```

## Regulatory Strategy (my section)

StepWise reports physiological data about a diagnosed condition, so it is a medical device under **Section 201(h) of the Food, Drug, & Cosmetic Act**. It only passively records ground forces and does not diagnose or treat, which matches **21 CFR 890.1575 (force-measuring platform)**: **Class I, exempt from 510(k)**. That means no premarket submission, but StepWise still has to meet the FDA's General Controls:
```
- Quality System Regulation (21 CFR Part 820)
- Accurate, non-misleading labeling
- Facility registration and device listing
- Complaint handling and Medical Device Reporting (MDR)
- Recordkeeping and post-market surveillance
```
Intended use drives classification, so marketing has to say StepWise *"monitors gait patterns associated with PD progression,"* never that it *"detects Parkinson's."* The app counts as a device software function because it analyzes device data. Since it gives no diagnosis or clinical recommendation, the system stays Class I. The app also stores health records, so it needs HIPAA compliance: access controls, encryption and an audit trail.

Launch would be US-only. International expansion would require ISO 13485 (quality management), IEC 62366-1 (usability engineering) and an FDA CDRH export certificate.

## Manufacturing and Cost

Sterling Industries, a US contract manufacturer (ISO 13485:2016, 21 CFR Part 820 compliant), would mold the ABS housing and assemble the insoles. Manufacturing in the US means no import duties, no facility to build, and easier quality control.
```
Bill of materials (per insole)
CR2450 battery           $1.32
Force sensors 8 x $13.45 $107.60
Memory foam insole       $2.00
BLE module               $4.95
PCB with IMU             ~$15.00
Total materials          $130.87
+ processing/assembly (~35% of total cost) -> ~$200 per insole, ~$400 per pair
```
The force sensors are 82% of the material cost, so cheaper sensors are the biggest cost-reduction target.

## Sales, Marketing and Financials (my section)

Competing PD monitors are expensive or bulky. Empatica's PKG is a Class II watch at about $225 per use. PDMonitor uses five body-worn sensors and costs about $12,000. Kinesia 360 costs $224/month. StepWise is one device in the patient's own shoe.
```
Channels:  Distributors (McKesson, Medline) -> hospitals, neurology, PT programs
           Direct-to-consumer -> search, Instagram/Facebook/LinkedIn, cable TV
Pricing:   $500 per pair ($100 margin, 20%) + $10/month app subscription
Funding:   SBIR grant (~$2M) once a prototype exists; VC as backup
           (Class I 510(k)-exempt R&D typically costs $100k-$500k)

First-year model (200,000 US users, adopted evenly over 12 months)
Insole profit      = 200,000 x $100                       = $20M
Subscription revenue = sum over n = 1..12 of 200,000 x (n/12) x $10 = $13M
```

## Exit Strategy (my section)

Early-stage medical device companies usually exit through acquisition rather than an IPO. With clinical validation and a clear regulatory pathway, ParkinSync would be a strong acquisition target for companies like Medtronic or Abbott. If adoption is strong, the alternative is to keep scaling independently. If clinical results don't support the device, we would wind down and move resources to a new venture.

## Critical Evaluation
- **No user testing yet.** Everything above is a design and a plan. Sensor accuracy, comfort and battery life still need to be proven on a prototype.
- **Thickness vs. electronics.** Our criteria targeted about 10 mm overall, but fitting the coin cell and PCB pushed the arch to 23 mm. A thinner battery or a more compact PCB would be the first redesign.
- **Cost.** Sensors dominate the bill of materials. Cheaper force sensors would let us lower the price or raise the margin.
- **Timeline.** About 1.5 years to market under the Class I exempt path. More than 3 years if we ran the full clinical trial program, which would make the device much easier to sell to clinicians and insurers.

[Full Design History File (PDF)]({{ "/assets/files/StepWise_Design_History_File.pdf" | relative_url }})
