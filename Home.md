# AuthorAI

Eine vollständige, **lokal laufende Autoren-Werkbank**: von der Buchidee über Storyboard,
Rohentwurf und Ausbau bis zur Kohärenz- und Stilprüfung — mit Charakteren, Weltenbau, Kanon,
Plot-Board, Recherche, Cover und Export.

```
Idee → Storyboard → Rohentwurf (~500 W) → Ausbau (3.000–5.000 W) → Kohärenz → Stil
```

Alles läuft auf deinem Rechner. Ein Bun-Server liefert Oberfläche und API aus; die Inhalte liegen
in einer lokalen **SQLite-Datenbank**, getrennt **pro Profil**. Es gibt keinen Cloud-Zwang und
keine Konten.

> **Diese Wiki ist die Eingangstür, nicht das Handbuch.** Die vollständige Dokumentation liegt im
> Repository unter [`docs/`](https://github.com/KT-Society/AuthorAI/tree/main/docs) — sie ist die
> einzige Quelle der Wahrheit und wird mit jeder Änderung gepflegt. Hier steht nur, was man zum
> Loslegen braucht.

## Loslegen

- **[Installation](Installation)** — drei Wege: Entwicklung, fertiges Binary, Installer
- **[FAQ](FAQ)** — die häufigsten Stolpersteine in Kurzform
- **[Roadmap](Roadmap)** — was als Nächstes kommen kann

## Wenn du mehr wissen willst

| Thema | Dokument |
| --- | --- |
| Alle Funktionen im Überblick | [README](https://github.com/KT-Society/AuthorAI#readme) |
| Die Stufen der Buch-Erzeugung im Detail | [pipeline.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/pipeline.md) |
| Architektur, Schichten, Grenzen | [architecture.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/architecture.md) |
| Alle HTTP-Routen mit Payloads | [api.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/api.md) |
| Typen, Felder, Persistenz-Keys | [data-model.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/data-model.md) |
| `.env`, Modelle pro Stufe, Einstellungen | [configuration.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/configuration.md) |
| Wenn etwas klemmt | [troubleshooting.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/troubleshooting.md) |
| Was sich wann geändert hat | [changelog.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/changelog.md) |
| Beitragen | [CONTRIBUTING.md](https://github.com/KT-Society/AuthorAI/blob/main/CONTRIBUTING.md) |

## Grundsätze

- **Lokal zuerst**: keine erzwungene Cloud, offline-fähig, Daten bleiben auf dem Rechner.
- **Austauschbar**: jeder externe Dienst (LLM, Recherche, Bilder) ist konfigurierbar und optional.
- **Keys bleiben serverseitig**: API-Schlüssel verlassen den Server nie Richtung Browser und
  landen nie in Logs oder Fehlermeldungen.
