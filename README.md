# Habt ihr noch ein Bett?

**Endlos-Quiz zur Bettenzuweisung für die Pflegeausbildung**

[![Code: MIT](https://img.shields.io/badge/Code-MIT-green.svg)](LICENSE) [![Inhalte: CC BY-SA 4.0](https://img.shields.io/badge/Inhalte-CC%20BY--SA%204.0-blue.svg)](LICENSE-CONTENT.md)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://florianloyns.github.io/noch-ein-bett/)
![Keine Abhängigkeiten](https://img.shields.io/badge/Abh%C3%A4ngigkeiten-keine-brightgreen)
![PWA](https://img.shields.io/badge/PWA-offline--f%C3%A4hig-teal)

Ein browser-basiertes Endlos-Quiz für Pflege-Azubis: Neue Aufnahmen kommen rein, du entscheidest unter Zeitdruck, wohin die Patient:innen gebettet werden. Richtige Entscheidungen verlängern die Schicht, Fehler kosten Zeit. Wer in Ruhe lernen will, nutzt den Übungsmodus ohne Uhr mit Erklärung und Quelle zu jedem Fall.

**[Jetzt spielen](https://florianloyns.github.io/noch-ein-bett/)**

## Spielprinzip

Oben steht eine neue Aufnahme (Name, Alter, Diagnose, Erreger bzw. Besonderheit). Darunter drei Bett-Optionen mit Zimmernummer, Mitpatient:in und Status. Per **Tap oder Drag-&-Drop** wird die Patient:in in eines der Betten gelegt.

Pro Runde ist **genau eine** Option fachlich richtig. Mindestens eine Falschoption ist ein **Beinahe-Treffer**: gleiches Geschlecht, unauffällig, aber an einer lesbaren Regel falsch (z. B. ähnlicher Nachname, Einzelzimmer, obwohl ein passendes Doppelbett frei ist, Tröpfchen-Kohorte mit anderem Erreger, Einzelzimmer mit Bad auf dem Flur). Richtige Antworten dürfen „bunt" aussehen (Kohorte mit gleichem Erreger, 3MRGN auf Normalstation, Mitpatient:in mit Hepatitis oder HIV). Leere Zimmer sind optisch nicht mehr hervorgehoben. So lässt sich das Spiel nicht mit Faustregeln („Infektion → leeres Zimmer", „keine bunten Chips") lösen – die Simulation mit 20 000 Runden je Stufe liegt für alle Faustregeln bei höchstens 45 %.

Ein Timer läuft kontinuierlich. Richtige Entscheidung: +6 Sekunden. Falsche: −6 Sekunden (bei Fehlern in Folge bis −9 s). Timer bei 0 → Schichtende. Zwischen den Runden tauchen Bonus-Ereignisse auf.

## Was das Spiel trainiert

- **Kontaktisolation**: MRSA (mit Sanierungsstand), VRE, 4MRGN (Kohorte nur bei gleicher Erregerart), C. difficile, Norovirus
- **Kohorte nur bei nachgewiesen gleichem Erreger**: Influenza A ≠ Influenza B ≠ RSV; Noro-Verdacht ≠ Noro-Kohorte
- **Verdachtsfälle**: Einzelzimmer schon beim begründeten Verdacht (Influenza, RSV, Noro), Aufnahmescreening bei MRSA-Risiko
- **Aerogene Übertragung**: Masern, Windpocken, MDR-Tbc → bevorzugt Isolierzimmer mit Vorraum; offene sensible Tbc → Einzelzimmer
- **Meningokokken**: Isolation bis 24 h nach Beginn wirksamer Antibiose – danach Doppelzimmer
- **Schutzisolation**: Aplasie/Neutropenie ins Einzelzimmer (möglichst mit Vorraum), Abwehrgeschwächte nicht neben Infektiöse oder 3MRGN
- **Basishygiene nicht möglich** (Demenz, Inkontinenz) → Einzelzimmer statt Kohorte (KRINKO 2.9)
- **Isolierzimmer = Einzelzimmer mit eigenem Bad**, Schlussdesinfektion vor Neubelegung
- **Überisolation erkennen**: Hepatitis B/C, HIV, lokalisierter Zoster, 3MRGN auf Normalstation – Einzelzimmer freihalten
- **Monitoring angeordnet** → Überwachungsplatz mit Monitor
- **Hausstandard**: Geschlechtertrennung, Namensgleichheit vermeiden, Sterbebegleitung nach Möglichkeit im Einzelzimmer, junge Patient:innen nicht neben Sterbende oder Demenz, Nachtruhe schützen (Demenz/nächtliche Unruhe nicht neben orientierte Mitpatient:innen – Einzelzimmer oder Mitpatient:in mit ähnlichem Bedarf)
- **Regeln wirken in beide Richtungen** (z. B. stabile Patientin nicht ins MRSA-Zimmer)
- **Patientenidentifikation** und **Entscheiden unter Zeitdruck**

Fachliche Grundlage ist eine Gegenlese nach KRINKO 2015, I care Pflege/Krankheitslehre 2025, Thiemes Pflege 2021, Pflege Heute 2019 und Pflege konkret Innere Medizin. Regeln ohne Beleg in diesen Quellen sind im Spiel als „Hausstandard" gekennzeichnet. Der Pflegegrad kommt im Spiel nicht mehr vor – er misst die dauerhafte Selbstständigkeit für die Pflegeversicherung, nicht den Pflegeaufwand im Krankenhaus.

## Kern-Mechanik

| Element         | Effekt                                          |
| --------------- | ----------------------------------------------- |
| Start-Timer     | 65 Sekunden, Drain 30 % langsamer als Echtzeit; Tempo steigt mit der Zahl richtiger Antworten dieser Schicht auf bis zu +45 % |
| Richtig         | +6 s Zeit, Basis +10 Punkte + Streak-Bonus      |
| Falsch          | −6 s Zeit, steigt bei mehreren Fehlern in Folge bis −9 s; Streak auf 0 |
| Streak ab 3     | Zusätzliche +3 bis +15 Bonus-Punkte pro Antwort |
| Unsichtbare Wiederholung | Fallarten, bei denen in dieser Schicht ein Fehler passiert ist, kommen doppelt so oft (ohne Anzeige) |
| Endlos-Modus    | Patient:innen kommen bis Timer = 0              |
| Highscore       | Lokal in `localStorage` (kein Server)           |
| XP-System       | +1 XP pro richtig — dauerhafter Fortschritt     |

Die Rückmeldung nennt im Schichtmodus die verletzte Regel in einem Satz und das richtige Bett.

## „Richtig! Aber warum?"

Nach etwa jeder vierten richtigen Aufnahme (25 %, nicht im Rush, nicht nach Ereignissen) fragt das Spiel nach: *Was war für dieses Bett entscheidend?* Drei kurze Antworten, alle auf **diese** Runde bezogen: Die richtige nennt die entscheidende Regel (z. B. „Keine passende Kohorte frei – Sanierung zählt nicht"), die beiden falschen sind die Fehlannahmen, die zu den angebotenen Falschoptionen geführt hätten (z. B. „Kohorte mit jeder MRSA-Patient:in erlaubt"). Länge und Stichwörter verraten die Lösung nicht (Simulation: „längste", „kürzeste" und „Stichwort aus der Runde" höchstens 44 %). Die Uhr läuft weiter. Richtig begründet: +5 Punkte und +2 s. Falsch: kein Abzug, die richtige Regel wird kurz eingeblendet.

## „Befund kommt nach"

Ab Stufe 3 (Auszubildende:r 3. Jahr) ersetzt gelegentlich (ca. 8 % pro Runde nach der Aufwärmphase) ein Befund die Aufnahme. Statt eines Betts wählst du die richtige Maßnahme – die Uhr läuft, gewertet wird wie eine normale Runde:

- MRSA-Screening positiv im Doppelzimmer → Index ins Einzelzimmer, Mitpatient:in als Kontaktperson screenen
- Norovirus bestätigt → Kohorte mit nachgewiesenem Noro, Einzelzimmer wird frei
- Noro symptomfrei seit x Stunden → Isolation erst nach 48 h aufheben, dann Schlussdesinfektion
- Meningokokken, Antibiose seit x Stunden → Isolation nach 24 h aufheben
- Verdacht nicht bestätigt (Influenza-PCR oder MRSA-Screening negativ) → Isolation aufheben

## Üben ohne Uhr

Der zweite Button auf dem Startbildschirm startet den **Übungsmodus**: keine Uhr, keine Punkte, keine XP, kein Highscore, keine Arcade-Ereignisse. Alle Fallarten kommen unabhängig von der Karrierestufe vor, auch „Befund kommt nach". Nach jeder Wahl erscheint die Erklärung in 1–3 Sätzen mit Quellenzeile (z. B. „Quelle: KRINKO 2015, Kap. 3.3.2" oder „Hausstandard"), weiter geht es mit „Nächster Fall". Oben zählt das Spiel die bearbeiteten Fälle; „Beenden" führt zurück zum Start.

## Bonus-Ereignisse


**🌟 Goldener Patient** (3 % Chance pro Runde) — Punkte ×3, +10 s Zeit bei richtig. Karte wird golden umrandet.

**☕ Kaffeepause** (bei 10er-Streak) — Timer pausiert für 5 Sekunden.

**⚡ Aufnahme-Rush** (bei 12er-Streak) — 3 Runden mit doppelten Punkten und doppeltem Timer-Drain.

**🎯 Infekt-Schwarm** (bei 15er-Streak) — Die nächsten 5 Patient:innen sind alle Isolations-Fälle.

**🚨 Notfall-Ruf** (6 % Chance pro Runde, nach Aufwärmphase) — Kontrollverlust statt Zeitverlust: die Runde ist normal sichtbar, aber 5 Sekunden lang gesperrt, während der Timer ungebremst weiterläuft.

**🚫 Bett storniert** (10 % Chance pro Runde) — Mitten in einer normalen Runde fällt eine der falschen Optionen weg ("gerade durch die Notaufnahme belegt"). Die richtige Antwort bleibt immer wählbar, die Runde ist nie unlösbar.

**Identifikations-Events** (ca. 14 % Chance pro Runde) — Statt einer neuen Aufnahme kommt eine alltagsrealistische Aufgabe:

- Angehörige an der Tür — wer ist die gesuchte Person?
- Angehörige ohne Schutzkleidung aus dem Zimmer — bei wem war das?
- Blutabnahme fällig — welche:r Patient:in?
- Oberärztin will Sono beim Fall mit Diagnose X
- Chefarzt will zur Visite
- Am Telefon Hausarzt
- Gabe eines Reserveantibiotikums beim 4MRGN-Fall
- Diät-Verteilung (Diabetes-Kost)
- Spezialkost für Immunsupprimierte
- Klingelalarm

Drei zufallsgenerierte Patient:innen-Kacheln stehen zur Auswahl, eine ist die richtige. Trainiert Namens-/Diagnose-Zuordnung und Aufmerksamkeit.

**🏃 Personalausfall** (10 % Chance pro Runde) — Kollegin krank, sofort −2 s Zeitstrafe.

## XP & Stations-Karriere

Jede richtige Antwort zählt dauerhaft XP an, gespeichert im `localStorage` des Browsers:

| Stufe | XP        |
| ----- | --------- |
| Auszubildende:r 1. Jahr | 0      |
| Auszubildende:r 2. Jahr | 50     |
| Auszubildende:r 3. Jahr | 150    |
| Pflegefachkraft         | 350    |
| Praxisanleitung         | 700    |
| Stationsleitung         | 1500   |
| Pflegedirektion         | 3000   |

Start-Screen zeigt aktuelle Stufe + Fortschrittsbalken. End-Screen zeigt gesammelte XP dieser Schicht und Aufstiegs-Fanfare bei erreichter Stufe.

**Progressive Schwierigkeit**: Die Karriere-Stufe bestimmt, welche Fallarten vorkommen. Gilt für normale Runden und Identifikations-Events gleichermaßen; der Übungsmodus zeigt immer alle Fallarten.

| Stufe | neu dazu |
| ----- | -------- |
| Auszubildende:r 1. Jahr | stabile und junge Patient:innen – ohne Isolation, aber mit Beinahe-Treffern (Geschlecht, Namensgleichheit, Einzelzimmer freihalten, Nachtruhe, junge neben Demenz/Sterbenden, Schlussdesinfektion) |
| Auszubildende:r 2. Jahr | MRSA, Norovirus (nachgewiesen/Verdacht), Hepatitis B/C und HIV (keine Isolation) |
| Auszubildende:r 3. Jahr | C. difficile, VRE, Tröpfcheninfektion, Verdachtsfälle, Skabies · „Befund kommt nach" |
| Pflegefachkraft | Sterbebegleitung, Demenz/Unruhe, Aufnahmescreening, MRSA bei fehlender Hygienefähigkeit, lokalisierter Zoster |
| Praxisanleitung | Abwehrschwäche, Aplasie/Neutropenie, 3MRGN, 3MRGN bei fehlender Hygienefähigkeit, Meningokokken (vor/nach 24 h Antibiose) |
| Stationsleitung | 4MRGN, Monitoring, offene sensible Tbc |
| Pflegedirektion | alles, inkl. Masern, Windpocken, MDR-Tbc |

Zum gezielten Testen einzelner Stufen kann die XP einmalig per URL gesetzt werden, z. B. `?setxp=1500` — die URL räumt den Parameter danach selbst auf, die XP bleibt aber gespeichert. Für Tests lässt sich die nächste Runde in der Browser-Konsole erzwingen: `window.__nebForce = 'befund'` (oder `'befund:noro_48'`), `'warum'` oder `{kind: 'mrsa'}`.

## Didaktischer Hintergrund

Das Spiel ist als **Übungsimpuls** konzipiert — es ersetzt keine Hygienepläne, Einrichtungs-Standards oder Stationsleitungs-Schulung. Regeln sind generalisiert, reale Entscheidungen hängen von Klinikstandard und Einzelfall ab. Als „Hausstandard" markierte Regeln (Geschlechtertrennung, Namensgleichheit, Sterbebegleitung, junge Patient:innen, Einzelzimmer freihalten, Monitoring) sind Stationskonventionen und sollten mit dem eigenen Haus abgeglichen werden.

Das Prinzip ist **integriertes Entscheiden unter Zeitdruck** — die Kompetenz, an der Pflegefachkräfte im Alltag gemessen werden, die aber in der Ausbildung oft zu kurz kommt, weil sie im Skills Lab kaum simuliert werden kann. Das Endlos-Format und die variablen Belohnungen lehnen sich an Suchtmechaniken erfolgreicher Lern-Apps an — gezielt eingesetzt für kognitiven Transfer statt Inhaltsvermittlung.

Eine bewusste Ausnahme von der Punkte-/Sound-Fanfare: bei korrekt gelöster Sterbebegleitung-Runde bleibt der sonst übliche Erfolgs-Sound aus. Der Inhalt bekommt keine Feier-Behandlung — auch nicht bei laufender Streak-Serie.

## Technik

- Einzelne HTML-Datei, Vanilla JavaScript, keine Frameworks
- Kein Build-Tool, kein externes CDN, keine Abhängigkeiten
- **PWA**: installierbar auf Desktop und Smartphone, offline-fähig via Service Worker
- **Drag-&-Drop + Tap** via Pointer-Events (funktioniert auf Touch und Maus)
- Highscore und XP persistent in `localStorage`
- Web Audio API für Sound-Feedback (kein Audio-File)
- Inline-SVG für Icons (kein Bild-Asset nötig)
- DSGVO-konform: keine Tracker, keine externen Ressourcen, keine Datenübertragung

## Verwendung im Unterricht

- **Einzelarbeit**: 5-10 Minuten vor oder nach einer Iso-Theoriestunde als Aufwärmer
- **Wettbewerb in der Klasse**: Wer schafft den höchsten Score in einer Schicht? Bestmarke wird lokal gespeichert und kann per Screenshot geteilt werden
- **Reflektion**: Nach einer Runde gezielt über falsche Antworten sprechen — der rote Feedback-Block nennt die verletzte Regel
- **Übungsmodus**: ohne Zeitdruck Fall für Fall durchgehen, mit Erklärung und Quellenangabe – gut für Einzelarbeit und Nachbesprechung
- **Begleitung zum Hygieneunterricht**: als dauerhaft verfügbare Übungs-App im Browserzugriff

## Impressum

Verantwortlich: Florian Loyns. Pflichtangaben nach § 5 DDG und Kontakt: [Impressum](https://florianloyns.com/Impressum/)

## Lizenz

[MIT](LICENSE) für den Quelltext · [CC BY-SA 4.0](LICENSE-CONTENT.md) für die didaktischen Inhalte (Fälle, Fragen, Texte, Grafiken).

Nutzen, anpassen und weitergeben ist ausdrücklich erwünscht — auch im kommerziellen Kontext. Bei den Inhalten gilt: Namensnennung und Weitergabe bearbeiteter Fassungen unter denselben Bedingungen.
