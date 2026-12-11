---
title: "Acasă"
type: hub
category: general
status: published
publish: true
aliases:
  - "CyberCraft Wiki"
  - "CyberCraft Docs"
  - "Index"
  - "Home"
tags:
  - hub
  - general
  - status/published
summary: "Pagina principală a wiki-ului echipei CyberCraft (Colegiul Tehnic „Edmond Nicolau” Focșani) cu acces rapid la ghiduri, glosarul de termeni, hărți vizuale și traseul de onboarding."
---

%% TODO: Adaugă logoul oficial CyberCraft în Attachments/logos/ (ex. cybercraft_logo.webp) și integrează-l aici. %%

# Bine ai venit pe CyberCraft Wiki!

### Ghidul _aproape complet_ pentru toți cei care își doresc să facă parte din echipa de robotică CyberCraft.

Explorează toate secțiunile fiindcă fiecare este importantă pentru înțelegerea întregului proces.
Acest wiki funcționează **nu doar ca un ghid**, ci și ca **o documentație interconectată** pentru principalele lucruri pe care le vom face în [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]].

> [!info] Cine suntem?
> **CyberCraft** (`#[NUMĂR]` — *de completat cu numărul oficial FTC*) este echipa de robotică [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge (FTC)]] a **Colegiului Tehnic „Edmond Nicolau” din Focșani, Vrancea** — **Mecatronică · Inginerie · Inovație**.
> Proiectăm, construim și programăm de la zero un robot pe platformă [[Termeni/Control Hub|REV Control Hub]] (sezonul `2026–2027`), ne documentăm munca în [[Termeni/Portofoliul Inginerului|caietul de inginerie]] și ducem educația STEM mai departe către colegii mai mici din Vrancea.
> Ne poți contacta la `contact@cybercraft.ro` *(provizoriu)* și pe platformele echipei (vezi [[Organizarea echipei#Online|Mediul de lucru]]).

---

## Începe de aici (Prima zi în echipă)

Dacă ești recrut nou (clasa a IX-a sau prima ta zi în FTC), urmează traseul de mai jos pentru a înțelege rapid cum funcționează competiția și unde te potrivești cel mai bine:

```mermaid
flowchart LR
    A["Ziua 1: Despre FTC"] --> B["Mentalitate & Organizare"]
    B --> C["Proiectare 3D"]
    B --> D["Mecanică & Electronică"]
    B --> E["Programare"]
    B --> F["Portofoliu & Jurizare"]
    C & D & E & F --> G["Primul sezon"]
```

1. Citește [[Despre FTC]] pentru a înțelege regulile de bază ale competiției, structura unui meci și comunitatea.
2. Parcurge [[Mentalitate de succes]] pentru a vedea cum gândim, iterăm și testăm un robot.
3. Vezi [[Organizarea echipei]] pentru roluri, departamente și accesul pe platformele online.
4. Alege departamentul care ți se potrivește folosind tabelul de mai jos!

### Cum alegi departamentul?

| Ce îți place să faci | Departamentul potrivit | De unde începi |
| --- | --- | --- |
| Să desenezi 3D, să rezolvi puzzle-uri spațiale, să printezi 3D | **Proiectare 3D (CAD)** | [[Proiectare 3D/Ce este Proiectarea 3D|Ce este Proiectarea 3D?]] |
| Să construiești cu mâinile, să folosești unelte, să asamblezi și să cablezi | **Mecanică și Electronică** | [[Mecanică și Electronică/Hardware și unelte|Hardware și unelte]] |
| Să scrii cod, să lucrezi cu senzori, algoritmi și automatizări | **Programare** | [[Programare/Java|Java]] & [[Programare/Android Studio|Android Studio]] |
| Să scrii, să faci design grafic, poze, prezentări sau să vorbești în public | **Portofoliu, PR & Jurizare** | [[Portofoliu și Jurizare/Despre Engineering Portfolio|Despre Engineering Portfolio]] |

---

> [!info]- Despre acest Vault
> **CyberCraft Wiki** este organizat în stil wiki pentru navigare prin **Graph View**, legături directe către [[Glosar Termeni.base|glosarul de termeni tehnici]] și filtre dinamice în Obsidian Bases:
> - **Index complet**: [[Vault Index.base]] — toate ghidurile, categoriile și paginile publicate
> - **Glosar de termeni**: [[Glosar Termeni.base]] — cele 36 de fișe rapide din `Termeni/`
> - **Ciorne în lucru**: [[Ciorne.base]] — pagini nepublicate (`status: draft`, `publish: false`)
> - **Hartă vizuală**: [[Harta Wiki CyberCraft.canvas]] — panorama conexiunilor dintre domenii
> - **Pregătit pentru Obsidian Publish**: fiecare notă folosește proprietățile `status` și `publish` astfel încât doar conținutul finalizat (`publish: true`) să fie publicat.

---

## Domenii principale

> [!info] FIRST Tech Challenge
> Descoperă o comunitate mare de pasionați de robotică, valorile FIRST și structura echipei noastre.
> - [[Despre FTC|Ce este FTC?]]
> - [[Mentalitate de succes]]
> - [[Organizarea echipei]]

> [!abstract] Proiectare 3D (CAD)
> Învață cum să modelezi robotul în [[Termeni/CAD|CAD]] înainte de a-l construi și cum să pregătești piese pentru [[Termeni/Printare 3D|printare 3D]].
> - [[Proiectare 3D/Ce este Proiectarea 3D|Ce este Proiectarea 3D?]]
> - [[Proiectare 3D/Ghid Onshape|Ghid Onshape]]
> - [[Proiectare 3D/Printarea 3D|Printarea 3D]]

> [!tip] Mecanică și Electronică
> Construiește un robot fiabil, gata să facă față oricărei provocări.
> - [[Mecanică și Electronică/Furnizori principali|Furnizori principali]]
> - [[Mecanică și Electronică/Hardware și unelte|Hardware și unelte]]
> - [[Mecanică și Electronică/Componente mecanice|Componente mecanice]]
> - [[Mecanică și Electronică/Componente electronice|Componente electronice]]
> - [[Mecanică și Electronică/Mecanisme des întâlnite|Mecanisme des întâlnite]]
> - [[Mecanică și Electronică/Cum se concepe un robot|Cum se concepe un robot]]
> - [[Mecanică și Electronică/Robot ușor de condus|Robot ușor de condus]]
> - [[Mecanică și Electronică/Cablare|Cablare]]

> [!example] Programare
> Scrie codul în [[Termeni/Java și OOP|Java]] care va da viață robotului și învață mediul de dezvoltare FTC.
> - [[Programare/Java|Java]]
> - [[Programare/Android Studio|Android Studio]]
> - [[Programare/Git și GitHub|Git și GitHub]]
> - [[Programare/Java în FTC|Java în FTC]]
> - [[Programare/Cum ajunge codul în robot|Cum ajunge codul în robot]]
> - [[Programare/Teoria controlului|Teoria controlului]]
> - [[Programare/SimplicityFTC|SimplicityFTC]]
> - [[Programare/Alte resurse de programare|Alte resurse de programare]]

> [!note] Portofoliul Inginerului
> Prezintă concis robotul, planurile echipei și activitățile de [[Termeni/Outreach|outreach]] ale echipei dintr-un sezon.
> - [[Portofoliu și Jurizare/Despre Engineering Portfolio|Despre Engineering Portfolio]]
> - [[Portofoliu și Jurizare/Portofoliu Non-Tehnic|Portofoliu Non-Tehnic]]
> - [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliu Tehnic]]

> [!success] Procesul de Jurizare
> Află ce caută juriul și cum să îți pui în valoare munca în interviu și la stand.
> - [[Portofoliu și Jurizare/Sfaturi generale de jurizare|Sfaturi generale de jurizare]]
> - [[Portofoliu și Jurizare/Discursul de jurizare|Discursul de jurizare]]
> - [[Portofoliu și Jurizare/Jurizarea de la stand|Jurizarea de la stand]]

> [!question] Resurse
> Aici găsești principalele resurse externe și unelte care te vor ajuta în FTC.
> - [[Resurse FTC|Resurse FTC]]

> [!note]- Ciorne în lucru și pagini de revizuit
> Paginile aflate încă în revizuire internă (`status: draft`, `publish: false`) sunt centralizate în [[Ciorne.base|Ciorne în lucru]].

---

## Navigarea în Wiki (Bases & Canvas)

- [[Vault Index.base|Vault Index]] — Tabel și carduri cu toate notele din wiki
- [[Glosar Termeni.base|Glosar Termeni]] — Dicționarul cu 36 de concepte cheie (`Termeni/`)
- [[Ciorne.base|Ciorne în lucru]] — Evidența ghidurilor aflate în redactare
- [[Harta Wiki CyberCraft.canvas|Harta Wiki CyberCraft]] — Harta vizuală a întregului ecosistem de cunoștințe

> [!tip]- Cum extinzi acest Wiki (Unelte locale Obsidian)
> Această secțiune este destinată editorilor care lucrează local în Obsidian. Folderul `_Templates/` are proprietatea `publish: false` și este exclus automat din Obsidian Publish:
> - [[_Templates/Notă Ghid|Șablon Notă Ghid]] — pentru un ghid nou publicabil (`status: published`, `publish: true`)
> - [[_Templates/Termen Tehnic|Șablon Termen Tehnic]] — pentru o fișă nouă de concept în `Termeni/`
> - [[_Templates/Ciornă Ghid|Șablon Ciornă Ghid]] — pentru articole aflate în lucru (`status: draft`, `publish: false`)

## Termeni cheie și legături

- [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge (FTC)]] · [[Termeni/Gracious Professionalism|Gracious Professionalism]] · [[Termeni/Principiul KISS|Principiul KISS]]
- [[Termeni/CAD|CAD]] · [[Termeni/Onshape|Onshape]] · [[Termeni/Printare 3D|Printare 3D]]
- [[Termeni/Control Hub|Control Hub]] · [[Termeni/Java și OOP|Java și OOP]] · [[Termeni/Portofoliul Inginerului|Portofoliul Inginerului]]
