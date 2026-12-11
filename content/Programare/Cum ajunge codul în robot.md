---
title: "Cum ajunge codul în robot?"
type: guide
category: programare
status: draft
publish: false
aliases:
  - "Încărcarea codului în robot"
tags:
  - ghid
  - programare
  - status/draft
cssclasses:
  - draft-note
summary: "Ghid pas-cu-pas pentru conectarea la Control Hub (USB-C sau Wi-Fi + ADB), compilarea și instalarea aplicației Robot Controller din Android Studio și depanarea erorilor frecvente."
---

# Cum ajunge codul în robot?

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei înainte de publicare.

> [!info] Context rapid
> Codul Java scris în [[Programare/Android Studio|Android Studio]] este compilat într-o aplicație Android (`.apk`) numită **Robot Controller** și instalat pe [[Termeni/Control Hub|REV Control Hub]] prin cablu USB-C sau Wi-Fi (ADB).

## Fluxul de deploy

```mermaid
sequenceDiagram
    participant AS as Android Studio
    participant GR as Gradle (Build)
    participant ADB as ADB (USB-C / Wi-Fi)
    participant CH as REV Control Hub
    participant DS as Driver Station

    AS->>GR: Run TeamCode (Shift+F10)
    GR-->>AS: Generează fișier .apk
    AS->>ADB: Trimite aplicația Robot Controller
    ADB->>CH: Instalează & repornește aplicația
    DS->>CH: Selectează OpMode → INIT → PLAY
    CH-->>DS: Telemetrie live
```

---

## Pasul 1: Conectarea laptopului la Control Hub

Există două metode principale de conectare:

### Metoda A: Cablu USB-C (Recomandată pentru prima conectare)
1. Pornește robotul (bateria conectată și întrerupătorul pe ON).
2. Conectează un cablu **USB-C de date** (nu doar de încărcare!) între laptop și portul USB-C al [[Termeni/Control Hub|Control Hub]]-ului.
3. Control Hub-ul va apărea automat în bara de sus din Android Studio (de obicei ca `REV Robotics Control Hub`).

### Metoda B: Wireless prin Wi-Fi + ADB (Ideală la testări pe teren)
1. Conectează laptopul la rețeaua Wi-Fi a Control Hub-ului (ex. `FTC-<NUMAR>-RC`).
2. Deschide **Terminal** în Android Studio (sau folosește **REV Hardware Client**) și rulează comanda:
   ```bash
   adb connect 192.168.43.1:5555
   ```
3. După mesajul `connected to 192.168.43.1:5555`, Control Hub-ul apare ca dispozitiv disponibil în Android Studio.

---

## Pasul 2: Compilare și instalare (*Build & Deploy*)

1. În bara de sus a Android Studio, asigură-te că este selectată configurația **`TeamCode`** și dispozitivul **`REV Robotics Control Hub`**.
2. Apasă butonul verde **Run (`Shift + F10`)**.
3. Gradle compilează codul (prima compilare poate dura 1–2 minute; următoarele durează 10–20 de secunde), instalează `.apk`-ul pe Control Hub și repornește aplicația *Robot Controller*.

> [!tip] REV Hardware Client
> Instalează [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client/) pe laptopul de programare: îți permite să actualizezi ușor firmware-ul, OS-ul Control Hub-ului și aplicația Driver Station, dar și să conectezi ADB printr-un singur click.

---

## Pasul 3: Rularea codului pe Driver Station

1. Așteaptă ca aplicația **Driver Station** să se reconecteze la Control Hub (LED-ul verde/albastru stabil).
2. Selectează OpMode-ul tău din lista de **Autonomous** sau **TeleOp**.
3. Apasă **INIT**, verifică telemetria, apoi apasă **PLAY**.

> [!danger] Siguranță înainte de primul test!
> Pune întotdeauna **robotul pe un stand** (cu roțile în aer) înainte de a rula cod nou pentru prima dată! O direcție inversată la un motor sau o eroare într-o buclă PID poate face robotul să plece brusc de pe masă.

---

## Depanare rapidă (Troubleshooting)

| Simptom | Cauză frecventă | Soluție |
| --- | --- | --- |
| Control Hub-ul nu apare în Android Studio pe USB | Cablu USB doar de încărcare (fără fire de date) sau robot oprit | Schimbă cablul cu unul de date verificat; verifică LED-ul de alimentare al Hub-ului |
| `adb connect` eșuează pe Wi-Fi | Laptopul nu este pe Wi-Fi-ul Control Hub-ului | Conectează-te la SSID-ul Control Hub-ului și reîncearcă comanda |
| Eroare „SDK Version Mismatch” pe Driver Station | Versiunea aplicației Driver Station nu corespunde cu versiunea FTC SDK din `TeamCode` | Actualizează Driver Station din REV Hardware Client sau actualizează SDK-ul din repo |
| Aplicația se blochează imediat la `INIT` | Nume din `hardwareMap.get(...)` nu există în configurația activă de pe Driver Station | Verifică exact numele (case-sensitive) în *Configure Robot* pe Driver Station |

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Control Hub|Control Hub]], [[Termeni/Java și OOP|Java și OOP]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]]
- **Ghiduri înrudite**: [[Programare/Android Studio|Android Studio]], [[Programare/Java în FTC|Java în FTC]], [[Mecanică și Electronică/Componente electronice|Componente electronice]]
