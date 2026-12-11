---
title: "IMU"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Inertial Measurement Unit"
  - "Pinpoint"
  - "OTOS"
tags:
  - termen
  - mecanică
  - status/published
summary: "Unitate de măsurare inerțială (Inertial Measurement Unit) pentru orientare 3D, accelerație și fuziune de senzori cu Pinpoint sau OTOS."
---

# IMU

## Definiție rapidă

**IMU (Inertial Measurement Unit)** este un modul electronic care măsoară orientarea robotului pe cele 3 axe tridimensionale (unghiul/heading-ul), precum și viteza unghiulară și accelerația pe fiecare axă. Aceste date sunt esențiale pentru menținerea direcției și rotațiile precise în autonomie și teleoperare.

## În contextul FTC și CyberCraft

- Control Hub-ul are un **IMU integrat**, însă acesta comunică intern prin protocolul **I²C**, care are timp de citire mai mare și poate încetini bucla de execuție a codului.
- În comunitatea FTC și documentația CyberCraft sunt evidențiate două module dedicate de localizare cu IMU integrat: **goBILDA Pinpoint** (calculator de odometrie care combină 2 roți cu un IMU pentru poziția absolută pe teren) și **SparkFun OTOS** (*Optical Tracking Odometry Sensor*, senzor optic + IMU).

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]]
- Termeni înrudiți: [[Termeni/Control Hub|Control Hub]], [[Termeni/Protocoale de comunicare|Protocoale de comunicare]], [[Termeni/Encoder|Encoder]], [[Termeni/Roți Mecanum|Roți Mecanum]]
