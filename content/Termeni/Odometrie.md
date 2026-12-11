---
title: "Odometrie"
type: term
category: programare
status: published
publish: true
aliases:
  - "Odometry"
  - "Localizare"
  - "Pod-uri de odometrie"
tags:
  - termen
  - programare
  - mecanică
  - status/published
summary: "Metoda prin care robotul își calculează continuu poziția (X, Y) și orientarea pe teren folosind roți libere cu encodere sau senzori optici."
---

# Odometrie

## Definiție rapidă

**Odometria** (*localization*) este procesul prin care robotul își urmărește continuu poziția exactă `(X, Y)` și unghiul de orientare (`heading`) pe terenul [[Termeni/FIRST Tech Challenge|FTC]], fără a depinde de cât de mult patinează roțile motorizate.

## În contextul FTC și CyberCraft

- **Dead wheels (pod-uri de odometrie)**: 2 sau 3 [[Termeni/Roți Omni și de Tracțiune|roți omni]] nealimentate, apăsate ușor pe teren și conectate la [[Termeni/Encoder|encodere]] externe (cuplare recomandată cu **goBILDA Pinpoint** și un [[Termeni/IMU|IMU]]).
- **Senzori optici (OTOS)**: folosesc un senzor optic asemănător unui mouse + IMU pentru a urmări deplasarea pe dale, economisind spațiu sub șasiu.
- Stă la baza bibliotecilor de autonomie precum **Pedro Pathing** și **Road Runner**, permițând trasee rapide și repetabile în cele 30 de secunde de Autonomous.

## Vezi în ghiduri & termeni înrudiți

- [[Acasă|Acasă — Hub Wiki]]
- [[Glosar Termeni.base|Glosar Termeni]]
- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliu Tehnic]]
- Termeni: [[Termeni/Encoder|Encoder]], [[Termeni/IMU|IMU]], [[Termeni/Computer Vision și AprilTag|Computer Vision și AprilTag]]
