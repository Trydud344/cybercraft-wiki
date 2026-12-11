---
title: "Teoria controlului"
type: guide
category: programare
status: draft
publish: false
aliases:
  - "Control Theory FTC"
tags:
  - ghid
  - programare
  - status/draft
cssclasses:
  - draft-note
summary: "Ghid practic de teoria controlului în FTC: Open-loop vs. Closed-loop, PIDF (P, I, D și Feedforward), tuning pas-cu-pas cu FTC Dashboard, cod Java 8 și Motion Profiling."
---

# Teoria controlului

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei de programare înainte de publicare.

> [!info] Context rapid
> [[Termeni/Teoria Controlului și PID|Teoria controlului]] este ceea ce transformă un mecanism care „se mișcă aproximativ” într-un lift, braț sau șasiu care ajunge **rapid, repetabil și precis** la poziția dorită, indiferent de nivelul bateriei.

## Open-loop vs. Closed-loop

- **Open-loop (buclă deschisă)**: trimiți o putere fixă motorului (ex. `motor.setPower(0.6)`) fără să verifici unde a ajuns mecanismul. Depinde de baterie, frecare și greutate.
- **Closed-loop (buclă închisă)**: citești continuu poziția reală cu un senzor ([[Termeni/Encoder|encoder]] sau [[Termeni/IMU|IMU]]), calculezi **eroarea** (`țintă - poziție curentă`) și ajustezi automat puterea motorului.

```mermaid
flowchart LR
    SP["Setpoint (Țintă)"] --> ERR["Calcul eroare (e = țintă - actual)"]
    ERR --> PID["Controller PIDF"]
    PID --> MOT["Motor DC"]
    MOT --> MEC["Mecanism (Lift / Braț)"]
    MEC --> SEN["Senzor (Encoder / IMU)"]
    SEN -->|"Feedback"| ERR
```

---

## PIDF explicat intuitiv

Un regulator **PIDF** calculează puterea motorului ca sumă a 4 termeni:

$$\text{output} = k_P \cdot e + k_I \cdot \int e\,dt + k_D \cdot \frac{de}{dt} + k_F$$

- **P (Proporțional — `kP`)**: cu cât ești mai departe de țintă, cu atât împingi mai tare. Dacă `kP` e prea mare, mecanismul depășește ținta (*overshoot*) și oscilează.
- **I (Integral — `kI`)**: adună eroarea mică rămasă în timp pentru a elimina eroarea staționară (*steady-state error*). În FTC se folosește rar (și cu limitare contra *integral windup*), deoarece Feedforward rezolvă problema mai curat.
- **D (Derivativ — `kD`)**: acționează ca o „frână” proporțională cu viteza cu care te apropii de țintă — amortizează oscilațiile.
- **F (Feedforward — `kF` / `kG` / `kS`)**: putere constantă (sau în funcție de unghi, $k_G \cdot \cos(\theta)$ la brațe) care compensează direct **gravitația** și frecarea statică, fără să aștepte apariția unei erori!

---

## Procedură practică de tuning cu [[Termeni/FTC Dashboard|FTC Dashboard]]

1. **Începe cu toate constantele pe `0`**.
2. **Reglează `kF` / `kG` (Feedforward)** prima dată: crește ușor valoarea până când liftul/brațul stă pe loc fără să cadă sub propria greutate.
3. **Crește `kP`** până când mecanismul ajunge rapid la țintă și începe să oscileze ușor.
4. **Crește `kD`** până când oscilațiile dispar și oprirea este fermă, fără vibrații.
5. **Adaugă `kI` doar dacă mai rămâne o eroare mică** (de obicei `kI = 0` este suficient dacă `kF` e bine reglat).

### Tabel de diagnostic la tuning PID

| Comportament robot | Cauză probabilă | Ce ajustezi |
| --- | --- | --- |
| Se mișcă foarte încet și nu ajunge la țintă | `kP` prea mic sau `kF` insuficient | Crește `kF` (dacă e contra gravitației), apoi crește `kP` |
| Oscilează rapid în jurul țintei | `kP` prea mare sau `kD` prea mic | Crește `kD` sau scade ușor `kP` |
| Vibrează / „bâzâie” zgomotos | `kD` prea mare (amplifică zgomotul encoderului) | Scade `kD` |
| Se oprește constant cu 2–3 cm sub țintă | Gravitația trage în jos | Crește `kF` (pentru lift: constant; pentru braț: `kG * cos(unghi)`) |

> [!warning] Siguranță la testarea PID
> - Pune întotdeauna **opritoare mecanice** și **limite software** (ex. `Range.clip(power, -0.5, 0.5)`) la primele teste.
> - Verifică semnul encoderului înainte de a porni bucla: dacă semnul e inversat, motorul va fugi la putere maximă în direcția opusă!

---

## Mini-exemplu de cod Java (Java 8 — FTC SDK)

```java
public class SimplePIDF {
    private final double kP, kI, kD, kF;
    private double integralSum = 0;
    private double lastError = 0;

    public SimplePIDF(double kP, double kI, double kD, double kF) {
        this.kP = kP;
        this.kI = kI;
        this.kD = kD;
        this.kF = kF;
    }

    public double calculate(double target, double current, double dtSeconds) {
        double error = target - current;
        integralSum += error * dtSeconds;
        double derivative = (dtSeconds > 0) ? (error - lastError) / dtSeconds : 0;
        lastError = error;

        return (kP * error) + (kI * integralSum) + (kD * derivative) + kF;
    }
}
```

---

## Motion Profiling (Profil trapezoidal de viteză)

Dacă îi dai unui PID un salt brusc de la `0` la `1000` ticks, motorul va pleca cu șoc maxim (uzând curelele și făcând roțile să patineze). **Motion Profiling** generează o țintă care se mișcă lin, urmând un profil trapezoidal de viteză (accelerație controlată → viteză constantă → decelerație lină):

```mermaid
xychart-beta
    title "Profil trapezoidal de viteză (Motion Profiling)"
    x-axis "Timp (s)" [0.0, 0.2, 0.4, 0.6, 0.8, 1.0, 1.2]
    y-axis "Viteză (%)" 0 --> 100
    line [0, 50, 100, 100, 100, 50, 0]
```

Pentru explicații interactive aprofundate, citește [CTRL ALT FTC](https://www.ctrlaltftc.com/).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Teoria Controlului și PID|Teoria Controlului și PID]], [[Termeni/Encoder|Encoder]], [[Termeni/IMU|IMU]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]]
- **Ghiduri înrudite**: [[Programare/Java în FTC|Java în FTC]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Resurse FTC|Resurse FTC]]
