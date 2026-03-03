# 🧠 Intro to Git

> Dieses Dokument erklärt alle Git-Grundlagen und Workflows, die für die Mitarbeit in der Organisation **HTL-Projekte** notwendig sind.

---

# 🟢 Absolute Beginner

## 1. Was ist Git?

**Git** ist ein Versionskontrollsystem.
Es speichert:

* Jede Änderung am Code
* Wer sie gemacht hat
* Wann sie gemacht wurde
* Warum sie gemacht wurde (Commit-Message)

### Unterschied:

* **Git** → läuft lokal auf deinem PC
* **GitHub** → Online-Plattform für Repositories

---

## 2. Was ist ein Repository?

Ein **Repository (Repo)** ist ein Projekt mit Versionsverlauf.

Beispiele:

```
SEW-4AHIT-CinemaProject
MEDT-3AHIT-PortfolioWebsite
```

Jedes Schulprojekt bekommt ein eigenes Repository.

---

## 3. Installation

Download:
[https://git-scm.com/](https://git-scm.com)

Überprüfung:

```bash
git --version
```

---

## 4. Erste Einrichtung

Einmalig konfigurieren:

```bash
git config --global user.name "Vorname Nachname"
git config --global user.email "deine.email@example.com"
```

Diese Daten erscheinen in jedem Commit.

---

## 5. Projekt hochladen (Neues Repository)

### Schritt 1 – Repository in der Organisation erstellen

* Organisation öffnen
* „New Repository“
* Namenskonvention beachten
* Kein automatisches README erstellen (wenn lokal vorhanden)

---

### Schritt 2 – Lokal initialisieren

```bash
git init
```

---

### Schritt 3 – Dateien hinzufügen

```bash
git add .
```

---

### Schritt 4 – Commit erstellen

```bash
git commit -m "Initial commit"
```

---

### Schritt 5 – Mit Remote verbinden

```bash
git remote add origin https://github.com/HTL-Projekte/RepoName.git
```

---

### Schritt 6 – Push

```bash
git branch -M main
git push -u origin main
```

---

# 🔵 Beginner

## 1. Repository klonen

Wenn du an einem bestehenden Projekt arbeitest:

```bash
git clone https://github.com/HTL-Projekte/ProjektName.git
```

---

## 2. Branches

Ein **Branch** ist eine separate Entwicklungslinie.

Branch erstellen:

```bash
git checkout -b feature-login
```

---

## 3. Standard-Workflow in HTL-Projekte

1. Repository klonen
2. Neuen Branch erstellen
3. Änderungen machen
4. `git add .`
5. `git commit -m "..."`
6. `git push`
7. Pull Request erstellen

---

## 4. Pull Requests (PR)

Ein Pull Request bedeutet:

> „Bitte überprüft meine Änderungen und merged sie.“

Vorgehen:

* Branch pushen
* „Compare & Pull Request“
* Beschreibung hinzufügen
* Reviewer taggen

---

## 5. Issues

Issues werden genutzt für:

* Bugs
* Feature Requests
* Aufgaben
* Verbesserungsvorschläge

Guter Issue enthält:

* Titel
* Beschreibung
* Reproduktionsschritte
* Screenshot (falls relevant)

---

## 6. Discussions

Discussions sind für:

* Architekturfragen
* Projektideen
* Allgemeine Organisationsthemen

Nicht für konkrete Bugs → dafür Issues verwenden.

---

# 🟡 Advanced

## 1. Vor dem Arbeiten aktualisieren

```bash
git pull origin main
```

So vermeidest du Konflikte.

---

## 2. Merge

```bash
git merge main
```

Standardmethode zum Zusammenführen.

---

## 3. Rebase (Fortgeschritten)

```bash
git rebase main
```

Erzeugt lineare Commit-History.

Nur verwenden, wenn verstanden.

---

## 4. Forking

Wenn kein Schreibzugriff vorhanden:

1. Repository forken
2. In eigenem Fork arbeiten
3. Pull Request an Hauptrepository senden

Fork = eigene Kopie des Projekts.

---

## 5. .gitignore

Dateien, die nicht ins Repository gehören:

```
bin/
obj/
node_modules/
.env
*.log
```

Keine:

* Build-Artefakte
* Passwörter
* ausführbare Dateien (.exe)

---

## 6. Saubere Commit Messages

Schlecht:

```
update
fix
test
```

Gut:

```
Fix: NullReferenceException im LoginController
Add: Validierung für Email-Feld
Refactor: Service-Klasse ausgelagert
```

---

## 7. Tags & Releases

Version markieren:

```bash
git tag v1.0
git push origin v1.0
```

Gut für:

* Abgaben
* stabile Versionen
* Präsentationen

---

# 🔴 Expert

## 1. GitHub Flow (Empfohlen)

Struktur:

* `main` → stabile Version
* `feature-*` → Entwicklungsbranches
* Pull Request → Review → Merge

Direkte Commits auf `main` vermeiden.

---

## 2. Branch Protection

Empfohlen:

* main nicht direkt pushbar
* PR verpflichtend
* Mindestens 1 Review

Einstellung unter:
Settings → Branch Protection

---

## 3. Konflikte lösen

Bei Konflikt:

```text
<<<<<<< HEAD
Dein Code
=======
Anderer Code
>>>>>>> branch
```

Vorgehen:

1. Konflikt manuell entscheiden
2. Marker entfernen
3. Datei speichern
4. Commit erstellen

---

## 4. Code Reviews

Ein Review sollte prüfen:

* Lesbarkeit
* Struktur
* Naming
* Architektur
* Sicherheitsaspekte
* Performance

Nicht nur „LGTM“.

---

## 5. Organisations-Standards

Für HTL-Projekte gilt:

* Jedes Projekt hat ein README
* Beschreibung im Wiki verlinkt
* Namenskonvention einhalten
* Keine sensiblen Daten committen
* Keine fertigen Lösungen ohne Erklärung hochladen

---

# 🎯 Ziel dieses Dokuments

Nach Durcharbeiten dieser Wiki-Seite solltest du:

* eigenständig Repositories verwalten können
* professionell mit Branches arbeiten
* Pull Requests erstellen & reviewen können
* Konflikte lösen
* sauber dokumentieren

Damit arbeitest du auf Industrie-Niveau – nicht nur auf Schulniveau.