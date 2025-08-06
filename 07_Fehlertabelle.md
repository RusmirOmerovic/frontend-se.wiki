# 🛠️ 07 – Fehlertabelle & Problemlösungen

In diesem Abschnitt sind typische Fehler, Herausforderungen und Bugs aufgeführt, die während der Entwicklung des Projekts `frontend-se` aufgetreten sind – jeweils mit Beschreibung, Ursache und Lösung.

---

## 🔐 Authentifizierung & Session

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| Keine Session verfügbar | Beim Aufruf von `auth.getSession()` war `session` `null` oder `undefined`. | Sicherstellen, dass der Supabase Client korrekt initialisiert ist. Beim Mount der App `auth.getSession()` **asynchron** und **innerhalb `useEffect`** ausführen. |
| `user_roles` nicht angelegt | Nach Registrierung hat der User keine Rolle und sieht keine Daten. | In `assignRoleIfMissing()` nach dem Login prüfen, ob ein Eintrag in `user_roles` vorhanden ist. Wenn nicht: automatische Zuweisung anhand der E-Mail-Domain. |
| Registrierung funktioniert nicht zuverlässig | Nutzer werden in Supabase `auth.users` angelegt, aber nicht direkt im Dashboard sichtbar. | `.onAuthStateChange()` oder `auth.getSession()` verwenden, um Zustand nach erfolgreicher Registrierung abzurufen. Optional Serverzeit abwarten oder Verzögerung einbauen. |

---

## 👥 Rollenbasierte Anzeige

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| Projekte/Kommentare werden nicht angezeigt | Die Policies erlauben keinen Zugriff, da `auth.uid()` nicht zum Projekt passt. | `select`-Policy prüfen: `projects.owner_id = auth.uid()` oder `EXISTS(SELECT ... FROM user_roles WHERE role = 'tutor')`. |
| Tutor sieht keine Inhalte | Rolle wurde nicht korrekt zugewiesen (z. B. bei falscher E-Mail-Domain). | Temporäre Änderung: `@web.de` als Tutor-Domain setzen. In Produktion wieder zurück auf `@iu.org`. |
| Buttons (z. B. Löschen) fehlen bei Studierenden | Abfrage z. B. `user.id === ownerId` oder `role === "student"` ist nicht korrekt gesetzt. | Übergabe der Props `role`, `user`, `ownerId` an Unterkomponenten prüfen. Fallback-Checks hinzufügen. |

---

## 🗃️ Datenverwaltung

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| Eingaben werden nicht gespeichert | Supabase `.insert()` oder `.update()` schlägt still fehl. | `.throwOnError()` oder Fehlerprüfung nach jedem Insert/Update einbauen. Oft liegt es an fehlenden Foreign Keys oder `null`-Feldern. |
| Daten sind im Dashboard leer | `useEffect()` führt `fetch()` aus, bevor `user` oder `role` verfügbar sind. | Einbau von Abbruchbedingungen: `if (!user || !role) return;`. |
| Kommentare erscheinen ohne Autor | Join auf `user_profiles` fehlt oder liefert kein Ergebnis. | In `supabase.from("comments").select("*, user_profiles(...)")` sicherstellen, dass Foreign Key korrekt ist und `user_id` verbunden ist. |

---

## 🧨 Auth-User löschen

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| `auth.admin.deleteUser()` schlägt fehl | Nur mit Service Role Key erlaubt. | Löschen über `/api/deleteUser` Route, die mit dem Supabase-Admin-Key aufgerufen wird (Server-side!). |
| Daten bleiben nach Löschung erhalten | Nur `auth.users` wird gelöscht, aber nicht `projects`, `milestones`, etc. | Vor dem Auth-Löschaufruf alle Tabellen per `delete().eq(...)` durchgehen. Siehe Funktion `handleDeleteAccount()` im Dashboard. |

---

## ☁️ Storage / Dateiupload

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| Dateien nicht sichtbar | Datei-Pfad oder Bucket-Zugriffsrechte sind nicht korrekt. | Sicherstellen, dass die Policy auf `storage.objects` Zugriff für `project-files` und `auth.uid()` erlaubt. |
| Tutor kann keine Dateien sehen | Nur `owner === auth.uid()` erlaubt Zugriff. | Zusätzliche Policy einbauen mit `EXISTS(SELECT 1 FROM user_roles WHERE role = 'tutor')`. |

---

## 🧠 Weitere Hinweise

| Problem | Beschreibung | Lösung |
|--------|--------------|--------|
| Projekt-Metadaten sind unklar strukturiert | Kein fester Platz für Teamname, Vision etc. | Erste Zeile in `milestones` oder separates `project_meta` Feld nutzen. |
| UI zeigt falsche Inhalte an | Zustand (`state`) nicht aktuell bei Wechsel oder Löschung. | Nach jeder Aktion (`insert`, `update`, `delete`) `fetch()` neu auslösen. Oder mit Optimistic UI arbeiten. |
| Policy-Änderungen greifen nicht | Änderungen im Supabase-Dashboard werden nicht übernommen. | Sicherstellen, dass Policies gespeichert sind. Manchmal muss das Projekt neu deployed oder neu verbunden werden. |

---

Diese Liste kann im Verlauf des Projekts erweitert werden. Ziel ist es, alle Stolpersteine sichtbar und nachvollziehbar zu dokumentieren.
