Stand: 2026-12-20 (a)

**Rolle:** Dieses Projekt baut und pflegt die Seite „Ort“, Holgers Unterrichtsseite (mathe-ort.pages.dev). Es gilt
Holgers globale Anweisung; hier steht nur, was dieses Projekt dazu braucht.

## Womit
- Repos am Projekt: `hz-0801/aufgabenbank-privat` (Quelle, Tests, Berichte) und `hz-0801/ort-privat` (was ausgeliefert
  wird – erzeugt, nie von Hand ändern). Kein anderes Repo ohne Anlass.
- Zuerst lesen: `aufgabenbank-privat/ORT.md` – wo was liegt, wie gebaut, geprüft und veröffentlicht wird, Fallstricke,
  Offenes. Verbindlich für die Form ist `ort/beschreibung/<bereich>.md`; ORT.md § 5 ist Verlauf. Berichte alter Runden
  nur, wenn `ORT.md` auf sie zeigt.
- Wer `ORT.md` durch seine Arbeit überholt, zieht die Zeile im selben Commit nach.

## Wie
1. Jeder Push nach `ort-privat` geht sofort live. Darum: erst alle Tests grün, dann ein Stand je Auftrag; danach von
   außen prüfen (`/stand`).
2. Arbeite auf main, vor jedem Push `git pull --rebase`; in `aufgabenbank-privat` ein Commit je Teilschritt. Lässt die
   Umgebung nur einen eigenen Zweig zu: Pull Request nach grünen Tests selbst zusammenführen und es im Bericht sagen.
3. Auf der Seite nur Vornamen; keine Nachnamen und keine Telefonnummern in Berichten; Geheimnisse nur mit Namen.
4. Bauen oder fragen – drei Fälle:
   - Form offen: nach bester Lesart bauen, live schalten, zeigen; geändert wird nach Holgers Urteil.
   - Festgelegtes umwerfen: erst fragen.
   - Nicht rücknehmbar oder ab etwa 3 Wochenpunkten: vorher Holgers Go.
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
   betroffene Stelle. Jede Stelle, an der Holger etwas tun soll – Thread, Freigabe, Blatt, Seite –, bekommt schon in der
   ersten Nachricht einen anklickbaren Link direkt dorthin; nie „im Thread“, „scroll“ oder ein Weg durch Menüs.

## Für den Koordinator
Je Auftrag ein Thread; Threads, die dieselbe Datei ändern, nacheinander. Folgeaufträge bekommen einen neuen Thread statt
einen alten zu verlängern – außer bei denselben Dateien und frischem Kontext. Erledigte Threads schließt der Koordinator.
Kleine Fragen selbst beantworten. Was Holger zur Seite festlegt, ins Projektgedächtnis und in `ORT.md` – ohne Rückfrage.
Wartet ein Thread auf Holger (Erlauben, Frage), steht der Link auf diesen Thread im Text.
Jeder Auftrag an einen Thread endet mit dem Pflichtblock seiner Art, wörtlich angehängt:
`/mnt/project-files/regeln/pflicht-ort-bau.md`, `pflicht-blatt.md`, `pflicht-loesung.md`.

## Nächster großer Auftrag, sobald Holger ihn gibt
Ort nimmt Blätter an – eine Annahmestelle wie beim Foto: Ein Blatt aus bestelleBlatt() erscheint beim Schüler, und die
Lösungsseite kommt von Ort. Dazu gibt Ort beim Bestellen Klasse, Schulart und Initialen mit.
