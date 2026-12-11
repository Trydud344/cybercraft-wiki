---
title: "OpMode și LinearOpMode"
type: term
category: programare
status: published
publish: true
aliases:
  - "OpMode"
  - "LinearOpMode"
  - "@Autonomous"
  - "@TeleOp"
  - "Telemetrie"
  - "HardwareMap"
tags:
  - termen
  - programare
  - status/published
summary: "Structura de bază a oricărui program FTC, cu etapele init/run, annotările @Autonomous/@TeleOp, HardwareMap și telemetrie către Driver Station."
---

# OpMode și LinearOpMode

## Definiție rapidă

Un **OpMode** (*Operational Mode*) este programul de bază care definește logica de funcționare a robotului în FTC, clasificat prin annotările **`@Autonomous`** (rulare fără comenzi de la driver) și **`@TeleOp`** (controlat de driveri). În proiectele CyberCraft se preferă extinderea clasei **`LinearOpMode`**, care oferă o viteză mai bună de rulare și un flux secvențial clar între fazele `init` și `run`.

## În contextul FTC și CyberCraft

- Ciclul de viață are două etape — **init** (pregătire fără deplasare) și **run** (execuție activă) — controlate cu `waitForStart()`, `opModeInInit()`, `opModeIsActive()`, `isStopRequested()` și `sleep()`.
- **`HardwareMap`** leagă numele componentelor din cod (motoare, servo-uri, senzori) de porturile configurate în aplicația Driver Station; atributele `name` și `group` din annotări organizează alfabetic programele în meniul de selecție.
- **Telemetria** trimite date în timp real către Driver Station folosind `telemetry.addData()` și un singur apel `telemetry.update()` la finalul fiecărei iterații din buclă.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Programare/Java în FTC|Java în FTC]], [[Programare/Cum ajunge codul în robot|Cum ajunge codul în robot]], [[Programare/Java|Java]]
- Termeni înrudiți: [[Termeni/Java și OOP|Java și OOP]], [[Termeni/Control Hub|Control Hub]], [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]]
