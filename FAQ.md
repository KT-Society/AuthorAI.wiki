# FAQ

Kurzantworten auf die häufigsten Fragen. Die ausführlichen Fälle — inklusive Ursache und Lösung —
stehen in
[troubleshooting.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/troubleshooting.md).

## Generierung

**„Kein OPENROUTER_API_KEY … in der .env gefunden"**
Die Keys werden aus der **Root-`.env`** gelesen (nicht aus `packages/promptgen/.env`). Nach dem
Eintragen den Server neu starten — die Umgebung wird beim Start geladen. In den Einstellungen
zeigen Chips an, ob Tavily und der LLM-Anbieter erkannt wurden.

**„Bitte eine Model-ID angeben"**
Für die aktive Stufe ist kein Model gesetzt. Entweder in den Einstellungen ein Model pro Schritt
hinterlegen oder direkt im Assistenten in der oberen Leiste. Leer bedeutet: erbt das
Standard-Model.

**Die Vorschau bleibt leer, der Text kommt erst am Ende**
Dann liefert dein Anbieter kein Streaming (`stream: true` wird abgelehnt). Der Server fällt
automatisch auf den normalen Aufruf zurück — Ergebnis und Funktion sind identisch, es fehlt nur
das Mitlesen während der Generierung. Bei einem eigenen Anbieter die Base-URL prüfen.

**Der Ausbau erreicht die Ziel-Wortzahl nicht**
Der Server hängt bis zu drei Fortsetzungsrunden an (bis ≥ 90 % des Ziels). Bleibt es darunter,
liegt es meist am Model: für den Ausbau ein mittleres bis starkes Model wählen. Das Wortziel pro
Kapitel steht in der Detailansicht.

**Kapitelüberschriften werden plötzlich englisch**
Das ist Language-Drift bei langen Antworten. Der Language-Lock ist in allen Prompts verankert;
bleibt es trotzdem, ein sprachstärkeres Model für diese Stufe nehmen.

## Kanon & Kontinuität

**„Kein Manuskript-Text …" beim Ableiten von Fakten**
Gewollt: Aus einem Plan (Storyboard) lässt sich nichts belegen. Erst Kapitel schreiben (ein
Rohentwurf genügt), dann ableiten.

**Warum sind nach dem Scan weniger Vorschläge da als live?**
Live siehst du die **rohen** Vorschläge, nach dem Lauf die **belegten**. Verworfen werden
Vorschläge ohne wörtliches Zitat, Zitate, die nicht im Kapiteltext stehen, und Dubletten. Der
Dialog nennt beide Zahlen — der Kanon ist dadurch nachprüfbar statt geraten.

**Der Scan lief lange — kann ich unterbrechen?**
Ja. Übernimm, was da ist: Der erreichte Kapitelstand wird gespeichert, der nächste Lauf bietet
„bei Kapitel N weitermachen?" an. Übersprungene Kapitel werden als Warnung genannt.

## Struktur & Import

**„Storyboard ableiten" / „Szenen ableiten" ist ausgegraut**
Beide brauchen **Manuskript-Text** (mindestens ein Kapitel mit Rohtext oder Ausbau) und eine
**Model-ID für „Storyboard"**. Ohne beides bleiben die Knöpfe inaktiv.

**Der Import findet nur ein Kapitel**
Dann enthielt die Datei keine (wiederkehrenden) Überschriften. Kapitel im Markdown als
`## Kapitel 1: Titel` oder als eigene Zeile `Kapitel 1: Titel` markieren — beides wird erkannt.
Ohne Struktur wird der Text vollständig als **ein** Kapitel aufgenommen, nichts geht verloren.

## Daten

**Ich habe alles gelöscht — kommen die Einträge wieder?**
Nein. Eine bewusst geleerte Sammlung bleibt leer (auch nach einem Neustart). Neu ableiten kannst
du sie im Buch über „Storyboard ableiten" bzw. in „Charaktere" über „Figuren aus Manuskript
ableiten".

**Wo liegen meine Daten?**
In der lokalen SQLite-Datenbank `data/authorai.db` (im Repo-Root bzw. neben dem Binary) —
getrennt pro Profil. Zusätzlich lassen sich alle Profildaten in der App als **JSON** exportieren
und wieder importieren.

**Wie sichere ich den Stand?**
Zwei Ebenen: In der App das **Projekt-Backup** (JSON, pro Profil, für Umzüge). Für den kompletten
Arbeitsstand gibt es im Repository `backup/backup.py` — ein Skript, das den ganzen Workspace als
RAR/ZIP archiviert (ausführlich:
[development.md](https://github.com/KT-Society/AuthorAI/blob/main/docs/development.md)).
