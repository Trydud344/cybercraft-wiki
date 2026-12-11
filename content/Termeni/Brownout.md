---
title: "Brownout"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Consum de curent"
  - "Rezistență internă"
tags:
  - termen
  - mecanică
  - status/published
summary: "Cădere bruscă de tensiune care resetează temporar electronica robotului atunci când consumul depășește capacitatea bateriei de 12V / 20A."
---

# Brownout

## Definiție rapidă

Un **brownout** este stingerea pentru o fracțiune de secundă a electronicii robotului cauzată de scăderea bruscă a tensiunii bateriei sub pragul minim de funcționare. În timpul unui brownout, comunicarea cu **Driver Station** se întrerupe temporar, iar toate mecanismele se opresc.

## În contextul FTC și CyberCraft

- Bateriile legale în FTC funcționează la **12 V** și au o limită de siguranță de **20 A**; un robot tipic alimentează simultan cel puțin 6 motoare sub sarcină, consumând deja o parte importantă din acest buget.
- Pentru a preveni brownout-urile, se aplică soluții mecanice și electrice: rații mai conservative pe motoare, **counter-springing** pe brațe și lifturi și evitarea blocării motoarelor sub sarcină.
- **Rezistența internă** a bateriei influențează direct cât curent poate livra fără cădere de tensiune; o rezistență internă mai mică este mai bună și se verifică periodic cu **analizorul de sănătate a bateriei** (goBILDA).

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]]
- Termeni înrudiți: [[Termeni/Motor DC și Curba de Performanță|Motor DC și Curba de Performanță]], [[Termeni/Servomotor|Servomotor]], [[Termeni/Control Hub|Control Hub]]
