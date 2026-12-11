---
title: "FSM (Mașină de stări finite)"
type: term
category: programare
status: published
publish: true
aliases:
  - "FSM"
  - "Finite State Machine"
  - "Mașină de stări finite"
tags:
  - termen
  - programare
  - status/published
summary: "Model software care împarte comportamentul unui mecanism într-un număr finit de stări clare și tranziții neblocante."
---

# FSM (Mașină de stări finite)

## Definiție rapidă

O **mașină de stări finite** (**FSM** — *Finite State Machine*) este o tehnică de programare prin care un mecanism (ex. intake, lift, transfer) se află într-o singură stare bine definită la un moment dat (de ex. `IDLE`, `EXTENDING`, `SCORING`, `RETRACTING`) și trece în starea următoare pe baza senzorilor, a unui timer sau a comenzilor driverului.

## În contextul FTC și CyberCraft

- **Elimină `sleep()` din TeleOp**: în loc să blochezi tot robotul așteptând un servo sau o glisieră, un FSM verifică starea la fiecare iterație a buclei `while (opModeIsActive())`, astfel încât driverul poate conduce normal în paralel.
- În [[Programare/Java|Java]], stările se definesc curat folosind un `enum` și o structură `switch-case`.
- Este un punct forte apreciat de jurați pentru **Control Award** în [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliul Tehnic]].

## Vezi în ghiduri & termeni înrudiți

- [[Acasă|Acasă — Hub Wiki]]
- [[Glosar Termeni.base|Glosar Termeni]]
- Ghiduri: [[Programare/Java în FTC|Java în FTC]], [[Programare/Java|Java]], [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliu Tehnic]], [[Resurse FTC]]
- Termeni: [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]]
