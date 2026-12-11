---
title: "Partea tehnică a Portofoliului Inginerului"
type: guide
category: portofoliu
status: published
publish: true
aliases:
  - "Portofoliu Tehnic"
tags:
  - ghid
  - portofoliu
  - status/published
summary: "Structurarea secțiunilor tehnice ale portofoliului: strategie de joc, ciclul iterațiilor, calcule și matrice de decizie, programare/Control Award și capturi CAD."
---

# Partea tehnică a Portofoliului Inginerului

> [!info] Context rapid
> Secțiunea tehnică a [[Termeni/Portofoliul Inginerului|Engineering Portfolio]] nu este un „catalog de piese”, ci povestea **procesului de inginerie**: de ce am ales fiecare design, ce a eșuat, ce am măsurat și cum am îmbunătățit robotul.

## 1. Strategia de joc și cerințele de design

Înainte de a prezenta mecanismele, dedică 1–2 pagini analizei jocului din sezonul curent:
- Analiza punctajului din *Competition Manual* și calculul **cycle time**-ului țintă.
- Lista de **cerințe de design** (*Design Requirements*) — ex. gabarit, viteză de deplasare, timp maxim de colectare, stabilitate la apărare.
- O **Matrice de decizie (*Decision Matrix*)** care arată juraților cum ați ales obiectiv arhitectura robotului:

| Criteriu (Pondere) | Gheară simplă | Intake activ cu role |
| --- | :---: | :---: |
| Viteză ciclu (×2) | 3 (6) | 5 (10) |
| Fiabilitate (×2) | 4 (8) | 5 (10) |
| Simplitate (×1) | 4 (4) | 4 (4) |
| **Scor total** | **18** | **24 (Ales)** |

---

## 2. Structura paginii unui mecanism (Iterații & Calcule)

În general, echipele își împart robotul în 3–4 subsisteme (ex. Șasiu, Intake, Lift, Outtake), dedicând fiecăruia o pagină sau jumătate de pagină care urmează ciclul complet al unei iterații:

```mermaid
flowchart LR
    P["Problemă"] --> I["Ipoteză"]
    I --> PR["Prototip"]
    PR --> T["Testare (date)"]
    T --> R["Rezultat"]
    R --> M["Modificare (Iterația următoare)"]
```

### Checklist pentru pagina unui mecanism
- [ ] **Cerința / necesitatea** mecanismului în strategia de joc.
- [ ] **Cum funcționează** (explicație scurtă + randare [[Termeni/CAD|CAD]] / poză reală adnotată).
- [ ] **Iterațiile** (`V1 → V2 → V3`): ce problemă concretă a apărut la testare și ce modificare am făcut (vezi [[Mentalitate de succes#Iterațiile|Iterațiile]]).
- [ ] **Calcule și date de testare**: rapoarte de transmisie, cuplu/viteză, **rată de succes măsurată** (ex. „18/20 colectări reușite în V2 vs. 11/20 în V1”) sau timp de ciclu.
- [ ] **Senzorii asociați** ([[Termeni/Encoder|encodere]], limit switch, senzor distanță).

> [!tip] Sfat practic CyberCraft
> Obișnuiți-vă să faceți **poze și notițe la orice prototip**! Chiar și o piesă ruptă sau un prototip din carton sunt dovezi excelente ale procesului de inginerie pentru *Think Award*.

---

## 3. Programare și Control (Esential pentru *Control* & *Think Award*)

Rezervă 2–3 pagini pentru software și automatizări:
- **Arhitectura software**: subsisteme, mașini de stări (FSM), bucle rapide (*loop-time*).
- **Control în buclă închisă**: [[Termeni/Teoria Controlului și PID|PIDF]] cu feedforward pe lift/braț, grafice de răspuns din *FTC Dashboard*.
- **Autonomie și localizare**: [[Termeni/Odometrie|odometrie]] ([[Termeni/Encoder|encodere]] / Pinpoint / OTOS + [[Termeni/IMU|IMU]]), traiectorii (*Pedro Pathing* / *Road Runner*) și [[Termeni/Computer Vision și AprilTag|Computer Vision / AprilTags]].
- **Automatizări TeleOp**: condus *field-centric*, macro-uri pe un singur buton, feedback vizual (LED-uri) pentru driveri.

> [!todo]- De completat de echipă
> - [ ] De adăugat o captură adnotată a unei pagini reale de portofoliu tehnic CyberCraft (indicând unde intră CAD-ul, calculul și iterația).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/Portofoliul Inginerului|Portofoliul Inginerului]], [[Termeni/CAD|CAD]], [[Termeni/Onshape|Onshape]], [[Termeni/Encoder|Encoder]], [[Termeni/IMU|IMU]], [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]]
- Ghiduri conexe: [[Portofoliu și Jurizare/Despre Engineering Portfolio|Despre Engineering Portfolio]], [[Portofoliu și Jurizare/Portofoliu Non-Tehnic|Portofoliu Non-Tehnic]], [[Proiectare 3D/Ce este Proiectarea 3D|Proiectare 3D]], [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Mentalitate de succes]]
