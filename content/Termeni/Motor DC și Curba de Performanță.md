---
title: "Motor DC și Curba de Performanță"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Cuplu"
  - "RPM"
  - "Rație"
  - "Direct Drive"
tags:
  - termen
  - mecanică
  - status/published
summary: "Actuatorul principal de 12V din FTC, caracterizat prin cuplu, RPM, rații interne/externe și puterea maximă la jumătate din cuplul de blocare."
---

# Motor DC și Curba de Performanță

## Definiție rapidă

**Motoarele DC** (de 12 VDC în FTC) sunt cele mai puternice actuatoare de pe robot, transformând energia electrică în mișcare de rotație. **Curba de performanță** ilustrează relația dintre sarcină, **cuplu** (forța exercitată la un braț de 1 cm, în `kg·cm` sau `N·m`), viteză (**RPM**, invers proporțională cu cuplul) și puterea utilă produsă.

## În contextul FTC și CyberCraft

- **Rația** (internă din cutia de viteze a motorului, ex. `13.7:1`, sau externă prin curele/roți dințate) scade viteza proporțional și crește cuplul în aceeași proporție; puterea maximă a motorului se obține la **jumătate din cuplul său maxim**, deci rația optimă oferă aproximativ dublul cuplului necesar sarcinii.
- **Evitați Direct Drive**: montarea mecanismului direct pe axul motorului expune cutia de viteze și axul la șocuri mecanice directe și îndoire; folosiți transmisii externe.
- **Gestionarea curentului și blocajele**: un motor blocat continuă să tragă curent până se arde; pentru dimensionarea rațiilor, CyberCraft recomandă **ILITE Drivetrain Calculator** și **Linear Mechanism Calculator**.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Mecanică și Electronică/Furnizori principali|Furnizori principali]]
- Termeni înrudiți: [[Termeni/Brownout|Brownout]], [[Termeni/Roți dințate|Roți dințate]], [[Termeni/Transmisie pe curea|Transmisie pe curea]], [[Termeni/Encoder|Encoder]]
