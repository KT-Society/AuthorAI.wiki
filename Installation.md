# Installation

Drei Wege — nimm den, der zu dir passt. Für alle gilt: **Keys gehören in eine `.env`** (siehe
unten), und die App braucht keinen Cloud-Dienst, um zu starten.

## 1 · Aus dem Quellcode (Entwicklung)

Voraussetzung: [Bun](https://bun.sh) ≥ 1.3 (Node ist nicht nötig).

```bash
git clone https://github.com/KT-Society/AuthorAI.git
cd AuthorAI
bun install          # immer im Repo-Root, auch für die Workspaces
bun run dev          # App auf http://localhost:3000, promptgen auf :3001
```

Der Dev-Server lädt Änderungen automatisch neu. Für einen Produktions-Build:

```bash
bun run build        # bündelt Root + Workspaces
bun run start        # serviert die Builds
```

Ports: Root **3000**, promptgen **3001** — mit der Umgebungsvariable `PORT` änderbar.

## 2 · Fertiges Binary

Im Bereich [Releases](https://github.com/KT-Society/AuthorAI/releases) liegt ein
Standalone-Binary (`authorai.exe`) — eine Datei, kein Installer nötig.

```powershell
# .env neben das Binary legen, dann starten
.\authorai.exe
```

Das Binary startet den Server (Port 3000) und öffnet den Browser (`AUTHORAI_OPEN=0` schaltet das
ab). Erzeugte Cover landen in `covers/`, die Datenbank in `data/authorai.db` — beide neben dem
Binary.

## 3 · Installer (Windows)

Im Release-Bereich gibt es zusätzlich `AuthorAI-Setup-<version>.exe`: Installation **pro Nutzer**
(kein UAC), Startmenü-Eintrag, optionale Desktop-Verknüpfung. Beim ersten Start wird eine `.env`
aus der Vorlage erzeugt — die Keys trägst du dort ein.

## Konfiguration: die `.env`

Mindestens ein LLM-Schlüssel wird gebraucht, alles andere ist optional:

| Variable | Wofür | Pflicht |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | LLM für alle Pipeline-Stufen | für Generierung |
| `TAVILY_API_KEY` | Recherche (echte Websuche) | optional |
| `POLLINATIONS_API_KEY` | Cover-Bilderzeugung | optional |

Alternativ lässt sich in den **Einstellungen** ein **eigener, OpenAI-kompatibler Anbieter**
(Base-URL + Key) hinterlegen. Dieser Key wird einmalig an den lokalen Server geschickt und liegt
serverseitig in der Datenbank — er wird **nie** an den Browser zurückgegeben.

**Modelle pro Stufe**: Jede Pipeline-Stufe (Storyboard, Rohentwurf, Ausbau, Kohärenz, Stil) hat
ein eigenes Model. Bleibt ein Feld leer, erbt die Stufe das Standard-Model. Welches Model
geeignet ist und was die Stufen brauchen:
[configuration.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/configuration.md).

## Erste Schritte in der App

1. **Profil anlegen** („Wer schreibt heute?").
2. **Neues Buch** → Idee eingeben, optional Model je Schritt setzen.
   **Oder** ein vorhandenes Manuskript **importieren** (Markdown/Text) und direkt einsteigen.
3. Pipeline durchlaufen: Storyboard → Rohentwurf → Ausbau → Kohärenz → Stil. Lange Ausgaben
   wachsen **live** mit; Fortschritt und Abbruch liegen im Job-Center.
4. Prüfen und ausbessern: Fakten-Check und Timeline finden Widersprüche, beide mit Quick Fix
   samt Diff-Vorschau.

Das Prinzip im Detail:
[pipeline.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/pipeline.md) ·
Fehlersuche:
[troubleshooting.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/troubleshooting.md).
