---
title: "SimplicityFTC"
type: guide
category: programare
status: draft
publish: false
aliases:
  - "Biblioteca SimplicityFTC"
tags:
  - ghid
  - programare
  - status/draft
cssclasses:
  - draft-note
summary: "Prezentarea bibliotecii SimplicityFTC, unde se situează între TeamCode și FTC SDK, și alternative mature din comunitatea FTC."
---

# SimplicityFTC

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Această pagină descrie statusul și rolul bibliotecii **SimplicityFTC** și așteaptă confirmarea echipei de programare cu exemplele curente din sezon.

> [!info] Context rapid
> **SimplicityFTC** este un strat de abstracție peste FTC SDK gândit să simplifice structurarea codului robotului (subsisteme, comenzi și configurare rapidă).

## Unde se situează SimplicityFTC?

```mermaid
flowchart TD
    TC["TeamCode (Codul tău de TeleOp / Autonomie)"] --> SIM["SimplicityFTC (Subsisteme, Comenzi, Utilitare)"]
    SIM --> SDK["FTC SDK (DcMotor, Servo, HardwareMap)"]
    SDK --> CH["REV Control Hub (Hardware)"]
```

## Ce problemă rezolvă?

În FTC SDK standard, codul pentru un robot complet poate deveni rapid greu de întreținut dacă toate motoarele, servo-urile și stările sunt scrise într-un singur fișier `LinearOpMode`. O bibliotecă de abstracție precum [SimplicityFTC](https://github.com/SimplicityFTC) (care include `SimplicityFTC-Quickstart` și documentația asociată pe GitHub) separă codul în **subsisteme** (ex. `Drivetrain`, `Intake`, `Lift`) și **acțiuni/comenzi** reutilizabile atât în TeleOp, cât și în Autonomous.

---

## Alternative mature în ecosistemul FTC

Dacă echipa alege o bibliotecă cu comunitate largă și documentație extinsă pentru sezonul curent, principalele opțiuni consacrate sunt:
- **[FTCLib](https://docs.ftclib.org/)** — cea mai cunoscută bibliotecă command-based în FTC (inspirată din WPILib).
- **[NextFTC](https://nextftc.dev/)** — framework modern, ușor și rapid, foarte popular în sezoanele recente.
- **[SolversLib](https://docs.seattlesolvers.com/)** — fork activ și modernizat al FTCLib.

> [!todo]- De completat de echipa de programare
> - [ ] De confirmat dacă echipa folosește în continuare `SimplicityFTC` în sezonul curent sau a migrat către o alternativă (ex. `NextFTC` / `FTCLib`).
> - [ ] Dacă rămâne activă: de adăugat snippet-ul exact de instalare din `build.dependencies.gradle` și un exemplu minimal de OpMode.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Java și OOP|Java și OOP]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]]
- **Ghiduri înrudite**: [[Programare/Java în FTC|Java în FTC]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Resurse FTC|Resurse FTC]]
