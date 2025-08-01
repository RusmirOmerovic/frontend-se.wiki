# 📦 Projektstatus: SE-Fallstudien-Tool (Stand: 01.08.2025)

## 🎯 Projektziel
Ein System zur Unterstützung von Studierenden und Tutor:innen bei der Durchführung von Software-Engineering-Fallstudienprojekten. Fokus: Automatisierung, Benutzerfreundlichkeit und moderne Tools. 

Hier soll das Frontend zur Projektübersicht, hauptsächlich für Tutoren gedacht, entstehen. 

## ⚙️ Technologien
- **Frontend:** React + Vite
- **Backend:** Supabase (PostgreSQL, Auth, Storage)


---

## ✅ Umgesetzte Funktionen

### 🔐 Benutzerverwaltung
- Registrierung, Login, Logout mit Supabase Auth
- Rollenvergabe nach E-Mail-Domain (Student / Tutor)
- E-Mail-Verifizierung mit Weiterleitung zu `/verify`
- Speicherung von Profildaten (`user_profiles`)

### 🗂 Projekt-Dashboard
- Rollenbasiertes Dashboard
  - Studenten: eigene Projekte
  - Tutoren: alle Projekte
- Projekte anlegen inkl. Datei-Upload (PDFs etc.)
- Kommentarbereich für Tutor-Feedback (sichtbar für alle)
- Profil bearbeiten (auch separat via /profil)

### 🗃 Datenbank
- Tabellen: `user_profiles`, `user_roles`, `projects`, `milestones`
- RLS aktiviert mit spezifischen Zugriffsrechten
- Upload-Pfade im Supabase Storage vorbereitet

### 🧪 Tests & Userflow
- Erfolgreiche Tests mit mehreren Nutzertypen
- Fehlerbehandlung bei RLS-Verstößen implementiert

---

## 🚧 Noch offen / Geplant

### 🔜 Nächste Features
- Meilenstein-Verwaltung (`milestones`) pro Projekt
- Fortschrittsanzeige und Bearbeitung von Meilensteinen
- Datei-Upload finalisieren (Storage-Logik, Dateiname mit ID)
- Bearbeiten / Löschen von Projekten fertigstellen
- Tutor-Projektübersicht als Tabelle ("could") 
- Export (CSV, PDF) pro Projekt (optional)

---

## 🧠 Learnings & Erkenntnisse

- Supabase RLS ist mächtig, aber anfangs trickreich → klare `auth.uid()` Policies nötig
- Rollenlogik besser **nicht beim Insert**, sondern **nach Verifizierung**
- Authentifizierung über Domains ist einfach, aber erweiterbar
- GitHub Template-Repos + Bash = super Booster für Projektstart
- MVP-Fokus ist essenziell – weniger "Perfekt", mehr "Es funktioniert"

---

## ❗ Einblick in typische Fehler/Probleme (gelöst)

| Fehlerbeschreibung | Ursache | Lösung |
|--------------------|---------|--------|
| `violates RLS policy for user_roles` | Kein Insert erlaubt | `user_id = auth.uid()` Policy ergänzt |
| `meilensteine` Spalte fehlt | Feld wurde gelöscht | auf `milestones`-Tabelle ausgelagert |
| `ProfileEditor` nicht gefunden | Kein Import in `Dashboard.jsx` | `import ProfileEditor` ergänzt |

---

## 👨‍💻 Team
- **Michael N.W., Niklas T. Rusmir O.** – Architektur, Bash, Frontend, Supabase
- **GPT-4** – Dokumentation, Projektstruktur, technisches Coaching

---

