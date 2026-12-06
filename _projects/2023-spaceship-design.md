--- 
layout: project
title:  SensTech Levodopa Biosensor
description: Just a spaceship that I designed
Continuous L-DOPA monitoring for Parkinson's disease, built with Cornell SensTech for SensUs 2026
technologies:
  - Electrochemical biosensing
  - Cyclic voltammetry and chronoamperometry
  - Enzyme and nanocomposite electrode fabrication
featured: true   # change to false if you don't want this on your home page
image: /assets/images/spaceship-design.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

I'm a wet lab member of Cornell SensTech, a student project team that competed in
SensUs 2026, an international biosensor competition. This year's challenge was
Parkinson's disease: building a sensor that tracks levodopa (L-DOPA), the main
Parkinson's medication, in the body.

## The Problem

Parkinson's patients cycle between "on" periods, when their medication controls their
symptoms, and "off" periods, when it doesn't. Those swings follow levodopa levels, but
doctors currently rely on occasional blood draws and handwritten symptom diaries, which
miss most of the changes. Dosing ends up being largely trial and error.

Our goal was a sensor that measures L-DOPA continuously in interstitial fluid, the fluid
just under the skin, so patients and clinicians can see drug levels in real time.

## The Sensor


The sensor is a gold electrode coated in five layers, each with its own job:

- **Gold nanoparticles** increase surface area and speed up electron transfer
- **Polyaniline (PANI)** anchors the enzyme while keeping the surface conductive
- **Tyrosinase**, crosslinked with BSA and glutaraldehyde, selectively oxidizes L-DOPA, producing the signal
- **Nafion** repels interfering molecules like ascorbic acid and uric acid
- **PEG hydrogel** keeps the sensor hydrated and prevents proteins from fouling the surface

We used square-wave voltammetry to find L-DOPA's oxidation peak (about 0.30 V), then ran
chronoamperometry at 0.4 V to measure concentration over time.

## Continuous Sampling

A 24 µL microfluidic cartridge sits over the electrodes. Each sample is pumped in, held
long enough for the signal to stabilize, then flushed out and replaced, so one sensor can
take repeated measurements without carryover between samples.


## Reader and App

The team built a custom wireless potentiostat (26.3 × 7.2 mm) that streams readings to a
companion app with separate patient and clinician views. The app includes symptom
tracking, a food log (protein intake affects how levodopa is absorbed), accessibility
features like read-aloud and large buttons, and a model that predicts upcoming "off"
periods. An adaptive algorithm recalibrates the sensor from its own recent readings to
correct for drift as the enzyme degrades.

## Results

- Limit of detection: 3.53 µM
- Sensitivity: 0.23 µA/µM
- Linearity: R² > 0.98

## My Role

- Characterized sensor response with cyclic voltammetry and chronoamperometry as part of a 6-member wet lab team
- Presented the design concept at the 2026 ASEE St. Lawrence Section Conference, answering questions from faculty and industry professionals

## What's Next

The team's next step is moving the validated electrode stack onto a wearable microneedle
patch that monitors L-DOPA continuously without blood draws.

*This was a team project. The full SensTech team, advisor Professor Warren Zipfel, and
coaches Nayan Banerjee and Professor Mohamed Ibrahim made it possible.*
