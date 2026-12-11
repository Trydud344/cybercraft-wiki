---
title: "Furnizori principali"
type: guide
category: mecanică
status: published
publish: true
aliases:
  - "Furnizori FTC"
tags:
  - ghid
  - mecanică
  - status/published
summary: "Lista principalilor furnizori și distribuitori (RO/UE și SUA/China) pentru componente mecanice, electronice, glisiere, curele și elemente de fixare în FTC."
---

# Furnizori principali

> [!info] Context rapid
> Alegerea furnizorului potrivit în România ține atât de **calitatea pieselor**, cât și de **timpul de livrare și taxele vamale**. Planificarea comenzilor din timp poate salva săptămâni întregi de sezon.

## De unde comand?

```mermaid
flowchart LR
    P["Ce am nevoie?"] --> E["Electronică & Control"]
    P --> S["Structură & Motoare"]
    P --> G["Glisiere & Curele"]
    P --> H["Șuruburi, Rulmenți & Unelte"]

    E -->|"RO/UE rapid"| PL1["Plex Robotics / Up-Robotics"]
    E -->|"Direct SUA"| REV["REV Robotics"]
    S -->|"Direct SUA"| GOB["goBILDA"]
    S -->|"RO/UE rapid"| PL2["Up-Robotics / Plex Robotics"]
    G --> MIS["Misumi RO & Powerbelt"]
    H --> ALI["AliExpress / Magazine locale (Dedeman, Hornbach)"]
```

---

## Tabelul furnizorilor principali

| Furnizor | Ce cumpărăm concret | Regiune / Livrare | Note practice |
| --- | --- | --- | --- |
| [goBILDA](https://www.gobilda.com/) | Structură metrică, motoare Yellow Jacket, roți Mecanum, axe REX, rulmenți | SUA (2–4 săpt. + TVA/vamă) | Standardul principal pentru structură și motoare în FTC |
| [REV Robotics](https://www.revrobotics.com/) | [[Mecanică și Electronică/Componente electronice#Sistemul de control|Sistemul de control]] ([[Termeni/Control Hub|Control Hub]], Expansion Hub, Servo Hub, senzori) | SUA (2–4 săpt. + TVA/vamă) | Sursa oficială pentru electronica legală FTC |
| [Up-Robotics](https://up-robotics.com/store/) | Reseller local FTC (piese goBILDA, REV, baterii, accesorii) | **România / UE** (2–5 zile, fără vamă) | Ideal pentru comenzi urgente în timpul sezonului |
| [Plex Robotics](https://plexrobotics.com/en) | Reseller din România ([[Termeni/Servomotor|servo-uri]] Plex Torque, componente FTC) | **România / UE** (2–5 zile, fără vamă) | Livrare rapidă, fără proceduri vamale |
| [AndyMark](https://www.andymark.com/) | Terenul oficial de joc, elemente de joc, *gray grippy tread* | SUA (2–5 săpt. + TVA/vamă) | Furnizorul oficial al terenului FTC |
| [Axon Robotics](https://axon-robotics.com/en-ro) | [[Termeni/Servomotor|Servomotoare]] de mare putere (Axon Max / Mini) și programator | Internațional / UE (1–3 săpt.) | Printre cele mai puternice servo-uri legale din FTC |
| [Misumi RO](https://ro.misumi-ec.com/) | [[Termeni/Glisieră și Mișcare Liniară|Glisiere liniare]] (seria SAR2XX), rulmenți și componente industriale | **România / UE** (1–2 săpt.) | Necesită cont de firmă/asociație; calitate industrială |
| [Powerbelt](https://powerbelt.ro/ro) | [[Termeni/Transmisie pe curea|Curele de transmisie]] (HTD, GT2) și fulii | **România** (2–5 zile) | Livrare rapidă în țară pentru curele la dimensiune |
| [AliExpress](https://www.aliexpress.com/) | Hardware ieftin ([[Termeni/Rulment|rulmenți]], [[Termeni/Piuliță Nylock și Elemente de Fixare|șuruburi]], conectori JST/XT30, inserții filetate) | China (2–6 săpt.) | Excelent pentru stocuri mari comandate din timp |
| **Magazine locale** (Dedeman, Hornbach, furnizori filament RO) | Profile aluminiu, unelte de atelier, șuruburi uzuale, filament PLA/PETG/TPU | **România** (pe loc / 1–2 zile) | Perfecte pentru prototipare rapidă și consumabile |

> [!tip] Sfat practic CyberCraft
> **Grupează comenzile din SUA** (goBILDA, REV, AndyMark) ca să împarți costul mare de transport și taxele de vămuire. Pentru piesele critice (motoare, servo-uri, curele, glisiere), comandă întotdeauna **piese de rezervă** înainte de Regională!

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]], [[Termeni/Servomotor|Servomotor]], [[Termeni/Glisieră și Mișcare Liniară|Glisieră și Mișcare Liniară]], [[Termeni/Transmisie pe curea|Transmisie pe curea]], [[Termeni/Control Hub|Control Hub]], [[Termeni/Rulment|Rulment]], [[Termeni/Piuliță Nylock și Elemente de Fixare|Piuliță Nylock și Elemente de Fixare]]
- **Ghiduri înrudite**: [[Mecanică și Electronică/Hardware și unelte|Hardware și unelte]], [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Resurse FTC|Resurse FTC]]
