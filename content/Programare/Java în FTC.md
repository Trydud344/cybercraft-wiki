---
title: "Java în FTC"
type: guide
category: programare
status: published
publish: true
aliases:
  - "Programare Java în FTC"
tags:
  - ghid
  - programare
  - status/published
summary: "Structura programelor FTC: OpMode și LinearOpMode, ciclu de viață, exemplu complet de TeleOp, HardwareMap, DcMotor, Servo, Gamepad și Telemetrie."
---

# Java în FTC

> [!info] Context rapid
> În [[Termeni/FIRST Tech Challenge|FTC]], fiecare program care rulează pe robot este un **OpMode** scris în [[Programare/Java|Java]] (compatibil Java 8), care leagă comenzile de pe gamepad și senzorii de motoarele și servo-urile fizice prin `HardwareMap`.

## Learn Java For FTC

[*Learn Java for FTC*](https://github.com/alan412/LearnJavaForFTC) este o carte destinată în special începătorilor, realizată de Alan Smith, mentorul echipei [16072 Quantum Quacks](https://ftcscout.org/teams/16072), ce adună la un loc toate conceptele fundamentale ale programării în FTC.

---

## Ce este un OpMode?

La baza oricărui cod care va rula pe robot stă un [[Termeni/OpMode și LinearOpMode|OpMode]]. Corespunzător etapelor unui meci FTC, acestea sunt de 2 feluri:

- [[Termeni/OpMode și LinearOpMode|@Autonomous]] — rulează autonom, fără comenzi de la driver.
- [[Termeni/OpMode și LinearOpMode|@TeleOp]] — primește și execută comenzi de la driveri (`gamepad1` și `gamepad2`).

> [!note]- Ce înseamnă `@`?
> Simbolul `@` marchează o [[Programare/Java#Annotări|annotare]] care îi spune aplicației *Robot Controller* să afișeze programul în lista de pe Driver Station.

### `LinearOpMode` vs. `OpMode`

În SDK-ul FTC există două clase de bază: `OpMode` (bazat pe metode separate `init()`, `loop()`, `stop()`) și **`LinearOpMode`** (unde scrii codul secvențial într-o singură metodă `runOpMode()`). În general preferăm **`LinearOpMode`** deoarece are un flux liniar ușor de citit și urmărit, atât pentru TeleOp, cât și pentru autonomii.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> INIT: Apasă INIT pe Driver Station
    INIT --> RUN: waitForStart() → Apasă PLAY
    RUN --> RUN: while (opModeIsActive())
    RUN --> STOP: Apasă STOP / Final meci
    STOP --> [*]
```

Câmpurile `name` și `group` din annotare controlează cum apare programul pe Driver Station: programele sunt sortate alfabetic pe grupuri, iar dacă vrem să grupăm câteva OpMode-uri împreună, putem să le setăm același `group`.

---

## Metodele de stare ale unui `LinearOpMode`

| Metodă | Ce face |
| --- | --- |
| `opModeInInit()` | Returnează `true` cât timp OpMode-ul este în etapa **INIT** (înainte de PLAY). |
| `waitForStart()` | Pune codul în pauză până când driverul apasă **PLAY** (sau **STOP**). |
| `opModeIsActive()` | Returnează `true` cât timp OpMode-ul rulează (după PLAY și înainte de STOP). |
| `isStopRequested()` | Returnează `true` dacă s-a cerut oprirea programului. |
| `sleep(ms)` | Oprește execuția pentru un număr de milisecunde. |

> [!warning] Atenție la `sleep()`!
> **Nu folosi `sleep()` în TeleOp!** Acesta blochează complet bucla și robotul nu va mai răspunde la gamepad pe durata pauzei. Folosește `sleep()` doar în autonomii foarte simple; pentru secvențe neblocante folosește `ElapsedTime` și [[Termeni/FSM (Mașină de stări finite)|mașini de stări (FSM)]].

---

## Exemplu complet de `TeleOp` (`LinearOpMode`)

```java
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorSimple;
import com.qualcomm.robotcore.hardware.Servo;

@TeleOp(name = "BasicTeleOp", group = "Examples")
public class BasicTeleOp extends LinearOpMode {

    @Override
    public void runOpMode() {
        // 1. Inițializare componente din HardwareMap
        DcMotor leftMotor = hardwareMap.get(DcMotor.class, "leftMotor");
        DcMotor rightMotor = hardwareMap.get(DcMotor.class, "rightMotor");
        Servo claw = hardwareMap.get(Servo.class, "claw");

        // Inversăm un motor dacă e montat în oglindă
        rightMotor.setDirection(DcMotorSimple.Direction.REVERSE);

        // Frânare activă când puterea este 0
        leftMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
        rightMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);

        telemetry.addData("Status", "Inițializat — apasă PLAY");
        telemetry.update();

        // 2. Așteptăm apăsarea butonului PLAY
        waitForStart();

        // 3. Bucla principală de TeleOp
        while (opModeIsActive()) {
            // Axa Y a joystick-ului este negativă în sus, deci o inversăm cu "-"
            double drive = -gamepad1.left_stick_y;
            double turn = gamepad1.right_stick_x;

            leftMotor.setPower(drive + turn);
            rightMotor.setPower(drive - turn);

            // Control servo de pe gamepad2
            if (gamepad2.a) {
                claw.setPosition(0.8); // Închis
            } else if (gamepad2.b) {
                claw.setPosition(0.2); // Deschis
            }

            // Telemetrie (apelăm update() o singură dată pe iterație!)
            telemetry.addData("Drive", drive);
            telemetry.addData("Claw Pos", claw.getPosition());
            telemetry.update();
        }
    }
}
```

---

## Componentele de bază în cod

### `HardwareMap`

```mermaid
flowchart LR
    COD["Cod Java: hardwareMap.get(DcMotor.class, 'fl')"] <-->|"Nume identic (case-sensitive)"| CFG["Configurație Driver Station ('fl')"]
    CFG <--> CH["REV Control Hub (Port Motor 0)"]
```

> [!warning] Atenție la numele din `HardwareMap`
> Numele scris în cod (ex. `"leftMotor"`) trebuie să coincidă **exact, caracter cu caracter (case-sensitive)** cu numele din configurația activă de pe Driver Station, altfel aplicația va da eroare la `INIT`.

### `DcMotor`, `Servo` și `Gamepad`

- **`DcMotor`**: `setDirection(Direction.REVERSE)` inversează sensul; `setZeroPowerBehavior(BRAKE / FLOAT)` controlează dacă motorul frânează activ la putere `0`; `setMode(RunMode.RUN_WITHOUT_ENCODER / RUN_USING_ENCODER / RUN_TO_POSITION)` alege modul de control.
- **`Servo`**: `setPosition(valoare)` acceptă valori între `0.0` și `1.0`.
- **`gamepad1` vs. `gamepad2`**: pe Driver Station, Driver 1 apasă `Start + A` (`gamepad1`), iar Driver 2 apasă `Start + B` (`gamepad2`).

### Telemetrie

[[Termeni/OpMode și LinearOpMode|Telemetria]] trimite date live de la robot către [[Termeni/Control Hub|Driver Station]] prin `telemetry.addData("Etichetă", valoare)` și `telemetry.update()`. Apelează `telemetry.update()` **o singură dată la finalul buclei** — altfel mesajele anterioare sunt șterse înainte să ajungă pe ecran.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Java și OOP|Java și OOP]], [[Termeni/Control Hub|Control Hub]], [[Termeni/Motor DC și Curba de Performanță|Motor DC și Curba de Performanță]], [[Termeni/Servomotor|Servomotor]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- **Ghiduri înrudite**: [[Programare/Java|Java]], [[Programare/Android Studio|Android Studio]], [[Programare/Cum ajunge codul în robot|Cum ajunge codul în robot]], [[Programare/Teoria controlului|Teoria controlului]], [[Programare/Alte resurse de programare|Alte resurse de programare]], [[Mecanică și Electronică/Componente electronice|Componente electronice]]
