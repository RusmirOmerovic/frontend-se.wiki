# 🔌 API & Datenfluss

Dieses Kapitel beschreibt die zentralen Datenflüsse zwischen Frontend und Supabase, inklusive aller wichtigen CRUD-Operationen, benutzerdefinierten Endpunkte und der Rolle von Sicherheitsmechanismen (z. B. Policies, auth.uid()).

---

## ⚙️ Kommunikation mit Supabase

Die React-App verwendet das **offizielle Supabase JS SDK**:

```js
import { createClient } from '@supabase/supabase-js';
const supabase = createClient(SUPABASE_URL, SUPABASE_KEY);
```

Alle Datenbankoperationen erfolgen über Methoden wie `select()`, `insert()`, `update()` und `delete()`.

---

## 🔐 Authentifizierung & Session-Handling

### Login/Signup:

```js
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'mail@example.com',
  password: 'password123',
});
```

### Aktuelle Session holen:

```js
const { data: { session } } = await supabase.auth.getSession();
```

Die UID aus der Session (`auth.uid()`) wird im gesamten System zur RLS-Absicherung verwendet.

---

## 📄 Profile & Rollen

Beim ersten Login wird automatisch ein Profil erstellt und eine Rolle gesetzt:

```js
await supabase.from('user_profiles').insert({ ... });
await supabase.from('user_roles').insert({ user_id, role });
```

Diese Einträge werden im `Dashboard` genutzt, um Rechte, Ansichten und Funktionen zu steuern.

---

## 📁 Projekte (projects)

### Projekte anzeigen:

```js
await supabase.from('projects').select('*');
```

*Studierende sehen nur eigene Projekte (via RLS), Tutor\:innen sehen alle.*

### Projekt anlegen:

```js
await supabase.from('projects').insert({ name, status, owner_id });
```

### Projekt aktualisieren:

```js
await supabase.from('projects').update({ name, status }).eq('id', projectId);
```

### Projekt löschen:

```js
await supabase.from('projects').delete().eq('id', projectId);
```

---

## 📌 Meilensteine (milestones)

Meilensteine sind direkt an Projekte gebunden (Foreign Key).

### Abrufen:

```js
await supabase.from('milestones').select('*').eq('project_id', id);
```

### Hinzufügen / Bearbeiten / Löschen:

Analog zu `insert()`, `update()`, `delete()` mit RLS-Bedingung: Projekt muss vom User sein.

---

## 🗂️ Dateien (milestone\_files)

Uploads laufen über Supabase Storage:

```js
const { data, error } = await supabase.storage
  .from('project-files')
  .upload(`project/${projectId}/${filename}`, file);
```

Tutor\:innen dürfen alle sehen, Studierende nur eigene Dateien. Auch Löschen erfolgt über `remove()`.

---

## 💬 Kommentare (comments)

Kommentare können von allen authentifizierten Usern erstellt und angezeigt werden. Nur eigene können bearbeitet oder gelöscht werden.

### Beispiel:

```js
await supabase.from('comments').insert({
  project_id,
  user_id,
  content: 'Super gemacht!'
});
```

RLS regelt Sichtbarkeit: Kommentare sind projektbasiert sichtbar für Projektinhaber\:innen und Tutor\:innen.

---

## 🧼 Account löschen

Ein API-Endpunkt unter `/api/deleteUser.js` löscht Auth-User via Service-Role-Key:

```js
await supabase.auth.admin.deleteUser(userId);
```

Frontend ruft diesen Server-Endpoint auf, um Accounts DSGVO-konform zu entfernen.

---

## 🔄 Zusammenfassung: Datenflüsse

* Alle Interaktionen laufen über Supabase SDK
* Die **UID** ist der zentrale Schlüssel für Policies
* Tutor\:innen haben erweiterten Lesezugriff
* CRUD-Operationen folgen klaren Pfaden
* Datei-Upload über Storage Bucket `project-files`
* Session-Management ist zentral für Navigation & RLS

Im nächsten Kapitel erklären wir den **Deployment-Prozess mit Vercel**.
