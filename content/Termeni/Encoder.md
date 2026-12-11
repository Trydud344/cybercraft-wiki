---
title: "Encoder"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Encodere"
  - "Encoder relativ"
  - "Encoder absolut"
  - "Odometrie"
tags:
  - termen
  - mecanică
  - status/published
summary: "Senzor care măsoară rotația unui ax sau a unei roți (relativ sau absolut), esențial pentru odometrie, localizare și controlul lifturilor."
---

# Encoder

## Definiție rapidă

**Encoderul** este un senzor care măsoară poziția și deplasarea de rotație a unui ax, permițând codului să știe exact cu cât s-a mișcat un mecanism sau o roată. Există două tipuri principale: **encoder relativ** (pornește de la o valoare `0` arbitrară la inițializare și numără impulsurile) și **encoder absolut** (raportează poziția exactă pe un interval de `0°–360°`, reluând de la `0` după o rotație completă).

## În contextul FTC și CyberCraft

- **Encoderele externe** montate pe roți libere (**roți omni**) formează ansamblurile de **odometrie**, transformând rotațiile măsurate în centimetri parcurși pentru localizarea precisă în autonomie.
- **Encoderele de motor** măsoară extensia mecanismelor precum glisierele și lifturile, oferind feedback pentru buclele de control (PID/PDFL).
- La cablarea pe **Control Hub**, trebuie respectată diferența dintre porturile de encoder `0–3` și porturile `1–2` (limitate la rata maximă de impulsuri citite).

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Mecanică și Electronică/Componente mecanice|Componente mecanice]]
- Termeni înrudiți: [[Termeni/Control Hub|Control Hub]], [[Termeni/Protocoale de comunicare|Protocoale de comunicare]], [[Termeni/IMU|IMU]], [[Termeni/Roți Omni și de Tracțiune|Roți Omni și de Tracțiune]]
