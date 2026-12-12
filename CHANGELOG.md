# Changelog

## 0.7.9 (12.12.2026)

- Speech2Anywhere empfiehlt jetzt Ollama 0.40.22; in dieser Fassung stürzt Ollama nicht mehr ab, wenn beim Herunterladen eines Modells eine fehlerhafte Antwort aus dem Netz kommt
- Ist eine ältere Fassung installiert, meldet sich Speech2Anywhere einmal und bietet das geprüfte Setup im Tray-Menü unter „Ollama-Empfehlung ansehen…“ an; neue Installationen bringen Ollama 0.40.22 gleich mit
- Von 0.5.5 bis 0.7.8 aus lädt das Update in der App nur das Programmpaket

## 0.7.8 (08.12.2026)

- Speech2Anywhere ist jetzt in Einklang mit der EU-KI-Verordnung in der Fassung der Verordnung (EU) 2026/1744
- Ein unzensiertes Modell bietet Speech2Anywhere nicht mehr an; das Startbild zeigt „NO CLOUD“ statt „UNCENSORED“, und bereits eingetragene Modelle bleiben unverändert
- Beim Bearbeiten per Sprachbefehl überarbeitet die KI nur den markierten Text, also Ton, Form, Länge, Rechtschreibung oder Sprache; verlangt ein Befehl neuen Inhalt, bleibt die Auswahl unverändert
- Das Sprachmodell lässt sich im Reiter „Politur“ weiter wechseln, etwa gegen neuere und bessere Modelle
- Von 0.5.5 bis 0.7.7 aus lädt das Update in der App nur das Programmpaket

## 0.7.7 (05.12.2026)

- Ein Mikrofon, das erst nach dem Programmstart eingesteckt oder eingeschaltet wird, findet Speech2Anywhere beim nächsten Diktat; vorher blieb es bis zum Neustart unsichtbar
- Von 0.5.5 bis 0.7.6 aus lädt das Update in der App nur das Programmpaket

## 0.7.6 (23.11.2026)

- Die Politur ändert nur noch Wörter, bei denen die Erkennung unsicher war; sicher erkannte Wörter setzt eine Gegenprüfung zurück, Füllwörter und Versprecher entfernt sie weiter
- Neuer Schalter „Wortgetreu“ im Reiter Politur: Die Politur setzt dann nur Satzzeichen und Großschreibung
- Gelernte Korrekturen greifen erst, wenn sie in zwei Diktaten vorkommen, und Paare, die nur nach Umformulieren aussehen, werden nicht mehr gelernt
- Gelernte Begriffe gehen über `whisper.learned_terms_in_prompt` in die Erkennung, voreingestellt aus
- Von 0.5.5 bis 0.7.5 aus lädt das Update in der App nur das Programmpaket

## 0.7.5 (21.11.2026)

- Siamkatze Zini: Die hellen Fellflecken bleiben im Kopf, über dem Kopf steht kein heller Rand mehr, und die Kopflinie ist durchgehend kräftig
- Von 0.5.5 bis 0.7.4 aus lädt das Update in der App nur das Programmpaket

## 0.7.4 (20.11.2026)

- Lernen aus Korrekturen: Ist die neue Schreibung eindeutig, etwa ein Name oder Fachbegriff, der fast gleich klingt, greift sie schon ab dem nächsten Diktat; Korrekturen werden alle drei Minuten ausgewertet, sobald die gesendete Nachricht da ist
- Reiter Sound: Den Klang wählst du in einer eigenen Auswahl, unabhängig vom Stil der Anzeige; die Schalter heißen „Beim Start“ und „Beim Ende“ und passen damit auch zum Umschalt-Modus
- Die Siamkatze heißt jetzt Zini und klingt echt: 13 Aufnahmen (Miauen, Schnurren, Knurren, Glöckchen), die sich zufällig abwechseln
- Alle Maskottchen sitzen samt Hut, Brille, Lampe, Helm und Pipette mit gleichem Abstand in ihrer Kachel, in der Anzeige wie in den Vorschaubildern
- Sprechen statt Tippen spart in unserer Messung 68,8 Prozent der Zeit
- Von 0.5.5 bis 0.7.3 aus lädt das Update in der App nur das Programmpaket

## 0.7.3 (19.11.2026)

- Neuer Anzeige-Stil „Siamkatze“ mit eigenen Tönen: Die Katze mit blauem Halsband und goldenem Glöckchen spricht mit, zuckt mit den Ohren, blinzelt, schwingt den Schwanz und schlägt mit der Pfote nach vorbeifliegenden Wortfetzen; beim Erkennen spielt sie mit Wolle, putzt sich, gähnt, schnurrt oder legt den Kopf schief
- Einstellungen, Reiter Anzeige: Vor jedem Stil der Auswahl steht ein kleines Vorschaubild der Anzeige, scharf bei 100 und 200 Prozent Bildschirmskalierung
- Von 0.5.5 bis 0.7.2 aus lädt das Update in der App nur das Programmpaket

## 0.7.2 (19.11.2026)

- Fachlisten ergänzt: rund 300 gängige Fachbegriffe, die Wikidata nicht oder nur am Rand liefert, stehen jetzt fest in den Listen, etwa Strafgesetzbuch, Bundesgerichtshof, Abschreibung, Bilanz, Tilidin, Anamnese, Firewall
- Von 0.5.5 bis 0.7.1 aus lädt das Update in der App nur das Programmpaket

## 0.7.1 (19.11.2026)

- Fachwortschatz: Alltagswörter lösen jetzt in allen acht Sprachen keinen Vorschlag mehr aus, vorher nur im Deutschen
- Einstellungen: Die Reiterleiste ist schmaler, das Fenster damit auch (auf Englisch 888 statt 1.023 Pixel); der Reiter heißt auf Englisch „Vocabulary“
- Fachwortschatz: Je verhörtem Wort gehen nur noch die ähnlichsten Begriffe an die Politur; englische Verneinungen wie „shouldn't“ lösen keinen Vorschlag mehr aus
- Anzeige-Stile Wirtschaft, Technik, IT und Medizin: Die Verzierung der Fehleranzeige liegt neben dem Text statt darunter; in Medizin schaut bei „Kein Signal“ kein Rest der EKG-Linie mehr hervor
- Einstellungen speichern auch dann richtig, wenn ein Abschnitt der Konfiguration als `{}` geschrieben ist
- Fachwortschatz wirkt jetzt überall, wo du diktierst, auch im Terminal und im Code-Editor (weiter nur mit eingeschalteter Politur)
- Fachlisten neu gebaut: Fachsynonyme wie Myokardinfarkt, Pneumonie und Metoprolol stehen jetzt in den Listen, dazu Serversoftware wie Nginx; Medizin bis 6.000 Begriffe, Medikamente und Chemie bis 5.000; weniger Fachfremdes an der Spitze von Jura, Wirtschaft und Technik
- Messung wiederholt: mit Fachgebiet 1 von 133 Fachbegriffen falsch, ohne 8; normale Diktate nicht schlechter
- Von 0.5.5 bis 0.7.0 aus lädt das Update in der App nur das Programmpaket

## 0.7.0 (19.11.2026)

- Fachwortschatz: Im neuen Reiter „Fachwortschatz“ schaltest du Fachgebiete ein (Medizin, Medikamente, Jura, Wirtschaft, Wissenschaft und Technik, Chemie, IT); die Politur erkennt verhörte Fachbegriffe dann im Zusammenhang, in allen acht Sprachen (in normalem Text, Chat und Mail, nur mit eingeschalteter Politur). Begriffe aus Wikidata, ohne Anspruch auf Vollständigkeit; ohne Auswahl bleibt alles wie bisher
- Gemessen mit 60 erfundenen Fach-Diktaten auf Deutsch und Englisch (Sprachausgabe): 2 statt 7 von 133 Fachbegriffen falsch, normale Diktate unverändert
- Sieben neue Anzeige-Stile mit eigenen Tönen: Medizin, Medikamente, Jura, Wirtschaft, Wissenschaft und Technik, Chemie, IT
- Von 0.5.5 bis 0.6.4 aus lädt das Update in der App nur das Programmpaket

## 0.6.4 (10.11.2026)

- Einstellungen, Reiter Politur: Das Modell wählst du aus einer Liste der in Ollama installierten Modelle, mit Größe; die geprüften gemma4-Modelle stehen oben, Einbettungs- und Cloud-Modelle stehen nicht in der Liste. Eintippen geht weiter, Speichern lädt ein neues Modell
- Solange der schnelle Modus an ist oder der Prozessor rechnet, ist das Feld ausgegraut, und darunter steht, welches Modell poliert
- Von 0.5.5 bis 0.6.3 aus lädt das Update in der App nur das Programmpaket

## 0.6.3 (10.11.2026)

- Steht eine neue Version bereit, zeigt das Tray-Symbol unten rechts eine grüne Zacke mit Pfeil; der Tooltip nennt die Version
- Gelernte Wörter: Die erste wartende Zeile ist beim Öffnen markiert, „Übernehmen“ und „Verwerfen“ wirken sofort und markieren die nächste Zeile; ohne Markierung sind die Knöpfe gesperrt, vorher blieb ein Klick ohne Markierung wirkungslos
- Von 0.5.5 bis 0.6.2 aus lädt das Update in der App nur das Programmpaket

## 0.6.2 (10.11.2026)

- Schrift ohne Farbsaum in allen Fenstern: Hinweise, Untertitel, Eingabefelder, Anleitung, Fußzeile und Menüs zeichnen in Graustufen, bei 100 % Skalierung glatt
- Knöpfe, Reiter und Titel zeichnen die Schrift schärfer; die Taste im gelben Hinweis (etwa F8) hat unten runde Ecken statt Stufen
- Von 0.5.5 bis 0.6.1 aus lädt das Update in der App nur das Programmpaket

## 0.6.1 (06.11.2026)

- Ohne große Grafikkarte: „Rechnen auf“ im Reiter „Mikrofon“ stellt Erkennung und Politur auf den Prozessor (Whisper small und gemma4:e4b), mit Hilfeseite zu Downloads und gemessenen Zeiten
- Die Ersteinrichtung misst Grafikkarte, Grafikspeicher, Kerne und Arbeitsspeicher, empfiehlt Prozessor oder Grafikkarte und lädt nur die Modelle dazu
- Reiter „Politur“: Der Knopf „Hugging Face…“ führt zu weiteren Modellen; Speichern lädt ein neu eingetragenes Modell, bevor es gilt
- Schrift, Knöpfe und Eingabefelder der Fenster zeichnen bei 100 % Skalierung glatt; das Tray-Menü zeigt den Zustand als Punkt (grün bereit, gelb bei der Arbeit, rot bei einem Fehler)
- Die Prüfung des Grafikspeichers rechnet mit gemessenen Werten (Whisper large-v3 4,2 GB, gemma4:12b 8,6 GB, gemma4:e4b 4,5 GB)
- Die Auswahl in der Ersteinrichtung ist im Windows-Dunkelmodus lesbar
- Von 0.5.5 bis 0.6.0 aus lädt das Update in der App nur das Programmpaket

## 0.6.0 (05.11.2026)

- Versprecher: Wer sich im Satz verbessert („am Dienstag, nein, am Freitag“), bekommt nur das Richtige; gilt in Mail, Chat und Fließtext, nicht im Terminal
- Die Politur antwortet in der Sprache des Diktats; im Reiter „Mikrofon“ wählbar sind Deutsch, Englisch, Französisch, Italienisch, Niederländisch, Polnisch, Portugiesisch, Spanisch oder die Erkennung
- Die Zwischenablage übersteht das Diktat: Bild, Dateien und formatierter Text liegen danach wieder darin
- Umschalten statt Halten (Reiter „Tasten“): einmal drücken, sprechen, noch einmal drücken
- „Datei transkribieren“ schreibt zusätzlich eine Untertiteldatei (`.srt`) mit Zeitmarken
- Die Oberfläche gibt es auch auf Englisch (Reiter „Mikrofon“, Zeile „Oberfläche“)
- Nach dem Speichern von Einstellungen bietet der Dialog „Jetzt neu starten“ an
- Von 0.5.5 bis 0.5.11 aus lädt das Update in der App nur das Programmpaket

## 0.5.11 (30.10.2026)

- Töne beim Diktat: ein kurzer Ton beim Loslassen der Taste, wenn der Text da ist, und bei Fehlern, passend zum Stil der Anzeige (der Weihnachtsmann lacht „Ho, ho, ho“, im Stil Comic klingt eine Marimba); ein- und ausschalten im Reiter „Sound“ der Einstellungen, auch einzeln für Drücken, Loslassen, fertigen Text und Fehler, dort auch zum Anhören; voreingestellt aus
- Von 0.5.5 bis 0.5.10 aus lädt das Update in der App nur das Programmpaket

## 0.5.10 (27.10.2026)

- Sicherheit beim Update: Die App prüft die Verbindung zu GitHub gegen ihre eigene Zertifikatsliste statt gegen die von Windows und vertraut der Wurzel „emSign ECC Root CA - G3“ nicht mehr, unter der eMudhra Zwischenzertifikate mit erratbaren Schlüsseln ausgegeben hat
- Von 0.5.5 bis 0.5.9 aus lädt das Update in der App nur das Programmpaket (rund 1,5 MB)

## 0.5.9 (26.10.2026)

- Anzeige im Stil Comic: Sind die „Wortfetzen“ an, liegen beim Polieren die ersten Wörter deines Diktats auf dem Bogen unter dem Bügeleisen statt „Bla bla blubb, bla bla!“
- Von 0.5.5 bis 0.5.8 aus lädt das Update in der App nur das Programmpaket (rund 1,5 MB)

## 0.5.8 (23.10.2026)

- Menü am Tray-Symbol: Steht die Maus über einem Punkt, wird sein rundes Symbol hell und hebt sich von der gelben Pille ab; der unterste Punkt „Beenden“ bleibt dabei im Rahmen
- Von 0.5.5, 0.5.6 und 0.5.7 aus lädt das Update in der App nur das Programmpaket (rund 1,5 MB)

## 0.5.7 (23.10.2026)

- Das Menü am Tray-Symbol im verspielten Comic-Stil: vor jedem Punkt ein rundes gelbes Symbol, der gewählte Punkt als gelbe Pille, oben eine Statuskarte mit dem Gesicht der Sprechblase, cremefarbene Fläche mit runden Ecken und gepunktete Trenner
- Von 0.5.5 und 0.5.6 aus lädt das Update in der App nur das Programmpaket (rund 1,5 MB)

## 0.5.6 (22.10.2026)

- Zwei neue Anzeige-Stile für die Saison, wählbar in den Einstellungen unter „Anzeige“: „Halloween (Hexenhut)“ mit Hexenhut, leuchtendem Kürbis im Hintergrund, Hexenkessel, Besen, Kürbisschnitzen und einem Mond als Uhr; „Weihnachten (Winternacht)“ mit Nikolausmütze und Bart in einer verschneiten Winternacht, Schlitten, Lichterbogen, Plätzchen und einem Adventskranz als Uhr
- Die Wortfetzen fliegen auch in beiden neuen Stilen; der Schalter „Wortfetzen“ gilt für Comic, Manga, Halloween und Weihnachten
- Ladeanzeigen beim Laden der Modelle (Ersteinrichtung, Einstellungen, Ollama-Empfehlung), beim Download des Ollama-Setups und beim Voll-Update: Prozent, „x,x von y,y GB“, Tempo und Restzeit; solange noch keine Bytes messbar sind (Whisper über Xet), Größe und Laufzeit mit laufendem Balken
- „Datei transkribieren“ zeigt, ob gerade die Spracherkennung geladen oder die Datei gelesen wird, danach den Fortschritt nach Audiozeit mit Restzeit; „Abbrechen“ hält beim nächsten Abschnitt an
- Die Willkommensseite nach einem Update nennt oben, was neu ist
- Von 0.5.5 aus lädt das Update in der App nur das Programmpaket (rund 1,4 MB) statt des ganzen Pakets

## 0.5.5 (20.10.2026)

- Kleine Updates: Hat sich seit deiner Version nur das Programm geändert, lädt Speech2Anywhere statt des ganzen Pakets (rund 3 GB) nur das Programmpaket (gut 1 MB), prüft die Prüfsumme, spielt es ein und startet von selbst neu. Das greift ab dem ersten Update nach 0.5.5
- Empfehlung zu Ollama: Jedes Release nennt die Ollama-Version und die Fassungen der Politur-Modelle, mit denen es gemessen ist. Ist dein Ollama älter als das geprüfte oder nutzt du eines der gemessenen Modelle in einer anderen Fassung, meldet Speech2Anywhere das einmal im Tray. Das Windows-Ollama und das Modell aktualisierst du dort per Knopf, nie automatisch
- Das Setup bringt Ollama 0.40.5 mit (vorher 0.32.15). Ein schon installiertes Ollama bleibt unangetastet; die Empfehlung aktualisiert es auf Knopfdruck mit genau diesem Setup, ohne neuen Download
- Einstellungen, Reiter „Anzeige“: Eine bewegte Vorschau spielt ein Diktat im gewählten Stil ab, mit Aufnahme, Erkennen, Politur und „Zack!“
- Comic-Anzeige: Oben rechts läuft je Diktat ein Wecker, ein Zeitring oder eine Sanduhr mit
- Comic-Anzeige: In den fliegenden Wörtern steht wieder ein „l“, vorher sah „bla“ wie „b!a“ aus
- Das Update aus der App startet das Setup wieder. Seit 0.4.1 endete es nach dem Download mit „Abgebrochen.“; für den Schritt auf 0.5.5 bitte das Setup einmal von Hand starten. Wer das Update in der App schon versucht hat, findet das geladene Setup unter `%LOCALAPPDATA%\Kira\update\v0.5.5`. Speech2Anywhere vorher im Tray beenden, sonst beendet das Setup es selbst
- Das Setup spielt das eingebettete Python bei jedem Update frisch ein, mit genau den Bibliotheksfassungen des Release
- „Datei transkribieren“ meldet wieder, wo das Transkript liegt, und überschreibt keine vorhandene Textdatei mehr; „Abbrechen“ beim Laden eines Modells wirkt wieder

## 0.5.4 (19.10.2026)

- Neuer Anzeige-Stil „Manga“: weiße Comic-Tafel mit Fokuslinien und Rasterpunkten; ein kleiner Kung-Fu-Kämpfer schlägt die erkannten Wörter als Lettering ins Bild, sitzt beim Erkennen und bei der Politur im Lotussitz, springt beim „ZACK!“ und geht bei einem Fehler k.o. Wählbar in den Einstellungen unter „Anzeige“
- Die Bügel-Szene der Comic-Anzeige zeigt einen zerknitterten Zettel mit Text, der Bahn für Bahn glatt und weiß wird; das Bügeleisen hat eine Stahlsohle und dampft
- Zwei Schriften für die Manga-Anzeige liegen bei (Bangers und eine Katakana-Teilmenge der Dela Gothic One, beide OFL-Lizenz)

## 0.5.3 (02.10.2026)

- Beim Sprechen fliegen in der Comic-Anzeige Fetzen der erkannten Wörter aus dem Mund, in warmen Gelb- und Orangetönen; bis die ersten Wörter da sind, kommt „bla, bla, blubb!“. Abschaltbar in den Einstellungen unter „Anzeige“, Schalter „Wortfetzen“
- Die Denkwolke beim Erkennen und bei der Politur ist hellgelb statt weiß
- „ZU NAH!“ steht auf rotem Grund

## 0.5.2 (02.10.2026)

- Neue Denk-Animation in der Comic-Anzeige: je Diktat Waschtrommel, Bügeleisen oder Zahnräder; bei langem Warten wechselt die Szene frühestens nach 5 Sekunden, ab 6 Sekunden schwitzt das Maskottchen
- Um die Aufnahme-Anzeige liegt ab dem zweiten Diktat kein Fensterrand mehr
- Der Zwischenspeicher des Grafiktreibers (`CUDA_CACHE_MAXSIZE`) wird auf 4 GB gesetzt, damit das erste Diktat nach dem Hochfahren schneller ist

## 0.5.1 (01.10.2026)

- Ein kurzes „Danke“ oder „Vielen Dank“ bleibt erhalten, wenn es deutlich gesprochen wurde; verworfen wird es nur bei Stille oder Geräusch
- Das Tray-Menü öffnet sofort, auch wenn die App gerade beschäftigt ist
- Das Tray-Symbol schreibt während der Aufnahme keine temporären Dateien mehr
- Die Aufnahme-Anzeige zeichnet sparsamer

## 0.5.0 (30.09.2026)

- Neuer Name Speech2Anywhere, neues Logo, alle Fenster im Comic-Stil
- Neue Aufnahme-Anzeige als Standard, das Logo im Tray plappert während der Aufnahme
- Diktat-Taste F8 oder F9; ein unbekannter Wert aus einer älteren Einstellung startet mit F8
- Der Regler für die Verstärkung springt nicht mehr, Werte über 5,0 bleiben erhalten
- „Gelernte Wörter“ und „Über“ passen auf kleinere Bildschirme
- Die GPU-Prüfung nennt das Urteil zuerst
- Das digitalroots-Logo führt auf die Webseite
- Echte Umlaute in Installer, Assistent und Meldungen

Einstellungen und gelernte Wörter bleiben erhalten. Bis Version 0.4.3 hieß die App Kira.
