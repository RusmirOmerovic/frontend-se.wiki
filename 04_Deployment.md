<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🚀 Deployment mit Vercel</h1><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Dieses Kapitel beschreibt den vollständigen Deploy-Prozess der Anwendung<span class="Apple-converted-space"> </span><em>frontend-se</em><span class="Apple-converted-space"> </span>mit<span class="Apple-converted-space"> </span><strong>Vercel</strong>. Ziel ist es, die Anwendung aus dem lokalen Entwicklungsstatus auf eine öffentlich zugängliche Domain zu bringen – mit Anbindung an Supabase, GitHub und einer sicheren .env-Verwaltung.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅ Voraussetzungen</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>GitHub-Repository:<span class="Apple-converted-space"> </span><a href="https://github.com/RusmirOmerovic/frontend-se">frontend-se</a></p></li><li><p>Supabase-Projekt inkl. aller Tabellen und Policies</p></li><li><p>Lokale Entwicklungsumgebung (Node.js, Vite etc.) ist eingerichtet</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🌐 Vercel Projekt anlegen</h2><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Anmelden unter</strong><span class="Apple-converted-space"> </span><a href="https://vercel.com/">https://vercel.com</a></p></li><li><p>„New Project“ klicken</p></li><li><p>Repository<span class="Apple-converted-space"> </span><code inline="">frontend-se</code><span class="Apple-converted-space"> </span>aus GitHub auswählen</p></li><li><p>Framework Preset:<span class="Apple-converted-space"> </span><code inline="">Vite</code></p></li><li><p>Root-Verzeichnis:<span class="Apple-converted-space"> </span><code inline="">/</code></p></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🔐 Umgebungsvariablen (.env)</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">In Vercel müssen folgende Variablen manuell gesetzt werden:</p>
Key | Beschreibung
-- | --
VITE_SUPABASE_URL | Supabase-Projekt-URL
VITE_SUPABASE_ANON_KEY | Supabase Public Anon Key
SUPABASE_SERVICE_ROLE_KEY | Server-seitiger Key für Admin-Operationen

<p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Diese findest du im Supabase-Dashboard unter:<br><strong>Project Settings &gt; API</strong></p><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>⚠️<span class="Apple-converted-space"> </span><code inline="">SUPABASE_SERVICE_ROLE_KEY</code><span class="Apple-converted-space"> </span>darf niemals im Client verwendet werden – wird hier nur für die serverseitige API<span class="Apple-converted-space"> </span><code inline="">/api/deleteUser</code><span class="Apple-converted-space"> </span>eingesetzt (Vercel Server Function).</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🛠️ Build Settings in Vercel</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Build Command</strong>:<span class="Apple-converted-space"> </span><code inline="">vite build</code></p></li><li><p><strong>Output Directory</strong>:<span class="Apple-converted-space"> </span><code inline="">dist</code></p></li></ul><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Diese Einstellungen erkennt Vercel bei Vite-Projekten automatisch.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📂 Deploy Ablauf (automatisiert)</h2><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Jeder Push auf den Branch<span class="Apple-converted-space"> </span><code inline="">main</code><span class="Apple-converted-space"> </span>triggert ein neues Deployment</p></li><li><p>Änderungen im Branch<span class="Apple-converted-space"> </span><code inline="">develop</code><span class="Apple-converted-space"> </span>oder<span class="Apple-converted-space"> </span><code inline="">testing</code><span class="Apple-converted-space"> </span>können via GitHub Actions gemerged werden</p></li><li><p>Live-Vorschau über<span class="Apple-converted-space"> </span><a href="https://frontend-se.vercel.app/">https://frontend-se.vercel.app</a></p></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">💡 Tipps</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Nutze GitHub Branches (<code inline="">develop</code>,<span class="Apple-converted-space"> </span><code inline="">main</code>) für eine saubere CI/CD-Pipeline</p></li><li><p>Setze Secrets niemals direkt in Quellcode ein</p></li><li><p>Verifiziere nach jedem Push die Live-Funktionalität und Konsolenausgaben</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧠 Hintergrundwissen</h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Vercel verwendet<span class="Apple-converted-space"> </span><strong>Serverless Functions</strong><span class="Apple-converted-space"> </span>für Dateien im Ordner<span class="Apple-converted-space"> </span><code inline="">api/</code></p></li><li><p>Die Datei<span class="Apple-converted-space"> </span><code inline="">api/deleteUser.js</code><span class="Apple-converted-space"> </span>wird als geschützte Backend-Funktion ausgeführt und löscht User-Accounts über den<span class="Apple-converted-space"> </span><code inline="">SUPABASE_SERVICE_ROLE_KEY</code></p></li><li><p>Die Authentifizierung auf Seiten von Supabase erfolgt durch JWTs, die über die<span class="Apple-converted-space"> </span><code inline="">supabase-js</code><span class="Apple-converted-space"> </span>Library abgewickelt werden</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅ Deployment abgeschlossen!</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Die Anwendung ist jetzt produktiv unter<span class="Apple-converted-space"> </span><a href="https://frontend-se.vercel.app/">https://frontend-se.vercel.app</a><span class="Apple-converted-space"> </span>verfügbar. 🚀</p># 🚀 Deployment mit Vercel

Dieses Kapitel beschreibt den vollständigen Deploy-Prozess der Anwendung *frontend-se* mit **Vercel**. Ziel ist es, die Anwendung aus dem lokalen Entwicklungsstatus auf eine öffentlich zugängliche Domain zu bringen – mit Anbindung an Supabase, GitHub und einer sicheren .env-Verwaltung.

---

## ✅ Voraussetzungen

* GitHub-Repository: [[frontend-se](https://github.com/RusmirOmerovic/frontend-se)](https://github.com/RusmirOmerovic/frontend-se)
* Supabase-Projekt inkl. aller Tabellen und Policies
* Lokale Entwicklungsumgebung (Node.js, Vite etc.) ist eingerichtet

---

## 🌐 Vercel Projekt anlegen

1. **Anmelden unter** [https://vercel.com/](https://vercel.com)
2. „New Project“ klicken
3. Repository `frontend-se` aus GitHub auswählen
4. Framework Preset: `Vite`
5. Root-Verzeichnis: `/`

---

## 🔐 Umgebungsvariablen (.env)

In Vercel müssen folgende Variablen manuell gesetzt werden:

| Key                         | Beschreibung                              |
| --------------------------- | ----------------------------------------- |
| `VITE_SUPABASE_URL`         | Supabase-Projekt-URL                      |
| `VITE_SUPABASE_ANON_KEY`    | Supabase Public Anon Key                  |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-seitiger Key für Admin-Operationen |

Diese findest du im Supabase-Dashboard unter:
**Project Settings > API**

> ⚠️ `SUPABASE_SERVICE_ROLE_KEY` darf niemals im Client verwendet werden – wird hier nur für die serverseitige API `/api/deleteUser` eingesetzt (Vercel Server Function).

---

## 🛠️ Build Settings in Vercel

* **Build Command**: `vite build`
* **Output Directory**: `dist`

Diese Einstellungen erkennt Vercel bei Vite-Projekten automatisch.

---

## 📂 Deploy Ablauf (automatisiert)

1. Jeder Push auf den Branch `main` triggert ein neues Deployment
2. Änderungen im Branch `develop` oder `testing` können via GitHub Actions gemerged werden
3. Live-Vorschau über [https://frontend-se.vercel.app/](https://frontend-se.vercel.app)

---

## 💡 Tipps

* Nutze GitHub Branches (`develop`, `main`) für eine saubere CI/CD-Pipeline
* Setze Secrets niemals direkt in Quellcode ein
* Verifiziere nach jedem Push die Live-Funktionalität und Konsolenausgaben

---

## 🧠 Hintergrundwissen

* Vercel verwendet **Serverless Functions** für Dateien im Ordner `api/`
* Die Datei `api/deleteUser.js` wird als geschützte Backend-Funktion ausgeführt und löscht User-Accounts über den `SUPABASE_SERVICE_ROLE_KEY`
* Die Authentifizierung auf Seiten von Supabase erfolgt durch JWTs, die über die `supabase-js` Library abgewickelt werden

---

## ✅ Deployment abgeschlossen!

Die Anwendung ist jetzt produktiv unter [https://frontend-se.vercel.app/](https://frontend-se.vercel.app) verfügbar. 🚀