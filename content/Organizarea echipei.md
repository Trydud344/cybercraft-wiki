---
title: "Organizarea echipei"
type: guide
category: general
status: published
publish: true
aliases:
  - "Structura echipei"
  - "Mediul de lucru"
tags:
  - ghid
  - general
  - status/published
summary: "Organigrama echipei CyberCraft (Colegiul Tehnic „Edmond Nicolau” Focșani) pe roluri și departamente, responsabilitățile fiecărui rol, spațiile fizice de lucru și platformele online folosite."
---

# Organizarea echipei

> [!info] Context rapid
> **CyberCraft** (Colegiul Tehnic „Edmond Nicolau”, Focșani · Vrancea) funcționează ca un mic startup de mecatronică: avem departamente tehnice și non-tehnice, roluri clare, mentori coordonatori și un mediu de lucru mixt (fizic și online).

## Cadru organizațional

```mermaid
flowchart TD
    MNT(["Mentor (Profesor coordonator)"]) -.->|"ghidează"| CAP(["Căpitan"])
    CAP --> TEH(["Departamente Tehnice"])
    CAP --> NT(["Departamente Non-Tehnice"])

    TEH --> MEC["Mecanică"]
    TEH --> CAD["Design CAD"]
    TEH --> ELE["Electronică"]
    TEH --> PRG["Programare"]
    TEH --> DT["Driving Team"]

    NT --> OUT["Outreach (PR, Social Media & Sponsori)"]
    NT --> CAI["Caiet de inginerie & Portofoliu"]

    R{{"Recrut"}} -.->|"evoluează în"| M["Membru"]
    R -.->|"sau"| V["Voluntar"]
```

### Roluri și responsabilități

| Rol / Departament | Responsabilități principale |
| --- | --- |
| **Mentor** | Profesor coordonator din cadrul Colegiului Tehnic „Edmond Nicolau” care ghidează echipa tehnic și organizațional. |
| **Căpitan** | Coordonează echipa, strategia de joc, calendarul sezonului, comunicarea cu mentorii/sponsorii și legătura dintre tehnic și non-tehnic. |
| **Mecanică** | Construiește șasiul (ex. tracțiune [[Termeni/Roți Mecanum|mecanum]]) și mecanismele robotului (intake, lift și braț). |
| **Design CAD** | Modelează piesele și asamblarea completă a robotului în 3D folosind [[Termeni/Onshape|Onshape]]. |
| **Electronică** | Se ocupă de cablaje, senzori, baterii și integrarea cu [[Termeni/Control Hub|REV Control Hub]]. |
| **Programare** | Scrie codul `TeleOp` și autonom ([[Termeni/Java și OOP|Java]], [[Termeni/Odometrie|odometrie]] și cameră pentru primele 30 de secunde). |
| **Outreach** | Gestionează social media (Instagram, TikTok, YouTube, Facebook), relația cu sponsorii (pachete *Aur*, *Argint*, *Prieten*) și evenimentele STEM din Focșani și Vrancea. |
| **Caiet de inginerie** | Documentează tot ce construim în *Engineering Notebook* și sintetizează [[Termeni/Portofoliul Inginerului|Engineering Portfolio]]. |
| **Driving Team** | Echipa de teren din timpul meciurilor: **Driver 1** (șasiu), **Driver 2** (mecanisme), **Coach** (strategie și timp) și **Human Player** (elemente de joc din zona dedicată). |
| **Recrut / Voluntar** | Membru nou aflat în perioada de învățare (parcurge ghidurile din wiki și participă la sarcini ghidate) sau voluntar care sprijină punctual evenimentele echipei. |

---

## Mediul de lucru

```mermaid
flowchart TB
    Mediu["Mediul de lucru CyberCraft"] --> Fizic["Fizic"]
    Mediu --> Online["Online"]
    Fizic --> Laborator["Atelier / Laborator"]
    Fizic --> Sala["Sală (teren FTC)"]
    Online --> WhatsApp["WhatsApp"]
    Online --> Meet["Google Meet"]
    Online --> Discord["Discord"]
    Online --> GitHub["GitHub"]
    Online --> Drive["Google Drive"]
    Online --> Onshape["Onshape"]
    Online --> Wiki["Obsidian / CyberCraft Wiki"]
```

### Fizic

Activitatea fizică a echipei se desfășoară în cadrul **Colegiului Tehnic „Edmond Nicolau” din Focșani**, în două zone principale:
- **Laborator (Atelier)**: locul unde proiectăm, printăm 3D, asamblăm robotul, cablăm și depozităm piesele și uneltele.
- **Sală (Terenul FTC)**: spațiul unde este montat terenul oficial al sezonului; aici testăm autonomia, facem iterări pe teren și organizăm antrenamentele driverilor.

> [!warning] Reguli de siguranță și ordine în spațiul fizic
> - Poartă **ochelari de protecție** ori de câte ori folosești bormașina, polizorul, Dremel-ul sau tai piese.
> - Pune **fiecare unealtă și cutie de șuruburi la loc** la finalul sesiunii.
> - Păstrează **terenul curat** (fără șuruburi, șpan sau resturi pe dale, deoarece pot deteriora roțile și encoderele).

### Online

| Platformă | Descriere |
| --- | --- |
| 💬 **WhatsApp** | Canalul principal de comunicare. Aici se postează anunțuri și stabilim cele mai importante detalii. |
| 📹 **Google Meet** | Cele mai multe ședințe online aici se desfășoară. |
| 📁 **Google Drive** | În Drive-ul echipei se află materiale pentru PR, documente și poze organizate pe ani. Accesul se acordă pe bază de rol. |
| 💻 **GitHub** | Realizăm diverse proiecte, cum ar fi acest ghid sau codul robotului! |
| 🎮 **Discord** | Platforma unde (foarte des) au loc sesiuni de lucru împreună. Aici nu se organizează ședințe oficiale. |
| 📐 **Onshape** | Platforma cloud de [[Termeni/CAD|proiectare 3D]] în care modelăm robotul colaborativ (vezi [[Proiectare 3D/Ghid Onshape|Ghid Onshape]]). |
| 📚 **Obsidian / CyberCraft Wiki** | Baza noastră de cunoștințe internă (acest wiki) pentru onboarding și documentație. |
| ✉️ **Contact & Social Media** | Email echipă: `contact@cybercraft.ro` *(provizoriu)*; canale de comunicare publică: Instagram, TikTok, YouTube și Facebook. |

> [!tip] Onboarding digital pentru recruți
> În prima săptămână, cere coordonatorului tău acces pe **grupurile de WhatsApp**, pe **serverul de Discord**, în organizația **GitHub** (dacă mergi pe Programare) și în echipa **Onshape Education** (dacă mergi pe Proiectare 3D / Mecanică).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]], [[Termeni/Outreach|Outreach]], [[Termeni/CAD|Proiectare 3D (CAD)]], [[Termeni/Onshape|Onshape]]
- Ghiduri pe departamente: [[Proiectare 3D/Ce este Proiectarea 3D|Proiectare 3D]], [[Mecanică și Electronică/Furnizori principali|Mecanică și Electronică]], [[Programare/Java|Programare]], [[Portofoliu și Jurizare/Portofoliu Non-Tehnic|Portofoliu Non-Tehnic]], [[Mentalitate de succes#Antrenamentul driverilor|Antrenamentul driverilor]]
