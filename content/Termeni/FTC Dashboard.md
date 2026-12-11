---
title: "FTC Dashboard"
type: term
category: programare
status: published
publish: true
aliases:
  - "ACME FTC Dashboard"
tags:
  - termen
  - programare
  - status/published
summary: "Interfață web live care rulează pe Control Hub pentru a vizualiza grafice de telemetrie, fluxul camerei și a regla constante PID fără recompilare."
---

# FTC Dashboard

## Definiție rapidă

**FTC Dashboard** este o bibliotecă open-source care deschide o interfață web în browser (la `http://192.168.43.1:8080/dash` când ești conectat la Wi-Fi-ul [[Termeni/Control Hub|Control Hub]]-ului) pentru a urmări grafice live ale senzorilor și a modifica variabile în timp real.

## În contextul FTC și CyberCraft

- **Tuning [[Termeni/Teoria Controlului și PID|PIDF]] rapid**: adnotezi o clasă cu `@Config` și poți schimba `kP`, `kI`, `kD`, `kF` direct din browser, fără să recompilezi și să reîncarci `.apk`-ul de 30 de ori.
- **Grafice și teren 2D**: afișează curba *țintă vs. poziție reală* (excelentă și pentru capturi în [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliul Tehnic]]) și vizualizarea live a camerei.

## Vezi în ghiduri & termeni înrudiți

- [[Acasă|Acasă — Hub Wiki]]
- [[Glosar Termeni.base|Glosar Termeni]]
- Ghiduri: [[Programare/Teoria controlului|Teoria controlului]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Portofoliu și Jurizare/Portofoliu Tehnic|Portofoliu Tehnic]]
- Termeni: [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]], [[Termeni/Control Hub|Control Hub]]
