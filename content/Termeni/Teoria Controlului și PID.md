---
title: "Teoria Controlului și PID"
type: term
category: programare
status: published
publish: true
aliases:
  - "PID"
  - "PDFL"
  - "Motion Profiling"
  - "FSM"
tags:
  - termen
  - programare
  - status/published
summary: "Metode matematice și software de control al mișcării în FTC: regulatoare PID/PDFL, Motion Profiling și automate cu stări finite (FSM)."
---

# Teoria Controlului și PID

## Definiție rapidă

**Teoria controlului** regrupează metodele matematice prin care un robot își reglează automat mișcarea (poziția unui lift, viteza unui flywheel sau traiectoria șasiului) pe baza feedback-ului de la senzori. Un regulator **PID** (*Proportional–Integral–Derivative*, sau variante precum **PDFL**) calculează corecția necesară din eroarea dintre poziția țintă și poziția măsurată, **Motion Profiling** generează profile line de viteză/accelerație, iar **FSM** (*Finite State Machine*) organizează comportamentul în stări discrete.

## În contextul FTC și CyberCraft

- Pentru înțelegerea și implementarea controlului în buclă închisă, ghidul CyberCraft indică resurse consacrate din comunitate: **Ctrl Alt FTC**, **The Cookbook** (Dairy Foundation) și **Game Manual 0** (inclusiv *Finite State Machines*).
- Pentru deplasarea autonomă și urmărirea traiectoriilor pe teren sunt recomandate biblioteci precum **Roadrunner** și **Pedro Pathing**, bazate pe localizarea cu **encodere** și **IMU**.
- Secțiunea dedicată din documentație (`Teoria controlului`) și biblioteca internă `SimplicityFTC` sunt marcate în prezent ca ciorne în lucru, fiind completate de lista curată de resurse externe.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Programare/Teoria controlului|Teoria controlului]], [[Resurse FTC|Resurse FTC]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Programare/SimplicityFTC|SimplicityFTC]]
- Termeni înrudiți: [[Termeni/Encoder|Encoder]], [[Termeni/IMU|IMU]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Java și OOP|Java și OOP]]
