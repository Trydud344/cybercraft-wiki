---
title: "Git și GitHub"
type: guide
category: programare
status: draft
publish: false
aliases:
  - "Ghid Git și GitHub"
  - "GitHub"
  - "Git"
tags:
  - ghid
  - programare
  - status/draft
  - git
cssclasses:
  - draft-note
summary: "Ghid pentru începători despre Git și GitHub în CyberCraft: autentificare cu GitHub CLI (gh), comenzile de bază (clone, pull, add, commit, push) și resurse de aprofundare."
---

# Git și GitHub

> [!warning] Ciornă gata de revizuire (Nepublicat)
> Această pagină este nouă și așteaptă revizuirea echipei de programare înainte de publicare.

> [!info] Context rapid
> În echipa de programare [[Termeni/FIRST Tech Challenge|FTC]], mai mulți elevi lucrează simultan pe același cod al robotului. **Git** și **GitHub** ne permit să salvăm versiuni ale codului, să colaborăm fără să ne trimitem arhive `.zip` pe WhatsApp și să revenim oricând la o versiune care funcționa.

## Ce este Git vs. ce este GitHub?

- **Git** este un program instalat pe calculatorul tău care ține un istoric de „checkpoint-uri” (*commits*) ale codului — exact ca salvările dintr-un joc video.
- **GitHub** este platforma online (în cloud) unde echipa păstrează copia comună a proiectului (*repository* / „repo”), astfel încât toată lumea să poată descărca și trimite modificări.

---

## Fluxul zilnic de lucru

```mermaid
flowchart LR
    CL["git clone (o singură dată)"] --> PL["git pull (aduci ultimele modificări)"]
    PL --> ED["Scrii cod în Android Studio"]
    ED --> AD["git add . (pregătești fișierele)"]
    AD --> CM["git commit -m '...' (salvezi checkpoint)"]
    CM --> PS["git push (trimiți pe GitHub)"]
    PS -.->|"Data viitoare"| PL
```

---

## Pasul 1: Instalare și configurare inițială

1. **Instalează Git**: descarcă-l de pe [git-scm.com](https://git-scm.com/downloads) (lasă opțiunile implicite la instalare).
2. **Spune-i lui Git cine ești** (deschide un terminal — *Command Prompt*, *PowerShell* sau terminalul din [[Programare/Android Studio|Android Studio]] — și rulează o singură dată):

```bash
git config --global user.name "Numele Tău"
git config --global user.email "emailul-tau-de-github@exemplu.com"
```

---

## Pasul 2: Autentificarea Git cu GitHub prin GitHub CLI (`gh`)

Cea mai simplă și sigură metodă de a lega Git de contul tău de GitHub (fără să te chinui cu parole sau token-uri copiate manual) este **GitHub CLI (`gh`)**:

1. **Instalează GitHub CLI** de pe [cli.github.com](https://cli.github.com/) (sau pe Windows: `winget install --id GitHub.cli`).
2. **Pornește autentificarea** în terminal:

```bash
gh auth login
```

3. **Alege opțiunile recomandate** când te întreabă `gh`:
   - *Where do you use GitHub?* → **`GitHub.com`**
   - *What is your preferred protocol for Git operations?* → **`HTTPS`**
   - *Authenticate Git with your GitHub credentials?* → **`Yes`**
   - *How would you like to authenticate GitHub CLI?* → **`Login with a web browser`**
4. Apasă **Enter**, copiază codul scurt afișat în terminal și aprobă conectarea în browser.

Gata! De acum înainte, `git push` și `git pull` vor funcționa automat, fără să îți mai ceară parola.

> [!tip] Preferi o interfață vizuală?
> Dacă la început terminalul ți se pare intimidant, poți folosi **[GitHub Desktop](https://desktop.github.com/)** sau tab-ul integrat **Git** din [[Programare/Android Studio|Android Studio]]. Totuși, merită să știi cele 5–6 comenzi de bază de mai jos — te scot din orice încurcătură!

---

## Comenzile de bază pe care le vei folosi zilnic

| Comandă | Ce face (pe înțelesul tuturor) | Când o folosești |
| --- | --- | --- |
| `git clone <link-repo>` | Descarcă proiectul de pe GitHub pe laptopul tău | **O singură dată**, când începi pe un laptop nou |
| `git status` | Îți arată ce fișiere ai modificat și dacă sunt pregătite de salvare | Oricând vrei să verifici ce se întâmplă |
| `git pull` | Descarcă ultimele modificări urcate de colegii tăi | **Întotdeauna** înainte să începi să scrii cod! |
| `git add .` | Marchează toate fișierele modificate pentru următorul commit | Înainte de `git commit` |
| `git commit -m "Mesaj clar"` | Creează un „checkpoint” local cu o descriere scurtă | După ce ai terminat o mică funcționalitate sau reparație |
| `git push` | Trimite commit-urile tale locale pe GitHub | După `commit`, ca să vadă și colegii modificările |

### Exemplu concret din viața de zi cu zi

```bash
# 1. Prima dată când descarci proiectul robotului:
git clone https://github.com/CyberCraft-FTC/robot-sezon.git
cd robot-sezon

# 2. Înainte să începi lucrul, aduci ce au lucrat colegii:
git pull

# ... modifici codul în Android Studio ...

# 3. Verifici ce fișiere ai schimbat:
git status

# 4. Pregătești, salvezi și trimiți pe GitHub:
git add .
git commit -m "Adauga control viteza pentru intake"
git push
```

---

## Două reguli de aur pentru începători

> [!tip] 1. Scrie mesaje de commit clare
> Evită mesajele precum `"fix"`, `"test"` sau `"asdf"`. Scrie scurt **ce ai schimbat** (ex. `"Inverseaza directia motorului stanga-fata"`), ca peste 2 săptămâni să știi ce făcea acel checkpoint.

> [!warning] 2. Folosește ramuri (*branches*) pentru teste mari
> Ramura principală (`main`) ar trebui să conțină mereu cod care **compilează și merge pe robot**. Dacă testezi o idee nouă, creează o ramură separată:
> ```bash
> git checkout -b test-autonomie
> ```
> Astfel poți experimenta în siguranță fără să strici codul echipei!

---

## Resurse accesibile pentru a aprofunda

| Resursă | Format | De ce o recomandăm începătorilor |
| --- | --- | --- |
| [Learn Git Branching](https://learngitbranching.js.org/) | Joc interactiv în browser | Cel mai bun mod vizual de a înțelege `commit`, `branch`, `merge` și `pull` |
| [GitHub Skills](https://skills.github.com/) | Cursuri practice oficiale | Exerciții ghidate direct pe GitHub, pas cu pas |
| [Git & GitHub for Beginners (Coder Coder)](https://www.youtube.com/watch?v=8Dd7KRpKeaE) | Video YouTube | Explicație clară și prietenoasă a conceptelor de bază |
| [GitHub Docs — Get Started](https://docs.github.com/en/get-started) | Documentație oficială | Ghiduri scurte despre cont, repository-uri și Pull Requests |
| [Oh Shit, Git!?!](https://ohshitgit.com/) | Ghid rapid de salvare | Soluții simple când ai făcut o greșeală în Git și vrei să o repari rapid |

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- **Termeni**: [[Termeni/Git și GitHub|Git și GitHub]], [[Termeni/Java și OOP|Java și OOP]], [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]]
- **Ghiduri înrudite**: [[Programare/Android Studio|Android Studio]], [[Programare/Java în FTC|Java în FTC]], [[Programare/Cum ajunge codul în robot|Cum ajunge codul în robot]], [[Organizarea echipei|Organizarea echipei]]
