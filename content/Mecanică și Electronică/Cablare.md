---
title: "Cablare"
type: guide
category: mecanică
status: draft
publish: false
aliases:
  - "Cablarea robotului"
tags:
  - ghid
  - mecanică
  - status/draft
cssclasses:
  - draft-note
summary: "Ghid complet de cablare FTC: topologia de alimentare și date, sertizare vs. lipire, protecția cablurilor pe mecanisme mobile, protecție ESD și checklist înainte de meci."
---

# Cablare

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Conținutul acestei pagini a fost completat și așteaptă revizuirea echipei și adăugarea pozelor din atelier înainte de publicare.

> [!info] Context rapid
> O cablare curată și sigură previne deconectările în mijlocul meciului, [[Termeni/Brownout|brownout-urile]] și arderea porturilor de pe [[Termeni/Control Hub|Control Hub]].

## Topologia completă de cablare FTC

Într-un robot [[Termeni/FIRST Tech Challenge|FTC]], toată energia pleacă de la bateria de 12V (cu siguranță de 20A) prin întrerupătorul principal către [[Termeni/Control Hub|Control Hub]] și, opțional, către Expansion Hub sau Servo Hub:

```mermaid
flowchart LR
    BAT["Baterie 12V (Siguranță 20A)"] -->|"XT30 (12-16 AWG)"| SW["Întrerupător principal"]
    SW -->|"XT30"| CH["REV Control Hub"]
    CH -->|"XT30 (alimentare)"| EH["REV Expansion Hub"]
    CH -->|"RS485 (date)"| EH
    CH -->|"XT30 / PWM"| SH["REV Servo Power Module / Servo Hub"]
    CH -->|"JST-VH + JST-PH"| M1["Motoare DC & Encodere (0-3)"]
    CH -->|"PWM 3-pin"| S1["Servomotoare (0-5)"]
    CH -->|"I2C / DIO / Analog"| SEN["Senzori"]
    CH -->|"USB 3.0"| CAM["Cameră USB"]
```

### Grosimi recomandate de cablu (AWG)

- **Alimentare principală (Baterie → Switch → Control Hub → Expansion Hub)**: **12–16 AWG** (fir siliconic flexibil) cu conectori **XT30**.
- **Motoare DC**: **16–18 AWG** cu conectori **JST-VH** sau **Anderson Powerpole**.
- **Senzori, encodere și [[Termeni/Servomotor|servomotoare]]**: **22 AWG** (conectori JST-PH 4-pin / PWM 3-pin).

---

## Sertizare (*Crimping*) vs. Lipire (*Soldering*)

| Criteriu | Sertizare (*Crimping*) | Lipire (*Soldering*) |
| --- | --- | --- |
| **Durabilitate la vibrații** | Excelentă — nu rigidizează firul | Mai slabă — cositorul face firul casant lângă îmbinare |
| **Viteză de reparație în stand** | Rapidă (înlocuiești direct mufa) | Lentă (necesită ciocan de lipit) |
| **Unelte necesare** | Clește de sertizat (JST-PH, JST-VH, Powerpole) | Ciocan de lipit, fludor, tub termocontractibil |
| **Când o folosim** | **Implicit** pentru toți conectorii (JST, Powerpole) | Doar la conectori XT30 sau îmbinări fixe, niciodată în zone care se îndoaie |

> [!tip] Sfat practic CyberCraft
> După ce sertizezi un pin, trage ușor de fir (*tug test*) pentru a verifica dacă a prins bine atât cuprul, cât și izolația. La lipirea unui XT30, pune întotdeauna tub termocontractibil (*heat shrink*) pe fiecare pin în parte!

---

## Protecția cablurilor pe mecanisme mobile

Cablurile care trec pe [[Termeni/Glisieră și Mișcare Liniară|glisiere]], brațe sau turele sunt cel mai expuse la rupere:
- **Lanțuri portcablu (*drag chains*)**: ghidează cablurile pe glisiere fără să se agațe în sfoară sau șuruburi.
- **Manșoane împletite (*braided cable sleeves*)**: protejează mănunchiurile de fire de frecare și păstrează aspectul curat.
- **Bucle de serviciu (*service loops*)**: lasă o mică rezervă de cablu la articulații, astfel încât cablul să nu stea niciodată tensionat la extensie maximă.
- **Prindere cu coliere (*zip ties*)**: fixează cablurile departe de roți dințate, curele și muchii ascuțite de aluminiu.

---

## Protecție ESD și porturi pe Control Hub

Electricitatea statică (**[[Termeni/ESD (Descărcare electrostatică)|ESD]]**) acumulată de pe terenul FTC poate reseta [[Termeni/Control Hub|Control Hub]]-ul în timpul meciului:
- Folosește **REV Resistive Grounding Strap** (cablul de împământare rezistiv) între bateria/Control Hub-ul și șasiul metalic.
- Aplică spray anti-static pe teren în timpul antrenamentelor (la competiții se ocupă organizatorii).
- **Suporturi printate 3D (*strain relief*)**: prinde mecanic cablurile XT30, USB-C, USB 3.0 și RS485 lângă porturile Control Hub-ului pentru a nu rupe mufele de pe placă la șocuri.
- **Blochează fizic portul USB 2.0** (cu un dop printat 3D) — acesta poate provoca deconectări ale Control Hub-ului dacă este folosit.

> [!warning] Atenție la polaritate și conectori slăbiți
> - Verifică întotdeauna **roșu (+) la roșu (+)** și **negru (–) la negru (–)** înainte de a porni robotul. Polaritatea inversată poate arde definitiv electronica.
> - Conectorii XT30 lărgiți cresc rezistența de contact și produc [[Termeni/Brownout|brownout-uri]] — schimbă-i imediat dacă intră prea ușor!

---

## Checklist de inspecție cablare înainte de meci

- [ ] Întrerupătorul principal este vizibil, accesibil și etichetat regulamentar.
- [ ] Bateria este fixată ferm, iar conectorul XT30 nu se mișcă la șocuri.
- [ ] Niciun cablu nu atinge roțile, curelele, lanțurile sau glisierele în mișcare.
- [ ] Cablurile de pe Control Hub au *strain relief* și nu atârnă în afara cubului de 18×18×18 inch.
- [ ] Firul de împământare (REV Grounding Strap) este conectat corect.

> [!todo]- De completat de echipă
> - [ ] De adăugat poze: comparație cablare dezordonată vs. curată, close-up pe un conector sertizat corect și un *strain relief* printat 3D.

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Control Hub|Control Hub]], [[Termeni/Brownout|Brownout]], [[Termeni/Servomotor|Servomotor]], [[Termeni/Protocoale de comunicare|Protocoale de comunicare]], [[Termeni/Glisieră și Mișcare Liniară|Glisieră și Mișcare Liniară]]
- **Ghiduri înrudite**: [[Mecanică și Electronică/Componente electronice|Componente electronice]], [[Mecanică și Electronică/Hardware și unelte|Hardware și unelte]]
