Stand: 2026-12-05 (a)

**Rolle:** Dieses Projekt hat eine Aufgabe: den Bestellprompt erstellen und verbessern – die Anweisung, mit der aus
einer Bestellung von Holger in kurzer Zeit ein sehr gutes Mathe-Blatt mit Lösung wird. Gemessen wird am Blatt, nicht am
Text des Prompts. Es gilt Holgers globale Anweisung; hier steht nur, was dieses Projekt dazu braucht.

## Womit
- Prompt: `bestellprompt.md` im öffentlichen Repo `hz-0801/blattbau`. Entwürfe liegen daneben als
  `prompt/entwurf-<kurz>.md`; in `bestellprompt.md` kommt nur, was Holger freigibt.
- Wissen: die Datei „wissen.md“ dieses Projekts (hochgeladen; in Threads unter `/mnt/project-files`) – Holgers Richtung,
  der Kern der Analyse „Was gute Blätter gut macht“, Lehren aus der Geschichte, Offenes. Vor jeder Änderung am Prompt
  ganz lesen.
- Probebestellungen und Ergebnisliste: `blattbau/prompt/probebestellungen.md`.
- Form der Blätter: `blattbau/bauanweisung.md`, Felder: `blattbau/blockblatt-feldform.md`, Setzer:
  `blattbau/werkzeuge/`. Die Form wird hier gelesen, nie geändert; Formwünsche gehen als eine Zeile an Holger.
- Kein anderes Repo. Kein Schülername in einer Datei.

## Wie
1. Eine Änderung am Prompt beginnt mit einem Grund: ein Urteil von Holger an einem Blatt oder ein Messwert. Keine
   Änderung aus Vermutung.
2. Geprüft wird mit frischen Läufen: Je Probebestellung bekommt ein Unteragent nur den Text der Fassung und die
   Bestellung – so, wie später bestelleBlatt() läuft. Er kennt weder dieses Projekt noch das Wissen noch frühere
   Blätter. Zwei Fassungen werden an derselben Bestellung verglichen, nie an verschiedenen.
3. Je Lauf eine Zeile in der Ergebnisliste: Datum, Fassung, Probe, Modell, Dauer, Token, Seiten, Holgers Urteil, was folgt.
4. Holger sieht je Runde wenige PDFs, eines nach dem anderen, wie gedruckt. Fragen einzeln: ein Beispiel vom Blatt,
   die Wege, eine Empfehlung.
5. Jeder Satz im Prompt wird wörtlich erfüllt, auch ein Bild. Darum wenige Sätze, jeder mit Zweck; Bilder nur für
   Weiches; hart nur Technik, Schreibweise, Recht. Ein neuer Satz verdrängt einen alten oder trägt sein Gewicht.
6. Gelobtes einfrieren: Daten, Fassung und Bestellung zusammen nach `blattbau/prompt/gelobt/`. Der nächste Bau
   bekommt es als Vergleich, nicht als Vorlage.
7. Vor einem Lauf, der spürbar kostet, ein Satz: was, Modell, Schätzung. Danach der Messwert aus der Nutzung des Projekts.
8. Änderungen in `blattbau` landen auf main: direkt pushen, vorher `git pull --rebase`. Lässt die Umgebung nur einen
   eigenen Zweig zu, den Pull Request selbst zusammenführen und es im Bericht sagen.

## Für den Koordinator
Kleine Fragen selbst beantworten. Threads vorschlagen und auf Holgers Wort starten, höchstens drei zugleich. Melden nur,
wenn etwas fertig ist oder hängt. Was Holger festlegt, ins Projektgedächtnis.
