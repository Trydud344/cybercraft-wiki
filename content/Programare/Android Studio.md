---
title: "Android Studio"
type: guide
category: programare
status: published
publish: true
aliases:
  - "Configurare Android Studio FTC"
tags:
  - ghid
  - programare
  - status/published
summary: "Configurarea mediului de dezvoltare Android Studio pentru FTC: JDK (Java 8 compatibility + JDK 17/JBR), structura FtcRobotController/TeamCode, Git/GitHub, Gradle și depanare."
---

# Android Studio

> [!info] Context rapid
> **Android Studio** este mediul oficial de dezvoltare (IDE) în care scriem, compilăm și încărcăm codul Java pe [[Termeni/Control Hub|REV Control Hub]].

## Ce este Android Studio?

Android Studio este un IDE (*Integrated Development Environment*) conceput de Google. Deoarece [[Termeni/Control Hub|sistemul de control]] folosește o variantă de Android ca sistem de operare, aplicația pe care o realizăm pentru a controla robotul trebuie să ruleze și ea pe Android.

> [!info] De ce un IDE dedicat?
> [[Programare/Java|Java]] este un limbaj pretențios din punct de vedere al structurii proiectelor și al dependențelor, iar Android Studio automatizează compilarea, autocompletarea și instalarea pe robot.

---

## De ce avem nevoie?

1. **[Android Studio](https://developer.android.com/studio)** — descarcă și instalează cea mai recentă versiune stabilă.
2. **[[Termeni/Java și OOP|JDK]] (Java Development Kit)**:
   - Codul FTC folosește **compatibilitate Java 8 (`VERSION_1_8`)**, dar versiunile moderne de Android Studio folosesc **JetBrains Runtime (JBR)** integrat sau **Eclipse Temurin JDK 17** pentru a rula Gradle (nu ai nevoie de cont Oracle!).
   - Poți verifica/schimba JDK-ul folosit de Gradle din: `Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK`.
3. **Proiectul oficial [`FtcRobotController`](https://github.com/FIRST-Tech-Challenge/FtcRobotController)** — aplicația de bază a sezonului curent, care include SDK-ul și exemple oficiale.

### Structura proiectului FTC

```mermaid
flowchart TD
    ROOT["FtcRobotController (Proiect)"] --> SDK["FtcRobotController (Modul SDK — NU modifica)"]
    ROOT --> TC["TeamCode (Codul echipei — aici scriem!)"]
    ROOT --> DEP["build.dependencies.gradle (Biblioteci externe)"]
    SDK & TC & DEP --> GR["Gradle Build"]
    GR --> APK["Aplicație .apk (Robot Controller)"]
```

- **`FtcRobotController` (modulul)**: conține SDK-ul oficial FIRST — nu îl modificăm.
- **`TeamCode`**: folderul în care scriem toate clasele noastre de TeleOp, Autonomous și subsisteme.
- **`build.dependencies.gradle`**: fișierul unde adăugăm biblioteci externe (FTC Dashboard, Pedro Pathing, Road Runner etc.).

---

## Colaborare cu Git și GitHub

> [!tip] GitHub & Mini-flux Git
> Creează-ți un cont de [GitHub](https://github.com/) și parcurge ghidul dedicat [[Programare/Git și GitHub|Git și GitHub]] (autentificare cu `gh auth login`, `clone`, `pull`, `commit`, `push` și `branch`).

### Checklist de configurare inițială

- [ ] Android Studio instalat.
- [ ] Repo-ul `FtcRobotController` (sau repo-ul CyberCraft al sezonului) clonat într-o cale **fără spații și fără diacritice** (ex. `C:\FTC\robot-code`).
- [ ] Primul **Gradle Sync** finalizat cu succes (necesită conexiune bună la internet).

> [!warning] Erori clasice la configurare
> - **Cale cu spații sau diacritice pe Windows** (ex. `C:\Users\Ștefan\Desktop\cod robot`) — poate provoca erori ciudate de compilare Gradle.
> - **Lipsă internet la primul Gradle Sync** — Gradle trebuie să descarce dependențele SDK-ului prima dată.
> - **Actualizare accidentală Gradle / AGP** — când Android Studio afișează pop-up-ul „Upgrade Gradle / Android Gradle Plugin”, **refuză-l**! Actualizarea poate rupe compatibilitatea cu Control Hub-ul.

---

## Componentele unui proiect Java (JDK, Gradle, JVM)

- **[[Termeni/Java și OOP|JDK]]** (*Java Development Kit*): setul de unelte pentru compilarea codului Java. În FTC, nivelul de compatibilitate al codului rămâne **Java 8** pentru stabilitate și compatibilitate cu OnBot Java și sistemul de control.
- **[[Termeni/Java și OOP|Gradle]]**: sistemul care gestionează dependențele (biblioteci externe) și construiește fișierul `.apk`.
- **[[Termeni/Java și OOP|JVM]]** (*Java Virtual Machine*): mașina virtuală care rulează **bytecode**-ul compilat, oferind portabilitatea specifică Java.

> [!todo]- De completat de echipă
> - [ ] De adăugat capturi de ecran cu *Project View* (`TeamCode`) și fereastra *Gradle JDK*.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Java și OOP|Java și OOP]], [[Termeni/Control Hub|Control Hub]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- **Ghiduri înrudite**: [[Programare/Java|Java]], [[Programare/Java în FTC|Java în FTC]], [[Programare/Cum ajunge codul în robot|Cum ajunge codul în robot]], [[Organizarea echipei|Organizarea echipei]]
