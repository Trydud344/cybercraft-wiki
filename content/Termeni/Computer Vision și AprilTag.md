---
title: "Computer Vision și AprilTag"
type: term
category: programare
status: published
publish: true
aliases:
  - "Computer Vision"
  - "AprilTag"
  - "Limelight"
tags:
  - termen
  - programare
  - status/published
summary: "Procesare vizuală cu camere (Logitech C920, Limelight 3A) pentru recunoașterea elementelor de joc și localizarea robotului prin AprilTag-uri."
---

# Computer Vision și AprilTag

## Definiție rapidă

**Computer Vision** reprezintă utilizarea camerelor video și a algoritmilor de procesare a imaginii pentru ca robotul să recunoască elemente de joc sau repere pe teren. **AprilTag-urile** sunt marcaje vizuale asemănătoare unor coduri QR amplasate pe marginile terenului FTC, a căror poziție absolută este cunoscută.

## În contextul FTC și CyberCraft

- În jocurile FTC, camerele (precum **Logitech C920** sau camere inteligente cu procesare dedicată precum **Limelight 3A**) sunt folosite atât în **autonomie**, cât și pentru alinierea și colectarea asistată a elementelor de joc în **teleoperare**.
- Folosind biblioteca de Computer Vision integrată în SDK-ul oficial FTC (`VisionPortal`), robotul își calculează ușor poziția relativă față de un **AprilTag** și deduce astfel poziția sa absolută pe teren.
- Secțiunea de resurse include documentația oficială FIRST pentru AprilTag-uri și ghidul *Game Manual 0* de Computer Vision.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Resurse FTC|Resurse FTC]]
- Termeni înrudiți: [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/IMU|IMU]], [[Termeni/Encoder|Encoder]]
