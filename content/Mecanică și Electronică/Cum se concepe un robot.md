---
title: "Cum se concepe un robot?"
type: guide
category: mecanică
status: draft
publish: false
aliases:
  - "Conceperea robotului"
tags:
  - ghid
  - mecanică
  - status/draft
cssclasses:
  - draft-note
summary: "Procesul complet de concepere a unui robot FTC: analiza jocului la Kickoff, minimizarea gradelor de libertate (DoF), matricea de decizie, prototipare rapidă și compromisuri."
---

# Cum se concepe un robot?

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei înainte de publicare.

> [!info] Context rapid
> Un robot câștigător nu este cel cu cele mai multe mecanisme, ci cel proiectat **intenționat** pentru strategia jocului: simplu, rapid pe ciclu și ușor de condus.

## Ciclul de concepere a robotului

```mermaid
flowchart TD
    A["1. Kickoff & Analiza Regulilor"] --> B["2. Strategie & Cycle Time"]
    B --> C["3. Prototipare rapidă"]
    C --> D["4. Matrice de decizie"]
    D --> E["5. CAD & Verificare DoF"]
    E --> F["6. Construcție, Testare & Iterație"]
    F -->|"Feedback de pe teren"| C
```

---

## Pasul 1: Analiza jocului la Kickoff

În primele zile după **Kickoff**, întreaga echipă citește atent *Competition Manual*:
1. **Identifică sursele de puncte cu cel mai bun ROI** (puncte câștigate raportat la complexitatea mecanică și timp).
2. **Analizează gabaritul și apărarea**: merită un robot mai mic (ex. 14–16 inch) ca să se strecoare ușor pe lângă adversari, sau jocul implică multă apărare și avem nevoie de un șasiu robust și greu de împins?
3. **Descompune un ciclu de punctare ([[Termeni/Cycle Time|Cycle Time]])**:

```mermaid
flowchart LR
    I["Intake (colectare)"] --> T["Transfer / Poziționare"]
    T --> D["Deplasare pe teren"]
    D --> O["Aliniere & Outtake (punctare)"]
```

Într-un meci de 2:00 TeleOp, reducerea unui ciclu de la 10 secunde la 6 secunde poate însemna **8 cicluri în plus** pe meci — adesea mult mai valoros decât un mecanism complex care punctează rar.

---

## Pasul 2: Minimizarea gradelor de libertate (DoF)

Un **[[Termeni/Grad de libertate (DoF)|grad de libertate]] (*Degree of Freedom — DoF*)** este o mișcare independentă a robotului (ex. o glisieră = 1 DoF, un braț rotativ = 1 DoF, o încheietură = 1 DoF, o gheară = 1 DoF).

**Regula de aur**: listează toate gradele de libertate necesare pentru a puncta, apoi încearcă să le **elimini pe rând**!
- Poți înlocui o încheietură cu un unghi fix? Ai eliminat un servo, cabluri, greutate și o potențială greșeală a driverului.
- Poți folosi un mecanism *pass-through* (fără transfer intern) în loc de două mecanisme separate? Ai eliminat o etapă întreagă din ciclu.

> [!tip] Legătura cu [[Termeni/Principiul KISS|Principiul KISS]]
> Fiecare DoF în plus adaugă greutate, consum de curent (risc de [[Termeni/Brownout|brownout]]), complexitate în cod și timp pierdut la reparații.

---

## Pasul 3: Prototipare rapidă înainte de CAD

Înainte de a petrece 30 de ore modelând în [[Termeni/CAD|CAD]], construiește prototipuri rapide (din carton, lemn, profile goBILDA și elastice) pentru a testa geometria reală cu elementele de joc oficiale. În 2 ore de prototipare fizică afli detalii despre frecare și aliniere pe care niciun CAD nu le arată.

---

## Pasul 4: Compromisuri și Matricea de decizie

În FTC, **totul este un compromis**: viteză vs. cuplu, greutate vs. rigiditate, precizie vs. timp de execuție. Pentru a alege obiectiv între două idei, evaluăm fiecare opțiune pe **6 parametri cheie** (note de la 1 la 5):

| Parametru | Opțiunea A: Gheară simplă (2 DoF) | Opțiunea B: Intake activ cu role (1 DoF) |
| --- | --- | --- |
| **Fiabilitate** | 4 | 5 |
| **Viteză (Cycle Time)** | 3 | 5 |
| **Greutate** | 5 | 4 |
| **Consum de curent** | 5 | 3 |
| **Simplitate (inversul complexității)** | 4 | 4 |
| **Toleranță la eroarea driverului** | 2 (necesită aliniere precisă) | 5 (*touch-it, own-it*) |
| **Total** | **23 / 30** | **26 / 30** |

În exemplul de mai sus, chiar dacă intake-ul activ consumă mai mult curent și e ușor mai greu, câștigă detașat la viteză și ușurința de condus pe teren.

---

## Pasul 5: CAD, Construcție și Iterație

Odată ce conceptul este validat prin prototip și matrice de decizie, îl modelăm complet în [[Proiectare 3D/Ghid Onshape|Onshape]], verificăm cubul de 18×18×18 inch, construim prima versiune cât mai devreme și alocăm timp real pentru **iterații și antrenamentul driverilor** (vezi [[Mentalitate de succes]]).

---

## Resurse recomandate

- [Workshop de design și strategie — 12993 RoboKings Aurum (YouTube)](https://www.youtube.com/watch?v=qIUIWsuzY8Q&t=250s) — explicație excelentă despre conceperea unui robot competitiv în FTC.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Principiul KISS|Principiul KISS]], [[Termeni/Brownout|Brownout]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]], [[Termeni/CAD|CAD]]
- **Ghiduri înrudite**: [[Mentalitate de succes|Mentalitate de succes]], [[Mecanică și Electronică/Mecanisme des întâlnite|Mecanisme des întâlnite]], [[Mecanică și Electronică/Robot ușor de condus|Robot ușor de condus]], [[Proiectare 3D/Ce este Proiectarea 3D|Ce este Proiectarea 3D]]
