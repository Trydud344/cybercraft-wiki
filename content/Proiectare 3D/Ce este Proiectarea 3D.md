---
title: "Ce este Proiectarea 3D?"
type: guide
category: cad
status: published
publish: true
aliases:
  - "Proiectarea 3D"
  - "Ce este CAD"
tags:
  - ghid
  - cad
  - status/published
summary: "Introducere în proiectarea 3D (CAD) în FTC, avantajele modelării pe Onshape, comparația metodelor de fabricație (COTS, printare 3D, CNC) și formatele de export."
---

# Proiectarea 3D

> [!info] Context rapid
> [[Termeni/CAD|CAD]] (*Computer-Aided Design*) ne permite să construim și să testăm virtual întregul robot înainte să tăiem prima placă sau să comandăm piese, economisind săptămâni de muncă și buget.

## Ce reprezintă?

Proiectarea 3D sau [[Termeni/CAD|CAD]] (Computer-Aided Design) este o tehnologie care permite crearea, modificarea și optimizarea unui design. Îți permite să înțelegi mai bine cum se potrivesc componentele unui proiect înainte de a le realiza în viața reală.

---

## De ce proiectăm în CAD înainte să construim?

În [[Termeni/FIRST Tech Challenge|FTC]], majoritatea echipelor de succes își proiectează în întregime roboții înainte de a-i construi:
- **Verificarea cubului de 18×18×18 inch**: putem măsura exact gabaritul de start al robotului înainte de inspecție.
- **Evitarea coliziunilor**: vedem din timp dacă un braț, o [[Termeni/Glisieră și Mișcare Liniară|glisieră]] sau un șurub lovește alt mecanism.
- **Estimarea centrului de greutate (CoG)**: putem poziționa bateria, motoarele și [[Termeni/Control Hub|Control Hub]]-ul jos și centrat.
- **Generarea listei de piese (BOM — *Bill of Materials*)**: știm exact ce șuruburi, rulmenți și motoare trebuie comandate.
- **Lucru în paralel cu programatorii**: programatorii pot vedea poziția senzorilor, a camerei și rapoartele de transmisie înainte ca robotul fizic să fie gata.

În cadrul echipei noastre, pentru proiectarea 3D folosim platforma online [Onshape](https://www.onshape.com/en/) (vezi [[Proiectare 3D/Ghid Onshape|Ghid Onshape]]).

> [!tip] Sfat practic CyberCraft
> Nu trebuie să modelezi motoare, șuruburi, roți sau profile de la zero! Biblioteca `FTC-Parts-Library` din [[Termeni/Onshape|Onshape]] conține modelele 3D oficiale de la goBILDA, REV Robotics, AndyMark și alți furnizori.

---

## Metode de fabricație în FTC

```mermaid
flowchart LR
    A["Idee / Schiță"] --> B["Onshape (CAD)"]
    B --> C["Verificare coliziuni & 18 inch"]
    C --> D["Export .3MF → Slicer → Printare 3D"]
    C --> E["Export .DXF / .STEP → CNC"]
    C --> F["Piese standard COTS"]
    D & E & F --> G["Asamblare robot"]
```

### Piese printate 3D

Una din cele mai valoroase unelte în FTC este o imprimantă 3D (vezi ghidul [[Proiectare 3D/Printarea 3D|Printarea 3D]]). Atât timp cât înțelegi factorii care influențează calitatea unei piese, poți face orice. O [[Termeni/Printare 3D|imprimantă 3D]] permite realizarea de piese cu forme complexe (suporturi de senzori, ghidaje, scripeți, carcase de protecție), care în același timp sunt ieftine și rezistente, putând suferi forțe surprinzător de mari.

### Plăci prelucrate CNC

Cu ajutorul atelierelor și partenerilor locali de prelucrare CNC și tăiere laser, putem produce plăci structurale care oferă un nivel incredibil de flexibilitate în conceperea robotului, imposibil de atins folosind doar piese de structură disponibile pe piață. Cele mai des folosite materiale în FTC sunt:
- **Aluminiu (ex. 6061, grosimi uzuale 3–5 mm)**: oferă rigiditate excelentă pentru șasiu și plăci portante, dar greutatea sa nu trebuie neglijată (folosim decupaje de ușurare — *pocketing*).
- **Policarbonat (grosimi uzuale 3–6 mm)**: este un plastic foarte rezistent la impact, care permite mici deformări elastice și își revine la forma inițială fără să crape.
- **Fibră de carbon**: foarte ușoară și rigidă, folosită punctual pentru brațe lungi sau piese unde greutatea este critică.

### Comparație rapidă

| Metodă | Avantaje | Dezavantaje | Unde o folosim pe robot |
| --- | --- | --- | --- |
| **Piese COTS (goBILDA / REV)** | Gata făcute, standardizate, ușor de înlocuit | Geometrie limitată la grila standard, mai grele | Șasiu de prototip, motoare, axe, rulmenți, șuruburi |
| **Printare 3D (PLA / PETG / TPU)** | Forme 3D complexe, iterație în câteva ore, cost mic | Mai puțin rigidă decât aluminiul, sensibilă la orientarea straturilor | Suporturi senzori/servo, ghidaje, role, protecții |
| **Plăci CNC (Aluminiu / Policarbonat)** | Rigiditate maximă, precizie milimetrică, aspect profesional | Timp de așteptare la producție, cost mai ridicat | Plăci laterale de șasiu, suporturi de glisiere, brațe |

### Formate de export uzuale

- **Pentru printare 3D**: `.3MF` (recomandat — păstrează unitățile în mm și rezoluția bună) sau `.STL`.
- **Pentru CNC / tăiere laser**: `.DXF` (pentru profile 2D pe tablă/placă) și `.STEP` (pentru modele 3D complete).

> [!todo]- De completat de echipă
> - [ ] De adăugat o imagine comparativă side-by-side între un robot CyberCraft în Onshape și robotul real construit.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/CAD|CAD]], [[Termeni/Onshape|Onshape]], [[Termeni/Printare 3D|Printare 3D]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- Ghiduri conexe: [[Proiectare 3D/Ghid Onshape|Ghid Onshape]], [[Proiectare 3D/Printarea 3D|Printarea 3D]], [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliu Tehnic]]
