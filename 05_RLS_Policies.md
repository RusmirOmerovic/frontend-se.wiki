# 🛡️ RLS Policies (Row-Level Security)

Row-Level Security (RLS) in Supabase ermöglicht eine feingranulare Zugriffskontrolle auf Daten. In diesem Projekt wurden alle Tabellen durch RLS abgesichert und gezielt durch **Policies** gesteuert. Das Ziel: Jeder Nutzer darf nur auf die Daten zugreifen, die seiner Rolle oder seinem Besitz entsprechen.

---

## 🔒 Warum RLS?

RLS sorgt dafür, dass z. B. Studierende nur ihre eigenen Projekte sehen oder bearbeiten können, während Tutor\:innen Leserechte auf alle Projekte haben – ohne den Code oder die API dafür anpassen zu müssen. Das Verhalten wird direkt in der Datenbank geregelt.

---

## 👥 Rollenbasierte Steuerung

Zugriffsrechte wurden durch die Tabelle `user_roles` definiert. Dort wird jeder Benutzer bei der Registrierung automatisch als `student` oder `tutor` gekennzeichnet.

```sql
-- Beispielhafte Rollen-Policy
SELECT *
FROM user_roles
WHERE user_id = auth.uid();
```

---

## 📁 Beispielhafte Policies

Im Folgenden einige zentrale RLS-Policies:

### 📌 Projekte

```sql
-- Studierende sehen nur ihre Projekte, Tutor:innen sehen alle
CREATE POLICY "select_projects" ON public.projects
  FOR SELECT TO authenticated
  USING (
    (auth.uid() = owner_id)
    OR EXISTS (SELECT 1 FROM user_roles WHERE user_roles.user_id = auth.uid())
  );
```

### 🧱 Meilensteine

```sql
-- Nur Besitzer-Projektzugriff
CREATE POLICY "update_ms" ON public.milestones
  FOR UPDATE TO authenticated
  USING (
    EXISTS (
      SELECT 1 FROM projects
      WHERE projects.id = milestones.project_id
        AND projects.owner_id = auth.uid()
    )
  );
```

### 💬 Kommentare

```sql
-- Jeder kann Kommentare zu sichtbaren Projekten hinzufügen
CREATE POLICY "insert_cmm" ON public.comments
  FOR INSERT TO authenticated
  WITH CHECK (
    user_id = auth.uid()
  );

-- Kommentar nur löschen, wenn von sich selbst
CREATE POLICY "delete_cmm" ON public.comments
  FOR DELETE TO authenticated
  USING (
    user_id = auth.uid()
  );
```

---

## 🗄️ Buckets (Storage)

Auch der Zugriff auf hochgeladene Dateien im Bucket `project-files` wurde über RLS geregelt:

```sql
-- Studierende dürfen nur auf eigene Dateien zugreifen
CREATE POLICY "select_data" ON storage.objects
  FOR SELECT TO authenticated
  USING (
    bucket_id = 'project-files'
    AND auth.uid() = owner
  );

-- Tutor:innen dürfen auf alle Dateien zugreifen
CREATE POLICY "select_tutors_data" ON storage.objects
  FOR SELECT TO authenticated
  USING (
    bucket_id = 'project-files'
    AND (
      auth.uid() = owner
      OR EXISTS (
        SELECT 1 FROM user_roles
        WHERE user_roles.user_id = auth.uid()
        AND user_roles.role = 'tutor'
      )
    )
  );
```

---

## 📦 JSON-Export der Policies

Alle aktiven Policies sind im Repository im Ordner `supabase/policies.json` gespeichert und können automatisch über Skripte dokumentiert oder geprüft werden.

---

## 🧪 Teststrategie

Die RLS-Policies wurden in verschiedenen Rollen-Konstellationen getestet (Student\:in, Tutor\:in, nicht eingeloggt) – sowohl über Supabase Studio als auch durch das Live-Frontend.

---

RLS bildet das Sicherheits-Fundament der Anwendung – direkt auf Datenbankebene. Änderungen in der App wirken sich nie auf die Datenzugriffsrechte aus.

🧠 **Tipp**: In Supabase Studio lassen sich Policies pro Tabelle einfach einsehen, testen und aktivieren/deaktivieren.
