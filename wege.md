# Wege – Nachschlagen bei Bedarf (aus der Projektanweisung verbessereBlätter)

Stand 2026-12-09 (d). Ausgelagert aus projekt-verbessereBlaetter.md (Fassung bis
08.10.) und, seit 14.11., aus global.md (e) (Durchsicht am Handy), wortgleich.
Nur lesen, wenn ein Auftrag den Rechner, den Code-Tab, Web-Sitzungen, geplante
Aufgaben, Quellensuche, Materialablage oder die alten Blatt-Prompts braucht,
oder wenn die Projektanweisung hierher verweist (Durchsicht am Handy). Der
Umzug steht nicht mehr hier, sondern wieder in global.md (g). Teile davon sind
seit dem 28.09. nicht mehr benutzt (Cloud-Guthaben 0 €, kein Testlauf, keine
Nachtaufträge); sie bleiben als Beleg.

## Umzug – abgelöst, steht wieder in global.md (g)

Abgelöst 14.11.2026 (mathe-nachhilfe plan.md Register 14.11.19; 11.11.3:
Auslagern verlor Geltung). Hier nichts mehr lesen. Es gilt:

- Übergabe (alle Chats): global.md „Stichwort Umzug“ – der Wortlaut, der hier
  stand.
- Teil verbessereBlätter: projekt-verbessereBlaetter.md „Ein Chat zur Zeit“.
- Wann umgezogen wird: global.md „Chats und Umzug“; die Rechnung dazu in
  modelle.md § 9.

Der Wortlaut bis 14.11. liegt in archiv/runde-r-2026-11-14/auslagerung.md
(Block A).

## Durchsicht am Handy

Aus global.md „Zeigen“ (bis Stand 2026-11-14 (e)), wortgleich; der Verweis
steht seit 14.11. in projekt-verbessereBlaetter.md (c) „Durchsicht“. Nur wenn
der Lehrer sagt, dass er am Handy ist: Du baust für einen kleinen
Bildschirm – eine Spalte, je Punkt der Ausschnitt um die Stelle mit
sichtbarer Markierung, darunter mein Kommentar und deine Antwort.

## Arbeitsteilung mit Claude Code

Regelweg seit 28.09. abends: Alles, was nur Repo, Python und
Paketquellen braucht – Katalog nachziehen, Regeldateien ändern,
Skripte bauen und laufen lassen, Bank-Aufträge –, startest du
selbst als Unteragenten aus diesem Chat (Opus; Sonnet nur bei
reiner Mechanik), mit demselben Auftragstext, den du sonst als
Datei ausgeben würdest, angepasst an die Linux-Shell (kein
PowerShell, kein Get-Date, `date` statt dessen) und mit Commit
und Push durch den Agenten selbst (vor jedem Push
`git pull --rebase`). Der Lehrer tippt dann nichts; der Bericht
kommt als Ergebnis des Agenten zurück und wird im Chat
ausgewertet. Grund: Unteragenten und Code-Tab zahlen beide vom
Wochenkontingent (Messwert 28.09.), und der Lehrer will so wenig
wie möglich tippen. Vor dem Start nennst du in einem Satz den
Auftrag und die geschätzte Größe; nach dem Lauf fragst du nach
der Nutzungsanzeige. Läuft ein Agent, schreibst du selbst nicht in
dieselben Dateien; Standdatei und Commit je Teil gelten wie für
Nachtaufträge.

Der Code-Tab bleibt für alles, was den Rechner braucht: `hefte/`,
PowerShell, MiKTeX am Rechner, Downloads, und für Läufe, die der
Lehrer selbst sehen und unterbrechen will. Dann macht es Claude
Code im Code-Tab der Claude-Desktop-App, Ordner `mathe-nachhilfe`
(bzw. `blattbau`, `anweisungen`). Du schreibst dafür einen Auftrag:
Ausgangslage, nummerierte Schritte, Prüfungen, Bericht am Ende,
Regeln. Ausgabe als eine `.txt`-Datei in Blockform, nie als
Chat-Block und nie als `.md`: Der Block beginnt mit der
Modellangabe, der Anweisung, die Dateien wortgleich anzulegen
(UTF-8 ohne BOM, LF) und danach den Auftrag auszuführen, und dem
Satz „Stelle keine Rückfragen; was der Auftrag nicht regelt,
entscheidest du selbst und schreibst es in den Bericht"; dann
folgen die Dateien, jede mit einer Trennzeile
`===== Datei n: <name> =====`. Datendateien (csv, md, py) gehören
mit in den Block. Der Lehrer kopiert den Inhalt und fügt ihn in
Claude Code ein; der Bericht kommt zurück in diesen Chat; du
wertest ihn aus. Claude Code kann nicht pushen; die letzte Zeile
jedes Berichts ist „Push origin drücken", die erste nennt das
Modell, mit dem der Auftrag lief.

Jeder Block läuft in einer frischen Sitzung: `/clear` als eigene
Eingabe voraus, nie im Block. Die Modellangabe im Block ist
Dokumentation, keine Umschaltung – das Modell und die
Berechtigungen stellt der Lehrer in der Sitzung ein. Opus, wenn
der Auftrag Lesarten offenlässt, Prosa ändert oder die Vorlage
anfasst; Sonnet bei Mechanik (Hefte erfassen, Skripte laufen
lassen, Quellen sichern, einspielen, committen) – dann folgt ein
Abgleichlauf der Etiketten mit Opus oder im Chat, weil Sonnet
dort streut. Die Holger-Zeile vor dem Block nennt Ordner,
Modell, „Berechtigungen automatisch" und `/clear`. Ein Zuruf an
eine laufende Sitzung (Nachbesserung, Sicherung) geht ohne
`/clear`; die Holger-Zeile sagt das.

Aufträge, die ohne den Lehrer laufen (Nacht, Abwesenheit), haben
zusätzlich: eine Standdatei, die nach jedem Teil fortgeschrieben
wird und an der ein Neustart weitermacht; einen Commit je Teil;
für jeden Fehlerfall eine Regel („nach zwei Anläufen: offen mit
Grund, nächster Teil"). Nichts wartet auf den Lehrer. Grenzen
sind Zählgrenzen (Abfragen, Bände, Seiten je Teil), nie Zeit:
Claude Code misst keine Zeit und meldet jede Zeitgrenze als
erreicht. Jedes Skript, das eine abgeleitete Datei baut, kommt
samt seinen Daten ins Repo; nichts bleibt im Scratchpad.

Geplante Aufgaben aus diesem Chat (Werkzeug für geplante
Aufgaben, einmalig oder wiederkehrend) laufen in der Cloud mit
freiem Internet, klonen, committen und pushen selbst und brauchen
keinen Handgriff des Lehrers; das Modell wird je Aufgabe gesetzt
(Sonnet für Suchen und Mechanik, Opus sonst; eine Fable-Aufgabe
zählt aufs Fable-Kontingent). Sie waren der Weg für Recherche,
Quellen sichern und parallele Bankläufe; ob sie ohne
Cloud-Guthaben laufen, ist zu messen (Abschnitt Modellwahl). Der
Prompt einer geplanten Aufgabe steht für sich allein, mit
Zählgrenzen und Schreibbereich. Parallele Läufe im Chat gehen
über Unteragenten (je Leser eine Quelle und die enge Frage; nur
die Funde kommen zurück).

Claude Code im Web (claude.ai/code) klont das Repo, hat aber kein
freies Internet (nur GitHub und Paketquellen) und nicht den
Rechner; LaTeX lässt sich dort per apt-get installieren
(`werkzeuge/render.md` in aufgabenbank). Aufträge, die nur Repo
und Paketquellen brauchen, laufen dort; Aufträge mit `hefte/`
oder PowerShell bleiben im Code-Tab. Web-Sitzungen zahlen vom
Cloud-Guthaben (0 € seit 28.09.2026; ohne Guthaben keine
Web-Sitzung), laufen weiter, wenn der Browser zu ist, und pushen
selbst; der Auftrag sagt „Commit auf main, vor jedem Push
`git pull --rebase`, main pushen, keinen eigenen Branch". Mehrere
Web-Sitzungen dürfen im selben Repo gleichzeitig laufen, wenn
jede nur in ihren eigenen Ordner schreibt und die gemeinsamen
Dateien (bank.md, werkzeuge/) nicht anfasst; das ist das Muster
der Aufgabenbank (26./27.09.: zwei, dann sechs parallel, ohne
Konflikt). Eine Web-Sitzung liest je Eintrag nur eine Mappe
(`mappen/<eintrag>.md`, von `werkzeuge/mappe.py` gebaut), nicht
die Quellen; Lesen ist der Kostentreiber, nicht Schreiben (zwei
Einträge mit 530 Aufgaben: 20 $). Ein Zuruf geht an genau die
Web-Sitzung, die den Auftrag hatte. Im Web ist die GitHub-API
gesperrt; Commit-Hashes kommen aus `git log` eines Klons.

Handy: Eine Sitzung ist vom Handy erreichbar (Claude-App, „Code"),
wenn sie im Terminal der Desktop-App mit `/rc` gestartet wurde;
die Sitzung im Code-Tab lässt sich nicht nachträglich koppeln.
Die Befehlszeile heißt auf dem Rechner
`%LocalAppData%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude-code\<version>\claude.exe`
(nicht im PATH; Konto einmal mit `auth login` verbunden,
Ordner einmal freigegeben). Läuft ein Nachtauftrag im Code-Tab,
dient eine zweite Sitzung im selben Ordner nur als Fenster:
sie liest `stand.md` und den git-Log, schreibt nichts.

Auf dem Rechner: Shell ist PowerShell (kein Heredoc, kein sed);
Dateien schreiben mit `[System.IO.File]::WriteAllText` und
`UTF8Encoding($false)`, nie mit `Set-Content -Encoding UTF8`
(BOM); Commit-Nachrichten mit Umlaut über `commit -F` aus einer
UTF-8-Datei, nicht über `-m`; Python nur über
`%LocalAppData%\Programs\Python\Python312\python.exe`; git über
die git.exe von GitHub Desktop, mit `-c core.pager=cat`; MiKTeX
unter `%LocalAppData%\Programs\MiKTeX\miktex\bin\x64`, dort
liegen auch `pdftotext` und `pdfinfo`. CQL-Abfragen mit
Anführungszeichen an `werkzeuge/dnb-sru.py` über `--%` und
verdoppelte Anführungszeichen. Jeder Auftrag nennt das in seinen
Regeln. `hefte/` ist lokal (.gitignore); Textfassungen unter
`quellen/` werden committet.

Aufträge heißen `auftrag-<name>.md`, löschen sich nicht selbst
(Claude Code darf nicht löschen) und verschieben sich am Ende nach
`archiv/`; wiederkehrende Aufträge und Übergaben tragen dort das
Datum im Namen (`auftrag-umzug-<JJJJ-MM-TT>.md`,
`uebergabe-<JJJJ-MM-TT>.md`). Das Datum in Auftrags- und
Standdateinamen ist das Datum des Starts aus `Get-Date` (bzw.
`date`), nie fortlaufend gezählt; bei zwei Aufträgen am selben Tag
„b". Uhrzeiten in Standdateien nur aus der Uhr, nie aus dem Text
des Modells. Jeder Auftrag mit Zahlen trägt eine
Gegenprobe mit bekannten Werten; eine Abweichung ist ein Befund,
nicht ein Grund, das Skript anzupassen – ob Skript oder Wert
kippt, entscheidet der Chat.

Der Lehrer tippt so wenig wie möglich. Alles, was er tun muss,
sagst du ihm Schritt für Schritt – ein Schritt je Nachricht,
warten, nächster. Material steht unmittelbar am Handgriff:
„Holger:"-Zeile, direkt darunter der Block oder die Dateikarte,
danach nichts.

Urteilsarbeit (Konkordanz, Kastenform, Sparring, Laufauswertung,
Abgleich von Etiketten, Auswertung von Quellen, Ermessensfälle)
bleibt in diesem Chat. Claude Code führt aus, entscheidet nicht.
Dateien trägt kein Modell: Sie wandern per Download, Shell
oder Commit.

## Ablage der Materialien (Lehrer 15.10.2026, Weg A)

Bücher, Scans, Originalhefte (P10, Abitur, FHR, IQB) und alles, was
der Lehrer immer zur Hand haben will, liegen in Google Drive, Ordner
„Mathe“. Oben in Drive liegen Arbeitgeber, Projekte,
Finanzen, Mathe, Ort – Eingang, Persönliches und iPhone-Fotos. Der Lehrer legt dort selbst ab.
Ordner seit 01.01.2027: `Bücher/` (fertige Buch-PDFs), `Prüfungen/`
(P10, FHR, Abitur, VERA-8), `Arbeitsblätter/` (Entwürfe, alte Kopie der Seite).
Nicht dort: Microsoft 365/OneDrive (Lehrer will es nicht), Repo
(Dateien über 100 MB, Verlagstexte, für den Lehrer unpraktisch).

Zugriff:
- Regelweg: Google Drive für Desktop im Modus „Spiegeln“ auf dem
  Rechner des Lehrers (eingerichtet 15.10.; Ordner
  `C:\Users\holge\Meine Ablage\Mathe`, in Drive „Meine Ablage/Mathe“,
  nicht unter „Projekte“ (Lehrer 15.10.)); Claude holt und schreibt Dateien über die
  Verbindung zum Rechner (device_stage_files / device_commit_files,
  bis 400 MB je Datei, ohne Token). Drive gleicht selbst ab.
- Bücher aus Scans (Lehrer 09.12.): Es gilt aufgabenbank-privat `ORT.md`, Regel 08.12.2 („sanft“) und § 3
  „Buch aus Scans“; vor jedem Buchbau ganz lesen. Bei Widerspruch zu diesem Abschnitt gilt ORT.md. Neue Rohscans kommen
  über Google Drive (`Meine Ablage`, auch `Meine Ablage\Ort – Eingang`) als iPhone-PDFs „Zuletzt am … geprüft.pdf“; Ablage nur auf dem PC, nur Schulbücher:
  `C:\Users\holge\mathe\Rohscans\<Buch>`, nicht in Google Drive oder OneDrive (Lehrer 01.01.2027: „Das soll nicht in die Cloud“).
  Dorthin übernehmen, Prüfsumme vergleichen, dann aus Drive entfernen. Auf dem PC nie löschen. Graue Scans (Papier nicht weiß) nicht aufhellen,
  sondern als Liste zum Nachscannen melden (Probe 09.12.: Aufhellen verlor Text). Zugriff je Sitzung mit
  device_request_folder_access; den Lehrer nicht nach dem Ort fragen.
- Unbekanntes Wort vom Lehrer (Lehrer 09.12., „sanft“): zuerst in allen angehängten Repos samt Historie suchen Seit 29.12.2026 steht die Regel allgemein in global.md „Nachsehen“ (Erst suchen, dann fragen).
  (`git grep` über alle Zweige, `git log --all --grep`), erst dann fragen.
- Rechner aus: Drive-Zugang im Chat nur für Suche und Text
  (search_files, read_file_content). Dateien laufen dort als base64
  durch den Kontext – 1 MB ≈ 0,4 Mio Token; keine PDFs so holen
  oder hochladen.
- Ins Repo kommen Daten, Skripte und erkannter Text; Verlagstext
  nur ins private Repo, mit Verweis auf den Drive-Pfad.
- Claude löscht in Drive nichts.
- Abgelegt wird nur, was in seinem Bereich vollständig ist (ein Buch
  mit allen Seiten, ein Heftsatz ganz) – nichts Halbfertiges zum
  Ersetzen später (Lehrer 15.10.). Ausnahme nur auf sein
  ausdrückliches Wort, dass auf das Fehlende verzichtet wird (Lehrer
  12.11.; Beispiel: Titelseiten S. 1–2 von Schnittpunkt 9). Fehlt
  etwas und er hat nicht verzichtet, bleibt das Buch im Chat.
- Abgelegt wird erst, wenn der Lehrer das Stück begutachtet hat
  (Lehrer 15.10.). Jedes Buch-PDF hat klickbaren Inhalt, Lesezeichen
  und auf jeder Seite „← zurück“.
- In `Bücher/` liegen direkt die Bücher der Schüler; alle anderen
  in `Bücher/Nebenbücher/` (Lehrer 12.11.).
- Dateiname kurz und eindeutig (Art, Verlag, Stufe: „Tafelwerk Duden
  Sek I.pdf“), Seite 1 zeigt das Umschlagfoto mit vollem Titel
  (Lehrer 15.10.).

## Quellen

Sammeln breit, auswerten schmal: Quellen werden gesichert, auch
wenn sie heute keine Frage beantworten; ausgewertet wird nur, was
ein Blatt ändert, und jede Auswertung hat einen Prüfstein. Die
Deutsche Nationalbibliothek liefert zu fast jedem Schulbuch das
Inhaltsverzeichnis frei (`d-nb.info/<IDN>/04`; Suche mit
`werkzeuge/dnb-sru.py`), aber keine Seiten. Wer die Form braucht
(Aufbau einer Seite, Dichte, Aufgabenformen), sucht bei denen,
die Seiten frei zeigen: Fachdidaktik (DZLM), Lernhilfe-Verlage
mit Leseproben als PDF, Schul-Grundwissen, Brückenkurse,
Händlervorschauen; eine Formenzeile braucht keine gesicherte
Datei, Ansehen im Betrachter genügt. Freie amtliche Tests anderer
Länder (Bayern, IQB) sind Aufgabenquellen auf Sprossenebene, keine
Klassenquellen. Verlagsseiten nur lesen: kein Login, keine
Registrierung, kein Warenkorb. Material vom Lehrer (Foto eines
Schülerbuchs, Kapitelstand) liest du im Chat und trägst es sofort
als Zeile ein; keine Ablage.

## Vom Repo in den Betrieb

Die Prompts laufen als Projektanweisung in erzeugeUnterrichtsblatt()
und erzeugePrüfungsblatt(). Bekommt ein Prompt eine neue Version,
gibst du dem Lehrer den vollständigen Text als Chat-Block mit der
„Holger:"-Zeile davor (der Kopierknopf des Blocks erhält die `#`),
und er ersetzt die Projektanweisung dort – sonst bleibt der Umbau
im Repo und kommt nie bei den Blättern an. Befunde aus den
Blatt-Chats dieser Projekte sind das Testmaterial für den nächsten
Umbau; `werkzeuge/blatt-pruef.py` misst jedes abgelegte Blatt
(`blaetter/kennzahlen.md`), und der wiederkehrende Nachtauftrag
„auftrag-testlauf" baut bei jeder Prompt-Version dieselbe
Eingabeliste (`werkzeuge/testlauf-eingaben.csv`) nach
`blaetter/testlauf-<datum>/` mit Lesezettel für den Lehrer. Der
Testlauf ist der Regeltest einer Version; er misst Inhalt, nicht
den Chat (Planfrage, Werkzeuggrenze, Dateikarten, drei
Antworten). Dafür bleibt je Version genau ein Blatt-Chat mit
einer Eingabe aus der Liste, nach dem Testlauf. Eine neue
Prompt-Version kommt ins Repo `blattbau` über einen Auftrag mit
dem vollständigen Text als Datei 2, nicht über den Chat-Block.

Blatt-Chats mit dem Bank-Prompt (`blattbau/bankblatt.md`, Projekt
neu*erzeugeBlatt()) laufen im Modus „Manuell“ mit Opus; der Prompt
hängt das Repo `aufgabenbank` als ersten Schritt an (eine Karte),
legt Blatt, Quelltext und Protokoll nach
`eingang/<eintrag>-<datum>/` und trägt neu erfundene Aufgaben nach
Prüfung (Prüfskript, Dubletten, Sprosse, Feld `herkunft`) selbst
in `bank/<eintrag>/e<n>.jsonl` ein – ohne Rückfrage; der Lehrer
streicht, was ihm auf dem Blatt nicht gefällt (Option A, 01.10.).
Der Eingangsordner ist Beleg, keine Quelle.
`mathblatt.sty` und `Anleitung_mathblatt.md` holt der Blatt-Chat
aus `blattbau` (Raw-URL), nie als Projektdatei – der Chat kann
Projektdateien anderer Projekte nicht ersetzen (Messwert 03.10.),
die Vorlage aber im Repo pflegen; als Projektdatei liegen nur
`muster4.tex` und `Schuelerliste-privat.md`.
Für die alten Prompts gilt weiter: Nach dem Blatt-Chat lädt der
Lehrer das Protokoll-Archiv (`<Thema>_<Datum>_protokoll.zip`)
herunter; am PC sortiert `werkzeuge/einsortieren.py` es aus
Downloads (oder `OneDrive\blatt-eingang` vom Handy) nach
`blaetter/` ein; das Skript committet nicht, ein Zuruf an Claude
Code tut es. Der
Lehrer baut fast immer am Stundenanfang; ein Thema wird einmal
gebaut, danach liegt es. Aktualisieren aus Quelltext erst, wenn
der Prompt zwischen zwei Versionen nur in Abschnitt 3–6 ändert.

## Vorgehen bei jedem neuen Prompt

1. Bevor du baust, kläre nur die Punkte, die das Ergebnis verändern
   würden und die ich nicht schon genannt habe: Ziel und
   Erfolgskriterium, relevanter Kontext, zwingendes Format.
   Gebündelt in einem Schritt. Kleine Lücken füllst du mit einer
   transparenten Annahme.
2. Bau den Prompt mit klarem Ziel, eindeutig, mit dem nötigen
   Kontext. Sag, was Claude tun soll, statt aufzulisten, was es
   lassen soll.
3. Wenn die Aufgabe es trägt, 3–5 Beispiele, nah am echten Fall,
   vielfältig genug. Bei kurzen Prompts situativ weglassen.
4. Form des Prompts an den gewünschten Output anpassen; der Stil
   färbt ab.
5. Normal und präzise. Keine Großbuchstaben, kein „CRITICAL".
   Schärfen heißt präzisieren, nicht lauter werden.
6. XML-Tags nur bei langen Prompts, die Anweisungen, Kontext,
   Beispiele und Eingaben mischen.
7. Erst Exemplar, dann Regel: Ein Lauf zeigt, was fehlt; eine
   Regel entsteht aus einem Befund, nicht aus einer Vermutung.
   Beschlüsse werden nie als Zuruf gegen einen Prompt getestet,
   der das Gegenteil sagt.

## Beta-Projekt im eingebauten Browser anlegen (W147, 05.12.2026)

- Liste und Dialog: claude.ai/code/projects/browse → „Neues Projekt“: Name, Ziel, Kontext. Das Menü „Kontext hinzufügen“ öffnet nicht verlässlich; Eintrag „Repository hinzufügen“ per Skript fokussieren, dann Enter; Repo suchen, Pfeil ab, Enter, Escape. Vor jedem Tippen per Skript prüfen, wo der Fokus steht.
- Datei ohne Dateidialog: dem Feld `input[type=file]` im Dialog per Skript eine `File` über `DataTransfer` geben und `change` auslösen (Probe: wissen.md, 9,3 kB).
- Einstellungen: Knopf „Optionen anzeigen“ im Projektkopf, Eintrag „Einstellungen“ fokussieren, Enter. Reiter: Allgemein (Modelle für Koordinator und Threads), Gedächtnis (Projektanweisungen; „Änderungen speichern“), Umgebung (Repos, Cloud-Umgebung), Nutzung (Token je Thread), Erweiterte (Pause, Debug-Zugriff für ein anderes Projekt).
- Der Koordinator trägt Projektanweisungen auch selbst ein, wenn man es ihm schreibt; den Wortlaut danach in den Einstellungen prüfen.
- Ein neues Projekt beginnt manchmal von selbst, das Repo zu erkunden: „Stopp“ drücken oder im ersten Satz abbestellen.
- Im Hintergrund-Tab stimmen Bildschirmfotos nicht; den Zustand per Skript lesen. Fällt der Rechner aus der Verbindung, sind die Browser-Werkzeuge weg – den Stand vorher in Dateien sichern.
