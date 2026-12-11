---
title: "Printarea 3D"
type: guide
category: cad
status: published
publish: true
aliases:
  - "Printare 3D și Slicere"
tags:
  - ghid
  - cad
  - status/published
summary: "Principiile printării 3D FDM, modelele de imprimante uzuale în FTC, filamente, setări critice în OrcaSlicer și toleranțe mecanice pentru laboratorul CyberCraft."
---

# Printarea 3D

> [!info] Context rapid
> [[Termeni/Printare 3D|Printarea 3D]] FDM ne permite să transformăm în câteva ore un model din [[Termeni/Onshape|Onshape]] într-o piesă funcțională de robot — cu condiția să alegem corect materialul, orientarea straturilor și toleranțele.

## Ce este printarea 3D?

[[Termeni/Printare 3D|Printarea 3D]] este procesul de producție a unui obiect tridimensional pe baza unui model [[Termeni/CAD|3D]] existent. Cel mai popular tip și cel folosit de noi este **FDM** (*Fused Deposition Modeling*), care produce obiecte prin depunerea strat cu strat de filament topit.

```mermaid
flowchart LR
    A["Onshape (CAD)"] --> B["Export .3MF"]
    B --> C["OrcaSlicer (Material, Pereți, Orientare)"]
    C --> D["Slice & Preview"]
    D --> E["Printare"]
    E --> F["Verificare toleranțe"]
```

O introducere oficială în domeniul printării 3D poate fi găsită chiar pe platforma FIRST, [aici](https://ftc-docs.firstinspires.org/en/latest/manufacturing/3d_printing/index.html#volunteer-special-thanks).

---

## Modele de imprimante uzuale în FTC

Mai jos sunt prezentate trei dintre cele mai populare imprimante FDM din comunitatea FTC, ca reper comparativ pentru volumul de printare și materialele suportate:

| BambuLab X1C | BambuLab A1 Mini | Prusa MK3S+ |
| :---: | :---: | :---: |
| ![[Attachments/cad/bambu-x1c.png\|240]] | ![[Attachments/cad/bambu-a1mini.png\|240]] | ![[Attachments/cad/prusa-mk3s.png\|240]] |

### Comparație imprimante FDM populare

| Imprimantă | Volum de printare | Materiale recomandate | Când o alegi |
| --- | --- | --- | --- |
| **BambuLab X1C** | 256 × 256 × 256 mm (incintă închisă) | PLA, PETG, TPU, ABS, ASA, PA-CF | Piese structurale mari, materiale tehnice, printuri rapide de înaltă precizie |
| **BambuLab A1 Mini** | 180 × 180 × 180 mm (deschisă) | PLA, PETG, TPU | Prototipuri rapide și piese mici/medii |
| **Prusa MK3S+** | 250 × 210 × 210 mm (deschisă) | PLA, PETG, TPU | Piese medii/lungi și printuri fiabile pentru PLA/PETG/TPU |

---

## Filamente folosite în FTC

| Material | Rezistență & proprietăți | Imprimantă | Utilizare tipică pe robot |
| --- | --- | --- | --- |
| **PLA / PLA+** | Rigid, ușor de printat, dar mai casant la șocuri | Oricare | Prototipuri rapide, suporturi de senzori, carcase ușoare |
| **PETG** | Mai flexibil și mai rezistent la impact decât PLA | Oricare | Suporturi de mecanisme, ghidaje, piese supuse la vibrații |
| **TPU** | Foarte flexibil, absoarbe șocurile, nu se sparge | Oricare (viteză mică) | Degete/role de intake, tampoane (*bumpers*), protecții de cabluri |
| **ABS / ASA / PA-CF** | Rezistență mecanică și termică ridicată | **Doar BambuLab X1C** | Piese cu solicitare mare (fulii, suporturi de glisiere, gheare) |

---

## Slicere și setări critice în OrcaSlicer

Un slicer este un program care generează pașii (*G-code*) pe care trebuie să îi urmeze imprimanta pentru a produce obiectul dorit. Pentru a evita problemele de compatibilitate, folosim [OrcaSlicer](https://orcaslicer.net/), un proiect open-source bazat pe [Bambu Studio](https://bambulab.com/en/download/studio), compatibil cu toate imprimantele noastre.

### Setări care contează cel mai mult în FTC

- **Wall Loops (3–5 pereți)**: pereții exteriori oferă cea mai mare parte din rezistența piesei — contează mult mai mult decât creșterea infill-ului la 80–100%!
- **Infill (15–30%, pattern Gyroid)**: oferă un raport excelent între rezistență, greutate și timp de printare.
- **Layer Height (`0.2 mm`)**: standardul echilibrat; folosește `0.16 mm` pentru detalii fine (dinți de roți dințate) sau `0.24 mm` pentru prototipuri rapide.
- **Suporți**: folosește **Tree Supports** pentru forme organice/înclinate și **Normal** pentru suprafețe plane; ideal, proiectează piesa astfel încât să necesite cât mai puțini suporți.

> [!warning] Regula de aur: Orientarea straturilor
> O piesă printată 3D este **mult mai slabă între straturi** decât de-a lungul straturilor (se poate delamina ușor dacă tragi perpendicular pe straturi). Orientează întotdeauna piesa în slicer astfel încât forța principală să acționeze **de-a lungul straturilor**, nu între ele!

---

## Toleranțe mecanice recomandate

Imprimantele FDM fac găurile ușor mai mici decât în CAD. Reguli practice pentru [[Termeni/Onshape|Onshape]]:
- **Găuri de trecere pentru șuruburi**: adaugă `+0.2–0.3 mm` (ex. pentru șurub `M4`, fă gaura de `4.2–4.3 mm`; pentru `M3`, fă gaura de `3.2–3.3 mm`).
- **Rulmenți și axe hexagonale/REX**: adaugă `+0.15–0.25 mm` pe diametru și testează pe un mic eșantion (*test print*) înainte de a printa o piesă mare.
- **Fixare durabilă**: folosește **inserții filetate (*heat-set inserts*)** sau locașuri hexagonale pentru [[Termeni/Piuliță Nylock și Elemente de Fixare|piulițe Nylock]] în loc să înfiletezi direct în plastic.

### Fluxul de lucru în laborator

1. Verifică dacă placa imprimantei (*build plate*) este curată și fără urme de amprente (curăță cu alcool izopropilic dacă e nevoie).
2. Trimite fișierul din OrcaSlicer pe **BambuLab X1C / A1 Mini** (prin Wi-Fi/LAN) sau pe card SD pentru **Prusa MK3S+**.
3. **Urmărește obligatoriu primul strat** — 90% din printurile eșuate se văd în primele 2 minute.

> [!todo]- De completat de echipă
> - [ ] De actualizat lista de imprimante cu aparatura exactă din atelierul CyberCraft (Colegiul Tehnic „Edmond Nicolau”).
> - [ ] De adăugat o schemă vizuală cu orientarea straturilor vs. direcția forței.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/Printare 3D|Printare 3D]], [[Termeni/CAD|CAD]], [[Termeni/Onshape|Onshape]], [[Termeni/Piuliță Nylock și Elemente de Fixare|Piuliță Nylock]]
- Ghiduri conexe: [[Proiectare 3D/Ce este Proiectarea 3D|Ce este Proiectarea 3D?]], [[Proiectare 3D/Ghid Onshape|Ghid Onshape]], [[Resurse FTC]]
