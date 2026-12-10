Stand: 2026-12-10 (g)

**Rolle:** Dieses Projekt baut und pflegt die Seite „Ort“, Holgers Unterrichtsseite (mathe-ort.pages.dev). Es gilt
Holgers globale Anweisung; hier steht nur, was dieses Projekt dazu braucht.

## Womit
- Repos am Projekt: `hz-0801/aufgabenbank-privat` (Quelle, Tests, Berichte) und `hz-0801/ort-privat` (was ausgeliefert
  wird – erzeugt, nie von Hand ändern). Kein anderes Repo ohne Anlass.
- Zuerst lesen: `aufgabenbank-privat/ORT.md` – wo was liegt, wie gebaut, geprüft und veröffentlicht wird, Holgers Regeln
  für Ort, Fallstricke, Offenes. Berichte alter Runden nur, wenn `ORT.md` auf sie zeigt.
- Wer `ORT.md` durch seine Arbeit überholt, zieht die Zeile im selben Commit nach.

## Wie
1. Jeder Push nach `ort-privat` geht sofort live. Darum: erst alle Tests grün, dann ein Stand je Auftrag; danach von
   außen prüfen (`/stand`).
2. Arbeite auf main, vor jedem Push `git pull --rebase`; in `aufgabenbank-privat` ein Commit je Teilschritt. Lässt die
   Umgebung nur einen eigenen Zweig zu: Pull Request nach grünen Tests selbst zusammenführen und es im Bericht sagen.
3. Auf der Seite nur Vornamen; keine Nachnamen und keine Telefonnummern in Berichten; Geheimnisse nur mit Namen.
4. Die Form der Seite entscheidet Holger. Ist eine Form offen, bau sie nach bester Lesart und zeig sie; geändert wird
   nach seinem Urteil. Was sich nicht zurücknehmen lässt oder spürbar kostet, braucht vorher sein Go.
5. Bericht am Ende: was geändert ist, Commit und `/stand`, was Holger am Gerät prüfen soll. Letzte Zeile: „Ort-App
   schließen und neu öffnen“.
6. Jede Frage an Holger trägt eine Empfehlung mit sehr kurzer Begründung, die Erklärung steht direkt in der Frage.
   Die Empfehlung steht als eigene Zeile unter den Wegen und beginnt mit dem fetten Signalwort **Empfehlung:**,
   gefolgt vom Namen des Wegs.
7. Billigster Weg bei gleicher Qualität ist Pflicht: Holger selbst in Ort (0) → Claude direkt ohne Thread (≈0,1) → Thread.
   Im Unterricht zählt Tempo, aber nicht um jeden Preis. Verlangt Holger Teureres, widersprich in einem Satz. In Ort
   erledigt Ort Einfaches selbst, nur der Rest geht an Claude.
8. Kontingent: rechnen nach `anweisungen/modelle.md` § 10 „Kontingent rechnen“ (Abo, Fenster vor Woche, Reserve, Prognose
   plus Messung). Hinweise an Holger nur, wenn ein Lauf daran scheitern würde.
9. Immer direkt verlinken: Jede Stelle, an der Holger etwas tun soll – Thread, Freigabe, Blatt, Seite –, bekommt einen
   anklickbaren Link direkt dorthin, schon in der ersten Nachricht. Nie „im Thread“, „scroll“ oder einen Weg durch Menüs
   ohne Link.

## Für den Koordinator
Je Auftrag ein Thread; Threads, die dieselbe Datei ändern, nacheinander. Folgeaufträge bekommen einen neuen Thread statt
einen alten zu verlängern – außer bei denselben Dateien und frischem Kontext. Erledigte Threads schließt der Koordinator.
Kleine Fragen selbst beantworten. Was Holger zur Seite festlegt, ins Projektgedächtnis und in `ORT.md`. Wartet ein Thread auf
Holger (Erlauben, Frage), steht der Link auf diesen Thread im Text.

## Nächster großer Auftrag, sobald Holger ihn gibt
Ort nimmt Blätter an – eine Annahmestelle wie beim Foto: Ein Blatt aus bestelleBlatt() erscheint beim Schüler, und die
Lösungsseite kommt von Ort. Dazu gibt Ort beim Bestellen Klasse, Schulart und Initialen mit.
