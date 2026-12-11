---
title: "Ghid Onshape"
type: guide
category: cad
status: published
publish: true
aliases:
  - "Onshape în CyberCraft"
tags:
  - ghid
  - cad
  - status/published
summary: "Prezentarea platformei CAD Onshape, onboarding în echipa CyberCraft, concepte de bază (Part Studio, Assembly, Mates), FeatureScripts FTC și export."
---

# Ghid Onshape

> [!info] Context rapid
> [[Termeni/Onshape|Onshape]] este platforma de [[Termeni/CAD|CAD]] în browser folosită de CyberCraft pentru a proiecta robotul colaborativ, în timp real, de pe orice laptop.

## Ce este Onshape?

[[Termeni/Onshape|Onshape]] este o platformă de [[Termeni/CAD|CAD]] în browser. Atuul principal al acestei aplicații este ușurința colaborării cu alți utilizatori, din acest motiv fiind o alegere bună într-o echipă de robotică. Un alt avantaj este portabilitatea proiectelor, permițându-ne să lucrăm fie acasă, fie în laborator, fără a fi necesar să mutăm fișierele de pe un dispozitiv pe altul.

> [!check] Primii 5 pași în Onshape la CyberCraft
> 1. Creează un cont gratuit **Onshape Education** (selectând rolul *Student* și Colegiul Tehnic „Edmond Nicolau”).
> 2. Trimite adresa de email a contului coordonatorului tehnic / căpitanului pentru a primi acces în **echipa CyberCraft Onshape**.
> 3. Setează unitățile implicite în **Milimetri (`mm`)** și **Grame (`g`)** din *My Account → Preferences → Units*.
> 4. Parcurge ghidul PDF și tutorialul video de mai jos.
> 5. Exersează într-un document propriu sau pe un **Branch** separat înainte de a modifica asamblarea principală a robotului!

---

## Structura unui document Onshape

```mermaid
flowchart TD
    D["Document Onshape"] --> PS["Part Studio (Piese custom)"]
    D --> LIB["FTC-Parts-Library (Piese COTS)"]
    PS & LIB --> ASM["Assembly (Asamblare cu Mates)"]
    ASM --> EXP["Export (.3MF / .STEP / .DXF)"]
```

- **Part Studio**: locul unde desenezi schițe 2D (*Sketches*) și creezi piese 3D custom (*Extrude*, *Revolve*, *Fillet*). Piese care se potrivesc între ele se modelează adesea în același Part Studio (*multi-part modeling*).
- **Assembly**: locul unde aduci piesele custom și piesele standard din `FTC-Parts-Library` și le legi între ele folosind **Mates**:
  - `Fastened Mate` — fixează rigid două piese (cel mai folosit).
  - `Revolute Mate` — permite rotația în jurul unui ax (roți, brațe, rulmenți).
  - `Slider Mate` — permite mișcarea liniară (glisiere).
- **Versions & Branches**: funcționează asemănător cu Git — poți crea o versiune „salvată” sau o ramură (*Branch*) pe care să experimentezi fără riscul de a strica robotul principal.

---

## Ghid de utilizare și scurtături esențiale

Pentru a vă facilita acomodarea cu acest program, echipa [19066 AiCitizens](https://ftcscout.org/teams/19066) a Colegiului Național „Alexandru Ioan Cuza” a realizat un [[Attachments/cad/onshape-guide.pdf|ghid de utilizare (PDF)]] foarte bun. Acesta prezintă pașii de la crearea unui cont la acomodarea cu uneltele prezente pentru proiectarea pieselor.

> [!info]- Previzualizare ghid Onshape (PDF)
> ![[Attachments/cad/onshape-guide.pdf]]

Petru Stoica, alumn al aceleiași echipe, a realizat un [tutorial](https://www.youtube.com/watch?v=FgXQw3s5k9g&ab_channel=Peru), care vă poate ajuta să vă familiarizați cu un workflow bun și câteva dintre bunele practici ale lucrului cu Onshape.

### Scurtături de tastatură esențiale

| Tastă / Comandă | Ce face |
| --- | --- |
| `Shift + S` | Creează o schiță nouă (*New Sketch*) |
| `N` | Aliniază camera perpendicular pe schița activă (*Normal to*) |
| `S` | Deschide meniul rapid de comenzi (*Shortcut toolbar*) |
| `P` | Ascunde/afișează planele de referință (*Top / Front / Right*) |
| `M` | Adaugă un `Fastened Mate` în Assembly |
| `Shift + E` | *Extrude* (transformă o schiță 2D în volum 3D) |
| `Shift + F` | *Fillet* (rotunjește muchiile pentru rezistență și ergonomie) |
| `D` | *Dimension* (setează cote exacte în schiță) |

---

## Echipe pe Onshape și `FTC-Parts-Library`

O funcționalitate inedită sunt echipele. Acestea permit realizarea unor colecții de documente la care orice membru are acces. Astfel, au apărut mai multe echipe publice, numite biblioteci, ce conțin fișiere utile și des folosite de echipe FTC.

Principala bibliotecă este `FTC-Parts-Library`, care conține produsele multor furnizori fundamentali în FTC (vezi [[Mecanică și Electronică/Furnizori principali|Furnizori principali]]), ușurându-vă munca. În loc să trebuiască să descărcați fiecare produs de pe site-ul furnizorului de fiecare dată când aveți nevoie de el, acesta se află la câteva clicuri distanță.

> [!info] Echipa CyberCraft Onshape
> Și echipa noastră are propria ei echipă pe Onshape, pentru a permite accesul tuturor membrilor la fișiere mai vechi, pentru a se familiariza cu munca noastră, dar și la fișierele curente, pentru a putea urmări procesul de lucru sau pentru a contribui la el.

---

## Generatoare de piese (FeatureScripts)

Onshape prezintă un sistem foarte bun de variabile și funcții (*FeatureScripts*), ce permit crearea unor unelte care *generează* piese în funcție de parametri dați de utilizator. Aceste unelte grăbesc foarte mult procesul de lucru și sunt esențiale la iterare.

FeatureScripts recomandate pentru FTC:
- **Belt & Pulley**: calculează distanța exactă între axe și generează fulii pentru [[Termeni/Transmisie pe curea|curele HTD / GT2]].
- **Spur Gear**: generează [[Termeni/Roți dințate|roți dințate]] parametrice (modul, număr de dinți, profil de ax).
- **Lighten**: creează automat decupaje triunghiulare/hexagonale (*pocketing*) în plăcile de aluminiu pentru reducerea greutății.
- **Laser Joint**: generează îmbinări de tip „tab & slot” pentru plăci tăiate CNC/laser.

---

## Export pentru fabricație

- **Pentru [[Proiectare 3D/Printarea 3D|printare 3D]]**: Click dreapta pe piesă → *Export* → Format **3MF** (sau STL), Units: **Millimeter**, Resolution: **Fine**.
- **Pentru CNC / Laser**: Click dreapta pe fața plană a plăcii → *Export as DXF/DWG* (pentru tăiere 2D) sau click dreapta pe piesă → *Export* → Format **STEP** (pentru prelucrare 3D).

> [!todo]- De completat de echipă
> - [ ] De adăugat o captură de ecran adnotată cu interfața Onshape (Feature Tree, tab-uri, `FTC-Parts-Library`).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/Onshape|Onshape]], [[Termeni/CAD|CAD]], [[Termeni/Printare 3D|Printare 3D]], [[Termeni/Roți dințate|Roți dințate]], [[Termeni/Transmisie pe curea|Transmisie pe curea]]
- Ghiduri conexe: [[Proiectare 3D/Ce este Proiectarea 3D|Ce este Proiectarea 3D?]], [[Proiectare 3D/Printarea 3D|Printarea 3D]], [[Mecanică și Electronică/Furnizori principali|Furnizori principali]], [[Resurse FTC]]
