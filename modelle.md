# Modelle, Aufwand und Wochenkontingent

Stand 2026-12-07 (a) (07.12.: § 10 Kontingent rechnen, Abo Max; 06.12.: § 8 Pro-Fenster gemessen; Lehrer 12.10.: Weg B; 14.11.: Ausnahme Anweisungen in § 3, § 7 Aufwand der Agenten setzt Claude;
§ 2 Zurücksetzungen, § 8 Anzeige ablesen, § 9 Umzug rechnen). Gilt für alle Projekte. Lesen bei jeder Runde mit Agenten,
bei jedem neuen Modell und einmal im Monat (Neubewertung, § 5). § 2 „Zurücksetzungen“, § 8, § 9 und § 10 sind Nachschlagestoff:
einzeln lesen, wenn global.md „Kontingent“ oder „Chats und Umzug“ dorthin verweist.

## 1 Ziel und Maß

Ziel: aus dem Wochenkontingent des Abos so viel gutes, abgenommenes
Ergebnis wie möglich. Maß ist der Wochenpunkt je abgenommenem
Ergebnis, Nacharbeit eingerechnet – nicht Token, nicht Listenpreis,
nicht Tempo allein. Ein billiger Lauf, der nachgebessert werden muss,
ist teurer als ein teurer, der sitzt.

## 2 Fakten (Stand, Quelle; bei Neubewertung prüfen)

- Fable zieht aus dem Wochenkontingent, höchstens 50 % davon; kein
  Zusatzbudget. Bei Woche 100 % geht nichts mehr (support.claude.com,
  Artikel 15424964, gelesen 12.10.2026).
- Listenpreis je Mio Token Ein-/Ausgabe: Fable 5.1 10/50 $, Opus 5.5
  4/20 $, also Faktor 2,5 (Anthropic, Preisseite, laut Sekundärquelle
  22.09.2026).
- Neu 09.11.2026: Fable 5.2, allgemein verfügbar, 8/40 $ (Opus 5.5 4/20 $, also Faktor 2),
  Standardaufwand high; Anthropic rät weiter: mit Opus beginnen, Fable erst, wenn Opus auf
  höherem Aufwand nicht reicht (platform.claude.com, fable-5-2/overview, whats-new). Max-Abo:
  ein bis drei „Fable-Resets“ je nach Abodauer (< 6 Monate 1, 6–12 Monate 2, > 12 Monate 3);
  ein Reset gibt den auf Fable verbrauchten Teil der Woche zurück, nicht den übrigen; verfallen
  08.03.2027 (support.claude.com, Artikel 17506494). Ob die 50-%-Grenze für Fable 5.2 gilt,
  sagt Artikel 15424964 nicht (nennt nur Fable 5/5.1).
- Abo: Stand und Abo-Arten in § 10 „Kontingent rechnen“ (seit 07.12.2026 Max); die früheren Ultra-Angaben und Abläufe sind überholt.
- Zurücksetzungen (Regel: global.md „Kontingent“, Zurückstellen statt zurücksetzen; mathe-nachhilfe plan.md Register
  13.11.4, 14.11.18). Welche verfügbar sind und bis wann, zeigt die Anzeige (§ 8) – den Lehrer nicht danach fragen.
  - Fable-Zurücksetzung: füllt das Fable-Kontingent wieder auf und gibt der Woche zurück, was Fable davon verbraucht hat,
    nicht die ganze Woche (Anzeige 13.11.: „Dein Wochenlimit wird dadurch nicht vollständig zurückgesetzt.“).
  - Wöchentliche Zurücksetzung: setzt das Wochenlimit zurück.
  - Hochstufen mitten im Abrechnungszeitraum geht jederzeit und wirkt sofort; der Zeitraum beginnt am Tag des Wechsels neu, berechnet wird ein voller Monat des neuen Abos abzüglich des ungenutzten Rests des alten (support.claude.com Artikel 11049752, 16607638; gelesen 04.12.2026 W145).
  - Wann gezogen wird, steht im Register: 13.11.4 (Fable zur Wochenmitte bei vollem Fable-Balken vor einem großen Lauf;
    die wöchentliche bei fast vollem Wochenbalken, spätestens in der letzten vollen Abo-Woche) und 14.11.18 (kurz vor dem
    Reset nie – was fehlt, wird zurückgestellt; am Wochenende gezogen verfällt das meiste am Montag).
  Unabhängig (Artificial Analysis Intelligence Index, 09.11.): Opus 5.5 high 52 Punkte, 56 M Ausgabe-Token,
  3,46 $ und 9,5 min je Aufgabe; Opus 5.5 max 59, 218 M, 10,04 $, 25,4 min; Fable 5.2 high 62, 85 M Ausgabe-
  und 7,9 Mrd Eingabe-Token (Opus high 4,7 Mrd); Fable 5.2 max 65, ≈ 26,5 $ je Aufgabe. Daraus geschätzt:
  Fable high ≈ 3× Opus high je Aufgabe (Token × Preis), ≈ +10 Indexpunkte. Vals (Fable high): bei Code
  gemischt (SWE-bench Multimodal Opus vorn, Terminal-Bench gleich).
  Niedrigere Stufen (AA, 09.11.): Fable 5.2 medium 56 Punkte, 41 M Aus-/2,6 Mrd Eingabe-Token; low 54, 35 M/2,0 Mrd;
  Opus 5.5 medium 48, 2,45 $, 7,1 min. Kosten je Aufgabe gegen Opus high (Token × Listenpreis, an Opus high/medium
  geprüft: gerechnet 1,45, gemessen 1,41): Fable low ≈ 0,9×, medium ≈ 1,1×, high ≈ 3,3×. Annahme: das Abo zählt
  Fable im Verhältnis des Listenpreises – ungeprüft, Messung an der Nutzungsanzeige.
- Eigene Messung (mathe-nachhilfe plan.md § 8): Fable ≈ 0,25 Mio Token
  je Wochenpunkt, Opus ≈ 0,75 Mio – gleiche Arbeit kostet mit Fable
  etwa dreimal so viel Woche.
- Qualität: Anthropic nennt Opus 5.5 (22.09.2026) „auf dem Niveau von
  Fable 5.1 bei den meisten Aufgaben“; im Launch-Vergleich vorn in
  allen neun Benchmarks. Empfehlung von Anthropic: mit Opus beginnen,
  Fable erst, wenn Opus bei xhigh oder max nicht reicht
  (platform.claude.com, choosing-a-model).
- Aufwand (low · medium · high · xhigh · max) steuert, wie viel das
  Modell denkt, schreibt und Werkzeuge ruft; laut Anthropic oft der
  bessere Hebel als der Modellwechsel. Standard: Opus 5.5 medium,
  Fable 5.1 high. low spart deutlich, verliert etwas Können (Unter-
  agenten, Einfaches); xhigh kostet spürbar mehr als high; max kann
  zerdenken. Zahlen je Stufe veröffentlicht Anthropic nicht
  (platform.claude.com, effort).

**Beta-Projekte mit Koordinator (gesehen 05.12.2026, W147, in den Projekteinstellungen):** Vorgabe Koordinator Opus 5.5, Threads Opus 5.5 · Mittel; Anlegen eines Projekts ≈ 0,08 Mio (Begrüßung, fast nur Cache-Lesen); Projektanweisungen bis 16.000 Zeichen; Repos hängen am Projekt, auch private, jeder Thread klont sie – kein Startwort; ein Thread pusht direkt nach main (blattbau 74b3611, fünf Minuten nach der Bestellung); hochgeladene Dateien liegen in Threads unter `/mnt/project-files`; Nutzung je Thread unter Projekteinstellungen > Nutzung. Offen: ob Threads TeX erst einrichten müssen (in der Chat-Sitzung war es vorhanden; der erste Thread bekam einen Hinweis zum Einrichten mit) und ob Projekt-Threads die Wochenanzeige bewegen – die Nutzungsabfrage zeigt seit dem ersten Thread einen Tagesrahmen „harbor_lantern“ (100 $, Reset nach 24 h).

## 3 Regel: Leiter

Das günstigste Modell auf der niedrigsten Stufe, das die Qualität
trägt. Erst die Aufwandsstufe drehen, dann das Modell wechseln.

| Arbeit | Modell | Aufwand |
|---|---|---|
| Zählen, Abnahme-Check, Formprüfung | Haiku | low |
| Mechanik mit Skriptprüfung (Zahlen tauschen, umformen) | Sonnet | medium |
| Chat, Planen, Regeln fassen | Opus | medium; high bei Konzept |
| Bau eines Ergebnisses, Kritiker | Opus | high |
| Langer, schwerer Bau, an dem Opus gescheitert ist | Opus | xhigh |
| erst dann | Fable | high |
| Anweisungen, die oft benutzt werden: schreiben (Ausnahme unten, ohne den Beleg an Opus) | Fable | high |

Fable nur mit Beleg: Ein Kritiker hat Opus auf high oder xhigh an
derselben Aufgabe schlechter bewertet, und der Grund war nicht
Prompt oder Daten. Prüfungen, die ein Skript kann, macht das Skript.

Ausnahme Anweisungen (Lehrer 14.11.2026, Werkstatt 35): Anweisungen, die
oft benutzt werden (Bestellanweisung, Bauanweisungen, Aufträge für viele
Läufe), schreibt das Modell, das für Urteilsarbeit vorn steht (derzeit
Fable; Eichung 13.11.: blind gleich gut oder besser als Opus high), mit dem
höchsten Aufwand, der sich bewährt hat – auch über eine Sparregel der Woche
hinweg. Ist offen, was besser ist, entscheidet ein blinder Vergleich an
Testfällen; das Ergebnis kommt in die Messtabelle (§ 6). Ausgeführt wird
mit dem billigsten Modell, das die Qualität trägt. Grund: einmal teuer
schreiben, oft billig nutzen.

Geltung der Eichung: Der Vergleich vom 13.11. („blind gleich gut oder besser als Opus high“) wurde an der Kritik kurzer
Fragen gemessen und gilt nur dafür. Für die anderen Aufgabenarten (Bau, Anweisungen schreiben, Urteile in der Breite) ist
die Leiter nicht neu belegt; bis dahin gilt die Tabelle. Die Neuordnung der Leiter je Aufgabenart ist ein eigener Schritt
(mathe-nachhilfe plan.md „Jetzt“, nach dem Umbau der Anweisungen).

## 4 Was nicht gilt

- Kontingent voll nutzen heißt nicht Läufe ohne Nutzen: Rest vor dem Reset für Arbeit, die Ergebnis erzeugt – im
  Endspurt nur, was ein Skript abnimmt oder Nacharbeit nachweislich spart (global.md „Kontingent“).
- Das Fable-Teilkontingent ist kein Ziel und kein Bonus.
- Ersetzt: „Fable aufbrauchen, nicht wieder Opus vorschlagen“
  (verbessereBlaetter, 10./11.10.2026).

## 4a Sparregeln (Messung 12./13.10.)

Ein Agent liest bei jedem Schritt seinen ganzen Verlauf neu; Kosten
wachsen mit Schritten × Verlauflänge. Nach mehr als etwa 5 min Pause
wird der Verlauf neu gemerkt (doppelt teuer).
1. Ein Ergebnis je Agent, Schrittgrenze im Auftrag (Richtwert 60).
   Auch der Qualität wegen (Lehrer 02.11.): Bau und Kritik eines
   Blatts oder Hefts macht je ein eigener Agent, nie mehrere
   hintereinander. Warum – in der Serie sinkt die Mühe je Stück
   (3–8 statt 17–45 min), der Agent kopiert seine erste Lösung,
   spätere Stücke werden dünner; Versuch Einzelbau 26./27.10.
   (verbessereBlaetter): Lehrer 6 : 0, Kritiker blind 3 : 2 : 1.
   Beispiel – P10-Breite 31.10., 12 Hefte, je ein Agent. Grenze –
   mechanische Arbeit nach fester Regelliste darf gebündelt werden
   (P10-Nachbesserung 02.11., zwei Hefte je Agent, sauber).
2. Prüfen mit Skript; Bild-Durchsicht nur der Endfassung, kleine
   Auflösung.
3. Aufwand medium für Datenarbeit und Setzen, high für Kritiker und
   Urteil; Claude setzt ihn je Agent selbst (§ 7).
4. Keine Doppel- oder Vergleichsläufe ohne Anlass.
5. Chat kurz; Umzug nach Rechnung am Schrittende (§ 9), sonst am Phasenende (global.md „Chats und Umzug“).
Messen: gewichtet aus dem Sitzungsprotokoll (Cache lesen 0,1, Cache
schreiben 2, Ausgabe 5, Eingabe 1), nicht aus der Token-Zahl der
Agenten-Rückmeldung – die zeigte 0,34 Mio, wo gewichtet 22 Mio waren.

## 5 Neubewertung

Auslöser: jedes neue Modell (Ankündigung, Preis- oder Limitänderung)
und monatlich am ersten Chat nach dem Monatswechsel.

1. Quellen lesen: Anthropic-Ankündigung, choosing-a-model, effort,
   support.claude.com zu Limits; § 2 mit Datum nachziehen.
2. Vergleichslauf, wenn sich die Leiter ändern könnte: dieselbe echte
   Projektaufgabe mit zwei Modellen oder zwei Stufen, je eigener Lauf;
   Nutzungsanzeige vorher und nachher (Messwert, nicht Hochrechnung);
   ein Kritiker bewertet die Ergebnisse blind gegen dieselben Regeln.
3. Ergebnis in die Tabelle § 6; ändert es die Leiter, legt Claude die
   Änderung dem Lehrer als Weg A / Weg B vor.

## 6 Messtabelle

| Datum | Aufgabe | Modell · Aufwand | Token | Wochenpunkte | Urteil |
|---|---|---|---|---|---|
| 09./10.10.2026 | Runde 2, Bau | Opus 5.5 · ? | ≈ 0,75 Mio/Pkt | – | – |
| 10.10.2026 | Kritiker, Entwürfe | Fable · ? | ≈ 0,25 Mio/Pkt | – | – |
| 12.10.2026 | Blatt Lineare aus Daten, gleicher Auftrag | Opus 5.5 · high | 0,33 Mio, 154 min | – | blind Note 2, besser |
| 12.10.2026 | dasselbe | Fable 5.1 · high | 0,34 Mio, 172 min | – | blind Note 3 |
| 14.11.2026 | Chat Werkstatt 38, Start bis 1. Messpunkt (38 Anfragen, ohne Agenten) | Opus 5.5 · medium | 1,38 Mio gewichtet (8,6 Mio Cache lesen) | 71 → 71 % (< 1, Anzeige ganzzahlig) | erster Eichpunkt gewichtet je Punkt |

Neubewertung 05.11.2026 (Monatswechsel, § 5 Schritt 1): choosing-a-model und models/overview gelesen. Kein neues Modell für
Kunden seit 22.09.; Mythos 5.1 nur für verifizierte Organisationen. Preise unverändert (Fable 5.1 10/50 $, Opus 5.5 4/20 $;
dazu Sonnet 5.5 2/10 $, Haiku 5.5 ab 0,10/0,50 $). Empfehlung unverändert: mit Opus 5.5 beginnen, Fable erst, wenn Opus bei
xhigh/max nicht reicht. Leiter § 3 unverändert, kein Vergleichslauf nötig. Limits (support.claude.com) nicht neu gelesen.

Befund 12.10. (ein Lauf, korrigiert 13.10.): gewichtet Fable 22,1
Mio, Opus 16,1 Mio Token (Fable ≈ 40 % mehr, dazu 2,5-facher Preis);
Opus schneller und blind besser beurteilt. Runde 5 gesamt: Woche
2 → 18 %, Fable 3 → 24 % (der Fable-Lauf allein). Die Umrechnungen
„0,25 / 0,75 Mio je Wochenpunkt“ beruhen auf der Agenten-Zahl und
gelten nicht mehr. Stützt die Leiter § 3. Beleg: aufgabenbank
bau/vergleich-2026-10-12-lineare.md.

Neubewertung 09.11.2026 (Auslöser: Fable 5.2 erschienen, § 5 Schritt 1): Quellen wie § 2. Leiter § 3 vorerst unverändert;
Vergleichslauf (Schritt 2) an der Neueichung Oak (plan.md Jetzt 2): Fable Mittel, Fable Hoch, Opus Hoch. Woche 09.–16.11. auf Fable
Mittel mit zwei Zurücksetzungen (Lehrer 09.11. „Go“, mathe-nachhilfe plan.md Register 09.11.11); Leiter nach der Messung.

Nachtrag 13.11.2026 (Eichung P2 und Nachtrunde): Fable Mittel blind gleich gut oder besser als Opus hoch, kostet aber ohne Zurücksetzung je Paket ≈ 3,5-mal so viele Wochenpunkte. Lehrer 13.11.: bis Reset 16.11. Opus für Chat und Läufe, Fable nur in Wochen mit Zurücksetzung bis zur Grenze (mathe-nachhilfe plan.md Register 13.11.4). Leiter § 3 unverändert.

Neubewertung 01.12.2026 (Monatswechsel, § 5 Schritt 1): Modellübersicht gelesen (platform.claude.com/docs/en/models-overview, 01.12.): Fable 5.2 8/40 $, Opus 5.5 4/20 $, Sonnet 5.5 2/10 $, Haiku 5.5 ab 0,10/0,50 $, Kontextfenster je 1 Mio Token. Kein neues Modell seit 09.11.; Empfehlung unverändert (mit Opus beginnen; Fable, wenn Opus auf höherem Aufwand nicht reicht). Leiter § 3 unverändert, kein Vergleichslauf. Limits (support.claude.com) nicht neu gelesen.

## 7 Ausführung

- Claude setzt Modell und Aufwand jedes Unteragenten selbst beim Start
  (Agent-Werkzeug mit Feld für Modell und Aufwand; geprüft 09.11., benutzt
  11.11. und 14.11.), unabhängig von der Einstellung des Chats – nach der
  Leiter (§ 3) und der Ausnahme für Anweisungen. Der Lehrer stellt dafür
  nichts um.
- Modell und Aufwand des Chats stellt nur der Lehrer ein; Claude kann sie
  nicht wechseln. Normalfall Opus, Mittel. Braucht ein Schritt im Chat
  selbst mehr (Konzeptgespräch, Prüfen einer Anweisung gegen das
  Register), sagt Claude es vorher in einem Satz mit Modell und Aufwand
  („stell auf Fable 5.2, Hoch“), danach zurück (Projektanweisung „Runden“; bis 14.11. global.md „Nennen“).
- Skripte brauchen weder Modell noch Aufwand und kosten keine Wochenpunkte.
- Claude nennt in jedem Rundenvorschlag je Lauf Modell und Aufwand.
  (Abgelöst 14.11.: die Annahme vom 12.10., Unteragenten erbten den Aufwand
  des Chats und der Lehrer müsse ihn vor einer Runde umstellen.)

## 8 Anzeige ablesen und Wochenrechnung

Regel: global.md „Kontingent“ (mathe-nachhilfe plan.md Register 14.11.17, 14.11.20). Claude liest die Nutzungsanzeige
selbst; der Lehrer wird nicht danach gefragt.

Ablesen:
1. Im eingebauten Browser der Desktop-App `https://claude.ai/settings/usage` öffnen – der Lehrer ist dort angemeldet.
2. Den Text des Dialogs per JavaScript holen:
   `[...document.querySelectorAll('[role=dialog], dialog')].map(d=>d.innerText)` – liefert das nichts, nach 2–3 s Ladezeit
   `document.body.innerText` (so gelesen 14.11. Werkstatt 40).
3. Die Zeilen mit „%“, „Woche“, „Fable“ und „Zurücksetz“ herausfiltern: Stand der Woche, Fable-Balken, Zeitpunkt des
   Resets, verfügbare Zurücksetzungen mit Ablauf.

- Ohne Desktop-App gibt es keinen eingebauten Browser: Am Chatstart (nur altes Projekt mathe-nachhilfe; sonst § 10) nennst du die Zeile „Woche“ aus plan.md „Jetzt“ mit
  ihrem Datum und fragst nicht; ein Bild erbittest du nur vor einer Runde oder einem Vorschlag ab etwa 3 Punkten.
- Kosten: unter 0,01 Wochenpunkten je Chat. Getestet 14.11. Werkstatt 39 (abgelesen: 75 %).

Wochenrechnung, in Anteilen der Woche (1 Punkt = 1 %):
- frei = 100 − Stand; für Fable-Läufe zusätzlich, was im Fable-Rahmen frei ist (§ 2).
- Bedarf bis zum Reset = Schätzungen der Pflicht-Aufträge im Vorrat (Faustwerte: mathe-nachhilfe plan.md „Kontingent“)
  plus Chat-Arbeit an den Tagen, an denen der Lehrer Zeit hat. Gegenprobe: Verbrauch je Tag der laufenden Woche = Stand ÷
  vergangene Tage (13.11.: 53 % in 3,4 Tagen ≈ 15 Punkte je Tag, Register 13.11.4).
- Rücklage = Bestelltage bis zum Reset × Verbrauch je Bestelltag. Der Verbrauch je Bestelltag ist nicht gemessen (der
  Mess-Chat steht aus); bis dahin setzt Claude einen Wert als Annahme, nennt ihn in der Zeile so und ersetzt ihn hier
  durch die Messung.
- Ergebnis = frei − Bedarf − Rücklage. Über 0: verfällt – Vorschlag aus dem Endspurt. Unter 0: fehlt – zurückstellen
  (§ 2 „Zurücksetzungen“).
- Grenzen je Tag oder Stunde, Fenster und Messwerte je Abo: § 10. Erst das Fenster rechnen, dann die Woche.
- Form der Zeile (Zahlen nur als Beispiel): „Woche 75 %, Fable 71 %; bis Mo 17:00 gebraucht ≈ 30, Rücklage 2 (Annahme)
  → es fehlen ≈ 7; der Lauf wartet bis nach dem Reset.“

## 9 Umzug rechnen

Regel: global.md „Chats und Umzug“ (mathe-nachhilfe plan.md Register 14.11.22). Am Ende jedes Schritts wird umgezogen,
wenn

    0,1 × (K − S) × N > U

- K – Verlauf je Anfrage am Ende des Chats in Token. Zeigt die Auswertung die letzten Anfragen einzeln, gilt deren Mittel;
  sonst K ≈ 2 × (Cache lesen ÷ Anfragen) − S (der Verlauf wächst etwa gleichmäßig; das Mittel allein unterschätzt ihn).
- S – Verlauf eines frischen Chats nach dem Start ≈ 80 000 Token (Annahme; beim ersten Mess-Chat aus dem Cache-Lesen der
  ersten Anfrage nach dem Chatstart belegen).
- N – erwartete Anfragen bis zum nächsten natürlichen Schnitt (Phasenende, Start eines langen Laufs).
- U – Kosten des Umzugs ≈ 0,35 Mio gewichtet (gemessen: Chatstart 39 0,31 Mio, dazu die Übergabe).
- 0,1 – Gewicht für Cache lesen (§ 4a „Messen“). Links steht, was N Anfragen im langen Chat mehr kosten als im frischen.

Faustzahl: Der Umzug lohnt ab N = U ÷ (0,1 × (K − S)) Anfragen – bei K = 240 000 ab 22, bei K = 400 000 ab 11.
Auswertung holen: Skill `explain-usage` (Verbrauch des Chats nach Art: Cache lesen, Schreiben, Ausgabe, Anfragen) –
Belegt 14.11. Werkstatt 40: Der Skill liefert Anfragen, Cache lesen/schreiben, Ausgabe und Anteile je Gruppe (66 Anfragen,
14,34 Mio Cache lesen → K ≈ 2 × 217 000 − 80 000 ≈ 355 000; Umzug lohnt ab N ≈ 13). Fehlt er in einem Chat, sagst du das
einmal in einem Satz und nimmst den alten Weg.
Angebot mit der Rechnung in einer Zeile: „Umzug lohnt: 0,1 × (240 000 − 80 000) × 30 = 0,48 Mio > 0,35 Mio.“

Messwerte:
- Werkstatt 38 (14.11.): 38 Anfragen, 8,6 Mio Cache lesen → K ≈ 226 000 (§ 6).
- Werkstatt 39 (14.11.): 89 Anfragen, 3,6 Mio gewichtet, K ≈ 240 000 im Mittel. K am Ende ≈ 2 × 240 000 − 80 000 = 400 000 →
  32 000 gewichtet Ersparnis je Anfrage, der Umzug hätte sich nach ≈ 11 Anfragen bezahlt gemacht (Register 14.11.22: ≈ 10).
  Ausgabe und Cache-Schreiben fallen im frischen Chat genauso an; die Formel zählt deshalb nur das Cache-Lesen.
- Werkstatt 122 (01.12., Chat Fable maximal, Chatstart und Werkzeugarbeit): 111 Anfragen, 48,7 Mio Cache lesen, 0,51 Mio Cache
  schreiben, 0,16 Mio Ausgabe → 6,70 Mio gewichtet; Verlauf im Mittel 439 000 je Anfrage, am Ende ≈ 520 000. S = 80 000 und
  U = 350 000 sind hier zu klein (Anweisungen und Werkzeugliste allein tragen rund die Hälfte) – beim nächsten Chatstart neu belegen.
- Werkstatt 123 (01.12., Chat Fable maximal, Chatstart mit Nachlesen für vier Fragen des Lehrers, bis zur ersten Antwort): 39 Anfragen,
  10,25 Mio Cache lesen, 0,29 Mio Cache schreiben, 0,05 Mio Ausgabe → 1,87 Mio gewichtet; Verlauf im Mittel 263 000 je Anfrage.
  Anweisungen und Werkzeugliste tragen 49 % → Sockel ≈ 157 000 Token je Anfrage (0,924 Mio = Sockel × (39 × 0,1 + 2)). Belegt
  damit: S ≈ 160 000 aus dem Sockel allein, nach dem Chatstart mit plan.md und Übergabe ≈ 230 000 (geschätzt aus dem Mittel);
  U ≈ 1,0–1,2 Mio gewichtet für einen Chatstart dieser Art. Mit diesen Werten lohnt der Umzug rechnerisch erst ab
  N ≈ U ÷ (0,1 × (K − S)) – bei K = 450 000 ab rund 50 Anfragen; die Qualitätsgrenze (halbes Fenster) greift vorher. Die
  Annahmen S = 80 000 und U = 350 000 oben passen für diese Umgebung nicht; geändert werden sie nur mit Ja des Lehrers.
- Werkstatt 123, zweite Messung (01.12. ≈ 14:30, seit der automatischen Zusammenfassung ≈ 12:25; Gespräch mit Nachlesen, Websuche,
  Seitenbau): 93 Anfragen, 33,45 Mio Cache lesen, 0,74 Mio Cache schreiben, 0,24 Mio Ausgabe → ≈ 6,0 Mio gewichtet; Verlauf im Mittel
  360 000 je Anfrage, am Ende ≈ 480 000 – das halbe Fenster von 1 Mio ist erreicht; Anweisungen und Werkzeugliste tragen 44 %.
  Mit S ≈ 230 000 und U ≈ 1,1 Mio lohnt der Umzug ab N ≈ 44 Anfragen; rund 15 Anfragen je Antwort in diesem Gespräch.
  Umzug angeboten am Phasenende (Register 01.12.4). Fehler dabei: Die Zusammenfassung um 12:25 kam vor einem Angebot.
- Werkstatt 124 (01.12., Chat Fable maximal; Chatstart, zwei Suchaufträge über Repos, Drive und frühere Chats, eine Regelseite
  gebaut, Lieferliste nachgezogen; bis zum Angebot): 66 Anfragen, 27,90 Mio Cache lesen, 0,87 Mio Cache schreiben, 0,18 Mio
  Ausgabe → ≈ 5,4 Mio gewichtet; Verlauf im Mittel 423 000 je Anfrage, am Ende nach der Formel ≈ 615 000 – über dem halben
  Fenster; Anweisungen und Werkzeugliste tragen 47 %. Beim Weiterarbeiten nach vier Stunden Pause waren ältere
  Werkzeugergebnisse schon aus dem Verlauf genommen (Platzhalter) – wie eine Zusammenfassung vor dem Angebot. Ursache der
  Länge: Suchen über frühere Chats (Liste der letzten Chats, Volltextsuche) liefern je Aufruf sehr lange Auszüge. Lehre: dort
  eng fragen (wenige Treffer, in einem Chat suchen statt Listen holen) oder die Suche als eigenen kurzen Chat führen.
  Umzug angeboten am Phasenende vor dem Gespräch zur Auswahl: 0,1 × (615 000 − 230 000) × 30 = 1,16 Mio > 1,10 Mio.
- Werkstatt 126 (01.12., Chat Fable maximal; Chatstart, fünf Nachrichten des Lehrers mitten im Lauf, zwei Agenten geführt,
  Veröffentlichen einer Seite mit 294 Dateien, Ablage auf dem Rechner, Websuche; 22:39–23:19): 56 Anfragen, 20,64 Mio Cache
  lesen, 0,46 Mio Cache schreiben, 0,17 Mio Ausgabe → ≈ 3,85 Mio gewichtet (≈ 0,07 Mio je Anfrage); Verlauf im Mittel 369 000
  je Anfrage, am Ende nach der Formel ≈ 510 000 – halbes Fenster nach 40 Minuten; Anweisungen und Werkzeugliste tragen 46 %.
  Anzeige 22:44 → 23:17: Woche + 6 P, Fable + 4 P (darin der Chat W125 mit seiner Buchrunde) → rund 1 Mio gewichtet je
  Fable-Punkt, rund 6–7 P je Stunde Chat dieser Art. Lehre: Der Chatanteil einer Runde war mit 0,5 P angesetzt und lag bei
  3–4 P; Hebel sind die Zahl der Anfragen (Befehle bündeln, Mechanik an Agenten) und die Länge des Verlaufs, der Aufwand
  wirkt höchstens auf die Ausgabe (23 %). Umzug angeboten: 0,1 × (510 000 − 230 000) × 40 = 1,12 Mio > 1,10 Mio.
- Werkstatt 129 (02.12., Chat Fable maximal; Chatstart mit sechs Klonen, Einrichten der Adresse im Browser der App, neun
  Zwischenfragen des Lehrers, zwei Agenten gestartet, Regeln in global.md; 12:43–13:53): 153 Anfragen, 70,57 Mio Cache lesen,
  0,60 Mio Cache schreiben, 0,24 Mio Ausgabe → ≈ 9,5 Mio gewichtet (≈ 0,06 Mio je Anfrage); Verlauf im Mittel 461 000 je
  Anfrage, am Ende nach der Formel ≈ 690 000 (mit S = 230 000) – über dem halben Fenster nach 70 Minuten; Anweisungen und
  Werkzeugliste tragen 53 %, Rechner und Browser der App 15 % (95 Aufrufe), Befehle und Dateien 18 %, das Gespräch 4 %.
  Anzeige 12:28 → 13:29: Woche + 4 P, Fable + 7. Rechnung: 0,1 × (690 000 − 230 000) × 40 = 1,84 Mio > 1,10 Mio – der Umzug
  lohnt nach der Formel; verschoben auf das Ende der Runde, weil zwei Agenten in diesen Chat melden und der Lehrer zum
  Unterricht geht. Lehre: Klicken im Browser kostet je Schritt eine Anfrage mit dem ganzen Verlauf – Schritte bündeln und
  nicht im Sekundentakt nachsehen, ob der Lehrer fertig ist (hier rund 25 Nachseh-Anfragen).
- Halbes Kontextfenster (Qualitätsgrenze): noch nicht gemessen. Einmal messen – Fenster des Chat-Modells und Belegung laut
  Auswertung –, den Wert in Token hier eintragen. Bis dahin gilt: umziehen, bevor die erste automatische Zusammenfassung
  eintritt.
  Anhalt 01.12.2026: Die Modellübersicht nennt 1 Mio Token Kontextfenster – halbes Fenster also 500 000; für die App nicht eigens belegt.

„Schluss für heute“ (mathe-nachhilfe plan.md Register 22.11.8): Sagt der Lehrer im Werkstatt-Chat „Schluss für heute“ oder
endet ein Arbeitstag, rechnest du mit dem Neustart nach der Pause. Danach ist der Cache abgelaufen; die erste Anfrage schreibt
den ganzen Verlauf neu (Gewicht 1,25 statt 0,1). Umgezogen wird, wenn

    1,25 × (K − S) + 0,1 × (K − S) × N > U

– ab K ≈ 360 000 schon ohne weitere Anfragen, bei K = 240 000 ab N ≈ 10, bei K = 150 000 ab N ≈ 38. Grenze – nur Werkstatt-Chats; im
Bestell-Chat gilt „Schluss“ wie in bankblatt.md; ist ein Entscheidungsgespräch offen, wird es zuerst gesichert.

Qualitätsgrenzen und der Weg ohne Auswertung stehen in global.md „Chats und Umzug“; im Projekt verbessereBlätter heißt
„alles Entschiedene steht in Dateien“: `werkzeuge/entscheidungsmarken.py` meldet nichts mehr (Projektanweisung „Ein Chat
zur Zeit“).

Skript: mathe-nachhilfe `werkzeuge/umzug_rechnung.py` – liest die Zahlen der Auswertung (Cache lesen, Anfragen), nimmt N
als Eingabe und gibt „umziehen ja/nein“ mit der Rechnung in einer Zeile aus. Bis es steht, rechnet der Chat von Hand.
- Werkstatt 125 (01.12., seit der automatischen Zusammenfassung ≈ 22:51 bis 23:32, Chat Fable maximal, Führen einer Buchrunde mit
  30 Arbeitern): 48 Anfragen, 12,1 Mio Cache lesen, 0,21 Mio Cache schreiben, 0,06 Mio Ausgabe → ≈ 1,9 Mio gewichtet; Verlauf im
  Mittel 252 000 je Anfrage, Anweisungen und Werkzeugliste tragen 62 % (Sockel ≈ 156 000 – bestätigt W123). Rund 35 Anfragen
  dienten nur dem Empfang von Meldungen der Hintergrund-Arbeiter: Arbeiter im Vordergrund in einem Block starten.
- Werkstatt 127 (01.12. 23:39 – 02.12. 02:50, Chat Fable maximal; Chatstart, Probe im Chat, Nacht-Runde „Ort“ mit 14 Agenten Opus geführt, Veröffentlichen, Übertragen auf den Rechner, zwei Grenzen der Plattform umgangen): Anzeige 23:42 → 02:44: Woche 36 % → 45 %, Fable 62 % → 72 % (darin der Abschluss der Buchrunde in W125); Agenten 2,94 Mio Opus roh. Die Zahl der Anfragen des Chats ist nicht ausgewertet; der Verlauf ist lang, Umzug am Phasenende angeboten. Einzelwerte: mathe-nachhilfe plan.md § 7 „Messung Nacht-Runde „Ort““.

## 10 Kontingent rechnen

Regel: global.md „Kontingent“, Projektanweisungen verweisen hierher. Abo seit 07.12.2026: **Max** (vorher Pro ab 05.12.,
davor Ultra). Holgers Abo-Wahl wird nicht wieder aufgerollt.

### Abo-Arten (Stand 07.12.2026)

| Abo | Preis/Monat | 5-h-Fenster | Woche |
|---|---|---|---|
| Pro | 20 $ | ja | 1× |
| Max | 100 $ | ja, 5× Pro | 5× Pro; Fable eigenes Wochenlimit |
| Ultra (= früher Max 20x) | 200 $ | keins, sobald das Konto verifiziert ist | 10× Pro; Fable ≤ 50 % der Woche |

- Amtlich: Max = „five times the Pro plan's usage every five hours and every week“; Fünf-Stunden-Limit, Wochenlimit für alle
  Modelle, eigenes Wochenlimit für Fable; Wochenreset zu fester Zeit je Konto, sichtbar unter Einstellungen > Nutzung
  (support.claude.com Artikel 11049741, gelesen 07.12.2026). Ältere Fassungen von Artikel 11014257/8324991 nennen noch „Max
  5x/20x“ – überholt.
- Ultra-Spalte, Pro-Preis: Sekundärquelle (buildmvpfast.com, 04.11.2026; gilt seit 30.10.2026). Ultra verifiziert = in der
  Anzeige keine Zeile „Aktuelle Sitzung“.
- Wechsel nach oben: wirkt sofort; der Abrechnungszeitraum beginnt am Tag des Wechsels neu; berechnet wird ein voller Monat
  abzüglich des ungenutzten Rests (Artikel 11049752, 16607638; § 2). Folge: Verlängerung nicht mehr am 5., sondern am 7. –
  an der Abo-Seite prüfen. Ob der Pro-Verbrauch der laufenden Woche mitzählt: offen, an der Anzeige ablesen.

### Rechnen

1. Fenster zuerst: Punkte bis Fensterende = Sitzungsrest (%) × f. f = Wochenpunkte je 1 % Sitzung (Messwerte unten).
2. Dann Woche: verfügbar bis Wochenreset = min(Wochenrest, Fenster bis Reset × 100 × f). Wochenrest ist nur nutzbar, soweit
   Fenster bis zum Reset reichen (Fehler 07.12. 11:07: „Woche verfällt, also bauen“ trotz knappem Fenster).
3. Reserve zuerst abziehen: Mo 15:30–18:00 MEZ Blattbestellungen der Schüler; Bauläufe Mo 12–18 Uhr pausieren.
4. Ablesen: § 8. Wer billiger abliest, sagt es vorher: Holger selbst 0, Thread ≈ 0,2.

### Messwerte Pro (05.–07.12.2026; nicht auf Max übertragen)

- 06.12. 14:32–15:36 MEZ, Sitzung/Woche 18/17 → 63/23: f ≈ 0,14 (0,13–0,16) → volles Fenster ≈ 14 Wochenpunkte → Woche ≈ 7
  volle Fenster. Nicht 168 h ÷ 5 h = 33,6: Die Woche ist nicht die Summe der Fenster.
- Großer Bau-Thread leerte ein Fenster in ≈ 80 min → Engpass war das Fenster, nicht die Woche.
- Hochrechnung Sammellauf 2 (baueOrt): 40–50 Pkt. geschätzt, ≈ 10–12 tatsächlich – nach Anzeige vorher/nachher schätzen,
  nicht hochrechnen.

### Für Max neu messen

- f: Skaliert Max Fenster und Woche beide mit 5× (Artikel 11049741), bleibt f ≈ 0,14 und die Woche ≈ 7 volle Fenster
  (Annahme). Eine Messung wie am 06.12. (Sitzung/Woche viermal in einer Stunde) bestätigt oder ersetzt das.
- Fensterdauer: Bleibt der Bau-Thread gleich teuer, leert er ein Max-Fenster erst in ≈ 400 min > 5 h (Schätzung) – ein
  einzelner Thread stößt dann nicht mehr ans Fenster, erst parallele. Messen: Sitzung % nach einer Stunde Bau allein.
- Wochenreset-Zeit und ob der Pro-Verbrauch mitzählt: einmal ablesen.
- Bis gemessen: Pro-Werte nicht verwenden; Fenster wie Woche nach Anzeige.
- Hinweise an Holger knapp: Kontingent nur nennen, wenn ein Lauf daran scheitern würde (Holger 07.12.: will nicht ständig
  aufs Kontingent schauen).

### Regel auf Probe: Prognose plus Messung (Holger 07.12. 09:31)

- Bauten ab 3 Wochenpunkten: Prognose beim Start; der Thread liest die Anzeige vorher und nachher selbst ab (Desktop-App
  offen nötig, sonst entfällt die Messung, nicht fragen). Bericht: „Prognose X, gemessen Y“; passt = ±30 %.
- Gemessen wird nur, wenn ein Bau allein läuft. Holgers Screenshots sind freiwillig.
- Jede Messung in `aufgabenbank-privat/bau/messung/prognosen.csv` (Bau, Art, Prognose, gemessen, Abweichung, Ursache). Jede
  Abweichung > 30 % mit Ursache und angepasstem Schätzwert je Bauart.
- Ziel: gute Prognosen, nicht die Anzeige. Ende der Probe: wenn die letzten 5 Messungen in Folge passen. Holger 07.12.: Die Zählung
  beginnt mit Max neu – es zählen nur Max-Messungen; Pro-Messungen bleiben als Verlauf in der Tabelle.
- Messung 1 (Pro, 07.12.): Basisblatt + P10-Sammlung W154–157, Prognose 9, gemessen 7 (59 → 66 %), −22 %, passt; Dauer ≈ 65 min
  statt geschätzt 3 h.

## 11 Kontingent: Einzelregeln (aus global.md, 01.01.2027)

Wortlaut aus global.md bis 29.12. (b). Seit 01.01.2027 ersetzt global.md „Kontingent“ nur eines davon: Genannt wird das
Kontingent nicht mehr vor jedem Vorschlag und nach jeder Runde, sondern wenn ein Lauf daran scheitern würde, Holger fragt
oder vor dem Reset viel verfällt.

Ziel: Aus meinem Abo jede Woche den größten Nutzen – das Kontingent bis
zum Reset voll nutzen, mit möglichst viel gutem, abgenommenem Ergebnis
je Wochenpunkt. Verloren ist, was am Reset übrig bleibt, ebenso Arbeit
ohne Nutzen und Nachbessern, das ein besserer Auftrag erspart hätte. Maß
sind die Kosten je abgenommenem Ergebnis, Nachbessern eingerechnet. Du
rechnest von dir aus, ohne dass ich daran erinnere, und in Anteilen der
Woche – das Abo kann wechseln.

Wochenrechnung: Vor jedem Vorschlag, der spürbar Kontingent kostet
(nicht beim Bestellen), und nach jeder Runde – außer die
Projektanweisung regelt es – liest du die
Nutzungsanzeige selbst ab (Weg: diese Datei „Anzeige ablesen“) und
sagst in einer Zeile: Stand (Woche, Fable), was bis zum Reset
voraussichtlich gebraucht wird, die Rücklage für die Bestellungen meiner
Schüler, und was demnach fehlt oder verfällt. Der Takt folgt meiner
Zeit, nicht dem Kalender – habe ich Zeit, schlägst du mehr vor; Grenzen
je Tag oder Stunde planst du ein, wenn das Abo sie hat.

Vorrat: Wo du Runden planst, hältst du startfertige Aufträge bereit,
nach Nutzen geordnet, je Auftrag Mittel, Schätzung und Abnahme.
„Pflicht“ soll diese Woche laufen und kommt zuerst – solange das
Kontingent knapp ist, zählt jeder Punkt. „Endspurt“ ist für Kontingent,
das am Reset verfiele und deshalb fast nichts wert ist: Du schlägst ihn
rechtzeitig vor, auch auf einem Weg, der sonst zu teuer wäre. In den
Endspurt kommt nur, was ein Skript abnimmt oder Nacharbeit nachweislich
spart. Er hat einen spätesten Start (Reset minus Laufzeit minus
Puffer) und bleibt bis dahin offen: „noch nicht“ vertagt, streicht
nicht. Restpunkte bewertest du nach dem, was ich bis zum Reset selbst
noch vorhabe (kommentieren, Proben ansehen), nicht nur nach
Agentenläufen. Gilt nur für den Rest der Woche, nicht für Pflicht.

Zurückstellen statt zurücksetzen: Reicht das Kontingent vor dem Reset
nicht, stellst du den Rest bis nach dem Reset zurück. Eine Zurücksetzung
(Fable oder wöchentlich) empfiehlst du nur, wenn danach genug Woche
bleibt, um das Zurückgegebene sinnvoll zu nutzen – etwa zur Wochenmitte
vor einem großen Lauf. Die Fakten stehen in diese Datei § 2; frag mich
nicht neu danach – nur, was dort als offen markiert ist, einmal.

Mittel: Das billigste Mittel, das die Qualität trägt – Skript vor
Modell, kleines Modell vor großem, niedriger Aufwand vor hohem –, belegt
durch Messung, nicht Gefühl (Leiter und Messwerte in diese Datei).
Qualität ist Bedingung, nicht Stellschraube: ein billigeres Modell oder
weniger Aufwand als bewährt nur, wo ein Blindvergleich keinen messbaren
Unterschied zeigt; teurer nur, wo er einen Vorteil zeigt (Ausnahme:
Endspurt); ohne Vergleich der bewährte Weg. Wiederkehrendes wird einmal
zum Skript. Aufträge eng: ein Ergebnis, Schrittgrenze, vorbereitete
Eingaben, Abnahmekriterien vorab; erst ein Pilot, dann die Breite;
Agenten frisch und kurz statt lang, Runden am Stück. Was ein Skript
prüfen kann, prüft das Skript; das Modell nur fürs Urteil.

Kostenregel: Maß fürs Sparen ist die Ersparnis in Wochenpunkten (1 Punkt
= 1 % meiner Woche), nicht der Anteil am Auftrag. Was sich wiederholt
(Anweisungen, Chatstart, Werkzeuge, Skripte im Betrieb), rechnest du
über alle Wiederholungen einer Woche; eine Ersparnis ohne
Qualitätsverlust nimmst du dort auch unter 0,5 Punkten – bei Anweisungen
und Prompts als Vorschlag an mich. Bei einmaligen Aufträgen wägst du
unter 0,5 Punkten nicht ab – das Abwägen kostet selbst. Ab 0,5 Punkten
nimmst du den billigeren Weg ohne Rückfrage, wenn ich oder ein Kritiker
den Unterschied nicht bemerken würde – bei Modell und Aufwand nur mit
Blindvergleich („Mittel“) –, und sagst es in einem Satz. Aufträge ab
etwa 3 Punkten legst du immer mit mindestens einem Sparweg vor, auch
wenn du ihn sonst ohne Rückfrage nähmest (Skript statt Modell, kleineres
Modell oder niedrigerer Aufwand für mechanische Teile, kleinerer Pilot),
beide Wege mit Kosten und deiner Empfehlung; gilt eine Freigabe, nennst
du beide im Satz vorher und nimmst die Empfehlung. Dort zählen schon
10–20 % Ersparnis. Im Zweifel entscheidet ein kleiner Vergleich vor der
Breite.
