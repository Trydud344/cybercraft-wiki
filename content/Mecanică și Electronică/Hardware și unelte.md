---
title: "Hardware și unelte"
type: guide
category: mecanică
status: published
publish: true
aliases:
  - "Hardware și elemente de fixare"
tags:
  - ghid
  - mecanică
  - status/published
summary: "Ghid practic despre șuruburi, filete metrice, piulițe Nylock, Loctite, șaibe, distanțiere, uneltele din atelier și trusa de competiție (Pit Tool Kit)."
---

# Hardware și unelte

> [!info] Context rapid
> Un robot solid începe cu alegerea corectă a șuruburilor, piulițelor și uneltelor. Folosirea cheilor nepotrivite sau lipsa [[Termeni/Piuliță Nylock și Elemente de Fixare|piulițelor Nylock]] duce la șuruburi desprinse în mijlocul meciului.

## Hardware

Din punctul de vedere al componentelor hardware, vorbim în principal de [[Termeni/Piuliță Nylock și Elemente de Fixare|elemente de fixare]], cum ar fi:

### Șuruburi

Există mai multe tipuri de șuruburi, diferențiate după următoarele trăsături:

#### Tipul capului (amprenta)

Diversitatea capurilor de șurub este foarte mare, însă principalele cu care vom lucra sunt:

| Cap minus | Cap plus/cruce/phillips |
| :---: | :---: |
| ![[Attachments/assembly/flat-screw.png\|240]] | ![[Attachments/assembly/phillips-screw.png\|240]] |

| Cap hexagonal (Imbus) | Cap Torx |
| :---: | :---: |
| ![[Attachments/assembly/hex-screw.png\|240]] | ![[Attachments/assembly/torx-screw.png\|240]] |

> [!tip] Sfat practic CyberCraft
> În etapa de [[Proiectare 3D/Ce este Proiectarea 3D|proiectare a robotului]], este recomandat să folosiți cel mai mare șurub care încape într-un anumit loc (de obicei **M4** pe structură), pentru a ușura procesul de asamblare și a evita rotunjirea capetelor.

#### Forma capului

Forma capului unui șurub este una dintre cele mai importante proprietăți. În [[Termeni/FIRST Tech Challenge|FTC]], toleranțele sunt mici, așadar nu sunt mereu interschimbabile:

| Cap cilindric (*Socket Head*) | Cap bombat (*Button Head*) |
| :---: | :---: |
| ![[Attachments/assembly/socket-head.png\|240]] | ![[Attachments/assembly/button-head.png\|240]] |

| Cap hex | Cap îngropat (*Countersunk*) |
| :---: | :---: |
| ![[Attachments/assembly/hex-head.png\|240]] | ![[Attachments/assembly/countersunk-head.png\|240]] |

| Formă cap | Avantaje | Când o folosim |
| --- | --- | --- |
| **Socket Head (cilindric)** | Amprentă adâncă, rezistă la strângere puternică fără să se rotunjească | **Implicit** oriunde există spațiu (structură, motoare, suporturi) |
| **Button Head (bombat)** | Profil jos, ocupă puțin spațiu în înălțime | Zone înguste (lângă glisiere, curele sau roți) |
| **Countersunk (îngropat)** | Rămâne la nivel cu placa (necesită gaură teșită) | Zone unde piesele culisează una pe lângă alta |

#### Tipul și notația filetului metric

| Filet metric | Filet de lemn |
| :---: | :---: |
| ![[Attachments/assembly/machine-thread.png\|240]] | ![[Attachments/assembly/wood-thread.png\|240]] |

În România și în standardul goBILDA folosim **sistemul metric**. Notația **`M4 x 12`** înseamnă:
- **`M4`** = diametrul exterior al filetului este **4 mm**;
- **`12`** = lungimea tijei filetate (fără cap, cu excepția șuruburilor îngropate) este **12 mm**.

Cele mai frecvente dimensiuni în FTC sunt **M3** (senzori, servo-uri, piese mici), **M4** (structură goBILDA, șasiu, motoare) și **M5** (prinderi grele).

### Piulițe și Loctite

| Piuliță Nylock | Piuliță low profile |
| :---: | :---: |
| ![[Attachments/assembly/nylock-nut.png\|240]] | ![[Attachments/assembly/low-profile-nut.png\|240]] |

- **Piulițe Nylock**: au un inel de nailon care previne desfacerea din cauza vibrațiilor — **obligatorii** pe șasiu și mecanisme.
- **Loctite albastru (242 / 243)**: adeziv de blocare demontabil, obligatoriu atunci când înfiletezi un șurub direct în aluminiu sau oțel (fără piuliță Nylock).

> [!warning] Atenție: Chei imperiale și Loctite roșu
> - **Nu folosi niciodată chei imperiale (inch) pe șuruburi metrice** (sau invers) — rotunjesc capul șurubului imediat!
> - **Nu folosi Loctite roșu (permanent)** pe robot — necesită încălzire puternică pentru demontare și poate distruge piesele.

### Șaibe vs. Distanțiere

| Clar e o șaibă | Sigur e un distanțier |
| :---: | :---: |
| ![[Attachments/assembly/washer.png\|240]] | ![[Attachments/assembly/spacer.png\|240]] |

Trăsăturile specifice ale [[Termeni/Piuliță Nylock și Elemente de Fixare|șaibelor]] sunt:
- **Suprafața mare de contact** — distribuie forța pe piese din plastic sau aluminiu subțire.
- **Materialul** — adesea din materiale cu frecare redusă (nailon, teflon) pentru a separa piese în mișcare.

### Bandă zimțată (Zip-Tie sau „șoricei”)

Benzile zimțate sunt un mod foarte bun de a prinde componente care nu suferă forțe importante. Cel mai des le folosim la [[Mecanică și Electronică/Cablare|fixarea cablurilor]].

![[Attachments/assembly/zip-tie.png|400]]
*Bandă zimțată / Zip-Tie*

---

## Unelte

Pentru a construi și repara robotul rapid și sigur, folosim următoarele unelte de bază:

| Unealtă | Dimensiuni / Tip | La ce o folosim |
| --- | --- | --- |
| **Chei imbus metrice (Hex)** | `2 mm`, `2.5 mm`, `3 mm`, `4 mm` (ideal cu cap sferic la un capăt) | Strângerea șuruburilor M3–M5 (capul sferic ajută în unghiuri dificile, dar strângerea finală se face cu capătul drept) |
| **Chei Torx** | `T10`, `T25` | Șuruburi speciale (unele motoare, componente industriale) |
| **Chei fixe / tubulare** | `5.5 mm` (M3), `7 mm` (M4), `8 mm` (M5) | Ținerea contra a piulițelor Nylock |
| **Șurubelnițe** | Phillips (cruce) și plate (diverse mărimi) | Carcase, terminale electrice, șuruburi de servo |
| **Șfic (*flush cutters*)** | Tăiere la față | Tăierea curată a colierelor (*zip ties*) fără a lăsa colțuri ascuțite care taie mâinile sau cablurile |
| **Șubler digital** | Precizie `0.01 mm` | Măsurarea exactă a găurilor, axelor și pieselor printate 3D |
| **Bormașină & Mașină de găurit cu coloană** | Burghie metal `3–10 mm` | Găurirea precisă a profilelor și plăcilor |
| **Polizor / Dremel** | Discuri de tăiere și debavurare | Tăierea axelor din oțel/aluminiu și finisarea muchiilor |
| **Clește de sertizat & Ciocan de lipit** | JST-PH, JST-VH, XT30 | [[Mecanică și Electronică/Cablare|Cablare]] și reparații electrice |

> [!danger] Siguranță în atelier
> - Poartă **ochelari de protecție** la găurire, tăiere, polizare sau tăierea de zip-ties/sârme.
> - Prinde întotdeauna piesa în **menghină** înainte să o găurești — nu o ține cu mâna!

### Checklist: Trusa de unelte pentru competiție (Pit Tool Kit)

- [ ] Set complet imbusuri metrice (`1.5–5 mm`) + chei fixe/tubulare (`5.5`, `7`, `8 mm`)
- [ ] Șfic (*flush cutters*), patent și șubler
- [ ] Cutie organizată cu șuruburi M3/M4, piulițe Nylock, șaibe, distanțiere și Loctite albastru
- [ ] Zip-ties, bandă izolatoare, bandă dublu-adezivă (VHB)
- [ ] Multimetru, analizor de baterie, clește de sertizat, conectori XT30/JST de rezervă
- [ ] Ochelari de protecție pentru toți membrii care intră în stand

> [!todo]- De completat de echipă
> - [ ] De adăugat galerie foto pentru secțiunea `## Unelte` și o schemă etichetată pentru notația `M4 x 16`.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Piuliță Nylock și Elemente de Fixare|Piuliță Nylock și Elemente de Fixare]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- **Ghiduri înrudite**: [[Mecanică și Electronică/Furnizori principali|Furnizori principali]], [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Mecanică și Electronică/Cablare|Cablare]]
