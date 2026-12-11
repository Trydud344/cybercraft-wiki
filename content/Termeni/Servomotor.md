---
title: "Servomotor"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Servo"
  - "CRServo"
  - "Servo Hub"
  - "Servo Power Module"
  - "SPM"
  - "Counter-springing"
tags:
  - termen
  - mecanică
  - status/published
summary: "Actuator compact cu control precis de poziție (Servo) sau rotație continuă (CRServo), alimentat la 5V din Hub sau 6V prin Servo Hub / SPM."
---

# Servomotor

## Definiție rapidă

Un **servomotor (servo)** este un actuator compact folosit în FTC pentru mecanisme ușoare și rapide, disponibil în două moduri: **Servo** (control precis al poziției prin valori software între `0.0` și `1.0`, pe intervale de 180°, 270°, 360° sau până la 7 rotații) și **CRServo** (*Continuous Rotation Servo*, comportament similar unui motor continuu). Viteza sa unghiulară este exprimată în **secunde/60°**.

## În contextul FTC și CyberCraft

- Servo-urile (precum **Axon** și **Plex**, configurabile cu *servo programmer*) sunt mai fragile decât motoarele DC: trebuie evitat **Direct Drive**, recomandându-se susținerea brațului cu un **rulment** și folosirea de **counter-springing** (arcuri sau elastice) pentru a reduce inerția și șocurile la oprire.
- **SPM (Servo Power Module)** și **Servo Hub** alimentează până la 6 servo-uri la **6 V** (față de 5 V din Control Hub), crescând viteza și cuplul în limita a **15 A** total.
- **Servo Hub** înlocuiește și îmbunătățește SPM-ul, eliminând riscul de scurtcircuit de la conectorii cu șurub ai SPM-ului (la SPM, porturile și șuruburile nefolosite trebuie izolate cu bandă adezivă și limitate la max. 4 servo-uri de 4 A fiecare).

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Mecanică și Electronică/Furnizori principali|Furnizori principali]]
- Termeni înrudiți: [[Termeni/Control Hub|Control Hub]], [[Termeni/Rulment|Rulment]], [[Termeni/Brownout|Brownout]], [[Termeni/Motor DC și Curba de Performanță|Motor DC și Curba de Performanță]]
