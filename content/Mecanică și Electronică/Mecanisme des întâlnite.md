---
title: "Mecanisme des întâlnite"
type: guide
category: mecanică
status: draft
publish: false
aliases:
  - "Mecanisme FTC"
tags:
  - ghid
  - mecanică
  - status/draft
cssclasses:
  - draft-note
summary: "Ghid comparativ al mecanismelor consacrate în FTC: șasiuri (6WD, Mecanum, Swerve), sisteme de colectare (intake), ridicare și punctare (outtake)."
---

# Mecanisme des întâlnite

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei și adăugarea pozelor/GIF-urilor cu roboții CyberCraft înainte de publicare.

> [!info] Context rapid
> Înainte de a inventa un mecanism complet nou, merită să cunoști arhetipurile consacrate din [[Termeni/FIRST Tech Challenge|FTC]] (vezi și [secțiunea Common Mechanisms din Game Manual 0](https://gm0.org/en/latest/docs/common-mechanisms/index.html)).

## Arbore de selecție rapidă

```mermaid
flowchart TD
    S["Ce sarcină rezolv?"] --> DR["Deplasare (Șasiu)"]
    S --> IN["Colectare (Intake)"]
    S --> LF["Ridicare (Lift)"]
    S --> OT["Punctare (Outtake)"]

    DR -->|"Manevrabilitate rapidă (standard FTC)"| MEC["Mecanum"]
    DR -->|"Forță de împingere / teren accidentat"| WD6["6WD / Tank"]
    IN -->|"Viteză mare, fără aliniere fină"| ACT["Intake activ (role / compliant)"]
    IN -->|"Elemente grele / formă precisă"| CLW["Gheară (Claw)"]
    LF -->|"Extensie lungă & compactă"| GL["Glisiere liniare"]
    LF -->|"Extensie scurtă & rapidă"| B4["4-Bar / Virtual 4-Bar"]
```

> [!tip] Sfat practic CyberCraft
> Alege întotdeauna un **arhetip consacrat și fiabil** înainte de designuri exotice (ex. *Swerve* sau turele complexe). Un mecanism clasic, bine iterat, bate aproape mereu un mecanism complex neterminat ([[Termeni/Principiul KISS|Principiul KISS]]).

---

## 1. Șasiu (Drivetrain)

| Tip șasiu | Avantaje | Dezavantaje | Când îl alegi |
| --- | --- | --- | --- |
| **[[Termeni/Roți Mecanum|Mecanum]] (4WD)** | Permite *strafing* (mișcare laterală) și aliniere rapidă; standardul în FTC | Tracțiune mai mică la împingere; sensibil la centrul de greutate | **Aproape orice sezon FTC** cu teren plat și aliniere rapidă |
| **6WD / Tank** ([[Termeni/Roți Omni și de Tracțiune|roți omni + tracțiune]]) | Forță mare de împingere, trece ușor peste obstacole, construcție robustă | Nu poate face *strafing* lateral | Sezoane cu bariere fizice pe teren sau multă apărare |
| **Swerve** | Combină tracțiunea mare cu mișcarea omnidirecțională | Foarte complex mecanic și software, greu, ocupă mult spațiu | Doar echipe cu experiență avansată și resurse CNC ample |

---

## 2. Sisteme de colectare (Intake)

### Intake activ (role, tuburi chirurgicale, roți *compliant*)
Folosește un motor sau servo continuu care „trage” elementul de joc în interior la contact (*touch-it, own-it*).
- **Avantaje**: extrem de rapid, nu cere aliniere milimetrică din partea driverului.
- **Dezavantaje**: necesită tuning pentru a nu bloca sau prinde două elemente simultan (risc de penalizare).

### Gheară (Claw)
Folosește 1–2 [[Termeni/Servomotor|servomotoare]] pentru a prinde direct elementul de joc.
- **Avantaje**: foarte ușoară, compactă, consum mic de curent.
- **Dezavantaje**: driverul trebuie să alinieze precis robotul; mai lentă decât un intake activ.

---

## 3. Sisteme de ridicare

- **[[Termeni/Glisieră și Mișcare Liniară|Glisiere liniare]] (Misumi / Viper Slides)**: permit extensii mari dintr-un volum foarte compact (18 inch). Pot fi montate vertical sau la unghi.
- **Braț 4-Bar / Virtual 4-Bar**: menține orientarea constantă a capătului (ex. gheara rămâne mereu paralelă cu solul). Rapid și simplu pentru înălțimi mici și medii.
- **Turele**: permit rotirea mecanismului superior independent de șasiu — puternice, dar adaugă complexitate la [[Mecanică și Electronică/Cablare|cablare]].

---

## 4. Sisteme de punctare (Outtake) și Transfer

| Tip | Cum funcționează | Avantaje / Dezavantaje |
| --- | --- | --- |
| **Gheară (Claw)** | Prinde și eliberează elementul | Precisă și compactă, dar necesită prindere exactă |
| **Cuvă (*Bucket / Deposit*)** | Elementul cade într-o cuvă care se răstoarnă la destinație | Foarte rapidă și iertătoare la aliniere |
| **Lansator (*Flywheel*)** | Roți cu turație mare lansează proiectile (ex. sfere) | Punctare de la distanță; necesită control de turație ([[Termeni/Teoria Controlului și PID|PIDF]]) |

**Transfer vs. Pass-through**:
- **Cu transfer**: intake-ul din față pasează elementul către un outtake separat din spate (rapid, dar transferul trebuie reglat perfect).
- **Pass-through**: același mecanism (sau un braț care trece peste robot) colectează și punctează fără transfer intern (mai puține puncte de eșec).

> [!todo]- De completat de echipă
> - [ ] De adăugat poze/GIF-uri din roboții CyberCraft pentru fiecare categorie de mecanism.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Roți Mecanum|Roți Mecanum]], [[Termeni/Roți Omni și de Tracțiune|Roți Omni și de Tracțiune]], [[Termeni/Glisieră și Mișcare Liniară|Glisieră și Mișcare Liniară]], [[Termeni/Transmisie pe curea|Transmisie pe curea]], [[Termeni/Principiul KISS|Principiul KISS]]
- **Ghiduri înrudite**: [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Mecanică și Electronică/Cum se concepe un robot|Cum se concepe un robot]], [[Mecanică și Electronică/Robot ușor de condus|Robot ușor de condus]], [[Resurse FTC|Resurse FTC]]
