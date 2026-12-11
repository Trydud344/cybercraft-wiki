---
title: "Componente electronice"
type: guide
category: mecanică
status: published
publish: true
aliases:
  - "Componentele electronice"
tags:
  - ghid
  - mecanică
  - status/published
summary: "Ghid complet despre motoare DC, curbe de performanță, servomotoare, senzori (encodere, camere, IMU), protocoale de comunicare, sistemul de control și gestionarea bateriei în FTC."
---

# Componentele electronice

> [!info] Context rapid
> Electronica unui robot [[Termeni/FIRST Tech Challenge|FTC]] include **actuatoarele** (motoare și servo-uri), **senzorii** (encodere, IMU, camere) și **sistemul de control** (Control Hub, baterii, Servo Hub), toate funcționând pe un buget strict de **12V / 20A**.

## Arhitectura electrică și de control

```mermaid
flowchart TD
    DS["Driver Station (Driver Hub + Gamepads)"] <-->|"Wi-Fi Direct"| CH["REV Control Hub"]
    BAT["Baterie 12V / 20A"] --> SW["Întrerupător principal"]
    SW --> CH
    CH -->|"XT30 + RS485"| EH["REV Expansion Hub"]
    CH -->|"XT30 + PWM"| SH["REV Servo Hub / SPM (6V)"]
    CH --> ACT1["Motoare DC, Servo-uri, Senzori, Cameră"]
    EH --> ACT2["Motoare DC, Servo-uri, Senzori"]
    SH --> SRV["Servo-uri de mare putere (Axon / Plex)"]
```

## La ce ne referim prin componente electronice?

Componentele electronice reprezintă o gamă destul de largă de produse. În primul rând, este vorba despre actuatoare ([[Termeni/Motor DC și Curba de Performanță|motoare]] și [[Termeni/Servomotor|servomotoare]]), mai exact *mașinării* ce produc mișcare.

În al doilea rând, este vorba despre senzorii folosiți pentru ca robotul să poată *înțelege* mediul înconjurător. Nu în ultimul rând, ne referim la sistemul de control ([[Termeni/Control Hub|Control Hub]]), cel care face posibilă utilizarea tuturor celorlaltor componente menționate anterior.

---

## Motoare

[[Termeni/Motor DC și Curba de Performanță|Motoarele]] sunt cele mai puternice actuatoare pe care le avem la dispoziție în [[Termeni/FIRST Tech Challenge|FTC]]. Mai mulți dintre furnizorii principali au propriile lor motoare la vânzare, însă la bază toate sunt la fel. Cele mai des folosite sunt motoarele [Modern Robotics 12VDC](https://www.gobilda.com/modern-robotics-12vdc-motor/).

| Motor Modern Robotics 12VDC | Motor GoBilda 13.7:1 |
| :---: | :---: |
| ![[Attachments/assembly/motor.png\|240]] | ![[Attachments/assembly/gobilda-435.png\|240]] |

Pentru a putea înțelege mai bine motoarele este nevoie de câteva concepte de bază:

- **[[Termeni/Motor DC și Curba de Performanță|Cuplul]]** - forța pe care o poate exercita un motor la capătul unui braț de 1cm. Se măsoară în kg⋅cm sau N⋅m
- **[[Termeni/Motor DC și Curba de Performanță|RPM]]** - numărul de rotații pe minut pe care îl realizează un motor la curent maxim. Acesta este invers proporțional cuplului.
- **[[Termeni/Motor DC și Curba de Performanță|Rație]]** - numărul de rotații care intră, raportat la câte ies.  
  De exemplu 13.7:1 înseamnă că pentru fiecare 13.7 rotații ale motorului, vom avea o rotație la ieșire. Rațiile permit oarecum modificarea specificațiilor motorului.  
  Această rație de 13.7:1 face ca motorul să fie de 13.7 ori mai lent, însă îi oferă un cuplu de 13.7 ori mai mare. În general vom întâlni două tipuri de rații - interne și externe.  
  Cele interne sunt cele realizate de cutia de viteze a motorului.  
  Cele externe sunt cele realizate prin transmisii pe [[Termeni/Transmisie pe curea|curele]], [[Termeni/Roți dințate|roți dințate]] sau orice altceva. Astfel putem obține orice viteză/cuplu dorim pentru un anumit mecanism.

### Referință rapidă motoare FTC uzuale

| Motor | Turație (RPM) / Rație | Utilizare tipică pe robot |
| --- | --- | --- |
| **goBILDA Yellow Jacket 312 RPM** | `19.2:1` | Șasiu Mecanum cu cuplu mare sau lifturi grele |
| **goBILDA Yellow Jacket 435 RPM** | `13.7:1` | Șasiu Mecanum rapid (cel mai popular) sau glisiere rapide |
| **goBILDA Yellow Jacket 1150 RPM** | `5.2:1` | Intake activ rapid, transfer |
| **REV HD Hex Motor** | `20:1` / `40:1` | Mecanisme compacte sau lifturi cu cuplu mare |

### Curbele de performanță ale motoarelor

Foarte multe lucruri în lumea reală nu sunt liniare. În general este suficient să aproximăm marea majoritate folosind liniaritatea, însă cred că este mai important să înțelegem cum funcționează de fapt motoarele.

![[Attachments/assembly/motor-curve-light.webp|650]]

*Curba de performanță a unui motor DC*

Acest grafic ilustrează evoluția puterii unui motor, cu cât este aplicată mai multă forță pe el, până la maximul pe care îl poate duce.

Cifrele pentru RPM și cuplu nu sunt de la sine relevante, deoarece acestea se schimbă odată cu rația aplicată pe motor. Ce este cel mai important de ținut cont, este faptul că motorul produce cea mai mare putere la jumătate din cuplul său maxim.

Concluzia care trebuie trasă de aici este că, pentru un mecanism care vrem să ruleze la potențial maxim, rația optimă este cea care oferă cuplu dublu față de forța aplicată pe motor. Această opțiune însă, nu este mereu cea corectă și vom vedea la secțiunea despre [[#Bateriile și curentul|baterie și curent]] de ce.

Există și câteva calculatoare publice care pot fi folosite pentru a determina cu aproximare rația adecvată unor mecanisme des folosite în FTC:

- [ILITE Drivetrain Calculator](https://www.chiefdelphi.com/t/ilite-drivetrain-simulator-v2020/369188) - folosit pentru a determina rația pe care ar trebui să o folosim pentru un șasiu
- [Linear Mechanism Calculator](https://calculator.frc4322.com/linear-mechanism) - folosit pentru a determina rația cea mai bună pentru [[Termeni/Glisieră și Mișcare Liniară|mecanisme liniare]], cum ar fi lifturile

### Bune practici

Ceva de care ar trebui să ținem cont, este protejarea motoarelor. Practici bune în acest scop sunt:

- **Evitarea [[Termeni/Motor DC și Curba de Performanță|direct drive]]** - direct drive înseamnă atașarea mecanismului pe care îl angrenează direct pe axul motorului.  
  Această practică expune motorului la daune interne, dar și la îndoirea axului în cazul în care sunt aplicate în mod direct șocuri pe acesta. Alternativa constă în folosirea de transmisii externe despre care vom discuta în secțiunea următoare.
- **Gestionarea [[Termeni/Brownout|consumului de curent]]** - consumul de curent crește odată cu forța aplicată pe un motor.  
  Conform curbei de performanță, puterea maximă produsă de motor se află la jumătate din cuplul maxim. În general, nu este bine să depășim acest prag, deoarece începem să pierdem și din performanța mecanismului și să consumăm excesiv de mult curent, punând astfel sub risc motorul.
- **Atenția la blocaje** - dacă un motor nu se mai poate mișca, însă continuă să fie alimentat, acesta va continua să tragă din ce în ce mai mult curent până când va reuși să se miște sau se va arde.  
  De aceea, ar trebui să avem foarte mare grijă, în special din punct de vedere al programării, în momentul în care lucrăm cu motoare.

---

## Servouri

[[Termeni/Servomotor|Servo-urile]] la bază sunt tot niște motoare, însă cu un comportament destul de diferit. Există două moduri diferite pentru servo-uri:

- [[Termeni/Servomotor|CRServo]] (Continuous Rotation Servo) - acest mod se comportă exact ca un motor.
- [[Termeni/Servomotor|Servo]] - acest mod oferă un control foarte precis al poziției. Din punct de vedere software, le pot fi atribuite valori între 0.0 și 1.0, acestea reprezentând o poziție undeva în intervalul maxim pe care îl suportă. Există servo-uri cu intervale de 180, 270, 360 de grade, dar și unele care oferă mai multe rotații complete, până chiar la 7 rotații.

| Servo Axon Max | Servo Plex Torque |
| :---: | :---: |
| ![[Attachments/assembly/axon-max.webp\|240]] | ![[Attachments/assembly/plex-torque.png\|240]] |

Conceptele de cuplu, RPM și rație rămân oarecum la fel. Mai apare în plus conceptul de viteză unghiulară. În general o să îl întâlnim sub forma de secunde/60°, reprezentând timpul necesar pentru a parcurge 60° de rotație.

Un lucru inedit la servo-uri este posibilitatea de a folosi un [servo programmer](https://www.revrobotics.com/rev-31-1108/) pentru a seta și testa range-ul de folosire al acestuia. În cazul anumitor servo-uri, de exemplu cele Axon, ele folosesc un [program](https://docs.axon-robotics.com/axon-servos/servo-programmer) pe calculator prin care poți controla mai multe setări.

- **Plaja PWM**: majoritatea servo-urilor FTC răspund la impulsuri între **500–2500 µs** (sau **600–2400 µs** la unele modele); programarea corectă previne forțarea opritoarelor interne.
- **Spline (axul de ieșire)**: verifică întotdeauna compatibilitatea — **25T** (standard Futaba/goBILDA/Axon) vs. **24T** (Hitec).
- **Curent de stall**: servo-urile puternice (Axon/goBILDA) pot trage 3–4A în blocaj; folosește un **Servo Hub** când ai mai multe servo-uri solicitate.

### Bune practici

Comparativ cu motoarele, servo-urile sunt și mai fragile, necesitând și mai multă atenție în folosirea lor. Din punct de vedere al bunelor practici, evitarea direct drive rămâne în continuare o prioritate. De asemenea, mai există varianta de a fi protejate montând un [[Termeni/Rulment|rulment]] undeva de-a lungul atașamentului servo-ului, pentru a-i oferi încă un punct de susținere.

Un aspect foarte important de prevenit sunt șocurile. În general, brațele în FTC sunt angrenate folosind servo-uri, iar tendința generală este să folosim brațe destul de lungi, deoarece pot simplifica anumite sarcini ale jocului. În acele situații totuși, șocul în momentul în care brațul încearcă să se oprească devine foarte mare, riscând stricarea servo-urilor.  
Aici putem implementa conceptul de [[Termeni/Servomotor|counter-springing]], folosind un arc sau un elastic pentru a reduce din inerție, reducând șocul final. Puteți vedea implementarea în [acest](https://www.youtube.com/shorts/cLI090Csmi8) filmuleț folosind câteva arcuri pe un braț. De asemenea, [acest](https://www.youtube.com/watch?v=QsBT6OzlN24&t=84s&ab_channel=Technicbots8565) workshop ținut de echipa [14361 Robolobos](https://ftcscout.org/teams/14361?season=2022) ilustrează mai multe implementări de counter-springing și pentru alte tipuri de mecanisme.

[Acest](https://www.youtube.com/watch?v=pmneNLmWc10&ab_channel=Wolfpack%26Lupine-WaringRobotics) filmuleț realizat de echipa [18438 Wolfpack Machina](https://ftcscout.org/teams/18438?season=2022) explică și prezintă utilizarea corectă a servo-urilor în FTC.

---

## Senzori

Senzorii sunt o parte foarte importantă în FTC pentru a obține un robot fiabil, fie că este vorba de perioada de autonomie sau cea de teleoperare.

### Encodere

Pentru perioada de autonomie, aspectul cel mai important este localizarea. În acest sens, există niște senzori ce poartă numele de [[Termeni/Encoder|encoder]]. Scopul lor este măsurarea poziției de rotație.

La ce ne poate folosi acest lucru? De exemplu, în cazul localizării, folosim o roată care merge de-a lungul terenului odată cu robotul. Dacă știm câte unități s-a rotit această roată, putem face conversia în cm pentru a afla cât de mult s-a deplasat robotul nostru. [[Termeni/Encoder|Encoderele]] nu sunt folosite doar în cazul localizării robotului.

Ele pot fi folosite și pentru a determina cât de mult s-a extins un lift, folosind rotația motorului de exemplu. Encoderele îți permit să cunoști starea în care se află un mecanism. Există 2 tipuri principale de encoder:

- **[[Termeni/Encoder|Relativ]]** - acesta are la început o valoare 0, iar deplasarea este determinată față de acel 0 arbitrar.
- **[[Termeni/Encoder|Absolut]]** - acesta are un interval de 360 de grade și oferă poziția pe acel interval, similar cu poziția servo-urilor. În momentul în care depășește cele 360 de grade, începe iarăși de la 0.

| Encoder de motor | Encoder extern |
| :---: | :---: |
| ![[Attachments/assembly/motor-encoder.png\|240]] | ![[Attachments/assembly/external-encoder.png\|240]] |

### Camere

Un element nelipsit din jocurile FTC este utilizarea de [[Termeni/Computer Vision și AprilTag|computer vision]] folosind o cameră. Aceasta poate fi folosită pentru detectarea unor elemente specifice perioadei de autonomie, sau pentru detectarea elementelor de joc pentru a fi colectate eficient și punctate.

De asemenea, pe marginile terenului se mai află niște imagini, similare cu niște coduri QR, numite [april tag-uri](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/apriltag_intro/apriltag-intro.html) ([[Termeni/Computer Vision și AprilTag|AprilTag]]). Folosind biblioteca incorporată de computer vision, este foarte ușor să obținem poziția relativă față de ele. Astfel, cunoscând poziția lor absolută pe teren, putem determina poziția robotului pe teren destul de ușor.

| Logitech C920 | [Limelight 3A](https://limelightvision.io/products/limelight-3a) |
| :---: | :---: |
| ![[Attachments/assembly/webcam.png\|240]] | ![[Attachments/assembly/limelight.png\|240]] |

### Alți senzori

Alți senzori sunt deseori folosiți pentru a determina stările unor mecanisme ale robotului sau ale elementelor de joc:
- **Senzor de distanță (ToF)**: măsoară distanța până la un obiect folosind lumină laser/IR (ex. detectarea elementului în intake sau alinierea la perete).
- **Senzor de culoare**: identifică culoarea elementului de joc (ex. sortare automată) sau benzile colorate de pe teren.
- **Break-beam**: rază IR între emițător și receptor — detectează instantaneu trecerea unui element fără contact fizic.
- **Buton (Limit Switch / Touch Sensor)**: confirmă mecanic capătul de cursă (ex. glisiera a ajuns jos și putem reseta encoderul la `0`).

| Senzor de distanță | Senzor de culoare |
| :---: | :---: |
| ![[Attachments/assembly/distance-sensor.png\|240]] | ![[Attachments/assembly/color-sensor.png\|240]] |

| Break beam-uri | Buton |
| :---: | :---: |
| ![[Attachments/assembly/break-beams.png\|240]] | ![[Attachments/assembly/button.png\|240]] |

### Protocoale de comunicare

| Protocol | Impact asupra loop-time | Exemple senzori | Porturi Control Hub |
| --- | --- | --- | --- |
| **Digital (DIO)** | Foarte mic (rapid) | Limit switch, break-beam | Porturi Digital `0–7` |
| **Analogic** | Foarte mic (rapid) | Senzor potențiometric, senzori analogici distanță | Porturi Analog `0–3` |
| **Cuadratură** | Foarte mic (citire bulk) | Encodere motoare, pod-uri de odometrie | Porturi Motor/Encoder `0–3` |
| **I²C** | **Ridicat** (încetinește bucla) | IMU intern, senzori culoare/distanță REV, Pinpoint, OTOS | Porturi I²C `0–3` |

De ce trebuie să ținem cont de ele? Deoarece timpul de citire al protocolului [[Termeni/Protocoale de comunicare|I²C]] este mult mai lung decât al celorlalte protocoale, încetinind viteza codului robotului. Din această cauză, ar trebui evitați pe cât posibil senzorii I²C sau citiți doar când este strict necesar.

### IMU

[[Termeni/IMU|IMU]] (Inertial Measurement Unit) este un modul ce permite măsurarea orientării față de cele 3 axe ale sistemului tridimensional, dar și alți parametrii precum accelerația și viteza pe fiecare axă. Un astfel de IMU este integrat în [[#Control Hub și Expansion Hub|Control Hub]], însă trebuie ținut cont că acesta folosește protocolul [[Termeni/Protocoale de comunicare|I²C]].

Există, de asemenea, alte 2 produse foarte interesante ce conțin un IMU:

- [Pinpoint](https://www.gobilda.com/pinpoint-odometry-computer-imu-sensor-fusion-for-2-wheel-odometry/?srsltid=AfmBOooDG4LzVG8dq8ChpTcGNVmskizohiltAPpMYJrZsK2mI4I72jBq) - un calculator care, folosind 2 roți ce măsoară deplasarea robotului și un [[Termeni/IMU|IMU]] poate determina poziția absolută a robotului în teren.
- [OTOS (Optical Tracking Odometry Sensor)](https://www.sparkfun.com/sparkfun-optical-tracking-odometry-sensor-paa5160e1-qwiic.html) - un senzor optic care, folosind un IMU și o serie de imagini cu suprafața terenului calculează poziția robotului în teren.

---

## Sistemul de control

[Sistemul de control](https://docs.revrobotics.com/duo-control) este *creierul* robotului. Acesta rulează codul pe care îl scriem, și controlează toate celelalte componente electronice.

### Control Hub și Expansion Hub

[[Termeni/Control Hub|Control Hub]]-ul este partea principală a sistemului de control. Acesta este conectat la [[Termeni/Control Hub|Driver Station]] (telefonul/Driver Hub-ul care preia instrucțiunile de la driveri și le transmite robotului) prin Wi-Fi. Pe el rulează o versiune minimală de Android și aplicația [[Termeni/Control Hub|Robot Controller]] care gestionează comenzile primite și le transmite la celelalte componente electrice.

[[Termeni/Control Hub|Expansion Hub]]-ul este practic o extensie a Control Hub-ului, oferind aceleași porturi, însă fără capacitatea de a fi conectat prin Wi-Fi și fără sistemul de operare.

| Control Hub | Expansion Hub |
| :---: | :---: |
| ![[Attachments/assembly/control-hub.png\|240]] | ![[Attachments/assembly/expansion-hub.png\|240]] |

> [!danger] Atenționări critice pentru Control Hub
> - **Nu folosiți portul USB 2.0**: este conectat la placa de rețea; o descărcare ESD pe acest port poate arde Wi-Fi-ul Control Hub-ului ([detalii](https://cookbook.dairy.foundation/electrical/why_we_should_only_use_usb_30.html)).
> - **Porturile de encoder (`0` & `3` vs. `1` & `2`)**: porturile `1` și `2` au limitări de frecvență pentru encodere de rezoluție mare — folosiți porturile `0` și `3` pentru odometrie ([detalii](https://cookbook.dairy.foundation/electrical/how_to_wire_odometry_pods.html)).
> - **Porturile de servo (`0-1`, `2-3`, `4-5`)**: sunt grupate două câte două (max. 4A pe pereche). Dacă un port se defectează, pică și perechea lui.

### Bateriile și curentul

Bateriile în FTC vin cu o serie de specificații de bază, indiferent de modelul sau de furnizorul de la care au fost cumpărate. Acestea funcționează la 12V și pot oferi un curent de până la 20A.

> [!tip] Managementul bateriilor la competiție
> Etichetează și numerotează toate bateriile (ex. `B1–B6`), folosește-le prin rotație și intră în meci doar cu o baterie încărcată la **≥ 12.8–13.0V** și cu rezistență internă scăzută.

![[Attachments/assembly/battery.png|400]]
*Baterie*

Pentru a avea un robot fiabil, este important să avem grijă la [[Termeni/Brownout|consumul de curent]] al robotului în orice scenariu.

Un consum prea mare de curent la un moment dat, poate duce la [[Termeni/Brownout|brownout]] (stingerea pentru o fracțiune de secundă a electronicii, întrerupând comunicarea cu driver station-ul și oprind mecanismele). În general, un robot alimentează constant și simultan cel puțin 6 motoare care suferă forțe relevante, ducând la un consum minim de curent deja destul de ridicat, luând în calcul bugetul maxim de 20A.

Astfel, trebuie implementate soluții mecanice pentru a mai reduce din acest consum, fie prin alegerea unor rații mai "conservative" ale motoarelor în cadrul mecanismelor, fie folosind counter-springing pentru a reduce din forța aplicată asupra actuatoarelor.

Un alt parametru care afectează consumul de curent este [[Termeni/Brownout|rezistența internă]] a bateriei. [Analizorul de sănătate a bateriei](https://www.gobilda.com/12v-battery-health-analyzer-nimh-3000mah/) ne permite măsurarea acesteia. O rezistență internă mai mică, permite robotului să tragă mai mult curent din baterie. Această [postare](https://blog.eeshwark.com/robotblog/electrical-ramblings) conține și o secțiune despre consumul de curent și bugetarea acestuia.

### Servo Power Module și Servo Hub

[[Termeni/Servomotor|Servo Power Module]] (SPM) și [[Termeni/Servomotor|Servo Hub]] sunt două componente de electronică ce permit alimentarea a 6 servo-uri cu 6V, în loc de cei 5V furnizați de Control Hub și de Expansion Hub.

Principalul beneficiu al lor este creșterea specificațiilor de viteză și cuplu ale servo-urilor, oferind un bonus de performanță cu costul a unui consum de curent puțin mai mare.

| Servo Power Module | Servo Hub |
| :---: | :---: |
| ![[Attachments/assembly/sussy-problem-maker.png\|240]] | ![[Attachments/assembly/servo-hub.png\|240]] |

**[[Termeni/Servomotor|SPM]]** (Servo Power Module) a fost primul apărut și prezintă două posibile probleme:

- **Predispoziția la scurt circuit** - pentru a evita asta este recomandată acoperirea conectorilor șurub și a porturilor rămase goale cu bandă adeziva, deoarece orice reziduu metal poate provoca un scurt circuit.
- **Curentul total furnizat redus** - curentul pe care îl poate furniza un SPM este de 15A. Scopul principal de utilizare al său este alimentarea de servo-uri cu consum ridicat, iar de exemplu servo-urile Axon și Plex care definesc această categorie au consumul maxim de câte 4A fiecare, astfel fiind limitat la alimentarea a 4 servo-uri în loc de maximul de 6.  
  Aceasta nu este neapărat o problemă, deoarece consumul acestor servo-uri nu va atinge în mod realist 4A vreodată, însă este recomandat să tratăm totul ca în cazul extrem, pentru a evita apariția de defecțiuni foarte ușoare de prevenit.

Servo Hub-ul a venit ca o îmbunătățire asupra SPM-ului, rezolvând problemele de scurt circuitare, simplificând procesul de [[Mecanică și Electronică/Cablare|cablare]] și aducând alte câteva feature-uri de finețe. Curentul maxim este tot de 15A, însă după cum am spus, nu este o problemă în adevăratul sens al cuvântului, doar o limitare care ar trebui respectată.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Motor DC și Curba de Performanță|Motor DC și Curba de Performanță]], [[Termeni/Servomotor|Servomotor]], [[Termeni/Encoder|Encoder]], [[Termeni/Computer Vision și AprilTag|Computer Vision și AprilTag]], [[Termeni/Protocoale de comunicare|Protocoale de comunicare]], [[Termeni/IMU|IMU]], [[Termeni/Control Hub|Control Hub]], [[Termeni/Brownout|Brownout]], [[Termeni/Rulment|Rulment]], [[Termeni/Roți dințate|Roți dințate]], [[Termeni/Transmisie pe curea|Transmisie pe curea]], [[Termeni/Glisieră și Mișcare Liniară|Glisieră și Mișcare Liniară]]
- **Ghiduri înrudite**: [[Mecanică și Electronică/Componente mecanice|Componente mecanice]], [[Mecanică și Electronică/Cablare|Cablare]], [[Mecanică și Electronică/Furnizori principali|Furnizori principali]], [[Programare/Java în FTC|Java în FTC]], [[Resurse FTC|Resurse FTC]]
