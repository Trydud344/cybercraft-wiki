---
title: "Alte resurse de programare"
type: guide
category: programare
status: draft
publish: false
aliases:
  - "Alte resurse"
tags:
  - ghid
  - programare
  - status/draft
cssclasses:
  - draft-note
summary: "Traseul recomandat de învățare și cele mai bune resurse externe pentru programare FTC: Learn Java for FTC, CTRL ALT FTC, gm0, FTC Dashboard, Pedro Pathing și The Cookbook."
---

# Alte resurse de programare

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei înainte de publicare.

> [!info] Context rapid
> Comunitatea [[Termeni/FIRST Tech Challenge|FTC]] are resurse gratuite de nivel universitar pentru programare. Această pagină îți arată **ordinea recomandată** în care să le parcurgi fără să te simți copleșit.

## Traseul de învățare în Programare FTC

```mermaid
flowchart LR
    A["Java (baze)"] --> B["Android Studio & SDK"]
    B --> C["OpMode / TeleOp"]
    C --> D["FTC Dashboard"]
    D --> E["PIDF / CTRL ALT FTC"]
    E --> F["Pathing (Pedro / Road Runner)"]
```

> [!tip] Ordinea recomandată pentru un începător
> Începe cu [[Programare/Java|ghidul Java]] + *Learn Java for FTC*, apoi configurează [[Programare/Android Studio|Android Studio]] și scrie primul [[Programare/Java în FTC|LinearOpMode]]. Abia după ce miști un motor pe robot treci la **FTC Dashboard**, **CTRL ALT FTC** și biblioteci de pathing.

---

## Resurse esențiale pe niveluri

| Resursă | Nivel | Ce acoperă | Link |
| --- | --- | --- | --- |
| **Learn Java for FTC** | Începător | Carte gratuită de [[Termeni/Java și OOP|Java]] scrisă special pentru FTC (de la variabile la OpMode-uri) | [GitHub (PDF gratuit)](https://github.com/alan412/LearnJavaForFTC) |
| **Game Manual 0 (Software)** | Începător – Avansat | Arhitectură software, hardware map, FSM, viziune și bune practici FTC | [gm0.org/software](https://gm0.org/en/latest/docs/software/index.html) |
| **FIRST FTC Docs** | Începător – Intermediar | Documentația oficială FIRST pentru SDK, Control Hub, AprilTags și senzori | [ftc-docs.firstinspires.org](https://ftc-docs.firstinspires.org/) |
| **FTC Dashboard** | Intermediar | Interfață web live pentru grafice de telemetrie și tuning [[Termeni/Teoria Controlului și PID|PID]] fără recompilare | [acmerobotics.github.io/ftc-dashboard](https://acmerobotics.github.io/ftc-dashboard/) |
| **CTRL ALT FTC** | Intermediar | Explicații intuitive pentru [[Programare/Teoria controlului|Teoria controlului]], PIDF, Feedforward și Motion Profiling | [ctrlaltftc.com](https://www.ctrlaltftc.com/) |
| **The Cookbook (Dairy Foundation)** | Intermediar – Avansat | Rețete moderne de cod, biblioteci (Mercurial, Sinister) și ghiduri de electronică | [cookbook.dairy.foundation](https://cookbook.dairy.foundation/introduction.html) |
| **FTCLib / NextFTC / SolversLib** | Intermediar – Avansat | Framework-uri command-based pentru organizarea curată a subsistemelor și comenzilor | [FTCLib Docs](https://docs.ftclib.org/) |
| **Pedro Pathing** | Avansat | Urmărire reactivă de traiectorii pe curbe Bézier — rapidă și foarte populară în FTC | [pedropathing.com](https://pedropathing.com/) |
| **Road Runner v1.0** | Avansat | Planificare și urmărire de traiectorii autonome cu profile de mișcare | [rr.brott.dev](https://rr.brott.dev/docs/v1-0/installation/) |

---

## Comunități și cod de referință

- **[Unofficial FTC Discord](https://discord.gg/ftc)** — canale dedicate de `#programming`, `#control-theory` și `#vision` unde primești răspunsuri în câteva minute.
- **GitHub-uri publice ale echipelor de top** — căutarea de repository-uri din sezonul curent (după Regională/Worlds) este o sursă excelentă pentru a vedea arhitecturi reale.

Pentru lista completă de resurse (inclusiv Mecanică, CAD și Non-Tehnic), consultă [[Resurse FTC]].

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]], [[Termeni/Java și OOP|Java și OOP]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]]
- **Ghiduri înrudite**: [[Programare/Java în FTC|Java în FTC]], [[Programare/Teoria controlului|Teoria controlului]], [[Programare/SimplicityFTC|SimplicityFTC]], [[Resurse FTC|Resurse FTC]]
