---
title: "Cum îți faci robotul ușor de condus?"
type: guide
category: mecanică
status: draft
publish: false
aliases:
  - "Robot ușor de condus"
tags:
  - ghid
  - mecanică
  - status/draft
cssclasses:
  - draft-note
summary: "Principii mecanice și ergonomice pentru un robot FTC ușor de condus: ghidaje pasive, auto-aliniere, limitarea DoF, centru de greutate jos și automatizări simple."
---

# Cum îți faci robotul ușor de condus?

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei și adăugarea pozelor adnotate înainte de publicare.

> [!info] Context rapid
> Un robot „ușor de condus” (*driveable*) se proiectează **mecanic** în primul rând, nu doar din cod. Cu cât robotul absoarbe mai multe erori ale driverului, cu atât ciclurile devin mai rapide și mai constante sub presiunea meciului.

## Robot greu de condus vs. Robot ușor de condus

```mermaid
flowchart LR
    subgraph Greu["Robot greu de condus"]
        G1["Aliniere manuală la milimetru"] --> G2["3 comenzi separate (DoF)"]
        G2 --> G3["Corecții repetate"]
        G3 --> G4["Punctare lentă / ratări"]
    end
    subgraph Usor["Robot ușor de condus"]
        U1["Apropiere aproximativă"] --> U2["Ghidaj pasiv (auto-aliniere)"]
        U2 --> U3["1 buton (macro)"]
        U3 --> U4["Punctare rapidă & constantă"]
    end
```

---

## 1. Auto-aliniere mecanică (*Passive Alignment*)

Driverii văd terenul de la 3–4 metri distanță, adesea din unghiuri incomode. Soluțiile mecanice elimină nevoia de precizie milimetrică:
- **Pâlnii (*funnels*) și ghidaje în V**: dacă driverul ratează ținta cu 2–3 cm, ghidajul alunecă automat pe element sau pe stâlp și centrează robotul (ex. celebrele **pole guides în V** din sezonul *POWERPLAY*).
- **Opritoare mecanice (*hard-stops*)**: bare sau tampoane pe șasiu care se sprijină de peretele terenului sau de structura de punctare, garantând exact aceeași distanță la fiecare ciclu.

---

## 2. Intake iertător și limitatoare mecanice

- **Principiul *touch-it, own-it***: un intake activ lat, cu ghidaje laterale, colectează elementul imediat ce îl atinge, fără ca driverul să se oprească pentru a-l alinia.
- **Limitarea mecanică a capacității**: dacă regulamentul permite maxim 1 element (ca în *FREIGHT FRENZY*), proiectează geometria intake-ului astfel încât al doilea element să nu poată intra fizic — astfel eviți penalizările de posesie dublă fără să încetinești driverul.

---

## 3. Limitarea gradelor de libertate (DoF) și Centrul de Greutate (CoG)

- **Puține DoF**: nu forța driverul să controleze simultan unghiul brațului, înălțimea glisierei și deschiderea ghearei. Combină mișcările mecanic sau leagă-le într-un singur macro.
- **Centru de greutate jos și centrat**: montează bateria, motoarele și [[Termeni/Control Hub|Control Hub]]-ul cât mai jos și simetric. Un robot cu CoG centrat face *strafing* drept pe [[Termeni/Roți Mecanum|roți Mecanum]] și nu se răstoarnă la frânare bruscă.

---

## 4. Ergonomie și automatizări simple în TeleOp

- **Condus *field-centric***: folosind [[Termeni/IMU|IMU]]-ul din Control Hub, joystick-ul „înainte” mișcă robotul spre partea opusă a terenului indiferent cum e rotit șasiul.
- **Înălțimi presetate și macro-uri pe 1 buton**: un singur buton ridică glisiera la înălțimea exactă și pregătește outtake-ul.
- **Feedback vizual (LED-uri)**: o bandă LED care schimbă culoarea când senzorul detectează elementul în intake îi spune instantaneu driverului că poate pleca spre zona de punctare.

---

## Problemă în meci → Soluție mecanică

| Problemă recurentă în meci | Soluție mecanică recomandată |
| --- | --- |
| Driverul pierde 2–3 secunde aliniind gheara | Adaugă pâlnii / ghidaje în V sau treci la intake activ |
| Robotul prinde accidental 2 elemente (penalizare) | Adaugă limitator fizic de spațiu sau bară de respingere pe intake |
| Robotul deviază lateral când face *strafing* | Echilibrează centrul de greutate și verifică tensiunea curelelor |
| Robotul lovește prea tare structura de punctare | Montează bare de protecție (*bumpers*) și opritoare mecanice |

> [!tip] Nu uita de antrenament!
> Chiar și cel mai bun design mecanic are nevoie de ore pe teren. Citește secțiunea dedicată: [[Mentalitate de succes#Antrenamentul driverilor|Antrenamentul driverilor]].

> [!todo]- De completat de echipă
> - [ ] De adăugat poze adnotate cu un ghidaj în V (*POWERPLAY*) și un intake cu limitator mecanic (*FREIGHT FRENZY*).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Principiul KISS|Principiul KISS]], [[Termeni/Roți Mecanum|Roți Mecanum]], [[Termeni/IMU|IMU]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- **Ghiduri înrudite**: [[Mentalitate de succes#Antrenamentul driverilor|Antrenamentul driverilor]], [[Mecanică și Electronică/Cum se concepe un robot|Cum se concepe un robot]], [[Mecanică și Electronică/Mecanisme des întâlnite|Mecanisme des întâlnite]]
