---
title: "Despre FTC"
type: guide
category: general
status: published
publish: true
aliases:
  - "Ce este FTC"
  - "Despre FIRST Tech Challenge"
tags:
  - ghid
  - general
  - status/published
summary: "Prezentarea competiției FIRST Tech Challenge, structura unui meci, calendarul sezonului, principiile FIRST, jurizarea, premiile și comunitatea din România."
---

# Despre FTC

> [!info] Context rapid
> [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge (FTC)]] este competiția internațională de robotică în care elevii proiectează, construiesc și programează un robot, dar dezvoltă în același timp abilități de lucru în echipă, documentare tehnică și implicare în comunitate.

## Ce este FTC?

[[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]] este una dintre cele mai mari competiții de robotică din lume, cu mii de echipe din peste 80 de țări.

În fiecare an, în luna septembrie (la **Kickoff**), o nouă provocare este dezvăluită pe [pagina oficială FIRST Game & Season](https://www.firstinspires.org/robotics/ftc/game-and-season), iar elevii cu vârste cuprinse între 12 și 18 ani lucrează alături de mentori pentru a proiecta, construi și programa un robot care să rezolve sarcinile jocului.

Pe lângă competiție, participanții dezvoltă abilități STEAM (**S**cience, **T**echnology, **E**ngineering, **A**rts, **M**athematics), desfășoară activități în comunitate și aplică inovația în inginerie.

> [!note] Unofficial FTC Discord
> Recomandăm să intrați pe [serverul de Discord neoficial FTC](https://discord.gg/ftc).
> E locul perfect unde poți cere ajutor și poți să interacționezi cu persoane din alte echipe FTC.

---

## Structura unui meci FTC (2:30)

Meciurile FTC se joacă în format de **alianțe 2 vs. 2** (Alianța Roșie împotriva Alianței Albastre). Un meci durează **2 minute și 30 de secunde** de joc efectiv, împărțite astfel:

```mermaid
flowchart LR
    A["Autonomous (0:00–0:30)"] --> T["Tranziție (8s)"]
    T --> B["TeleOp (0:30–2:00)"]
    B --> C["Endgame (2:00–2:30)"]
```

- **Autonomous (30 secunde)**: Robotul rulează exclusiv pe baza codului pre-programat și a senzorilor (encodere, IMU, cameră/AprilTags). Driverii nu au voie să atingă controller-ele.
- **Perioada de tranziție (8 secunde)**: Pauză scurtă între Autonomous și TeleOp în care arbitrii punctează autonomia, iar driverii preiau controlul.
- **TeleOp (2 minute)**: Driverii (Driver 1, Driver 2, asistați de Coach și Human Player) controlează robotul manual cu ajutorul gamepad-urilor conectate la Driver Hub.
- **Endgame (ultimele 30 de secunde din TeleOp)**: Sarcini speciale cu punctaj ridicat (ex. parcare în zone dedicate, suspendare/agățare sau depuneri finale).

---

## Calendarul unui sezon FTC

Echipele din România participă mai întâi la cel puțin trei **League Meet**-uri (competiții organizate de alte echipe), apoi la **Regională**, având șansa de a se califica la **Națională**. Echipele de top de la Națională pot ajunge la **FIRST Championship**, etapa mondială.

```mermaid
flowchart LR
    K["Kickoff (Sept)"] --> P["Prototipare & Design (Sept–Nov)"]
    P --> L["League Meets (Nov–Ian)"]
    L --> R["Regională (Feb)"]
    R --> N["Națională (Mar)"]
    N --> W["FIRST Championship (Apr)"]
```

> [!tip] Cum arată o zi de competiție?
> O zi tipică de competiție include: **Inspecția robotului** (dimensiuni în cubul de 18×18×18 inch, greutate, hardware/software), **Interviul de jurizare**, **Meciurile de calificare**, **Selecția alianțelor** (echipele cel mai bine clasate își aleg partenerii) și **Playoffs** (meciurile eliminatorii) urmate de **Festivitatea de premiere**.

---

## Principiile FIRST

### More Than Robots

Dean Kamen a fondat FIRST pentru a celebra oamenii de știință și inginerii la fel ca pe sportivi, inspirând tinerii să viseze mare prin abilitățile lor în STEAM. Pentru el, FIRST nu e despre roboți, ci despre un sport în care fiecare copil poate excela.

### Coopertition

[[Termeni/Coopertition|Coopertition]]: echipele colaborează, chiar și în competiție, unde pot fi adversare. Reflectă spiritul de a concura oferind sprijin și oportunități celorlalți.

### Gracious Professionalism

[[Termeni/Gracious Professionalism|Gracious Professionalism]]: să ajuți alte echipe, să te bucuri de competiție și să te asiguri că toți au șanse egale, fără ca nimeni să fie lăsat în urmă.

Vezi și [valorile FIRST](https://www.firstinspires.org/robotics/fll/core-values)!

> [!note] FIRST Tech Challenge Romania
> **Nație Prin Educație** este partenerul **FIRST** în România din 2016, aducând programul **FIRST Tech Challenge** în țara noastră.

---

## Judging (Portofoliul, Interviurile și Premiile)

În FTC, pe lângă clasamentul de pe teren, există premii de jurizare acordate pe baza activității echipei pe parcursul întregului sezon (conform Secțiunii 6 din *Competition Manual*).

| Componentă de jurizare | Format | Ce evaluează jurații |
| --- | --- | --- |
| [[Termeni/Portofoliul Inginerului|Engineering Portfolio]] | Maxim **15 pagini** (+ copertă opțională) | Procesul de inginerie, iterațiile, codul, planul strategic, bugetul și activitățile de outreach |
| [[Portofoliu și Jurizare/Discursul de jurizare|Interviu de jurizare]] | **5 min** prezentare neîntreruptă + **~10 min** Q&A | Claritatea echipei, implicarea membrilor, cunoașterea robotului și a comunității |
| [[Portofoliu și Jurizare/Jurizarea de la stand|Pit Judging (la stand)]] | Vizite scurte pe parcursul zilei | Detalii tehnice direct pe robot, confirmarea datelor din portofoliu, spiritul de echipă |

### Principalele premii de jurizare

- **Inspire Award** — cel mai prestigios premiu FTC; recompensează echipa completă (robot competitiv, portofoliu excelent, impact în comunitate și model de *Gracious Professionalism*).
- **Think Award** — cel mai bun proces de proiectare inginerească documentat în [[Termeni/Portofoliul Inginerului|Engineering Portfolio]].
- **Connect Award** — conectarea echipei cu comunitatea locală și cu profesioniști din domeniul STEM/inginerie.
- **Reach Award** — extinderea accesului la STEM și FIRST către publicuri, elevi, echipe și voluntari noi (înlocuiește vechiul *Motivate Award*).
- **Sustain Award** — strategie solidă de sustenabilitate pe termen lung (plan strategic, buget, recrutare și transfer de cunoștințe).
- **Innovate Award** — soluții mecanice sau electrice originale, creative și fiabile pe robot.
- **Design Award** — design industrial funcțional și estetic, rezultat dintr-un proces clar de proiectare.
- **Control Award** — utilizarea avansată a senzorilor și a software-ului pentru autonomie și control (necesită secțiune dedicată în cele 15 pagini ale portofoliului).

Este foarte probabil ca la stand să nu fie mulți membri (în special cei de la tehnic vor fi la terenurile de practice ocupați cu robotul). De aceea este foarte important să fie la stand câteva persoane bine pregătite și de la tehnic, și de la non-tehnic.

Resurse utile pentru pregătirea jurizării:
- [Interview Question Bank](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/interview-question-bank.pdf) — întrebările oficiale pe care le pot pune jurații la interviu sau la stand.
- [Colecție de portofolii FTC (HiveMind)](https://portfolios.hivemindrobotics.net/ftc) — exemple reale de portofolii premiate.

---

## Outreach și impact în comunitate

> [!tip] Sfat
> **Reach** = numărul total de persoane care au aflat despre echipă printr-un anumit mediu sau eveniment; necesită o interacțiune reală sau o observare directă, nu doar apariția echipei în fundal.

Unul dintre scopurile unei echipe FTC e să atragă cât mai mulți oameni în FIRST și în domeniul STEAM. Sunt multe tipuri de activități și evenimente pe care o echipă le poate organiza în comunitatea locală sau FIRST.

Cele care contează cel mai mult și care asigură un premiu bun sunt cele care au **reach** și **impact măsurabil** (vezi secțiunea de [[Portofoliu și Jurizare/Portofoliu Non-Tehnic|Outreach din Portofoliul Non-Tehnic]]).

> [!example] Exemple
> _Workshop-uri online/fizice de mecanică, proiectare 3D, programare, design grafic pentru elevi/copii; organizarea unui League Meet; demonstrații ale robotului la diverse centre comerciale, piețe, locuri cu un public divers etc._

Organizarea de activități în colaborare cu instituții (școli, licee, universități, biblioteci, primării, [instituții publice](https://www.gov.ro/ro/institutii/institutii-publice)), asociații, cadre didactice, persoane din domeniul STEAM este foarte încurajată și contribuie la creșterea vizibilității echipei și programului FIRST.

> [!example] Exemple
> _Promovarea roboticii ca sport în colaborare cu o instituție/asociație; prezentarea echipei în fața unei universități/unor cadre didactice; prezentarea activității recente a echipei în fața unui sponsor; ajutor pentru o bibliotecă/un spital; colaborarea cu ingineri; conferință cu specialiști în domenii etc._

---

## Comunitatea din România

Nivelul de competiție din țara noastră se ridică exponențial de la an la an.

- În sezonul **CENTERSTAGE**, campioana mondială a fost o echipă din România, [AiCitizens](https://ftcscout.org/teams/19066), iar în sezonul **FREIGHT FRENZY**, tot o echipă din România a fost campioană mondială, [Delta Force](https://ftcscout.org/teams/17713).
- România se numără constant printre primele țări din lume ca număr de echipe FTC, alături de SUA, China și Canada.

Prin urmare, în fiecare sezon trebuie să evoluăm și noi, nu doar pentru a ține pasul, ci și pentru a concura la un nivel înalt.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]], [[Termeni/Coopertition|Coopertition]], [[Termeni/Gracious Professionalism|Gracious Professionalism]], [[Termeni/Outreach|Outreach]], [[Termeni/Portofoliul Inginerului|Portofoliul Inginerului]]
- Ghiduri conexe: [[Mentalitate de succes]], [[Organizarea echipei]], [[Portofoliu și Jurizare/Despre Engineering Portfolio|Despre Engineering Portfolio]], [[Portofoliu și Jurizare/Sfaturi generale de jurizare|Sfaturi generale de jurizare]]
