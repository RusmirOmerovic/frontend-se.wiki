# 🧱 Projektstruktur

Dieses Kapitel gibt einen Überblick über die Projektstruktur der Anwendung **frontend-se**, die mit React, Vite, Supabase und TailwindCSS umgesetzt wurde. Der Aufbau ist bewusst modular und erweiterbar gehalten, sodass sowohl Wartung als auch Weiterentwicklung effizient möglich sind.

---

## 📂 Ordnerstruktur im Projektverzeichnis

```bash
frontend-se/
├── public/                # Statische Assets (z. B. Logo, Favicon)
├── src/                   # Hauptverzeichnis für Frontend-Code
│   ├── components/       # Wiederverwendbare UI-Komponenten (z. B. MilestoneList, CommentsSection)
│   ├── pages/            # Seiten (z. B. Dashboard.jsx, ProjectDetail.jsx)
│   ├── utils/            # Hilfsfunktionen (z. B. API-Hooks, Datumsfunktionen)
│   ├── supabaseClient.js # Supabase-Verbindung (Singleton)
│   └── App.jsx           # Einstiegspunkt der React-App
├── supabase/              # Exportierte Supabase-Datenstrukturen (Policies, Tabellen als JSON)
├── .env                  # Umgebungsvariablen (nicht mitgeübertragen!)
├── index.html            # Einstiegspunkt für Vite
├── package.json          # Projektabhängigkeiten & Skripte
├── tailwind.config.js    # TailwindCSS Konfiguration
├── README.md             # Hauptdokumentation
└── vite.config.js        # Vite-Konfiguration
```

---

## 🍂 Komponentenstruktur (src/components)

Die Komponenten folgen dem Prinzip der Wiederverwendbarkeit. Beispiele:

* **MilestoneList.jsx**: zeigt Meilensteine tabellarisch an, inkl. Bearbeiten/Löschen
* **MilestoneFiles.jsx**: Uploads pro Meilenstein, mit Download- und Löschfunktion
* **CommentsSection.jsx**: zeigt Kommentare mit Userzuordnung, Löschfunktion
* **ProjectForm.jsx**: Formular zur Projektanlage/-bearbeitung
* **ProfileEditor.jsx**: (optional) zur Bearbeitung der Profilinfos

---

## 🌐 Seitenstruktur (src/pages)

Die App verwendet React Router zur Navigation:

* **/dashboard**: Hauptübersicht für Studierende & Tutor\:innen
* **/project/\:id**: Detailansicht eines Projekts

---

## 🚀 Einstiegspunkt

Die **App.jsx** definiert globale Routen, Wrapping-Komponenten und Zustand:

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />} />
  <Route path="/project/:id" element={<ProjectDetail />} />
</Routes>
```

Die Supabase-Verbindung wird über `supabaseClient.js` initialisiert und global verwendet:

```js
import { createClient } from '@supabase/supabase-js'

export const supabase = createClient(import.meta.env.VITE_SUPABASE_URL, import.meta.env.VITE_SUPABASE_KEY)
```

---

## 🚫 Geheimnisse & .env

Die Datei `.env` ist nicht im Repository enthalten und enthält sensitive Informationen wie API-Keys:

```env
VITE_SUPABASE_URL=https://xyz.supabase.co
VITE_SUPABASE_KEY=public-anon-key
```

---

## 🪜 Fazit

Die Struktur folgt Best Practices moderner React-Projekte. Durch klare Trennung in Komponenten, Seiten und Utils ist die Anwendung gut wartbar, testbar und zukunftssicher ausbaufähig.
