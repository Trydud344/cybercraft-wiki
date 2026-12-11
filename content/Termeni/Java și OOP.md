---
title: "Java și OOP"
type: term
category: programare
status: published
publish: true
aliases:
  - "OOP"
  - "JDK"
  - "JVM"
  - "Gradle"
  - "Bytecode"
  - "Annotări"
tags:
  - termen
  - programare
  - status/published
summary: "Limbajul orientat pe obiecte folosit în FTC (Java 8), alături de ecosistemul său de compilare și execuție: JDK, JVM, bytecode, Gradle și annotări."
---

# Java și OOP

## Definiție rapidă

**Java** este limbajul principal de programare în FTC, bazat pe paradigma **OOP (Programare Orientată pe Obiecte)**, care structurează codul în clase, interfețe și obiecte pe patru principii fundamentale: **încapsulare**, **moștenire**, **polimorfism** și **abstracție**. Codul sursă este compilat cu **JDK** în **bytecode** și executat portabil pe **JVM** (*Java Virtual Machine*), cu dependențele gestionate de **Gradle**.

## În contextul FTC și CyberCraft

- În FTC se folosește **Android Studio** cu versiunea **Java 8** (aleasă pentru stabilitate și compatibilitate cu sistemul de control Android al robotului).
- **Nu actualizați versiunea de Gradle** atunci când Android Studio afișează pop-up-ul de upgrade: actualizarea strică compatibilitatea cu dependențele din SDK-ul `FtcRobotController`.
- Conceptele OOP sunt folosite direct în codul robotului: moștenirea clasei `LinearOpMode` prin `extends`, definirea stărilor prin `enum`, specificatorii de acces (`private`, `protected`, `public`), modificatorii `static`/`final` și **annotările** cu `@` (ex. `@Override`, `@Autonomous`, `@TeleOp`).

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Programare/Java|Java]], [[Programare/Android Studio|Android Studio]], [[Programare/Java în FTC|Java în FTC]]
- Termeni înrudiți: [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Control Hub|Control Hub]], [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]]
