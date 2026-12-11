---
title: "Control Hub"
type: term
category: mecanică
status: published
publish: true
aliases:
  - "Expansion Hub"
  - "Driver Station"
  - "Robot Controller"
tags:
  - termen
  - mecanică
  - status/published
summary: "Unitatea centrală REV Robotics a robotului FTC (Control Hub), extinsă cu Expansion Hub și controlată prin Wi-Fi de Driver Station."
---

# Control Hub

## Definiție rapidă

**Control Hub** (produs de REV Robotics) este „creierul” sistemului de control al robotului FTC: rulează o versiune minimală de Android și aplicația **Robot Controller**, executând codul echipei și comandând motoarele, servo-urile și senzorii. **Expansion Hub** oferă porturi suplimentare identice, dar fără modul Wi-Fi sau sistem de operare propriu, iar **Driver Station** este telefonul/consola de pe care driverii transmit comenzile prin Wi-Fi.

## În contextul FTC și CyberCraft

- **Nu folosiți portul USB 2.0** al Control Hub-ului: este legat la placa de rețea, iar o descărcare electrostatică pe acest port poate arde modulul Wi-Fi, făcând Control Hub-ul inutilizabil.
- **Porturile de encoder** au diferențe hardware interne: porturile `1` și `2` sunt limitate la numărul de impulsuri pe care îl pot citi corect comparativ cu porturile `0` și `3` (important la **odometrie**).
- **Porturile de servo** sunt grupate în perechi (`0-1`, `2-3`, `4-5`), fiecare pereche furnizând maxim **4 A** la **5 V**; dacă un port din pereche se defectează, nici celălalt nu mai funcționează.
- Componentele conectate fizic în hub trebuie declarate exact cu același nume în configurația Driver Station și în `HardwareMap` din cod.

## Vezi în ghiduri & termeni înrudiți

- Ghiduri: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Programare/Android Studio|Android Studio]], [[Mecanică și Electronică/Cablare|Cablare]]
- Termeni înrudiți: [[Termeni/IMU|IMU]], [[Termeni/Encoder|Encoder]], [[Termeni/Servomotor|Servomotor]], [[Termeni/OpMode și LinearOpMode|OpMode și LinearOpMode]], [[Termeni/Brownout|Brownout]]
