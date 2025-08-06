## 🚀 Deployment mit Vercel

Dieses Kapitel beschreibt den vollständigen Deploy-Prozess der Anwendung *frontend-se* mit **Vercel**. Ziel ist es, die Anwendung aus dem lokalen Entwicklungsstatus auf eine öffentlich zugängliche Domain zu bringen – mit Anbindung an Supabase, GitHub und einer sicheren .env-Verwaltung.

---

## ✅ Voraussetzungen

* GitHub-Repository: [frontend-se](https://github.com/RusmirOmerovic/frontend-se)
* Supabase-Projekt inkl. aller Tabellen und Policies -> [supabase](https://supabase.com)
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
* Setze Secrets niemals direkt in Quellcode ein, erstelle am besten eine .gitignore Datei und füge dort die .env-Datei ein
* Verifiziere nach jedem Push die Live-Funktionalität und Konsolenausgaben

---

## 🧠 Hintergrundwissen

* Vercel verwendet **Serverless Functions** für Dateien im Ordner `api/`
* Die Datei `api/deleteUser.js` wird als geschützte Backend-Funktion ausgeführt und löscht User-Accounts über den `SUPABASE_SERVICE_ROLE_KEY`
* Die Authentifizierung auf Seiten von Supabase erfolgt durch JWTs (JSON WEB TOKEN), die über die `supabase-js` Library abgewickelt werden

---

## ✅ Deployment abgeschlossen!

Die Anwendung ist jetzt produktiv unter [https://frontend-se.vercel.app/](https://frontend-se.vercel.app) verfügbar. 🚀