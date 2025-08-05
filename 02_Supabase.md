# 🗃️ Supabase & Datenbankstruktur

Dieses Kapitel beschreibt die gesamte Backend-Architektur des Projekts: Tabellen, Relationen, Authentifizierung, Policies (RLS) und Bucket-Speicher. Die Grundlage bildet Supabase mit PostgreSQL und aktivierten Row-Level-Security-Regeln.

---

## 🔐 Authentifizierung & Rollenvergabe

Supabase verwendet das integrierte Auth-System. Beim ersten Login wird automatisch eine Rolle ermittelt und gespeichert:

* `student`: Wenn die Mail-Domain nicht `@iu.org`
* `tutor`: Wenn die Mail-Domain `@iu.org` (Testweise z. B. `@web.de`)

Die Rolle wird in der Tabelle `user_roles` gespeichert und bei jedem Login überprüft.

---

## 🧩 Tabellenstruktur & Beziehungen

### 1. `user_profiles`

Speichert die persönlichen Nutzerdaten:

* `id` (PK, = auth.uid())
* `vorname`, `nachname`
* `geburtsdatum`
* `matrikelnummer`

### 2. `user_roles`

Legt die Rolle des Nutzers fest:

* `user_id` (FK zu auth.users)
* `role` (z. B. `student`, `tutor`)

### 3. `projects`

Enthält alle Projektinformationen:

* `id` (PK)
* `name`, `status`, `startdatum`
* `owner_id` (FK zu `user_roles.user_id`)

### 4. `milestones`

Liste aller Meilensteine pro Projekt:

* `id`, `title`, `due_date`, `status`, `description`
* `project_id` (FK zu `projects`)

### 5. `milestone_files`

Dateien zu Meilensteinen (z. B. PDFs, Bilder):

* `id`, `milestone_id`, `path`, `name`
* S3 Bucket: `project-files`

### 6. `comments`

Kommentare zu Projekten:

* `id`, `content`, `project_id`, `user_id`
* `created_at`

---

## 🧠 Relationen (ER-Modell)

* Ein `user_profile` hat genau eine `user_role` - 1:1
* Ein `project` gehört zu einem `student` - 1:1
* Ein `project` hat viele `milestones` - 1:n
* Jeder `milestone` kann viele `milestone_files` enthalten - 1:n
* Jedes `project` kann viele `comments` enthalten - 1:n
* `comments.user_id` referenziert `user_profiles`, ein Nutzer kann mehrere Kommentare schreiben/lesen - 1:n

---

## 🛡️ Row-Level Security (RLS)

### Definition:

*Quelle: Google: 

Row-Level Security (RLS), oder Sicherheit auf Zeilenebene, ist ein Mechanismus, der in Datenbanken und Business Intelligence-Systemen verwendet wird, um den Zugriff auf Daten auf der Ebene einzelner Zeilen zu steuern. Anstatt Benutzern vollen Zugriff auf eine Tabelle zu gewähren, ermöglicht RLS, dass Benutzer nur die Zeilen sehen können, für die sie spezifische Berechtigungen haben

### Zielsetzung:

* Nur authentifizierte Nutzer dürfen CRUD-Operationen durchführen
* `tutor` darf alles sehen, aber nichts bearbeiten
* `students` dürfen nur eigene Daten sehen/bearbeiten/löschen

### Beispiele:

* `projects`: Studenten sehen nur eigene Projekte, Tutor\:innen sehen alle
* `milestone_files`: Nur Ersteller darf hochladen/löschen, Tutor\:innen sehen alle
* `comments`: Jeder darf schreiben, nur eigene bearbeiten/löschen

Alle Policies sind als `.json` im Projektordner unter `/supabase/policies.json` gespeichert.

---

## 🗂️ Bucket-Speicher

Dateien (z. B. Bilder, PDFs) werden im Supabase Bucket `project-files` gespeichert. Jeder Nutzer hat einen eigenen Unterordner nach dem Schema:

```
project-files/
  user/<user_id>/
    project/<project_id>/...
```

Uploads erfolgen direkt per Supabase Storage API.

Tutor\:innen erhalten Lesezugriff auf alle Dateien.

---

## ✅ Fazit

Die Datenstruktur ist konsistent, normalisiert und sicher durch RLS. Sie unterstützt sowohl individuelle Benutzerrechte als auch Teamfunktionen (z. B. Überblick durch Tutor\:innen).

Weiter geht's mit: [03\_API]([03_API](https://github.com/RusmirOmerovic/frontend-se/wiki/03_API))