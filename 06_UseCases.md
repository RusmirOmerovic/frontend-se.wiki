### ✅ 06 – Anwendungsfälle (Use Cases)

In diesem Abschnitt werden typische Anwendungsfälle der Webanwendung *frontend-se* beschrieben. Die Szenarien zeigen auf, wie unterschiedliche Rollen mit dem System interagieren und welche Funktionalitäten im Alltag relevant sind.

---

## 👨‍🎓 Studierende (Rolle: `student`)

### 🟢 Projekt anlegen

**Ziel**: Ein neues Projekt starten

* Formular im Dashboard öffnen
* Titel, Beschreibung, Start-/Enddatum und Status eingeben
* Speichern → neues Projekt erscheint in der Übersicht

### 🟡 Meilensteine hinzufügen

**Ziel**: Arbeitsschritte strukturieren

* In der Projekt-Detailansicht Meilenstein anlegen (Titel, Beschreibung, Fälligkeit, Status)
* Bei Bedarf Dateien hochladen, zum zugehörigen Meilenstein (z. B. Abgabe, Screenshot, PDF, Video)

### 🔵 Kommentare verfassen

**Ziel**: Rückfragen oder Statusmeldungen hinterlassen

* In der Projektansicht Kommentar schreiben (Textfeld + Button)
* Kommentar erscheint sofort mit Zeitstempel und Name
* Eigene Kommentare können gelöscht werden

### 🔴 Projekt löschen

**Ziel**: Ein Projekt wird nicht weiterverfolgt

* Im Dashboard Button „Löschen“ klicken
* Projekt wird samt Meilensteinen, Kommentaren und Dateien entfernt

### 🧨 Account löschen

**Ziel**: Vollständige Datenlöschung

* Button im Dashboard klicken
* Alle Daten + Authentifizierung werden gelöscht (per Supabase Function + Service Role Key)

---

## 🎓 Tutor\:innen (Rolle: `tutor`)

### 🟢 Projekte einsehen

**Ziel**: Überblick über studentische Projekte erhalten

* Alle Projekte im Dashboard sichtbar (Rollenlogik im Frontend)
* Kein Bearbeiten möglich, nur Lesezugriff

### 🔵 Meilensteine und Dateien prüfen

**Ziel**: Fortschritte kontrollieren

* In Detailansicht Meilensteine einsehbar
* Dateien pro Meilenstein durchklickbar

### 🟣 Kommentare lesen und beantworten

**Ziel**: Rückmeldungen geben oder Fragen stellen

* Kommentarbereich verfügbar
* Eigene Kommentare möglich (werden nicht bearbeitbar, aber sichtbar gespeichert)

---

## 🧪 Testfälle für Prüfung

| ID  | Anwendungsfall                             | Erwartetes Ergebnis                                           |
| --- | ------------------------------------------ | ------------------------------------------------------------- |
| UC1 | Student erstellt Projekt                   | Projekt ist im Dashboard sichtbar                             |
| UC2 | Student lädt Datei hoch                    | Datei erscheint im Bucket & Milestone-Ansicht                 |
| UC3 | Tutor ruft Projekt eines anderen Users auf | Detailansicht ist lesbar, keine Editierfunktionen             |
| UC4 | Kommentar wird gespeichert                 | Kommentar sichtbar mit Namen und Zeitstempel                  |
| UC5 | Student löscht eigenes Projekt             | Alle verknüpften Daten (Milestones, Files, Comments) sind weg |
| UC6 | Account löschen                            | Kein Login mehr möglich, Daten gelöscht                       |

---

## ⚠️ Sicherheitshinweise

* Alle Interaktionen sind durch RLS Policies geschützt
* Es gibt keine Möglichkeit für unautorisierte Aktionen (z. B. Löschen fremder Projekte)
* Der Zugriff erfolgt ausschließlich über authentifizierte Supabase-User

---

Weiter zu [07\_Fehlertabelle]([07_Fehlertabelle](https://github.com/RusmirOmerovic/frontend-se/wiki/07_Fehlertabelle))