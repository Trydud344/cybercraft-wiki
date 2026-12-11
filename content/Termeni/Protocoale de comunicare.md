---
title: "Protocoale de comunicare"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "I2C"
  - "I²C"
  - "Cuadratură"
  - "Analogic"
  - "Digital"
tags:
  - termen
  - mecanică
  - status/published
summary: "Interfețele prin care senzorii comunică cu Control Hub-ul (Digital, Analogic, Cuadratură, I²C) și impactul lor asupra vitezei buclei de control."
---

# Protocoale de comunicare

## Definiție rapidă

**Protocoalele de comunicare** definesc modul electric și logic prin care senzorii transmit date către sistemul de control al robotului. În FTC, senzorii folosesc patru tipuri principale de interfețe: **Digital**, **Analogic**, **Cuadratură** (pentru encodere) și **I²C**.

## În contextul FTC și CyberCraft

- **I²C** are un timp de citire semnificativ mai lung decât protocoalele Digital, Analogic sau Cuadratură, ceea ce încetinește frecvența buclei (*loop time*) codului de pe robot.
- Din acest motiv, CyberCraft recomandă **evitarea pe cât posibil a senzorilor I²C** atunci când există alternative mai rapide (de exemplu, evitarea citirilor I²C redundante sau alegerea senzorilor cu ieșire analogică/digitală/cuadratură).
- Chiar și **IMU-ul integrat** în Control Hub comunică prin I²C, aspect de care programatorii trebuie să țină cont la optimizarea performanței.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]]
- Termeni înrudiți: [[Termeni/Control Hub|Control Hub]], [[Termeni/IMU|IMU]], [[Termeni/Encoder|Encoder]]
