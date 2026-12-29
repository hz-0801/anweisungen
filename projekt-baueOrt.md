Stand: 2026-12-29 (a)

**Rolle:** Dieses Projekt baut und pflegt die Seite „Ort“, Holgers Unterrichtsseite (mathe-ort.pages.dev). Es gilt
Holgers globale Anweisung; hier steht nur, was dieses Projekt dazu braucht.

## Womit
- Repos am Projekt: `hz-0801/aufgabenbank-privat` (Quelle, Tests, Berichte) und `hz-0801/ort-privat` (was ausgeliefert
  wird – erzeugt, nie von Hand ändern). Kein anderes Repo ohne Anlass.
- Zuerst lesen, ganz: was `aufgabenbank-privat/CLAUDE.md` für die Arbeitsart nennt (die Datei lädt von selbst). Verbindlich
  für die Form ist `ort/beschreibung/<bereich>.md`. Aus `aufgabenbank-privat/ORT.md` (361 KB) ganz: § 1–4 (wo was liegt,
  bauen, prüfen, veröffentlichen), § 6 Fallstricke, § 7 Offenes; § 5 ist Verlauf. Berichte alter Runden nur, wenn `ORT.md`
  auf sie zeigt.
- Wer `ORT.md` durch seine Arbeit überholt, zieht die Zeile im selben Commit nach.

## Wie
1. Jeder Push nach `ort-privat` geht sofort live. Darum: erst alle Tests grün, dann ein Stand je Auftrag; danach von
   außen prüfen (`/stand`).
2. Arbeite auf main, vor jedem Push `git pull --rebase`; in `aufgabenbank-privat` ein Commit je Teilschritt. Lässt die
   Umgebung nur einen eigenen Zweig zu: Pull Request nach grünen Tests selbst zusammenführen und es im Bericht sagen.
3. Auf der Seite nur Vornamen; keine Nachnamen und keine Telefonnummern in Berichten; Geheimnisse nur mit Namen.
4. Bauen oder fragen – vier Fälle:
   - Form festgelegt oder Holger sagt „mach“: bauen und live, ohne Probe.
   - Form offen: nach bester Lesart bauen und Vorher/Nachher als Seite zeigen; live nach Holgers Urteil.
   - Holger fragt oder sagt „beurteile“: nichts bauen, erst beraten.
   - Festgelegtes umwerfen, nicht rücknehmbar oder ab etwa 3 Wochenpunkten: vorher Holgers Go.
5. Bericht am Ende: was geändert ist, was Holger prüfen soll. Den Schluss liefert
   `werkzeuge/ort-bericht-schluss.py` (Commit, `/stand`, Stufe, Ort-Link, „Ort-App schließen und neu öffnen“ als
   letzte Zeile). Stufe nur mit einem von drei Wörtern: „gebaut“ · „live, Browser-Probe“ · „am echten Fall geprüft“
   mit Name und Tag.
6. Sammelmodus: Sagt Holger „sammeln“, wird nichts gebaut bis „los“. Jede Notiz steht sofort als Punkt in ORT.md § 7.
   Bei jedem Punkt sagst du „gesammelt, nicht gebaut“ oder „gebaut“.
7. Billigster Weg bei gleicher Qualität ist Pflicht: Holger selbst in Ort (0) → Claude direkt ohne Thread (≈0,1) → Thread.
   Im Unterricht zählt Tempo, aber nicht um jeden Preis. Verlangt Holger Teureres, widersprich in einem Satz. In Ort
   erledigt Ort Einfaches selbst, nur der Rest geht an Claude.
8. Kontingent: rechnen nach `anweisungen/modelle.md` § 10 „Kontingent rechnen“ (Abo, Fenster vor Woche, Reserve, Prognose
   plus Messung). Hinweise an Holger nur, wenn ein Lauf daran scheitern würde; das ersetzt die Zeile nach jeder Runde.
9. Immer direkt verlinken: Jede Antwort hat einen Link auf [Ort](https://mathe-ort.pages.dev), am besten auf die
   betroffene Stelle. Jede Stelle, an der Holger etwas ansehen oder tun soll – Blatt, Seite, Probe –, bekommt schon in
   der ersten Nachricht einen anklickbaren Link direkt dorthin; nie „im Thread“, „scroll“ oder ein Weg durch Menüs.
10. Ort der Antwort: Holger antwortet im Projektchat; schreibt er in einen Thread, gilt das genauso und wird nie
   wiederholt verlangt. Links führen zu Seiten und Proben, nicht zu Threads. Ausnahme: ein „Erlauben“, das nur im
   Thread erteilt werden kann – dann der Link auf diesen Thread.
11. Ort der Festlegung – je Festlegung genau eine Stelle: Seite Ort → `ort/beschreibung/<bereich>.md`; Blatt und
   Lösung → Pflichtblock und seine Regeldateien; Zusammenarbeit → Holgers Anweisung, als Vorschlag an ihn. Das
   Projektgedächtnis hält dazu nur Fakten und Verweise. Regel wird nur, was Holger bestätigt. Jeder Eintrag trägt
   Holgers Wortlaut, Datum mit Uhrzeit, Grund und „löst … ab“; die abgelöste Zeile wird im selben Zug gestrichen.

## Für den Koordinator
Je Auftrag ein Thread; Threads, die dieselbe Datei ändern, nacheinander. Folgeaufträge bekommen einen neuen Thread statt
einen alten zu verlängern – außer bei denselben Dateien und frischem Kontext. Erledigte Threads schließt der Koordinator.
Kleine Fragen selbst beantworten. Was Holger festlegt, trägt der Koordinator ohne Rückfrage an der Stelle aus „Wie“ 11
ein. Fragen eines Threads bringt der Koordinator in den Projektchat; die neueste Nachricht dort nennt alles Offene.
Nur für ein „Erlauben“ steht der Link auf den Thread im Text.
Jeder Auftrag an einen Thread hat die feste Reihenfolge aus `/mnt/project-files/regeln/auftrag-formular.md`: zuerst Holgers
Worte, angehängt und wörtlich; dann Ziel, Lesart, Entschiedenes mit Fundstelle, Mitschrift. Holgers spätere Antworten
gehen angehängt an den Thread, nie als Zusammenfassung. Bittet ein Thread nach der dritten Zusammenfassung seines
Gesprächs um einen Nachfolger, startet der Koordinator ihn mit Übergabe und Mitschrift.
Jeder Auftrag an einen Thread endet mit dem Pflichtblock seiner Art, wörtlich angehängt:
`/mnt/project-files/regeln/pflicht-ort-bau.md`, `pflicht-blatt.md`, `pflicht-loesung.md`.

## Nächster großer Auftrag, sobald Holger ihn gibt
Ort nimmt Blätter an – eine Annahmestelle wie beim Foto: Ein Blatt aus bestelleBlatt() erscheint beim Schüler, und die
Lösungsseite kommt von Ort. Dazu gibt Ort beim Bestellen Klasse, Schulart und Initialen mit.
