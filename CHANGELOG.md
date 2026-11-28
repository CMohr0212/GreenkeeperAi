# Änderungen

Was sich in jeder Fassung getan hat — Funktionen und Bedienung, keine Technik.

---

## 4.0.4 — 28. November 2026
**Fußleiste und KI-Dienst**

### Anders
- Die Fußleiste im Anlegen mit „Zurück“ und „Weiter“ steht fest am unteren Bildschirmrand und scrollt nie mit

### Behoben
- „API-Schlüssel einfügen“ im Anlegen öffnete den KI-Dienst unsichtbar unter dem Anlegen-Fenster; die App wirkte eingefroren
- Ein Fenster, das über einem anderen aufgeht, liegt jetzt immer obenauf

---

## 4.0.3 — 28. November 2026
**Tablet und ältere iPhones**

### Neu
- Tour: Ein Tipp neben die Karte holt sie in die Bildmitte und hebt sie hervor; nach dem dritten Tipp endet die Führung

### Anders
- Auf Tablets und breiten Bildschirmen sitzt die Leiste mit Heute, Sammlung und BOTaniker unten wie am Handy; die Eingabe des BOTanikers sitzt darüber
- Der Knopf „Neue Pflanze anlegen“ zeigt ein großes, kräftiges Plus, der Trieb steht klein daneben
- Willkommen bei leerer Sammlung: „Erste Pflanze anlegen“ öffnet das normale Anlegen, ebenso der Knopf am Ende der Startrunde. Die Führung durchs Anlegen bleibt als Kapitel unter Einstellungen › App Tour
- Die Karte der Tour bleibt immer ganz im Bild
- Die Fußleiste im Anlegen sitzt fest am unteren Rand

### Behoben
- Auf dem iPad stand die Reiterleiste mitten im Bild
- In der Tour lag „Weiter“ bei manchen Schritten außerhalb des Bildes
- Auf iPhones und iPads mit iOS vor 16.4 fiel ein Teil der App aus; die Suche in der Artenbibliothek fand dann nichts
- Auf iOS vor 15.4 hatten einige Fenster keine Höhengrenze

---

## 4.0.2 — 17. November 2026
**Ein Abstand ohne Winter**

### Neu
- Hydro, Wasserglas und Semi-Hydro: Im Fenster „Gießabstand“ stellst du den Wasserwechsel selbst ein. „Vorschlag der Gießart übernehmen“ holt die Vorgabe zurück

### Anders
- Ist „Im Winter größere Abstände“ aus, hat jede Pflanze einen Gießabstand fürs ganze Jahr, den Sommerwert. Das Fenster „Gießabstand“ zeigt dann einen Zähler „Abstand“, die Gießklassen in den Einstellungen eine Zahl je Klasse. Der gespeicherte Winterwert bleibt erhalten und gilt wieder, sobald du den Schalter einschaltest
- Ist der Schalter an, gibt es Sommer und Winter wie bisher, auch beim Wasserwechsel
- Die Stufen sanft, normal und stark strecken nur noch Abstände aus der Gießklasse; ein Abstand, den du selbst eingetragen hast, gilt so, wie er dasteht
- Frostgrenze im KI-Anlegen: keine eigene Zeile mehr in „Platz und Pflege“. Der Wert der KI gilt immer, auch wenn die Artenbibliothek eine andere Zahl nennt; du siehst ihn in der Zusammenfassung und im Steckbrief

### Behoben
- Mit ausgeschaltetem Schalter wurden die Abstände im Winter trotzdem länger

---

## 4.0.1 — 15. November 2026
**Neues Symbol, Ladebildschirm**

### Neu
- Neues App-Symbol: ein Monstera- und ein Alocasia-Blatt auf Papier
- Ladebildschirm beim Start: Aus einem Topf wächst ein Trieb zu den beiden Blättern, etwa drei Sekunden. Das Endbild bleibt stehen, bis die App geladen ist
- Auswahl der Sammlung: „Löschen“ unter den Aktionen. Die App fragt nach und nennt, was mitgeht; „Rückgängig“ gibt es dafür nicht

### Anders
- Frostgrenze im Anlegen: Legst du mit der KI an, steht ihr Wert als Zeile da und wird ohne zweite Auswahl übernommen. Nennt die Artenbibliothek eine andere Zahl, wählst du weiter selbst
- Bei „Von Hand“ und „Aus der Bibliothek“ gibt es neben den Knöpfen ein Feld für die genaue Gradzahl. „Winterhart“ bleibt −15 °C

### Behoben
- Die Rückmeldung nannte die App in Text und Betreff noch „Pflanzenglossar“
- Der Papier-Hintergrund von Botanisch fehlte nach einem Update ohne Netz
- Die Beschreibung der App nannte noch den Standort

---

## 4.0.0 — 14. November 2026
**GreenkeeperAi 4.0**

### Neu
- Neuer Grundstil mit den Designs Botanisch und Terrarium. Beim ersten Start fragt die App nach Modus und Design. Der Modus Sammler zeigt wenig, Entdecker alles; einzelne Teile lassen sich in den Einstellungen an- und abschalten
- Navigation über die Reiter Heute, Sammlung und BOTaniker, auch durch Wischen nach links und rechts. Die Einstellungen liegen hinter dem Zahnrad. Werkzeuge öffnen als Fenster aus dem BOTaniker und aus der Karte
- Anlegen in fünf Stufen: zuerst das Foto, dann das Artwissen, KI-Stufe wählbar. Raum, Stellplatz und Gießart sind Knöpfe, Raum und Topf sind Pflicht
- Gießmodus mit Gießwegen und Symbolen, Hinweiskärtchen, festen Gießtagen und Topffrage. Die Gießliste ordnet nach Raum und Stellplatz, mit „Alle gegossen“ oder „Nacheinander“ und Bildern; offene Termine lassen sich dort abhaken
- Tag-System: Markierungen ohne Wirkung und Tags mit Wirkung (Gießpause, Gießabstand verkürzen oder verlängern, Düngen sperren, Dünger, Schädlingsbekämpfung, Winterruhe). Markierungen bleiben an der Pflanze und lassen sich filtern; neue Tags legt man überall an, wo man einen wählt
- Kalender mit Terminen und Serien: Woche und Monat, Kachel auf Heute, Vorschau der Gießtage. Termine gelten für einzelne oder mehrere Pflanzen, die Auswahl zeigt Bilder und eine Suche. Vorlagen mit Serien sind änderbar und löschbar. „Erledigt“ trägt in den Verlauf ein und setzt den Tag des Termins
- Doktor, Umtopf-Assistent und Anzucht bieten den passenden Termin an
- Pflanzenkarte: Gießzeile (ein Tipp auf „gelernt“ erklärt den Rhythmus, mit „Zurücksetzen“), Notiz und die Reiter Verlauf, Platz, Pflegeheft, Steckbrief und Stammbaum. Der Verlauf zeigt den Kalender der Pflanze mit Löschen einzelner Einträge, „Geplant“ mit „Erledigt“ und einen Zeitstrahl
- Pflegeheft als Register mit sieben Kategorien: eigene Einträge, „KI fragen“ mit Vorschlägen und ein Spickzettel für ein leeres Heft. Das Anlegen füllt das Heft je Kategorie
- BOTaniker als Chat mit acht Werkzeug-Kacheln, im Gespräch als Leiste über der Eingabe. Die Pflanze gilt über mehrere Nachrichten. Eine Frage geht über den Knopf „KI“ direkt an die KI; Antworten nennen ihre Sicherheit und „So prüfst du es“, fragen nach, statt zu vermuten, und lassen sich mit Kategorie ins Pflegeheft übernehmen
- Sammlung mit Liste, Galerie und Raster 3 bis 5. Langes Drücken wählt mehrere Pflanzen: Gegossen, Gießen später, Tag setzen, Verschieben, jeweils mit Rückgängig, dazu „Termin planen“ für alle Gewählten. Tags stehen im Filter-Fenster, gesetzte als Marken unter der Suche
- Anzucht in der Sammlung: Umschalter „Pflanzen | Anzucht“, Gefäße als Kacheln mit Foto, Stecklingen, nächstem Wasserwechsel und Wurzel-Balken, nach Raum und Stellplatz, mit eigener Ansichtswahl und Mehrfachauswahl („Versorgt“, „Verschieben“). Das Plus legt neue Stecklinge und Gefäße an, Stecklinge auch ohne Mutterpflanze
- Stammbaum als Reiter der Karte mit Mutter, Ablegern und Sprung in den Baum der Pflanze
- Rankhilfe je Pflanze (Moosstab, Kokosstab, Gitter, Brett). Ein Moosstab erinnert beim Gießen mit „+ Moosstab“ oder mit eigenem Rhythmus auf einer eigenen Karte im Gießmodus, auch wenn die Pflanze nicht gegossen wird
- Frostgrenze beim Anlegen und Bearbeiten als Knöpfe, von der KI vorbelegt; sie steht im Steckbrief
- Substrat-Mix mit Standardmischungen
- App Tour: kurze Runde nach dem Willkommen, Kapitel „Grundlagen“ und „Werkzeuge“ in einer Übersicht mit Fortschritt, „Weiter“ von Kapitel zu Kapitel und „Erste Pflanze geführt anlegen“. Die Tour kreist ein, statt abzudunkeln, und löst nichts aus
- Erklärtexte einstellbar: Aus, Knapp oder Ausführlich
- Nachschlagen nennt die Besonderheiten der Arten in Worten

### Anders
- Einstellungen neu geordnet: Sammlung (Räume, Tags), Pflege (Gießen, Wetter, Nachschlagen, Haustiere), App (Ansicht, KI-Dienst, Sicherung, App Tour) und Hilfe. „Gießen“ und „Nachschlagen“ ersetzen Gießcenter und Bibliothek, die Gießklassen stehen in „Nachschlagen“. Unter Sicherung steht der Speicher der Fotos mit „Fotos verkleinern“
- Rückfragen, Hinweise und Eingaben erscheinen in App-Fenstern statt in Browser-Dialogen. Auswahllisten sind Knöpfe, lange Listen und das KI-Modell ein Dropdown
- KI: Modellwahl mit Tempo und Hinweisen, schnellere Nachschlage-Anfragen, Laufzeit-Zähler mit Modellwechsel und ein Protokoll mit Token und Tempo. Sorten werden gezielter erkannt
- Der Steckbrief ist ein Block: Art, botanischer Name, Sorte, Licht, Gießklasse, Düngebedarf, Winterruhe, Giftigkeit je Tier, Merkmale, Herkunft. Giftigkeit heißt giftig, nicht giftig oder nicht geprüft, Düngebedarf nein, wenig, mittel oder hoch. Der Warnkasten der Karte hat einen eigenen Schalter
- Fotos lassen sich über das Teilen-Menü sichern. Löschen einer Pflanze fragt in der Karte nach und nennt, was mitgeht
- Der Vertretungszettel nennt Raum und Stellplatz in einer Liste statt in der Grundriss-Zeichnung
- Heute und der Gießmodus lassen Pflanzen in der Gießpause aus
- Der erste Start legt keinen Raum mehr an; neue Räume und Stellplätze entstehen beim Anlegen und direkt beim Verschieben
- Gefäße der Anzucht stehen an Raum und Stellplatz. Ein früherer Bereich ist jetzt ein Stellplatz gleichen Namens im ersten Raum
- Winterruhe gibt es nur noch als Tag, den man je Pflanze setzt
- Substrat mischen zeigt den Block „Worauf du achten solltest“ nicht mehr
- Die Verknüpfung „Rundgang“ am App-Symbol entfällt

### Gut zu wissen
- Entfernt: Grundrissplaner mit Lichtberechnung, Aufgabenliste, Zustände mit Zustandsfragen und Ereignisknöpfen, „Kartei auffrischen“, Düngerrechnung und „Dünger selbst ansetzen“, Wachstum, Rundgang, Wunschliste, der Reiter Werkzeuge, das Gießplan-Werkzeug mit Jahreszeiten-Alarmen, der Schalter „Pflegehinweise auf den Karten“, die Pflegetexte der Karte, die Balken der Gießabstände und die Liste „Einträge“
- Beim ersten Start mit 4.0.0 baut die App vorhandene Daten um und löscht die Daten der entfernten Teile, ohne vorher eine Sicherung zu verlangen. Pflanzen, Gießdaten, Fotos, Räume und Stellplätze bleiben. Eine Sicherung aus 3.34 lässt sich weiter einlesen

---

## 3.34.0 — 2. November 2026
**Ohne App Tour**

### Anders
- Die App Tour ist entfernt. Nach dem Willkommen startet keine Runde mehr; der letzte Schritt hat nur noch „Loslegen“. Auf Heute erscheint kein Angebot der Runde, auf der leeren Startseite stehen keine Links zur Runde oder zur geführten Einrichtung, und unter Mehr fehlt der Punkt „App Tour“. Erklärungen stehen weiter hinter dem i oben rechts in jedem Bereich.

---

## 3.33.0 — 26. Oktober 2026
**Richtige Art, schnelles Modell**

### Anders
- Beim Holen der Modellliste misst die App die Dauer jeder Prüfanfrage. Braucht sie länger als 15 Sekunden oder läuft sie in die Zeitgrenze, steht das Modell mit „(langsam)“ in der Auswahl und wird nicht vorausgewählt. Vorausgewählt ist das neueste schnelle Modell. War ein langsames gewählt, stellt „Neu holen“ auf das empfohlene um; eine schnelle Wahl von Hand bleibt. Die Meldung nach dem Holen nennt die langsamen Modelle.
- Anlegen und „Kartei auffrischen“ bitten die KI, eine Kreuzung zweier Arten als Formel zu schreiben (Gattung art × art) und den Sortennamen nur unter Sorte.

### Behoben
- Beim Übernehmen einer KI-Antwort reichte ein Teiltreffer in der Bibliothek: Aus „Drosera“ wurde „Drosera capensis“, aus „Sonnentau“ der Kap-Sonnentau, mit dessen Licht, Gießklasse und Giftigkeit. Jetzt gilt die Bibliothek nur bei gleichem botanischem Namen (Sortenzusatz in Anführungszeichen zählt nicht) oder gleichem deutschen Namen, und nie bei einer Kreuzung. Sonst gelten die Angaben der KI.
- Bei einer Kreuzung stand nur die Gattung im botanischen Namen.

---

## 3.32.0 — 25. Oktober 2026
**KI: eine Anfrage pro Tipp**

### Neu
- Unter Mehr, Einstellungen, KI-Dienst stehen unter „Letzte Anfragen“ die letzten 20 Anfragen an Google: Uhrzeit, Zweck (Anlegen, Doktor, Anzucht, Kartei, Prüfung), Modell, Ergebnis mit Googles Kurztext, Dauer, Zahl der Zeichen und Bilder. Damit lässt sich das Diagramm in Google AI Studio nachzählen. Das Protokoll liegt nur auf dem Gerät und geht nicht in die Sicherung.
- Schlägt eine Frage fehl, stehen darunter „Noch einmal“ und „Mit … versuchen“ (das nächste Modell der Liste), beim Anlegen, im Doktor und beim Bestimmen in der Anzucht. „Mit … versuchen“ ändert die Auswahl nicht.

### Anders
- Ein Tipp auf „Fragen“ schickt genau eine Anfrage. Bis 3.31.0 fasste die App bei Überlastung und nach 30 Sekunden nach und wich danach auf zwei weitere Modelle aus, bis zu vier Anfragen je Tipp.
- Die App bricht eine Frage nicht mehr nach 30 Sekunden ab. Die Laufanzeige nennt das Modell und zählt die Sekunden hoch, abbrechen kannst du selbst. Erst nach zwei Minuten gibt die App auf.
- In der Modellliste stehen nur noch Modelle der Form „Gemini Zahl Flash“ und „Gemini Zahl Flash Lite“. Beim Holen der Liste bekommt jedes eine kurze Prüfanfrage. Antwortet Google mit „limit: 0“, ist das Modell nicht kostenlos und fällt heraus. Leitet Google ein Modell auf ein anderes der Liste um, fällt es ebenfalls heraus. Die Meldung nach dem Holen nennt, was ausgeblendet wurde.
- Antwortet ein Modell später im Gebrauch mit „limit: 0“, wird es aus der Liste genommen.
- Eine ältere gespeicherte Liste zeigt Modelle außerhalb dieser Form nicht mehr an.
- Beim Anlegen und beim Bestimmen in der Anzucht denkt das Modell nur kurz nach (Denkstufe niedrig).
- Lehnt ein Modell die Denkstufe ab, merkt sich die App das. Beim Anlegen, im Doktor und in der Anzucht geht der nächste Tipp ohne Denkstufe; nur die Kartei fragt sofort ein zweites Mal ohne.
- Die Kartei weicht bei Überlastung nicht mehr auf ein anderes Modell aus. Die Wiederholung je Pflanze in der Warteschlange bleibt. Ein Fotobündel darf zwei Minuten statt 90 Sekunden brauchen.

### Behoben
- Bei jedem abgelehnten Bild stand „Meist ist der Schlüssel falsch kopiert“. Die Meldungen nennen jetzt das Modell und Googles Text. Vom Schlüssel ist nur die Rede, wenn Google den Schlüssel ablehnt.
- Die Fehlermeldung stammte vom letzten Ausweichmodell, das Auswahlfeld zeigte aber das gewählte.
- Der Anlege-Auftrag kündigte „ein bis drei MASSNAHME-Zeilen“ an, die er gar nicht fragt. Der Satz fällt weg, auch im kopierten Prompt.

---

## 3.31.0 — 27. September 2026
**Aufräumen, Teil 2**

### Neu
- Fassungen, die alte Daten löschen, verlangen vorher eine Sicherung. Beim ersten Start erscheint ein Fenster mit „Sicherung herunterladen“. Es lässt sich nicht wegtippen, auch nicht mit Zurück, und geht zu, sobald der Download startet. Erst danach wird aufgeräumt. Klappt der Download nicht, gibt es einen zweiten Versuch und danach zusätzlich „Ohne Sicherung weiter“. Dann bleibt alles, wie es ist, und das Fenster kommt beim nächsten Start wieder. Ohne Pflanzen und Gießeinträge erscheint es nicht. 3.31.0 ist die erste solche Fassung.

### Anders
- Beim Löschen einer Pflanze verschwinden auch ihre Ereignisse, „gesehen“ und der Umtopfplan.
- Reste bereits gelöschter Pflanzen werden einmal entfernt. Ereignisse von Eltern- und Mutterpflanzen, auch von Müttern einer Anzucht, bleiben stehen. Die höchste je vergebene Nummer bleibt gemerkt, damit keine alte Nummer neu vergeben wird.
- Alte Kopien des Gießabstands ohne „eigener Rhythmus“ werden entfernt. Die App hat sie schon vorher nicht mehr gelesen.
- Der Bereich „Aus der Sammlung genommen“ unter Mehr ist weg, ebenso „Auf Originalwerte zurück“ in der Karte. Beides gehörte zu mitgelieferten Pflanzen, und die gibt es nicht mehr.
- Unter „Was sich geändert hat“ stehen die letzten zehn Fassungen. Alle älteren stehen hier; der Link steht unter der Liste.
- Nicht mehr benutzter Code und nicht mehr benutzte Gestaltungsregeln sind entfernt.
- Felder, die in den Grundwerten fehlten, stehen jetzt dort: ablegerErbe, ansicht, anzucht, einfach, fassungGesehen, gruppierung, hinweisWeg, histAnsicht, installBandWeg, installiert, kartei, kartenTab, kiDienst, pflegehinweise, samAnsicht, sicherTage, sortierung, speicherFest, speicherGefragt, teilenDefekt, umtopfPlan.

---

## 3.30.0 — 26. September 2026
**Aufräumen, Teil 1**

### Neu
- Der Kartei-Streifen („Prüfe 1 von 50“) lässt sich einklappen. Eingeklappt bleibt rechts unten eine kleine Marke mit Anteil und Laufzeit; ein Tipp klappt ihn wieder auf. Der Zustand gilt bis zum Ende des Laufs.

### Behoben
- Nach der letzten Übernahme in der Kartei verschwand die Meldung nach einem Augenblick.
- Der offene Kartei-Streifen verdeckte die letzte Zeile der Seite.
- Die Kartei meldete „Alles ausgefüllt“, obwohl bei manchen Pflanzen der Düngebedarf fehlte. Die Karte zeigte dann nichts, der Düngeplan rechnete still mit „Normal“.
- Der Anlegen-Auftrag nannte der KI achtzehn statt zwanzig Schlüsselwörter.
- Zwischen Mitternacht und zwei Uhr trugen Giftprüfung und Vermehrungsauskunft den Vortag ein.
- Vermehrungswege, die nur aus der KI-Auskunft stammen (z. B. „Blattsegment“), gingen beim Neuladen verloren.
- Gesperrte Knöpfe sahen an vielen Stellen tippbar aus, etwa „Bestimmen“ ohne Foto.
- „Neu in diesem Monat“ zählte immer null.
- „Ueber“ statt „Über“ im Gießcenter.

### Anders
- Die interne Nummer (etwa „E-106“) steht auf keiner Karte mehr.
- Im botanischen Namen steht nur noch der botanische Name. Ein deutscher Name in Klammern oder eine Sorte in Anführungszeichen werden beim Laden entfernt, auch aus alten Sicherungen und aus neuen KI-Antworten. Ein Synonym in Klammern bleibt.
- „Seit“ steht bei allen Pflanzen als Datum. Aus „selbst angelegt“ wird der früheste Eintrag der Pflanze; gibt es keinen, bleibt das Feld leer.

---

## 3.29.0 — 26. September 2026
**Anzucht, Teil 2**

### Neu
- Mischtopf: Beim Eintopfen „Mit anderen Gruppen zusammen“ wählen. Stecklinge aus mehreren Gruppen und Gefäßen, auch verschiedener Arten, werden eine Pflanze. Die Karte erbt von der Hauptpflanze (Vorgabe: die größte Gruppe) und zeigt „Mit im Topf: …“.
- Gegossen wird im Mischtopf nach der Pflanze, die am längsten ohne Wasser auskommt. Passen die Gießklassen nicht zusammen, sagt es die App vor dem Eintopfen.
- Ist eine Pflanze im Mischtopf giftiger als die Hauptpflanze, steht das auf der Karte.
- Im Stammbaum stehen weitere Mütter unter dem Namen. Die Nebenmütter nennen den Ableger unter „Mit im Topf bei“.
- „Per Foto bestimmen“ für Anzuchtgruppen ohne Mutter. Art und Sorte übernimmst du einzeln per Tipp. Ohne Schlüssel geht es über Kopieren und Einfügen.
- „Bearbeiten“ an jeder Anzuchtgruppe: Gefäß, Anzahl, Methode und Start korrigieren, bei Gruppen ohne Mutter auch Art und Sorte. Das schreibt keinen Eintrag in den Verlauf.
- Neuer Vermehrungsweg „Blattsteckling mit Stiel“ für Begonie, Peperomie und Usambaraveilchen.

### Behoben
- Unter „Wohin?“ hieß der Knopf wie die Wahl darüber. Jetzt nennt er das Gefäß, zum Beispiel „In Glas 2 setzen“.
- Die Gefäßliste steht alphabetisch, Glas 2 vor Glas 10.
- Oben stand die KI-Auskunft zur Art, darunter andere, geratene Wege. Jetzt zeigen die Kacheln die Wege der Auskunft.

---

## 3.28.1 — 23. September 2026
**Gießhinweise im Winter**

### Behoben
- Im Winter verdrängte der allgemeine Wintersatz der Gießklasse den Satz der Gießgruppe. Bromelien lasen „tiefer prüfen“ statt Trichter, Kakteen verloren „Topf anheben“.
- Ein Fenster, das sofort wieder geschlossen wird, holt den Fokus nicht mehr nachträglich vom Knopf weg, der es geöffnet hat.

### Anders
- Eigene Wintersätze für Trichterbromelie, Wüstenkaktus, Blattsukkulente, Knollenspeicher, Rindenepiphyt, Sumpfpflanze, Kannenpflanze und Knolle mit Trockenruhe. Laub, Dünnblättrige, Hartlaub und Moorbeet behalten den Satz ihrer Klasse.

---

## 3.28.0 — 22. September 2026
**Anzucht**

### Neu
- **Werkzeug „Anzucht“** statt „Vermehren“, an derselben Stelle. Oben die Übersicht: Bereiche mit ihren Gefäßen, Gefäße ohne Bereich darunter, je Gefäß Medium, Zahl der Stecklinge und nächster Wasserwechsel.
- **Bereiche, Gefäße, Gruppen.** Ein Bereich (etwa das Anzuchthaus) fasst mehrere Gefäße. Ein Gefäß hat Name, Medium (Wasser, Substrat, Moos, Perlite), Startdatum und Fotos. Darin stehen Gruppen: Stecklinge einer Herkunft mit Anzahl, Methode und Verlauf.
- **Wasserwechsel im Gießplan.** Wassergläser stehen in Heute, im Gießmodus und in der Gießplan-Vorschau wie eine Pflanze in Wasserkultur, mit Knopf „Wasser gewechselt“. Abstand je Gefäß, Vorgabe 7 Tage. Substrat, Moos und Perlite: „Befeuchtet“, Vorgabe 10 Tage, abschaltbar.
- **Bereich mit eigenem Rhythmus.** Das Anzuchthaus steht als ein Eintrag im Gießplan, Vorgabe alle 10 Tage befeuchten. Wassergläser darin behalten ihren eigenen Wechsel.
- **„Wohin?“** in der letzten Stufe von „Neue Stecklinge“: in die Anzucht (Vorgabe) oder gleich als eigene Pflanzen wie bisher.
- **Frei eintragen** für Stecklinge ohne Mutter in der Sammlung.
- **Verlauf je Gruppe:** Wurzeln sichtbar, erstes neues Blatt, eigene Notiz.
- **Entnehmen**, auch einzeln: eintopfen (je Steckling eine Karte oder alle in einen Topf, mit Erbe von der Mutter), umsetzen in ein anderes Gefäß (Verlauf wandert mit, gleiche Herkunft kommt zur vorhandenen Gruppe) oder Ausfall. Leere Gruppen verschwinden, ihr Verlauf bleibt an der Mutterkarte.
- **Mutterkarte** zeigt „In Anzucht: 15 Blattstecklinge · Glas 1“.
- **Sicherung:** Die Anzucht und die Gefäßfotos gehen mit.

### Anders
- Gefäße sind keine Pflanzen: Sie stehen nicht in Kartei, Lücken, Sammlungszahl oder Doktor.

---

## 3.27.0 — 22. September 2026
**Verlässliche Sorten und Pflegeangaben**

### Anders
- **Sorte mit Beleg.** Die KI nennt die sichtbaren Merkmale, an denen sie die Sorte erkennt (`SORTE_BELEG`), und ähnliche Sorten (`SORTEN_VERWECHSLUNG`). Der Code legt die Sicherheit fest: ohne Foto keine Sorte, ohne Beleg nur „niedrig“ (Hinweis, keine Zeile), mit Verwechslung höchstens „mittel“. Gilt für Kartei und Anlegen.
- **Vorhandene Sorte bleibt.** Nennt die Antwort eine andere, erscheint sie als „Sorte (strittig)“ mit Beleg und lässt sich nur einzeln übernehmen.
- **Bibliothek als Referenz.** Weicht eine Antwort bei Gießklasse, Licht, Frost, Wuchsform oder Dünger von der Artenbibliothek ab, ist die Zeile markiert und nur mit „Einzeln übernehmen“ zu setzen. „Übrige übernehmen“ lässt sie aus.
- **Feste Grenzen je Familie.** Aronstab-, Maranten-, Begonien-, Gesnerien- und Bromeliengewächse: kein Frost unter 5 °C, keine volle Sonne, keine Winterruhe. Kakteen und Dickblattgewächse: keine dauerhaft feuchte Erde. Solche Antworten erscheinen nur als Hinweis.
- **Gleiche Art, gleiche Angaben.** Pflanzen mit gleichem botanischen Namen kommen ins selbe Bündel, der Auftrag verlangt dieselben Artangaben. Bündel mit Fotos denken auf mittlerer Stufe.
- **Schärfere Aufträge.** Mehr verbotene Allerwelts-Pflegeschritte, keine Winterruhe für tropische Arten, Sortenmerkmale nur der Sorte, Licht bei panaschierten Sorten für die Sorte. „wie Karte“ auch für Sortenmerkmale und Vermehrung.
- **Herkunft auf der Karte.** Unter dem Steckbrief steht, welche Angaben von der KI und welche von dir stammen.

### Behoben
- **Spitzname als Sorte.** Der Auftrag nannte die Pflanze beim Spitznamen, „Beauty“ und „King Green“ kamen als Sorte zurück. Der Name aus der Karte geht nicht mehr mit, und eine Sorte gleich dem Spitznamen wird verworfen.
- **Trivialname als Sorte.** „Dracaena trifasciata (Bogenhand)“ bot „(Bogenhand)“ als Sorte an.
- **503.** Die Kartei weicht bei Überlastung einmal auf das nächste Modell aus.

---

## 3.26.0 — 22. September 2026
**Kartei schneller**

### Anders
- **Bündel.** Die Kartei fragt bis zu fünf Pflanzen in einer Anfrage, zwei Bündel gleichzeitig. 50 Pflanzen brauchen etwa zehn Anfragen statt fünfzig — das schont auch Googles Kontingent.
- **Denkstufe.** Beim Auffrischen denkt die KI auf niedriger Stufe und antwortet schneller. Anlegen und Doktor bleiben gründlich.
- **Laufzeit.** Unter dem Balken stehen Laufzeit, Modell und die geschätzte Restzeit. Jede fertige Pflanze nennt ihre Dauer, die Leiste unten die Laufzeit.
- **Warten sichtbar.** Muss die App wegen zu vieler Anfragen pausieren, zeigt sie das mit Countdown — so lange, wie Google es verlangt.

### Behoben
- **Tageskontingent.** Ein erschöpftes Kontingent wurde immer wieder versucht. Jetzt hält der Lauf an und nennt die Uhrzeit, ab der es weitergeht. Fortsetzen macht dort weiter.
- **Fehlende Pflanze im Bündel.** Nur sie wird allein noch einmal gefragt.

---

## 3.25.0 — 21. September 2026
**Pflegeschritte und Winterruhe**

### Neu
- **Pflegetexte beim Anlegen.** Die KI nennt Pflegeschritte und Winterruhe der Art. Sie kommen mit „Anlegen“ auf die Karte.
- **Pflegetexte in der Kartei.** Wo keine stehen, schlägt die Kartei sie vor, vorhandene gleicht sie ab. Fehlende Pflegeschritte oder Winterruhe zählen als Lücke. „Keine“ wird als geprüft vermerkt und löscht nie einen vorhandenen Text.
- **Bearbeiten.** Pflegeschritte (ein Schritt je Zeile) und Winterruhe lassen sich in der Karte selbst ändern.

### Anders
- **„wie Karte“.** Stimmt „Wichtig“, die Pflegeschritte oder die Winterruhe inhaltlich, sagt die KI „wie Karte“, und das Abgleich-Fenster zeigt keine Zeile. Dafür gehen diese drei Texte der Karte im Auftrag mit, Steckbriefwerte weiterhin nicht.
- **Nur Artwissen.** Regeln, die für jede Zimmerpflanze gelten, sind im Auftrag verboten.

### Behoben
- **Winterruhe-Text.** Jede Pflanze mit Winterruhe bekam den Text der Venusfliegenfalle. Ein eigener Text hat jetzt Vorrang.

---

## 3.24.0 — 21. September 2026
**Kartei: Kreuzen statt Anhaken**

### Anders
- **Abgleich-Fenster nur mit Kreuzen.** Die Kästchen sind weg. Was nicht passt, kreuzt du mit × weg, den Rest übernimmt „Übrige übernehmen“ mit einem Tipp. Die Art geht weiterhin zuerst, die Rückfrage bei der Gießklasse bleibt.
- **Eigene Angaben** sind deutlicher markiert und gehen beim Übernehmen mit, wenn du sie nicht wegkreuzt.

### Behoben
- **Sorte im botanischen Namen.** Beim Anlegen landete ein Sortenname der KI im botanischen Namen, etwa „Brasil“. Er erscheint jetzt nur als unsichere Vermutung unter dem Feld Sorte.
- **Hängender Balken.** Eine stockende Antwort hielt den Kartei-Balken unbegrenzt kurz vor dem Ziel. Die Zeitgrenze gilt jetzt bis zum Ende der Antwort.
- **Foto lädt nicht.** Der Kartei-Lauf wartet höchstens zehn Sekunden auf ein Foto und fragt dann ohne Bild.

---

## 3.23.0 — 16. September 2026
**Die KI erkennt die Sorte**

### Neu
- **Sortenvorschlag beim Anlegen.** Die KI nennt die Sorte samt Sicherheit. Bei hoher oder mittlerer Sicherheit steht sie schon im Feld, mit dem Hinweis „KI-Vorschlag“. Bei niedriger steht darunter „Vielleicht“ mit dem Knopf „Als Sorte eintragen“. Ein eigener Eintrag bleibt stehen. Gespeichert wird erst mit „Anlegen“.
- **Sorte in der Kartei.** Eine erkannte Sorte erscheint als eigene Zeile im Abgleich-Fenster. Eine unsichere Vermutung steht nur als Hinweis da. „Keine Sorte“ bietet nie an, eine vorhandene zu löschen.
- **Sorte aus dem botanischen Namen.** Steht die Sorte noch im botanischen Namen, etwa „Philodendron hederaceum Brasil“, bietet die Kartei an, sie ins Feld Sorte zu verschieben und den Namen zu kürzen.
- **Ableger** erben auch, ob die Sorte von der KI oder von dir stammt.

### Anders
- **Fortschrittsbalken.** Er bewegt sich während einer laufenden Anfrage und hält kurz vor dem Ziel an, bis die Antwort da ist. Der Text nennt keine Prozentzahl mehr.
- **Ergebnisliste.** „Durchsehen ›“ führt zu den Abweichungen. Die Kästchen erscheinen erst nach „Noch einmal prüfen“, dazu „Ausgewählte prüfen“ und „Abbrechen“.
- **Beim Sammelübernehmen** kommt die Sorte direkt nach Art und botanischem Namen.

---

## 3.22.0 — 16. September 2026
**Kartei: Kästchen statt Knöpfe**

### Neu
- **Kästchen im Abgleich-Fenster.** Jede Zeile hat ein Kästchen. Unten stehen „Ausgewählte übernehmen“ und „Alle übernehmen“, jeweils mit Anzahl. Die Art wird immer zuerst übernommen.
- **Ableger erben alles Erbbare:** Art, botanischer Name, Sorte, Sortenmerkmale, Familie, Gießklasse, Giftigkeit, Wuchsform, Licht, Frostgrenze, Düngebedarf, Gießart, Wichtig, Wasserspeicher, Vermehrungswege, Pflegeschritte und Winterruhe. Bestehende Ableger bekommen leere Felder einmalig von der Mutter.

### Behoben
- **Knopf über dem Text.** Der Übernehmen-Knopf lag über dem alten Wert, der neue stand als schmale Spalte da. Jetzt steht der Wert in voller Breite unter dem Feldnamen.
- **„Nur mit Lücken“ nahm jede Pflanze ohne Foto mit** und damit fast alle Ableger. Ein fehlendes Foto ist keine Lücke mehr.
- **Ableger zählten als lückenhaft,** weil sie den wichtigen Hinweis der Mutter nicht erbten.
- **Sorte im botanischen Namen.** Die Kartei bot an, etwa „Brasil“ zu streichen. Stimmen Gattung und Art, gilt ein längerer Name nicht mehr als Abweichung, und es erscheint keine Zeile „andere Art“.

### Anders
- **Lücken aus der Bibliothek:** Frostgrenze und Wuchsform, die die Karte aus der Bibliothek zeigt, zählen nicht mehr als Lücke.
- **Eine Zahl für Lücken:** Kopfzeile und Kästchen zählen gleich.
- **Gießklasse beim Sammelübernehmen:** Wer die Rückfrage ablehnt, behält nur diese Zeile offen.

---

## 3.21.0 — 16. September 2026
**Kartei: Abgleich Pflanze für Pflanze**

### Neu
- **Abgleich-Fenster.** Ein Tipp auf eine Pflanze im Ergebnis öffnet ein Fenster. Jede Zeile zeigt den alten und den neuen Wert, dazu „Übernehmen“ und ×. Einen Knopf für alles auf einmal gibt es nicht.
- **Eigene Angaben zuerst.** Was du selbst eingetragen hast und die Antwort anders sieht, steht oben und ist mit „von dir gesetzt“ markiert.
- **Offene Abweichungen zählen.** Die Ergebnisliste nennt je Pflanze, wie viel noch offen ist. Durchgesehene Pflanzen verschwinden; ist alles durch, ist das Ergebnis weg.
- **Familie und Düngebedarf** fragt die Kartei neu ab.
- **„Fertig — Rest verwerfen“** schließt eine Pflanze ab. Zurück und × schließen das Fenster, ohne etwas zu verwerfen.

### Behoben
- **„Ausgewählte noch einmal prüfen“ löschte die übrigen Ergebnisse.** Jetzt bleiben sie stehen, und wer den Nachlauf verwirft, behält das Ergebnis davor.

### Anders
- **Die Kartei fragt nur noch Artdaten ab:** Steckbrief, Gießklasse, Gießart, Licht, Frost, Düngebedarf, Wasserspeicher, Giftigkeit, Sortenmerkmale und Vermehrung. Zustand, Befund, Topf und Maßnahmen sind Sache des Doktors.
- **Jede gewählte Pflanze wird ganz abgefragt,** nicht nur ihre Lücken.
- **Der Doktor gleicht nicht mehr mit der Karte ab.** Die Kästen zu Abgleich, Art, Sortenmerkmalen und Giftigkeit sind weg, und er legt keine Vermehrungswege mehr ab.
- **Die Giftfrage** gilt in der Kartei wie bisher im Doktor: verschärft wird, entwarnt nie.

---

## 3.20.0 — 16. September 2026
**Auffrischen: aufgeräumt und fortsetzbar**

### Neu
- **Die Auswahl steht sofort da.** Unter „Kartei auffrischen“ erscheint das Bildgitter gleich beim Öffnen. Der Knopf „Einzelne auswählen“ entfällt.
- **Zwei Kästchen statt drei Knöpfen:** „Alle“ und „Nur mit Lücken“, jeweils mit Anzahl. Einzelne Pflanzen hakst du im Gitter an oder ab, die Kästchen ziehen nach.
- **Laufansicht.** Während eines Laufs verschwindet die Auswahl. Zu sehen sind ein Fortschrittsbalken mit Prozentzahl und die Pflanzen, die schon fertig sind.
- **Prozentzahl in der Leiste** am unteren Rand.
- **Anhalten und Fortsetzen.** Aus „Abbrechen“ wird „Anhalten“. Danach stehen „Fortsetzen“ und „Lauf verwerfen“ bereit.

### Behoben
- **Kein Lauf kam auf „alle fertig“.** Pflanzen, deren Anfrage beim Schließen der App oder beim Abbrechen gerade lief, fielen aus dem Lauf heraus. Jetzt werden sie nachgeholt.
- **Nach „Abbrechen“ ging es nicht weiter.** Die Warteschlange wurde geleert, einen Fortsetzen-Knopf gab es nie.

### Anders
- **Die Suche im Gitter filtert nur die Anzeige.** „Alle“ hakt immer alle Pflanzen an.
- **Ein Lauf aus 3.19.x lässt sich nur verwerfen**, nicht fortsetzen.

---

## 3.19.1 — 15. September 2026
**Löschen geht wieder**

### Behoben
- **„Pflanze löschen“ und „Aus der Sammlung nehmen“ wirken wieder.** Der Knopf brach seit einigen Fassungen ab, bevor gespeichert wurde — die Pflanze blieb stehen. Betroffen waren alle Pflanzen, eigene wie mitgelieferte.
- **Die Karte schließt sich nach dem Löschen.** Vorher blieb sie offen und zeigte die gelöschte Pflanze weiter.

---

## 3.19.0 — 15. September 2026
**Kartei auffrischen**

### Neu
- **Neuer Punkt unter „Mehr“: Kartei auffrischen.** Die KI geht auf Zuruf über die Sammlung und beantwortet zu jeder Pflanze, was in der Karte fehlt — und sieht sich am Kachelbild an, wie es ihr geht.
- **Drei Auswahlmöglichkeiten:** alle Pflanzen, nur die mit Lücken, oder einzeln angetippt. Die Einzelauswahl benutzt dasselbe Bildgitter wie der Pflanzendoktor, erweitert um Mehrfachauswahl mit „Alle anhaken“ und „Auswahl leeren“.
- **Der Auftrag richtet sich nach der Pflanze.** Fehlt viel, wird vollständig gefragt; ist die Karte voll, geht es nur um Merkmale, Zustand und Maßnahmen; ohne Foto nur um das, was aus dem Namen folgt.
- **Drei Anfragen gleichzeitig.** Meldet Google „zu schnell“, geht die Schlange von selbst auf eine herunter und wartet eine Minute, statt abzubrechen.
- **Eine Leiste am unteren Rand** zeigt den Fortschritt und lässt sich jederzeit abbrechen. Die App bleibt währenddessen voll bedienbar.
- **Ein unterbrochener Lauf macht weiter.** Wer die App mittendrin schließt, findet den Lauf beim nächsten Öffnen dort, wo er stand.
- **Benachrichtigung am Ende** — in der installierten App und nur, wenn die Seite gerade nicht im Blick ist.
- **Ergebnisliste** mit einer Zeile je Pflanze: wie viele Angaben kamen, welcher Auftrag lief, und bei Fehlschlägen der Grund. Einzelne Zeilen lassen sich anhaken und noch einmal durchlaufen lassen.

### Bleibt wie es war
- **An deinen Pflanzen ändert ein Lauf nichts.** Die Antworten liegen als Ergebnis bereit. Das Durchsehen und Übernehmen folgt in der nächsten Fassung — und auch dann nur mit einem Knopf je Angabe.
- Der Pflanzendoktor, das Anlegen und die Herkunftsstempel aus 3.17.0 sind unverändert.

---

## 3.18.0 — 14. September 2026
**Sorten**

### Neu
- **Jede Pflanze kann eine Sorte tragen.** Neues Feld „Sorte“ beim Anlegen und unter „Bearbeiten“ — Freitext, den du selbst einträgst.
- **Die Sorte steht hinter dem Artnamen**, in einfachen Anführungszeichen: auf der Kachel in der Sammlung, im Kopf der Karte, auf der Pflanzenkarte im Grundriss und in der Pflanzenwahl.
- **Die Suche findet eine Pflanze über ihren Sortennamen.**
- **Ein Ableger erbt die Sorte seiner Mutter.** Ein Steckling ist dieselbe Sorte.
- **Die KI rät keinen Sortennamen mehr.** Der Auftrag verlangt stattdessen eine neue Zeile MERKMALE: was am Foto zu sehen ist — Muster und Farbe der Panaschierung, Blattform, Wuchs.
- **Der Doktor zeigt diese Merkmale in einem eigenen Kasten** mit Knopf „Merkmale übernehmen“. Ohne Antippen ändert sich nichts an der Pflanze.

### Bleibt wie es war
- Der botanische Name bleibt, was er war. Wer dort schon eine Sorte stehen hat, behält sie dort — es wird nichts umgeschrieben.
- Die Merkmale aus der Bibliothek im Reiter „Wissen“ sind etwas anderes und werden nicht angefasst.

---

## 3.17.0 — 14. September 2026
**Jede Angabe weiß, woher sie kommt**

### Neu
- **Sieben Felder tragen jetzt einen Stempel.** Art, Botanisch, Wuchsform, Gießklasse, Licht, Wichtig und Frost merken sich, ob der Wert von dir stammt, von der KI oder aus der Bibliothek.
- **Eine KI-Antwort überschreibt nicht mehr still, was du eingetragen hast.** Ein Bibliothekswert überschreibt keine KI-Antwort. Von Hand schlägt KI, KI schlägt Bibliothek.
- **Der Abgleich im Doktor zeigt trotzdem alles.** Auch wo deine eigene Angabe der Antwort widerspricht — mit dem Vermerk „von dir gesetzt“ daneben. Wer sich einmal vertippt hat, soll den Widerspruch sehen.
- **Jede Zeile im Abgleich hat einen eigenen Knopf „Übernehmen“.** Damit lässt sich auch eine eigene Angabe ausdrücklich korrigieren.
- **„Alles übernehmen“ lässt deine eigenen Angaben stehen** und sagt darunter, wie viele es waren.

### Bleibt wie es war
- Bestehende Pflanzen werden nicht angefasst. Felder ohne Stempel gelten als „aus der Bibliothek“ und stehen damit jeder Korrektur offen.
- Die Giftangabe behält ihren eigenen Weg mit den Status „fest“ und „strittig“.

---

## 3.16.0 — 12. September 2026
**Der Doktor rechnet mit deinen Angaben**

### Neu
- **Topfgröße, Topfform, Substrat und Abzugsloch gehen an den Pflanzendoktor.** Was in der Karte steht, bekommt er im Auftrag mit — er bewertet es, statt es ein zweites Mal am Foto zu schätzen.
- **Das Größenurteil hängt an der echten Zahl.** Steht ein Durchmesser in der Karte, urteilt der Doktor dagegen und nennt eine Zielgröße in Zentimetern, die davon abweicht — oder sagt, dass kein Umtopfen nötig ist.
- **Das Abzugsloch wird nicht mehr geraten.** Ist es eingetragen, übernimmt er die Angabe. Was er am Foto anders sieht, steht unter „nicht beurteilbar“ statt im Urteil.
- **Das Substrat wird mitbewertet.** Taugt es für die Art nicht, kommt der Wechsel als Maßnahme.
- **Widerspruch zur Art mit Knopf.** Nennt der Doktor eine andere Art und gibt sich dabei als sicher an, erscheint ein Kasten mit beiden Namen und dem Knopf „Art übernehmen“. Ohne Antippen ändert sich nichts, und eine eigene Giftangabe bleibt stehen.

---

## 3.15.0 — 12. September 2026
**Topf und Substrat trägst du ein**

### Neu
- **Topfart, Durchmesser, Substrat und Abzugsloch beim Anlegen.** Auf der Stufe „Platz und Pflege“ stehen vier neue Angaben: Topfart als Knöpfe mit Zeichnung, ein Schieber für den Durchmesser samt Literangabe, Substrat und Abzugsloch. Was die KI am Foto erkannt hat, steht vorgewählt da — entschieden wird am Gerät.
- **Der Schieber startet leer.** Ohne Angabe rechnet die App weiter mit einem Mittelwert. Ein voreingestellter Wert wäre eine Messung, die niemand vorgenommen hat, und er ginge sofort in die Gießmenge ein.
- **Kulturform entscheidet mit.** Im Wasserglas fällt der Block ganz weg, in Blähton ist das Substrat vorgewählt.
- **Nach dem Anlegen fragt die Karte nach dem Doktor.** Ein Tipp, und er bewertet Zustand, Befund und Pflege — mit Topf und Substrat, die gerade eingetragen wurden.
- **Der Reiter Pflege zeigt Substrat und Abzugsloch.**

### Besser
- **Maßnahmenauswahl und Topfeinschätzung sind aus dem Anlegen verschwunden.** Beides kam aus Antwortzeilen, nach denen der Anlegen-Auftrag seit 3.14.0 nicht mehr fragt — die Kästen standen leer da.

---

## 3.14.0 — 12. September 2026
**Anlegen bestimmt, Doktor bewertet**

### Neu
- **Der KI-Auftrag beim Anlegen ist auf die Bestimmung zugeschnitten.** Gefragt wird nach Art, Wuchsform, Licht und Gießweise — dazu neu nach dem, was am Bild wirklich zu erkennen ist: welches Substrat oben liegt, welche Topfart es ist und ob ein Abzugsloch zu sehen ist.
- **Zustand, Befund, Maßnahmen und das Urteil über die Topfgröße fallen beim Anlegen weg.** Sie gehören zum Pflanzendoktor. Der Auftrag ist damit gut ein Drittel kürzer, und die Antwort kommt schneller.
- **Die Giftigkeitsfrage richtet sich nach deinen Tieren.** Wer einen Hund hält, wird nach Hunden gefragt. Wer kein Tier hält, gar nicht.
- **Die Notiz beim Anlegen trägt nur noch, was zur Bestimmung gehört.**

---

## 3.13.1 — 12. September 2026
**Fotos gehen wieder groß**

### Behoben
- **Ein Foto auf der Pflanzenkarte antippen fror den Bildschirm ein.** Die große Ansicht öffnete hinter dem Kartenfenster — zu sehen war nichts, und weil die App alles außer dem obersten Fenster stilllegt, nahm auch die Karte keinen Griff mehr an. Nur zweimal Zurück half heraus. Die große Ansicht liegt jetzt vorn.

---

## 3.13.0 — 12. September 2026
**Die Geschichte einer Pflanze**

### Neu
- **Zeitstrahl auf der Karte.** Der Reiter Verlauf führt zusammen, was sonst an vier Stellen lag: Gießgänge, neue und verlorene Blätter, Fotos, Umtopfen, Vermehren und die Befunde des Doktors — das Neueste oben, nach Monaten gruppiert.
- **Die Gießabstände als Balken.** Ein Balken je Abstand zwischen zwei Gießgängen, der älteste links, dazu eine Marke beim gerechneten Rhythmus. Ein Tipp auf einen Balken sagt, wann gegossen wurde und wie viele Tage dazwischen lagen.
- **Vorschlag statt stiller Änderung.** Steht ein eigener Gießrhythmus und meldest du zweimal „noch feucht“ oder zweimal „staubtrocken“, fragt die Karte, ob der Wert auf die neue Zahl soll. Ein Tipp übernimmt, und die neue Zahl ist dann deine. Ohne Zustimmung ändert sich nichts.

### Besser
- **Balken oder Zeitstrahl** lassen sich mit einem Griff umschalten; die Wahl bleibt über alle Pflanzen hinweg stehen.
- **Wer erst zweimal gegossen hat**, sieht statt eines leeren Diagramms eine ruhige Zeile.
- **Ein eigener Rhythmus sperrt das Lernen nicht mehr.** Bisher hieß ein selbst gesetzter Wert: die App hört auf mitzudenken. Jetzt denkt sie weiter mit und fragt, wenn sie etwas gelernt hat.

### Behoben
- **Ein von Hand geänderter Rhythmus behielt den vorher gelernten Faktor.** Der schob die frische Zahl sofort wieder weg — genau dorthin, wo man sie gerade wegkorrigiert hatte. Ein Handwert fängt jetzt bei sich selbst an.

---

## 3.12.0 — 11. September 2026
**Die Pflanzenkarte kommt zur Ruhe**

### Neu
- **Licht am Platz.** Im Reiter Standort steht, wie viele Stunden Sonne an diesem Platz im laufenden Monat ankommen, dazu die Spanne, die die Art gewohnt ist, und ein Wort dazu: passt, zu wenig, zu viel. Steht die Pflanze nicht im Grundriss, wird nichts geraten — dann führt ein Knopf dorthin. Auf das Gießintervall wirkt die Angabe nicht.
- **Topf und Substrat.** Ein eigener Abschnitt im Reiter Pflege: Topfgröße, wann zuletzt umgetopft wurde, und die für die Art empfohlene Mischung mit ihren Teilen. Die Topfgröße lässt sich direkt auf der Karte nachtragen, von dort geht es in den Substratrechner.
- **Rhythmus von Hand.** Der Gießrhythmus lässt sich für Sommer und Winter getrennt festlegen. Eine Marke neben der Zahl sagt, woher sie kommt: Gießklasse, gelernt, von Hand oder Wasserwechsel. Zurück zur Gießklasse geht jederzeit.
- **Giftigkeit je Tier.** Der Abschnitt im Reiter Wissen zeigt eine Zeile für jedes Tier, das du eingetragen hast, mit eigener Einstufung. Die Begründung steht dahinter.
- **Steckbrief aus der Artenbibliothek.** Fehlen Familie, Wuchsform oder Frostgrenze, werden sie aus der Bibliothek ergänzt. Eigene Angaben bleiben unangetastet, und darunter steht, woher das kommt.

### Besser
- **Die Karte spricht dieselbe Sprache wie der Rest der App.** Jeder Abschnitt steht in einer weichen Kachel wie in Werkzeuge, die Überschriften in der Serifenschrift, Werte als Zeilen statt in Versalien und Schreibmaschinenschrift. Leere Abschnitte sagen ruhig, dass noch nichts da ist, statt zu mahnen.
- **Die Reiter sind schlichter Text mit Unterstrich** und bleiben beim Scrollen oben stehen. Vorher waren es Karteikartenreiter mit Rahmen, die nach oben weggescrollt sind.
- **Der Kopf beginnt mit dem Bild**, darunter das Fotoband, dann der Name. Ohne Foto steht statt eines leeren Kastens und eines gestrichelten Plusfelds eine einzige Zeile „Foto hinzufügen“.
- **Aufgaben stehen als eine Zeile** wie unter Mehr, mit dem, was offen ist, in der Unterzeile. Das Formular kommt erst beim Aufklappen. Vorher stand es offen über den Reitern und schob sie eine halbe Seite nach unten.
- **Die interne Kennung (E-100) steht nicht mehr unter dem Namen.** Sie hilft beim Erkennen der Pflanze nicht.
- **Die Giftigkeit steht nur noch an einer Stelle im Kopf**, in der Warnung — vorher zusätzlich als Zeichen daneben.
- **Der Reiter Wissen bleibt immer stehen.** Ist zur Art nichts hinterlegt, steht dort, was zu tun wäre. Vorher verschwand der Reiter ganz.
- „Noch nie gedüngt eingetragen“ steht jetzt ruhig da statt fett wie eine Fälligkeit.

### Behoben
- **Ohne eingetragene Tiere stand trotzdem eine Katzenwarnung auf der Karte.** Wer keine Tiere einträgt, bekommt die Frage jetzt gar nicht mehr gestellt — weder als Warnung noch als Abschnitt.
- **Ein von Hand gesetzter Gießrhythmus war nicht erreichbar.** Die App las das Merkmal, aber keine Stelle setzte es. Jetzt setzt es die Karte selbst.
- **Ein gelernter Faktor verschob einen eigenen Rhythmus.** Nach „alle 7 Tage“ stand dann „alle 9 Tage“ auf der Karte. Wo ein eigener Rhythmus gilt, lernt die App nicht mehr nach.
- Der Reiter Verlauf meldete „Noch nie als angesehen vermerkt“ und direkt darunter „Noch keine Einträge“ — zweimal dasselbe. Die erste Zeile fällt weg, solange nichts angesehen wurde.

### Gut zu wissen
- Klartext und Terrarium behalten ihr bisheriges Aussehen. Der ruhige Kartenaufbau gilt für Botanisch; die neuen Abschnitte gibt es in allen drei Designs.

---

## 3.11.0 — 11. September 2026
**Die Pflanzenkarte räumt auf**

### Behoben
- **Die Wachstumsrate rechnete zwei Blätter an zwei Tagen zu „15 Blättern im Monat“ hoch.** Eine Rate steht jetzt erst, wenn zwischen erstem und letztem notierten Blatt mindestens ein Monat liegt. Davor zeigt die Karte nur, wie viele Blätter seit wann notiert sind.
- **Selbst angelegte Pflanzen verloren ganze Abschnitte.** Es gab zwei Wege, eine Karte zu bauen: einen vollen für die mitgelieferten Pflanzen und einen kurzen für alle anderen. Der kurze ließ Giftigkeit, Steckbrief, Pflegeschritte und Probleme weg — auch wenn die Angaben vorhanden waren. Jetzt baut ein Weg jede Karte, und nur was wirklich fehlt, fällt weg.

### Neu
- **Vier Reiter: Pflege · Standort · Verlauf · Wissen.** Pflege sagt, was jetzt ansteht: Zustand, Gießen, Düngen, Pflegeschritte, Winterruhe. Standort, wo sie steht: Raum, Stellplatz, Tiere, Grundriss. Verlauf, was war: Gießabstände, Wachstum, Einträge, Befunde, Abstammung, Notizen. Wissen, was die Art ausmacht: Steckbrief, Merkmale, Herkunft, Giftigkeit, „Wenn etwas nicht stimmt“, Beobachtungen.
- **Eigener Abschnitt „Befunde des Doktors“** im Reiter Verlauf. Jeder Befund zeigt Datum und ersten Satz, der Rest öffnet sich per Tippen. Drei stehen offen, ältere liegen eingeklappt darunter. Unter „Notizen“ steht nur noch, was du selbst schreibst. Gespeichert ist alles wie vorher — nur die Anzeige ist neu.

### Besser
- **In Pflege und Standort klappt nichts mehr auf.** Jeder Abschnitt steht offen mit Überschrift da. Aufklapper gibt es nur noch für lange Texte („Wenn etwas nicht stimmt“) und für ältere Einträge.
- **Der Zustand steht als erste Zeile im Reiter Pflege** statt mitten im Gießen-Aufklapper.
- **Gießabstände und Wachstum sind in den Reiter Verlauf gezogen**, samt der Liste der letzten Gießtage.
- **Eindeutige Namen.** „Gießen und Verlauf“ heißt jetzt „Gießen“, „Statusänderung und Verlauf“ heißt „Einträge“. Der Link „Verlauf ansehen“ in der Abstammung führte in den Stammbaum und heißt jetzt auch so.
- **Einträge zeigen die fünf neuesten**, ältere liegen hinter „ältere anzeigen“.
- **Der kursive Gießtipp lässt Sätze weg, die die Warnung oben schon sagt.** Bei einer Venusfliegenfalle stand die Wasserregel vorher viermal auf einem Bildschirm. Ein Satz, der etwas anderes sagt, bleibt immer stehen.

---

## 3.10.8 — 8. September 2026
**Der Düngetag hört auf zu drängeln**

### Behoben
- **Der Düngetag löste bei jedem Rundgang aus, obwohl die Schwelle auf acht stand** — gestern bei einer Pflanze, heute bei zwei. Die Notbremse hängt am Zähler „wie oft gegossen, seit zuletzt gedüngt“, und der gab für eine nie gedüngte Pflanze die *gesamte* Gießhistorie zurück. Bei Gruppe Laub gilt „dringend“ ab dem sechsten Gießen — jede Pflanze, die seit Wochen gegossen und nie gedüngt wurde, war damit dauerhaft dringend, und eine einzige davon reichte, um die eingestellte Schwelle zu überspringen. Gezählt wird jetzt ab einem Stichtag: dem Tag, an dem das Düngen in dieser Sammlung zu laufen begann. „Nie gedüngt“ ist bei einer Sammlung, die es vor der Düngefunktion schon gab, kein Rückstand.
- **Die Notbremse hat eine Sperrfrist von vierzehn Tagen bekommen.** Sie soll einen Einzelgänger abholen, der sonst ewig auf Gesellschaft wartet — ohne Frist war sie die Regel und die Schwelle die Ausnahme. Wenn sie greift, steht es jetzt auch auf der Karte: heute wäre eigentlich kein Düngetag, aber eine Pflanze wartet deutlich zu lange.
- **Für zwei Pflanzen wurde eine volle Drei-Liter-Kanne angesetzt.** Die Menge hing an der Kannengröße statt am Bedarf. Die App rechnet jetzt aus den Topfgrößen der Kandidaten — etwa ein Fünftel des Topfvolumens je Gabe —, rundet auf halbe Liter auf und begrenzt nach oben durch deine Kanne. Auf der Karte steht deshalb „0,5 Liter anrühren · 1,3 ml Dünger hinein“ statt „7,5 ml in die 3-Liter-Kanne“. An der Stärke ändert das nichts: die Konzentration bleibt dieselbe, eine zu klein geschätzte Menge geht nur früher aus. Wo die Topfgröße fehlt, wird geschätzt, und die Karte sagt bei wie vielen — nachtragen lässt sie sich an der Pflanze.

### Neu
- **Ein Wunschtag für den Düngetag**, im Gießcenter unter Dünger. Wer immer sonntags düngt, will nicht am Mittwoch eine Kanne anrühren. Ist ein Tag gesetzt, reicht an ihm die halbe Schwelle; an allen anderen Tagen kommt kein Düngetag zustande. Weil ein ausgefallener Rundgang sonst eine ganze Woche kostet, wird nachgeholt: liegt seit dem letzten Wunschtag kein Düngetag, gilt er weiter, bis einer stattgefunden hat. Ohne gesetzten Tag bleibt alles wie bisher.

### Besser
- **Das Scrollprotokoll verfolgt jetzt die Position statt der Höhe.** Die erste Messung hat etwas Wichtiges gezeigt: während des Scrollens ändert sich die Höhe der Seite überhaupt nicht. Damit scheiden das Raster, die nachgeladenen Bilder und die klebende Suchleiste als Ursache aus — es muss jemand den Scrollstand aktiv setzen. Aufgezeichnet wird deshalb jeder Aufruf von `scrollTo`, `scrollBy` und `scrollIntoView` mitsamt der Stelle, die ihn ausgelöst hat, dazu ein Wächter, der einen Rücksprung auch dann notiert, wenn ihn niemand angefordert hat.

---

## 3.10.7 — 8. September 2026
**Kürzeres Update-Fenster, ehrliches Scrollen**

### Besser
- **Das Fenster nach einem Update zeigt nur noch die Kernpunkte.** Zuletzt war es neunzehn Absätze lang und las sich streckenweise wie alte Post — weil eine Fassungsnummer die Arbeit mehrerer Zwischenstände bündelte. Jeder Eintrag trägt jetzt eine Kurzfassung von höchstens fünf Sätzen; die zeigt das Fenster. Die vollständige Liste steht unverändert unter Mehr › Was sich geändert hat, einen Knopf entfernt. Ältere Einträge ohne Kurzfassung werden weiterhin ganz gezeigt.

### Behoben
- **Die Mechanik, die aus dem Blick gescrollte Karten zuklappte, ist ersatzlos entfernt.** Sie konnte seit dem Umbau auf das Kartenfenster gar nicht mehr greifen: die Details einer Pflanze stehen seither in einem eigenen Fenster, in der Liste trägt keine Karte mehr die Klasse „offen“, und der Beobachter fand deshalb nie etwas. Die beiden Reparaturen in 3.9.1 und 3.10.6, die genau hier ansetzten, haben den gemeldeten Fehler folglich nie berührt — die Prüfung rief die Funktionen direkt auf und blieb grün, während am Gerät nichts davon geschah. Mit der Mechanik fällt auch die Zeile weg, die die Verankerung des Browsers abschaltete; die hält jetzt wieder selbst dagegen, wenn sich oberhalb des Blicks etwas ändert.

### Neu
- **Scrollprotokoll unter Mehr › Hilfe.** Eine Messung, keine Funktion. Sie schreibt mit, wann sich die Höhe der Seite ändert, um wie viel, bei welchem Scrollstand, ob der Finger dabei noch in Bewegung war und in welcher Ansicht und Gruppierung. Damit lässt sich der Scrollfehler beim nächsten Auftreten belegen statt vermuten — nach drei Anläufen war das fällig.

---

## 3.10.6 — 8. September 2026
**Gießen lernt mit, Düngen sammelt sich**

### Neu — Düngen
- **Düngetag statt Einzeltermine.** Für eine einzelne Pflanze rührt niemand drei Liter an. Die App sammelt deshalb: sobald genug Pflanzen zusammenkommen, steht vor der ersten Karte des Rundgangs eine Vorbereitungskarte mit einer einzigen Zahl — wie viel Dünger in deine Kanne kommt — und der Liste, wer heute voraussichtlich mitkommt. Zwei Knöpfe: „Kanne ist fertig" und „Heute ohne Dünger". Letzteres verschiebt den ganzen Düngetag; die Zähler laufen weiter, nachdosiert wird nie.
- **Eine Kanne, eine schwache Dosis.** Der Unterschied zwischen den Pflanzen läuft über die Häufigkeit, nicht über die Konzentration — nur so bleibt es bei einem einzigen Anrühren. Halbe Herstellerdosis als Vorgabe.
- **Gezählt werden Gießvorgänge, nicht Tage.** Damit folgt der Dünger von selbst der Jahreszeit, dem Wetter, dem Standort und dem gelernten Rhythmus: wer im August alle fünf Tage gießt, düngt öfter als im Oktober, ohne dass eine zweite Jahreskurve gepflegt werden muss.
- **Grenzen je Gruppe, die immer gewinnen.** Die Reihenfolge ist Sperre, dann Grenze, dann Zähler — nichts weiter unten kann etwas weiter oben aushebeln. Frühestens alle 7 (Dünnblättrige, Epiphyten) bis 21 Tage (Kakteen, Speicher), höchstens 3 bis 16 Gaben je Saison. **Karnivoren nie:** Mineraldünger im Substrat tötet sie, deshalb hängt das an der Gruppe und nicht an einer Einstellung, die man versehentlich umstellt.
- **Gebucht wird nur, was heute wirklich Wasser bekommen hat.** „Noch feucht" und „Später" bekommen keinen Dünger, und auf einen staubtrocken gemeldeten Ballen gehört keiner — der wartet bis zum nächsten Mal.
- **Deine Kanne in den Einstellungen:** Größe, was auf der Flasche steht, halbe oder volle Dosis — und ab wie vielen Pflanzen ein Düngetag zustande kommt. Diese Zahl schlägt die App vor und lässt sich jederzeit überschreiben; „Vorschlag wieder verwenden" stellt sie zurück.
- **Gezählt wird nur, wer überhaupt Dünger bekommt.** Karnivoren und alles, was auf „nie" steht, fließen nicht in den Vorschlag ein: wer acht Venusfliegenfallen und zwei Efeututen hat, wartete sonst auf eine Schwelle, die nie zustande kommt. Und die Gruppen wiegen verschieden — ein Kaktus kommt seltener mit als eine Begonie.
- **Notbremse für Einzelgänger.** Wartet eine Pflanze doppelt so lange wie vorgesehen, gibt es einen Düngetag, auch wenn sich sonst niemand dazugesellt. Sperren und Grenzen überstimmt sie nicht.
- **Frisch umgetopft sperrt den Dünger sechs Wochen** statt vier — so lange trägt der Vorrat in vorgedüngtem Substrat. Am Gießen ändert das nichts: der Zustand streckt das Gießintervall nur um 15 Prozent und läuft nach vier Wochen aus. Gegossen wird also weiter, nur etwas zurückhaltender.

---

## 3.9.1 — 7. September 2026
**Gießen lernt mit**

### Neu
- Die App lernt aus deinen Rückmeldungen. „Noch feucht" verlängert den Gießabstand, „War staubtrocken" verkürzt ihn. Bisher gab es nur die eine Richtung, und der Abstand konnte deshalb nur wachsen. Gelernt wird höchstens einmal je Gießzyklus — zehnmal dieselbe Meldung in derselben Wartezeit ist eine Beobachtung, nicht zehn. Ein von Hand gesetzter Rhythmus gewinnt weiterhin.
- Dreizehn Gießgruppen unter den Klassen. Die Klasse bleibt, was sie war: die verständliche Ansage, wie oft gegossen wird. Die Gruppe sagt, wohin es kippt — bei einem Speicher ist „zu selten" kaum ein Fehler und „zu oft" tödlich, bei einer dünnblättrigen Pflanze ist es umgekehrt. Danach richtet sich, wie weit und wie schnell gelernt wird. Zugeordnet wird über die Gattung; ohne bekannte Gattung wird über die Klasse geschätzt und das auf der Karte gesagt.
- Am Ende des Rundgangs steht eine Karte mit dem, was unterwegs aufgefallen ist. Wer dauerhaft am unteren Anschlag steht und zweimal staubtrocken gemeldet wurde, bekommt den Verdacht ausgesprochen: bei Laub- und dünnblättrigen Pflanzen Wurzelbund oder Erde, die kein Wasser mehr annimmt, bei Speicherpflanzen ein zu kleiner Topf, bei Rindenepiphyten zersetztes Substrat. „Umgetopft" setzt das Gelernte zurück — neue Erde ist eine neue Pflanze. Unterwegs wird damit nicht unterbrochen.

### Behoben
- **Gruppieren und Sortieren überleben das Neuladen.** Beide standen nur im Arbeitsspeicher, waren also nach jedem Aktualisieren der App wieder auf dem Standard. Die Filter bleiben absichtlich flüchtig — ein vergessener Filter versteckt die halbe Sammlung, ohne dass man merkt warum.
- **In der Rasteransicht sprang das Scrollen.** Jedes nachgeladene Foto hat das gesamte Raster neu vermessen und alle Zeilenspannen neu gesetzt — bei vierzig Kacheln vierzig volle Durchgänge, jeder mitten in der Scrollbewegung. Das Dokument änderte dabei ständig seine Höhe, und der Browser zog den Scrollstand nach. Die Höhe einer Kachel hängt gar nicht am Foto, sondern nur an ihrer Kennung; steht sie schon, wird jetzt nichts mehr gerechnet.
- **Die Abkürzung „Vermehren" an der Karte führte in eine Sackgasse.** Die Pflanze war ausgewählt und wurde auch angezeigt, aber „Weiter" blieb grau — man musste sie in der Liste noch einmal anwählen. Der Knopf wird nur beim Stufenwechsel freigegeben, und der lief über die Abkürzung nie. Jetzt startet der Assistent direkt bei der Wahl des Weges, und Reste eines früheren Durchgangs werden vorher abgeräumt.
- **In der Sammlung ließ sich ab einem bestimmten Punkt nicht mehr scrollen** — man prallte zurück wie ein Ball von der Wand, besonders mit einer gewählten Sortierung und der Gruppierung „keine". Aus dem Blick gescrollte Karten klappen sich zu; das galt bisher auch für die Karten *unterhalb* des Sichtfensters. Damit schrumpfte das Dokument unter dem Finger, und der Browser klemmte den Scrollstand ans neue Ende. Jetzt klappt nur zu, was oberhalb liegt, und die Höhendifferenz wird gesammelt und einmal verrechnet statt für jede Karte einzeln.

### Besser
- An der Pflanzenkarte steht **„Umtopfen" statt „Substrat"**. Wer die Karte offen hat, steht vor der Pflanze und will sie umtopfen; ein Substrat für eine Gruppe oder eine bestimmte Art sucht man in Ruhe im Werkzeugreiter, dafür braucht es keine Abkürzung. Beide Abkürzungen springen gleich zur zweiten Stufe, weil die Pflanze schon feststeht.
- Der Zustand „Frisch umgetopft" sagt jetzt deutlich, was er meint: **weiter gießen**, nur eine Spur zurückhaltender, und sechs Wochen keinen Dünger. Die Aufgabe hieß bisher „Erst wieder normal gießen, wenn neuer Zuwachs kommt" — das ließ sich als Gießpause lesen. Gemeint war nie eine: der Zustand streckt das Intervall um 15 Prozent, aus acht Tagen werden neun.
- Wasser in der Wasserkultur wird alle fünf bis sieben Tage gewechselt statt alle sieben bis zehn. Im Winter stand dort eine Zehn — Wasser kippt in der geheizten Wohnung aber nicht langsamer, weil draußen Winter ist. Sieben Tage sind jetzt die äußerste Grenze, nicht der Normalfall.
- Die Karte im Gießmodus steht in einem Rahmen, das Foto ist wieder groß, und die Zeilen haben einen ruhigen Abstand. Vorher schwammen fünf Zeilen frei in der Bildschirmmitte, oben und unten viel Leere, und nichts hielt sie zusammen.
- Der Zustand wird im Rundgang abgefragt. Bisher stand die Nachfrage nur auf der Startseite unter „Nachfrage fällig" — und erst, wenn die volle Frist des Zustands abgelaufen war: bei „Ausgehungert" sechs Wochen. So lange rechnete die App mit einem Zustand, den es längst nicht mehr gab. Jetzt steht die Frage dort, wo du vor der Pflanze stehst, mit zwei Antworten: „Vorbei" beendet den Zustand, „Bleibt" verschiebt den Stichtag um zwei Wochen.
- Die Karte im Gießmodus zeigt nur noch, was an dieser Pflanze gerade anders ist. Der Satz zur Fingerprobe stand auf jeder Karte gleich — nach der zweiten Pflanze liest ihn niemand mehr, er nahm aber die Stelle ein, an der das Besondere stehen müsste. Er sitzt jetzt im Streifen unter dem Namen und lässt sich antippen.
- Der Probesatz passt zur Pflanze statt zur Klasse. Eine Fingerprobe bei dauernass stehendem Substrat konnte nie etwas messen: im Anstau wird der Wasserstand angesehen, eine Bromelie im Trichter gegossen, ein Kaktus gewogen, eine Kannenpflanze bleibt klamm und steht trotzdem nicht im Wasser.
- Kleineres Foto, Ort direkt beim Namen: die Karte passt ohne Scrollen auf ein Handy. „Später" bleibt leise.
- Beim Anlegen fragt der Prompt zusätzlich nach dem Wasserspeicher — eine Beschreibung dessen, was am Foto zu sehen ist. Die Gruppe bestimmt weiterhin die App aus der Gattung; die Angabe fängt nur auf, was die Gattungstabelle nicht kennt. Bestandspflanzen brauchen nichts: ihre Gruppe folgt aus dem botanischen Namen.

---

## 3.8.4 — 6. September 2026
**Am Finger bleiben**

### Besser
- Nach dem Vergrößern folgt der Grundriss dem Finger — auch beim üblichen Griff: mit zwei Fingern kneifen, einen heben, mit dem anderen weiterziehen. Ob geschoben werden darf, wurde bisher nur beim Aufsetzen des Fingers gefragt. Beim Kneifen lag da noch nichts außerhalb des Bildes, ein zweites Aufsetzen kommt bei diesem Griff nie — und so begann der Schub nie. Gefragt wird jetzt auch während der Bewegung, sobald nur noch ein Finger liegt.
- Ein Finger, der neben der Zeichnung hochgeht, blockiert das Schieben nicht mehr. Sein Eintrag blieb liegen, weil das Loslassen die Fläche nie erreichte; die nächste einzelne Berührung galt dann als zweiter Finger, und geschoben wurde bis zum Neuladen nicht mehr. Losgelassen wird jetzt überall gehört, und der erste Finger einer neuen Geste räumt auf, was liegen geblieben ist.
- Nach dem Vergrößern lässt sich der Grundriss wieder schieben. Beim Schieben wird bei jeder Bewegung neu gezeichnet — dabei verschwindet die Zeichnung unter dem Finger, der Browser meldet für das verschwundene Element „Zeiger verlassen", und der Zug war nach einer einzigen Bewegung zu Ende. Der Finger wird jetzt an der Fläche festgehalten, und ein verlassener Rand beendet nichts mehr; beendet wird, wenn der Finger hochgeht.
- Geschoben wird auch außerhalb des Vollbilds. Vergrößern mit zwei Fingern ging dort schon immer, schieben nicht — man sah einen Ausschnitt und kam an den Rest nicht heran. Bei Zoom 1 passt alles ins Bild, dann gehört der Wisch weiter der Seite.

---

## 3.8.2 — 6. September 2026
**Dem Finger folgen**

### Besser
- Der Grundriss lässt sich im Vollbild stufenlos schieben. Der Umrechnungswert für einen Wisch kam aus der Raumbreite in Zentimetern und der Kastenbreite — ohne den Zuschnitt des Ausschnitts auf das Verhältnis der Fläche, und für die Senkrechte wurde derselbe Wert genommen wie für die Waagerechte. Beides zusammen machte einen Wisch um ein Vielfaches zu groß: der Grundriss sprang ans Ende seines Spielraums, statt dem Finger zu folgen, und ließ sich nur zwischen zwei Ansichten hin- und herschieben.
- Was dasselbe sagt, steht in einem Kasten. Unter „Was nicht zusammenpasst" standen drei Meldungen untereinander, alle mit derselben Überschrift „für Katzen giftig", nur weil die Begründungen verschieden lauteten. Gruppiert wird jetzt nach Tier und Stufe; die Begründungen stehen zusammen hinter dem Aufklappen, jede mit den Pflanzen, die sie betrifft. „Stark giftig" und „giftig" bleiben getrennt — das sind zwei verschiedene Aussagen.

---

## 3.8.1 — 5. September 2026
**Wieder im richtigen Verhältnis**

### Besser
- Nach dem Verlassen des Vollbilds stand der Grundriss klein in einem viel zu hohen Kasten. Der Ausschnitt der Zeichnung trägt das Verhältnis der Fläche, auf der sie liegt — beim Verlassen wurde gezeichnet, während die Fläche noch die Größe des ganzen Bildschirms hatte, und danach maß niemand mehr nach. Jetzt wird gemessen, wenn die Größe steht. Dasselbe gilt fürs Drehen des Geräts: auch da behielt das Bild bisher das Verhältnis von vorher.

---

## 3.8.0 — 5. September 2026
**Weniger auf einmal**

### Neu
- Die Schreibtischlampe steht im Fach „Licht": 20 × 20 cm, 45 cm hoch, gerichtet wie der Klemmstrahler.
- Ein zweiter Schalter im Grundriss blendet die Pflanzenmarken aus. Beim Lichtstellen standen sie im Weg — man sah die Möbel nicht mehr, auf die die Lampe soll. Er liegt unter dem Lampenschalter im Bild und gilt damit in jedem Werkzeug, in der Ansicht und im Vollbild. Ausgeblendet heißt ausgeblendet: die Pflanzen bleiben, wo sie sind.

### Besser
- Die Möbelwahl klappt auf. Beim Öffnen ist jedes Fach zu, und aufgeklappt ist immer nur eins; offen bleibt, was du aufklappst, bis du ein anderes Fach öffnest. Dreißig Knöpfe am Stück waren ein langer Weg zu allem, was darunter steht.
- Lampen werden über den Möbeln gezeichnet, auf denen sie stehen. Nach der Höhe sortiert lag eine Schreibtischlampe mit 45 cm unter dem Schreibtisch mit 75 — unsichtbar, und nicht anzutippen, weil der Tisch den Finger fing. Für alles andere gilt weiter: wer höher steht, liegt oben.

---

## 3.7.2 — 5. September 2026
**Drei, die im Weg standen**

### Besser
- Im Vollbild lässt sich wieder jedes Möbelstück bearbeiten und löschen. Das Formular stand außerhalb der Bühne, die im Vollbild fest über dem ganzen Bild liegt — die Regel für den Vollbildstand gab es, sie konnte nur nie greifen. Jetzt liegt es darin, und im normalen Stand steht es dadurch direkt unter der Zeichnung statt ganz unten hinter allen Werkzeugleisten.
- Über dem Grundriss kann man wieder scrollen. Bisher nahm die Zeichnung jede Wischbewegung für sich; wer an ihr vorbei wollte, musste daneben ansetzen oder in mehreren Zügen stückeln. Möbel und Marken behalten den Finger an ihrem eigenen Element, im Kachelmodus und im Vollbild bleibt es wie es war.
- Karnivoren werden wieder täglich angesehen. Anstau und Winterruhe sind zwei Zustände und keine zwei Enden einer Kurve — dazwischen zu mitteln ergab im September sechs Tage für eine Pflanze, deren Wasserstand täglich zu prüfen ist. Umgeschaltet wird über den Zustand „Winterruhe der Karnivore" auf der Pflanzenkarte, nicht über den Kalender: ob eine Pflanze kühl genug steht, weiß der Mensch und nicht die App. In der Ruhe gilt der Winterwert der Klasse, und der Faktor des Zustands zählt dort nicht ein zweites Mal.

### Gut zu wissen
- Ein Abstand von einem Tag heißt jetzt überall „täglich" statt „alle 1 Tage".

---

## 3.7.1 — 5. September 2026
**Die letzte Reihe**

### Besser
- Im Vollbild lag die letzte Reihe der Möbelwahl unter der Leiste am unteren Rand. Solange die Wahl mit „Bauliches" endete, fiel es nicht auf; mit dem neuen Fach „Licht" waren Klemmstrahler und Pflanzenpanel nicht mehr zu erreichen, auch nicht durch Schieben — die Leiste deckt zu, sie schneidet nicht ab. Die Wahl hält sich den Platz jetzt frei und misst dafür, wie hoch die Leiste gerade wirklich ist: auf- und zugeklappt ist sie verschieden hoch.

---

## 3.7.0 — 5. September 2026
**Wo die Lampe hinleuchtet**

### Neu
- Lampen im Grundriss. In der Möbelwahl steht ein neues Fach „Licht" mit Deckenlampe, Stehlampe, Klemmstrahler und Pflanzenpanel. Eingetragen, gezogen, gedreht und gelöscht werden sie wie jedes andere Möbelstück.
- Jede Lampe zeigt, wohin sie leuchtet: Decken- und Stehlampe rundum, Strahler und Panel in die Richtung, in die sie gedreht sind. Wie weit der Kegel reicht, stellt ein Regler im Lampenfenster ein.
- Ein Lichtschalter in der Ecke des Grundrisses macht alle Kegel auf einmal an und aus. Er liegt im Bild und gilt damit in jedem Werkzeug, in der Ansicht und im Vollbild. Wo keine Lampe steht, gibt es ihn nicht.
- Jede Lampe hat zusätzlich ihren eigenen Schalter im Lampenfenster. Ausgeschaltet bleibt sie sichtbar, nur ihr Kegel verschwindet.

### Besser
- Der Kegel hört an der Wand auf. Licht fällt nicht durch Mauern, und eine Zeichnung, die über den Raum hinausläuft, behauptet etwas, was dort nicht ist.

### Gut zu wissen
- Die Lampe ist eine Zeichnung und sonst nichts. Sonnenstunden, Grundhelligkeit, Warnungen und Gießabstände rechnen weiter allein mit dem Tageslicht — was die Lampe beiträgt, steht in keiner Zahl. Sie nimmt auch keiner Pflanze Sonne weg und ist kein Stellplatz: unter der Deckenlampe steht eine Pflanze auf dem Boden, nicht auf 2,40 m.

---

## 3.6.0 — 4. September 2026
**Ein Jahr ohne Sprünge**

### Besser
- Gießabstände folgen einem weichen Jahresverlauf statt einem Schalter. Bis eben sprang am 30. September jedes Intervall auf den Winterwert — bei „alle 8 bis 12 Tage" über Nacht um vier Tage. Pflanzen folgen dem Licht, und das nimmt allmählich ab.
- Es gab drei verschiedene Jahresgrenzen: Sommer lief April bis September, die Saisonanpassung griff November bis Februar, die Düngepause Oktober bis Februar. Im Oktober galt schon der Winterabstand, aber noch keine Anpassung — gedüngt werden durfte trotzdem nicht mehr. Jetzt gilt überall dieselbe Kurve, mit Tiefpunkt am 21. Dezember und Höhepunkt am 21. Juni.
- Die Saisonanpassung aus dem Gießcenter wächst mit dem Winter herein, statt an einem Stichtag ganz einzusetzen.
- Die Düngepause hängt an derselben Kurve und läuft damit etwa von Mitte Oktober bis Anfang März.

---

## 3.5.0 — 4. September 2026
**Der Raum bleibt im Blick**

### Besser
- Im Editor steht der Grundriss direkt unter den Reitern und bleibt beim Scrollen oben stehen. Vorher lagen Hinweis, Werkzeugleiste, Lichtfenster und Infotext davor — wer den Raum auf dem Kompass ausrichten wollte, war zwei Bildschirme von dem Raum entfernt, den er ausrichtete.
- Die Bedienhinweise klappen zu. Sie standen dauerhaft als Absatz zwischen Reitern und Werkzeug und nahmen mehr Höhe ein als die Leiste, die sie erklärten.
- Warnungen zu giftigen Pflanzen stehen einmal je Grund statt einmal je Pflanze. Sechs Aronstabgewächse ergaben sechsmal denselben Absatz über Calciumoxalat, wortgleich. Jetzt: ein Kasten, alle Namen, der Grund einmal und hinter einem Aufklappen.
- Der Kasten „Bald wird es kalt" zeigt nur noch Pflanzen aus dem Raum, den man ansieht. Im Wohnzimmer standen bisher die Balkonpflanzen.

---

## 3.4.5 — 4. September 2026
**Sieben im Kreis, sieben in der Liste**

### Behoben
- Die ausgefahrene Namensliste eines Bündels bleibt im Bild. Stand das Bündel oben in der Ecke, lief sie über den oberen Rand hinaus und wurde dort abgeschnitten: im Kreis stand sieben, sichtbar waren sechs. Sie weicht jetzt in alle vier Richtungen aus.

### Besser
- Auch die Leiste im Vollbild klappt zu. Im Kopf steht, was gerade zu sehen ist — der Grundriss bekommt den unteren Rand zurück.

---

## 3.4.4 — 4. September 2026
**Wer höher steht, liegt oben**

### Besser
- Möbel werden von niedrig nach hoch gezeichnet. Ein Wandbrett auf 1,80 m lag bisher unter einem Sideboard auf 50 cm, wenn es früher eingetragen war — beim Ansehen wie beim Antippen. Die Reihenfolge in der Möbelliste bleibt davon unberührt.
- Die Leiste mit Lichtwahl und Monatsregler klappt zu. Im Kopf steht, was gerade zu sehen ist, etwa „Sonnenstunden · September" — die Zeichnung bleibt deutbar, ohne dass die Regler den Platz zwischen ihr und dem Text belegen.
- Die Ansicht erklärt sich selbst, statt den Hinweis des zuletzt gewählten Werkzeugs zu zeigen. Dort stand „Ziehen verschiebt, langes Tippen löscht" an einer Stelle, an der sich nichts verschieben und nichts löschen lässt.
- Der Bedienhinweis gehört zur aufgeklappten Leiste: wer sie zumacht, will die Zeichnung sehen und nicht die Anleitung.

---

## 3.4.3 — 4. September 2026
**Zusammenfassen statt wegschieben**

### Besser
- Stehen mehrere Pflanzen an derselben Stelle, zeigt die Ansicht einen Kreis mit ihrer Anzahl — genau dort, wo sie wirklich stehen. Angetippt fährt er die Namen aus, und jeder Name öffnet seine Karte.
- Bis eben wurden solche Marken auseinandergeschoben. Das kannte die Wand nicht und setzte Pflanzen neben den Raum, an Orte, an denen keine steht. Im Editor bleibt weiter jede Marke einzeln greifbar — dort muss man sie ja ziehen können.
- Möbelnamen laufen nicht mehr über ihre Nachbarn. Jedes Möbel trägt so viel Text, wie es breit ist; ein schmales Wandbrett bekommt einen gekürzten Namen, ein sehr schmales gar keinen. Die Höhe in Zentimetern fällt zuerst weg — sie steht auch in der Karte.

---

## 3.4.2 — 4. September 2026
**Unter dem Finger, nicht untereinander**

### Besser
- Eine Pflanze folgt dem Finger, statt beim ersten Millimeter unter ihn zu springen. Der Punkt, an dem du sie anfasst, bleibt der Punkt, an dem du sie hältst — auch wenn du sie am Rand erwischt hast.
- Wo mehrere Pflanzen dicht beieinanderstehen, werden die Namen weggelassen. Die Kreise bleiben, und die ausgewählte Pflanze behält ihren Namen.
- In der Ansicht rücken Marken, die aufeinanderliegen, auseinander — auch die, die auf keinem Möbel stehen. Im Editor bleibt jede da, wo du sie hingezogen hast.

---

## 3.4.1 — 4. September 2026
**Drehen, schieben, aufnehmen**

### Neu
- Möbel lassen sich drehen. Vier Lagen, ein Knopf im Möbelfenster. Breite und Tiefe tauschen dabei mit, damit Schatten und Stellfläche zum Bild passen — ein quer gestelltes Sofa steht auch für die Rechnung quer.
- Beim Anhängen eines Fotos steht die Kamera direkt daneben. Bisher führte jeder Weg über die Bilderauswahl des Telefons.

### Besser
- Im Vollbild lässt sich der Grundriss über die ganze Strecke schieben, nicht mehr nur zwischen zwei Punkten. Beim Zoomen bleibt er außerdem mittig, statt mit jeder Stufe weiter zur Seite zu wandern.

### Behoben
- Die Maße einer Wand oder eines Fensters öffneten sich hinter der Seite: die Tastatur ging auf, im Nichts wurde Text markiert, und die App schien zu hängen. Fenster liegen jetzt vor allem anderen.

---

## 3.4.0 — 3. September 2026
**Was im Raum steht**

### Neu
- Der Katalog ist gewachsen und in Gruppen geordnet: Sitzen, Ablegen, Für Pflanzen, Garten, Bauliches.
- Drinnen neu: Ecksofa, Sessel, Bett, Esstisch mit Stühlen, Schreibtisch, TV-Sideboard, Küchenzeile.
- Draußen neu: Baum, Strauch, Hecke, Zaun, Pergola, Hochbeet, Mauer, Säule.
- Zaun, Hecke, Mauer, Baum, Pergola, Schrank und Säule sind keine Stellplätze, sondern Hindernisse. Sie tragen nichts und nehmen Licht weg — über ihre ganze Höhe, nicht nur mit einem Brett. Eine Hecke vor dem Beet steht damit auch in der Rechnung.

### Besser
- Im Vollbild nimmt der Plan die ganze Fläche ein. Bisher hatte der Ausschnitt immer das Seitenverhältnis des Raums: ein hoher Raum blieb quer gehalten in der Höhe gefangen und ließ links und rechts alles leer, und Zoomen half nicht.

### Behoben
- Der zweite Tipp auf eine Wand schien nichts zu tun und sperrte danach die Bedienung. Das Maßblatt ging auf, lag aber hinter der Vollbildfläche.
- Beim ersten Öffnen der Sammlung lagen die Kacheln übereinander, bis man neu lud. Das Kachelgitter wurde vermessen, bevor es eine Breite hatte.

---

## 3.3.1 — 3. September 2026
**Weniger warten, weniger suchen**

### Neu
- Auch eine Wand lässt sich bemaßen. Zweimal auf ein Wandstück tippen öffnet die Breite — vorher ging das nur bei Fenstern und Türen.
- Der Verlauf einer Pflanze geht direkt aus ihrer Karte auf, ohne Umweg über den Stammbaum. Darüber steht, von wem sie abstammt; ein Tipp darauf führt weiter zur Mutterpflanze.

### Besser
- Im Pflanzendoktor stehen die Fotos ganz oben und in groß. Sie sind die eigentliche Arbeit, nicht ein Anhängsel unter dem Fragefeld.
- Der Auszug aus der Galerie steht offen, wenn es dort etwas zu holen gibt.
- Aus „Weiter“ wird auf der Fragestufe der Knopf „Fragen“. Die Antwort führt selbst weiter zur Einschätzung. Ohne ein einziges Merkmal bleibt er grau, statt auf eine leere Seite zu springen.
- Ein Foto in die Galerie zu legen gehört jetzt zur Einschätzung statt mitten in die Anfrage.

### Behoben
- Eine Anfrage an Google hatte keine Zeitgrenze: antwortete das Modell langsam, statt „überlastet“ zu melden, wartete die App unbegrenzt. Jetzt gilt eine Frist von dreißig Sekunden mit Bildern, fünfzehn ohne — danach geht es auf dem nächsten Modell weiter. Nachgefasst wird nur noch einmal und nur beim ersten Modell.

---

## 3.3.0 — 3. September 2026
**Der Raum wächst mit**

### Neu
- Unter „Fläche“ wird gewischt statt getippt. Was beim Aufsetzen des Fingers passiert — Boden anlegen oder wegnehmen — gilt für den ganzen Zug.
- Der Raum wächst in jede Richtung mit. Außen herum liegt ein blasser Rand; wer dort weitermalt, baut an, auch nach links und oben. Wände, Fenster, Möbel und Stellplätze wandern mit.
- Die Maße einer Wand stehen in einem eigenen Blatt statt in einem Systemfenster.
- Neu in diesem Blatt: was vor der Öffnung steht. Balkon, Dachüberstand, Markise, Haus gegenüber — Tiefe und Höhe eintragen, und die Sonnenrechnung nimmt es mit. Die flache Wintersonne hält so ein Balkon ab, die hohe Mittagssonne kommt darüber hinweg.
- Im Vollbild gibt es ein Werkzeug „Raum“: Name, Drehung auf dem Kompass, offener Himmel und Deckenhöhe.

### Besser
- Die Raumgröße wird nur noch für den ersten Wurf eingetragen. Alles danach wird gemalt, ohne dass die Einrichtung geleert wird.

### Behoben
- Die Grundhelligkeit war falsch skaliert: jeder Punkt in jedem Raum mit auch nur einem Fenster galt als „sehr hell“. Der Grundriss war einfarbig eingefärbt, und die Warnung „steht zu dunkel“ konnte nie auslösen. Der Maßstab ist an vier Fällen neu geeicht.

---

## 3.2.9 — 3. September 2026
**Türen, hinter denen kein Himmel ist**

### Neu
- Zwei neue Kantenarten: „Tür nach innen“ und „Durchgang nach innen“. Damit lässt sich im Plan festhalten, wo eine Öffnung nicht ins Freie führt, sondern in den nächsten Raum.
- Durch eine Innenkante fällt keine Sonne mehr. Grundhelligkeit kommt weiter an, aber nur zu einem Viertel — das Licht des Nachbarraums, aus zweiter Hand.

### Besser
- Bisher rechnete eine Zimmertür wie ein Fenster: der Flur schien mittags voll herein. Wer seine Türen umstellt, bekommt für Räume mit Durchgang deutlich ehrlichere Zahlen.

### Behoben
- Die Ansicht „Von vorne ansehen“ ist wieder draußen. Die beiden Schnitte zeigten nicht, was sie zeigen sollten. Die Rechnung dahinter bleibt bestehen: Böden verschatten einander weiterhin, und jeder Boden bekommt sein eigenes Licht.

---

## 3.2.8 — 3. September 2026
**Regale haben Böden**

### Neu
- Ein Möbel kann mehrere Böden haben. Im Möbelformular steht dafür „Böden“; ein Regal bringt vier mit, ein Kräuterturm drei. Die Höhen verteilen sich zunächst gleichmäßig und lassen sich danach einzeln zurechtziehen.
- „Von vorne ansehen“ zeigt das Möbel in zwei Schnitten: von vorne über die Breite und im Querschnitt von der Seite. Die Front färbt jedes Fach nach seinem Licht ein, der Querschnitt zeigt, wie weit das Licht nach hinten reicht und wo ein Boden es abschneidet.
- Pflanzen lassen sich einem Boden zuordnen — erst die Pflanze antippen, dann den Boden. Aus der Raumansicht führt ein Tipp auf das Möbel in dieselbe Ansicht, dort ohne Griffe.
- Unter den Bildern steht für jeden Boden, wie viele Sonnenstunden ankommen und wie weit Helligkeit zwischen der dunkelsten und der hellsten Ecke auseinanderliegt.

### Besser
- Das Licht wird für jeden Boden einzeln gerechnet: ein Boden verschattet den darunter, und gemessen wird über die ganze Fläche statt an einem einzelnen Punkt in der Mitte.

### Behoben
- Der Sonnenspeicher kannte keine Möbel und gab nach dem Verschieben eines Möbels weiter die alten Werte aus.

---

## 3.2.7 — 3. September 2026
**Ein Knopf, eine Stelle**

### Besser
- Jeder Assistent endet an derselben Stelle: Auf der letzten Stufe wird aus „Weiter“ die Abschlussaktion — „Pflanze anlegen“, „Umtopfen eintragen“, „Ableger anlegen“. Vorher lag der Abschluss mal unten in der Leiste, mal mitten im Text der letzten Stufe.
- Was beim Abschluss herauskommt, bleibt lesbar: die Bestätigung nach dem Umtopfen, die Liste der neuen Ableger nach dem Vermehren. Danach heißt der Knopf „Fertig“ und schließt das Werkzeug.
- Der Substratrechner hat auf der Ergebnisstufe wieder einen Knopf, statt nur „Zurück“.

### Behoben
- Die Meldung „Eingetragen.“ nach dem Umtopfen bekam niemand zu sehen — der Ablauf sprang vorher auf Stufe 1 zurück.

---

## 3.2.6 — 2. September 2026
**Die Raumansicht ist zurück**

### Neu
- Raumkarten haben zwei Knöpfe: Ansehen und Bearbeiten. Die Ansicht zeigt den gezeichneten Raum, ohne dass sich etwas verschieben lässt — ein Tipp auf eine Pflanze öffnet ihre Karte.
- Lichtschieber in der Ansicht: Monat, Uhrzeit, und die Wahl zwischen Sonnenstunden, Moment und Grundhelligkeit. Darunter die Konflikte des Raums.

### Besser
- Pflanzen auf demselben Möbel stehen in der Ansicht ausgerichtet nebeneinander statt übereinander. Im Editor bleibt jeder an seinem gezogenen Ort.

---

## 3.2.5 — 2. September 2026
**Aufgeräumte Diagnose, neue Kopf- und Fußleiste**

### Neu
- „Diagnose abschließen“ unten auf der letzten Stufe beendet den Durchgang und setzt ihn zurück. Nur dieser Knopf tut das — wer das Fenster verlässt, findet seine Eingaben wieder.
- Kopfleiste in allen Fenstern: Pfeil links, Titel mittig (kleiner gesetzt, darf umbrechen), rundes i rechts.

### Besser
- Die Einschätzung steht oben, der Kartenabgleich darunter im Aufklapper mit Zähler.
- Der Unsicherheitshinweis ist eine Zeile mit Kreuz statt acht Zeilen Fließtext.
- „Topf und Platz“ wiederholt die Empfehlung nicht mehr, die schon als Maßnahme dasteht.
- Wasserkultur: ein fehlender Wasserablauf gilt dort nicht als Mangel.
- Die Fußleiste mit Zurück und Weiter klebt am unteren Rand des Fensters.

---

## 3.2.4 — 2. September 2026
**Der Doktor blättert, die Mischungen liegen nebeneinander**

### Neu
- Feld für die eigene Frage im Pflanzendoktor. Sie steht im Prompt ganz oben und wird als Erstes beantwortet.
- Die Einschätzung nennt die Antwort auf deine Frage und die genaue Stelle am Blatt.

### Besser
- Der Pflanzendoktor blättert Stufe für Stufe wie die anderen vier Assistenten, statt sie zu stapeln.
- Der Doktor-Prompt ist ein Diagnoseauftrag, kein Bestimmungsauftrag mehr.
- Umtopfen: Zutatenauswahl und Rechnung sind getrennte Stufen, damit sieben statt sechs.
- Die machbare und die optimale Mischung liegen nebeneinander zum Wischen, statt untereinander zum Scrollen.

---

## 3.2.3 — 2. September 2026
**Fünf Fehler, die beim Testen auffielen**

### Behoben
- Fotos lassen sich auch dann hinzufügen, wenn schon eines da ist. Das Plusfeld ist jetzt ein Knopf mit einem einzigen Dateieingang statt eines Labels mit verstecktem Feld darin.
- Alle sechs Werkzeugkacheln sind gleich hoch. Die erste war 6 px flacher, weil die Regel für die erste Sektion einer Ansicht ihr einen Außenrand gab.
- Der Substratrechner zeigt die Pflanzenbilder sofort. Er wurde einmal beim Start aufgebaut, da sind die Fotos noch nicht gelesen.
- Der Stammbaum zählt richtig. Eine Linie ohne Mutterpflanze zählte ihre Mitglieder doppelt — zwei Pflanzen standen als vier Ableger da. Und sie heißen jetzt Pflanzen, nicht Ableger.
- Eine abgeschnittene KI-Antwort wird gemeldet, statt halb eingelesen zu werden. Die zu knappe Obergrenze für die Antwortlänge ist weg.

---

## 3.2.2 — 2. September 2026
**Zwei hartnäckige Fehler**

### Behoben
- Fotos aus der Pflanzenkarte hinzufügen und Bilder vergrößern gehen wieder. Der Handler wurde beim Zeichnen der Sammlung gesetzt, das Kartenfenster entsteht aber später — jetzt fängt die App das Ereignis am Dokument ab.
- Die Werkzeugkachel oben rechts sitzt gerade. Das Aussehen der Kachel gehört jetzt zum Abschnitt statt zum Knopf darin.

---

## 3.2.1 — 2. September 2026
**Feucht gemeldet ist nicht versäumt**

### Behoben
- „Noch feucht“ im Gießmodus ließ die Pflanze weiterhin als überfällig gelten, und die Gießtreue zählte sie als Versäumnis. Solange die Meldung gilt, steht jetzt „als feucht gemeldet“ auf der Karte, samt Tag zum Wiederansehen — und die Treue bleibt unberührt.
- Läuft die Frist ohne neue Meldung ab, ist sie wieder überfällig.

---

## 3.2.0 — 1. September 2026
**Alles Schritt für Schritt, Filter mit Verstand**

### Neu
- Substratrechner in vier Stufen: Pflanze, Topf, Vorrat, Mischung. Topfform über Knöpfe mit Zeichnung statt Karussell.
- Umtopfen hat eine eigene Substrat-Stufe; Pflanze, Topfgröße und Form kommen von oben.
- Vermehren als Assistent mit Kachelgitter, kompakten Wegkacheln und bis zu zehn Ablegern, jeder mit Namen und Bild.
- Filter in einem eigenen Fenster: sortieren nach Fälligkeit, Name, Zugang oder letztem Gießen; filtern nach neun Zuständen.
- Gruppieren nach Gattung, Familie, Typ, Zustand, Fälligkeit und Abstammung.
- Aktive Filter als Marken über der Sammlung, zum Wegtippen.
- Notizen getrennt: eigene Notiz oben, Befunde als datierte Liste darunter.

### Besser
- Alle Assistenten benutzen dieselben Bausteine.
- Auf der Karte steht der Verlauf vor den Eintrageknöpfen.
- Der rote Warnkasten wiederholt sich nicht mehr, wenn der eigene Hinweis dieselbe Regel abdeckt.

### Behoben
- Fotos hinzufügen und Bilder vergrößern gingen in der Kartenansicht gar nicht.
- Ein Befund konnte sich über den Rohtext-Weg in den Notizen verdoppeln.
- Die Werkzeugkachel oben rechts saß zu hoch.

---

## 3.1.0 — 1. September 2026
**Auswahl mit Bildern, Wasserkultur, weniger Fehlversuche**

### Neu
- Pflanzenwahl im Doktor und beim Umtopfen als Gitter mit Bildkacheln: zwei Spalten, Suchfeld darüber, Name und botanischer Name auf der Kachel. Das Auswahlfeld beim Umtopfen und die enge Liste im Doktor sind weg.
- Beim Anlegen kommt zuerst die Frage, wie die Pflanze steht: in Erde, im Wasserglas oder in Blähton. Wasserkultur heißt Wasser wechseln alle 7 bis 10 Tage, Hydrokultur Wasserstand halten alle 10 bis 16 Tage. Beides war intern längst vorgesehen, war beim Anlegen aber nicht erreichbar.
- Die KI soll die Kulturform am Bild erkennen und meldet sie zurück.
- Bei „überlastet“ fragt die App nach 2 und nach 6 Sekunden noch einmal nach und weicht danach auf das nächstältere Modell aus — nie auf eine Lite-Variante, nie mehr als eine Generation zurück, höchstens zwei Schritte.
- Ein überlastetes Modell wird zehn Minuten lang übersprungen. Der Wartezustand sagt, was gerade passiert.

### Behoben
- Bilder aus der KI-Anfrage liegen anschließend in der Fotoauswahl und lassen sich dort herausnehmen.
- Ein unlesbares Bild hielt das Anlegen-Fenster offen und ließ die alte Auswahl beim nächsten Öffnen stehen. Das Fenster schließt jetzt, sobald die Pflanze gespeichert ist; nach zwanzig Sekunden gilt ein Bild als unlesbar.
- Lange botanische Namen liefen in der Auswahlliste ineinander.
- Ein abgelehnter Schlüssel (400) wird nicht mehr wiederholt.
- Hinweis in den Einstellungen, dass das neueste Modell meist auch das vollste ist.

---

## 3.0.1 — 1. September 2026
**Anlegen Schritt für Schritt**

### Neu
- Pflanzen anlegen läuft in einem eigenen Fenster mit fünf Stufen: woher die Angaben kommen, welche Art, wer sie ist, wo sie steht, was noch dazu soll. Das lange Formblatt am Fuß der Sammlung ist weg.
- Dritter Weg zum Anfangen: „Von Hand“, wenn weder Bibliothek noch KI passen.
- Zustand, Gießklasse, Licht und Giftigkeit über Knöpfe statt über Auswahlfelder.
- Kommt die Art aus der Bibliothek, zeigt die Pflegestufe nur eine Zusammenfassung mit Ändern-Knopf.
- Fotos als Miniaturenreihe mit Vorschau; einzelne Bilder lassen sich wieder wegnehmen.
- Zusammenfassung vor dem Anlegen: Name, Art, Zustand, Standort, Pflege, Bilderzahl.
- Pflanzendoktor: durchsuchbare Liste mit Bildern statt Auswahlfeld, dieselbe Ansicht wie im Stammbaum.

### Besser
- Der Direktweg zur KI hängt nicht mehr an der Dienstwahl, sondern allein am hinterlegten Schlüssel. Der Kopierweg rutscht darunter in eine Klappe.
- Ohne Schlüssel führt der Hauptknopf zur Einrichtung statt einen fremden Dienst zu öffnen.
- Die Wahl von ChatGPT, Claude oder Perplexity sitzt jetzt im Kopierweg.
- Bei Bibliotheksarten nennt die Zusammenfassung die Giftigkeit im Klartext.

---

## 3.0.0 — 1. September 2026
**Die App fragt selbst**

### Neu
- Pflanzendoktor und Anlegen können Gemini direkt fragen. Bild wählen, „Fragen“ antippen — die Antwort kommt von selbst in die Felder. Kein Kopieren, kein Wechseln in eine andere App, kein Zurückkopieren.
- Dafür trägst du unter Mehr › Einstellungen › KI-Dienst deinen eigenen Google-Schlüssel ein. Er ist in einer Minute geholt und für das kostenlose Kontingent ohne Kreditkarte zu haben. Was Google damit darf und was nicht, steht auf derselben Seite.
- Bis zu fünf Bilder gehen mit. Im Doktor lassen sie sich neu aufnehmen oder aus der Galerie der Pflanze nehmen.
- Das Modell wählt die App selbst: sie holt die Liste bei Google und nimmt das neueste stabile. Ein anderes lässt sich jederzeit wählen — im Doktor, beim Anlegen und in den Einstellungen. Das Empfohlene trägt ein Häkchen.
- Fehler sprechen Klartext: Kontingent erschöpft, Schlüssel abgelehnt, Google überlastet, keine Verbindung.

### Besser
- Ist der Direktweg aktiv, klappt der Kopierweg zusammen. Er bleibt vollständig erhalten — der Schlüssel ist eine Abkürzung, keine Voraussetzung.
- Der Schlüssel liegt in einem eigenen Fach auf dem Gerät, geht nicht in die Sicherungsdatei und wird nur maskiert angezeigt.
- Ein Schlüssel von Anthropic oder OpenAI wird erkannt und benannt. Beide folgen später; diese Fassung kann nur Gemini.

---

## 2.10.3 — 30. August 2026
**Grundriss repariert**

### Behoben
- Fenster und Türen ließen sich nicht breiter als 50 cm eintragen — jede Eingabe darüber wurde stillschweigend auf eine Kachel gekürzt. Jetzt gilt, was du einträgst: bei 130 cm rücken die übrigen Abschnitte derselben Wand zusammen, und die Wand bleibt so lang, wie der Raum sie vorgibt. Gezeichnet wird weiter im 50er-Raster.
- Der Planer sprang beim Öffnen sofort in den zuletzt bearbeiteten Raum. Er beginnt jetzt immer bei der Raumliste.
- Im Vollbild kam man nach dem Hineinzoomen nicht mehr ganz heraus. Die Untergrenze wird jetzt aus der Fläche gerechnet, und ⥂ zeigt wieder den ganzen Raum.
- Aus der Möbelbearbeitung kam man im Vollbild nicht mehr heraus — der Schließen-Knopf stand ganz unten im Formular. Jetzt steht einer oben in der Ecke, und Escape schließt ebenfalls.
- Nach dem Setzen einer Pflanze im Vollbild blieb sie in der Seitenleiste stehen, als hätte sie noch keinen Platz.
- Im Vollbild ließen sich keine Pflanzen in den Raum setzen — die seitliche Leiste kannte nur Möbel und Wände. Jetzt steht dort auch die Liste der Pflanzen ohne Platz.

### Besser
- Beim Setzen einer Pflanze steht ein kleines Foto neben dem Namen.

---

## 2.10.1 — 30. August 2026
**Der Stammbaum als Baum**

### Neu
- Der Stammbaum beginnt mit einer Liste aller Linien, durchsuchbar, mit Foto und Angabe der Generationen. Ein Antippen zeigt den Baum dieser einen Linie.
- Der Baum zeichnet echte Ebenen: Ausgangspflanze oben, Ableger darunter, deren Ableger wieder darunter — verbunden durch Linien. Die Lage wird gerechnet, es passt sich also an, wenn die Sammlung wächst.
- Eine Pflanze im Baum antippen öffnet ein Blatt mit ihrem Verlauf: Vermehrungsschritte und Ereignisse in einer Zeitleiste, dazu der Weg in ihre Karte.

### Besser
- Vorher war der Stammbaum eine flache Liste — Mutterpflanze, darunter die Kinder als Zeilen. Ab der zweiten Generation stand ein Enkel gleichberechtigt neben einem Kind, und die Abstammung war nicht mehr abzulesen.

---

## 2.10.0 — 30. August 2026
**Düngen**

### Neu
- Die App weiß jetzt, wann eine Pflanze Dünger braucht. Grundlage ist die Bedarfsstufe aus der Artentabelle: Starkzehrer alle sieben Tage, normal alle drei Wochen, sparsam alle drei Monate. Die Düngerart aus dem Gießcenter streckt das — Stäbchen halten doppelt so lange, Langzeitdünger ein Vielfaches.
- Auf der Pflanzenkarte steht unter Pflege, wann zuletzt gedüngt wurde und wann es wieder dran ist.
- Ist beim Gießen eine Pflanze auch zum Düngen fällig, erscheint im Gießmodus ein Haken „Mit Dünger gießen“. Ein Antippen trägt beides ein. Bei Stäbchen und Langzeitdünger bleibt der Haken weg.
- Auf Heute steht eine Zeile, wie viele Pflanzen dran sind. Sie führt in die Sammlung, gefiltert auf genau diese.
- Der Umtopf-Assistent fragt, ob Langzeitdünger untergemischt wurde. Dann ist ein halbes Jahr Ruhe.

### Besser
- Vier Gründe halten das Düngen an, und jeder nennt sich beim Namen: Arten, die nie gedüngt werden, die Winterpause, frisch umgetopfte Pflanzen und alles, was gerade nicht gesund ist.
- Es wird nichts nachgeholt. Wer drei Monate nicht gedüngt hat, düngt jetzt einmal, nicht viermal.

---

## 2.9.32 — 30. August 2026
**Noch feucht heißt länger Ruhe**

### Besser
- „Noch feucht“ galt bisher nur bis Mitternacht — am nächsten Tag stand dieselbe Pflanze wieder als überfällig auf der Liste. Substrat, das heute feucht ist, ist es morgen aber meistens auch. Die Rückmeldung setzt jetzt eine Frist: einen Tag bei Anstau- und Durstig-Pflanzen, zwei bei normalen, fünf beim Kakteenmodus.
- Der Knopf im Gießmodus sagt vorher, wie lange Ruhe ist. Auf der Pflanzenkarte steht dann „Noch feucht — wieder in zwei Tagen“ statt „überfällig“.
- Am Gießabstand ändert die Frist nichts. Der verschiebt sich weiterhin nur, wenn die Rückmeldung mehrfach kommt und du zustimmst.

---

## 2.9.31 — 30. August 2026
**Ruhe und eine Runde**

### Neu
- Eine kurze Runde durch die App: sieben Schritte, je ein Satz, zeigt wo was liegt. Läuft nach dem Willkommen oder auf Anforderung unter Mehr › App Tour.
- Wer die App schon nutzt, bekommt die Runde einmal angeboten. Weggetippt kommt das Angebot nie wieder.

### Besser
- Kein Kapitel startet mehr von allein. Früher ploppte auf jedem Reiter, beim ersten Öffnen jedes Werkzeugs und beim ersten Aufklappen einer Karte ungefragt eine Erklärung auf. Alle Kapitel bleiben unter Mehr › App Tour einzeln abrufbar, und dieselben Erklärungen stehen hinter dem i in jedem Bereich.
- Das Willkommen ist kürzer: die Liste der fünf Bereiche ist raus, weil die Runde sie gleich danach am echten Ort zeigt. Die beiden Fragen zu Haustieren und Grundriss bleiben.
- An jeder Stelle zum Wegtippen steht jetzt, wo die Runde wiederzufinden ist.
- Der Hintergrund in Botanisch ist ein Papierbild statt des gekachelten Blattmusters. Es gilt auf allen vier Reitern.
- Die Werkzeugkacheln sind alle gleich hoch, unabhängig von der Länge der Beschriftung.

### Behoben
- Alle Fenster — Willkommen, Tour, Gießmodus, Rundgang, Pflanzenkarte, Werkzeuge — standen mitten auf der Seite statt darüber, ließen sich nicht scrollen und blockierten die Reiter. Eine Regel für den neuen Hintergrund hatte allen elf Overlays ihre Verankerung genommen.
- Die Runde beendete sich selbst, sobald sie von Heute zur Sammlung wechseln wollte.
- Woher eine Pflanze stammt und was von ihr abstammt, lag im Reiter Verlauf noch einmal in einem zugeklappten Akkordeon. Der Block steht jetzt offen am Anfang des Reiters.
- Der Gießplan stand doppelt: als eigene Kachel in den Werkzeugen und im Gießcenter. Die Kachel ist weg, seine Heimat ist das Gießcenter.

---

## 2.9.27 — 30. August 2026
**Umtopfen und Bibliothek**

### Neu
- Umtopf-Assistent unter Werkzeuge. Fünf Schritte — Pflanze, Grund, neuer Topf, Stecklinge, Abschluss. Am Ende wird alles auf einmal eingetragen: neue Topfgröße, Verlaufseintrag, Zustand „frisch umgetopft“ samt vierwöchiger Düngesperre.
- Gehen beim Umtopfen Stecklinge ab, werden sie als eigene Pflanzen angelegt und im Stammbaum mit der Mutter verbunden — auf demselben Weg wie im Vermehren-Werkzeug.
- Findet der Doktor einen zu kleinen oder durchwurzelten Topf, merkt er die Pflanze vor. Sie steht dann im Assistenten in einer eigenen Gruppe ganz oben.
- Bibliothek unter Mehr › Pflege: alle Arten zum Nachschlagen, auch die, die du nicht besitzt. Dazu vier Rezepte für selbst angesetzten Dünger und acht Nachschlagetexte zu Wasser, Substrat und Nährstoffen.

### Besser
- In verschachtelten Fenstern führt der Knopf oben links eine Ebene zurück statt gleich aus dem Fenster heraus.
- Die Werkzeugkacheln sind alle gleich hoch, unabhängig von der Länge der Beschriftung. Höhe und Symbolgröße folgen der Fensterbreite.
- Ereignisse setzen den Zustand jetzt selbst. Der Code dafür stand doppelt am Ereignisknopf und im Rundgang.

---

## 2.9.26 — 30. August 2026
**Gießcenter**

### Neu
- Alles zum Gießen unter einem Dach: Mehr › Gießcenter führt zum Gießplan, zum Vertretungszettel und zu den drei Einstellungen, die für alle Pflanzen gelten.
- Wasser: welche Wasserart du nimmst und wie hart dein Leitungswasser ist. Die Härte bleibt leer, solange du sie nicht nachgeschlagen hast.
- Dünger: womit du düngst und ob von Oktober bis Februar Pause ist.
- Rhythmus: im Winter setzt die App größere Gießabstände an. Sanft, normal oder stark. Abschaltbar für Wintergarten und Pflanzenlampen.

### Besser
- Der Urlaubszettel heißt jetzt Vertretungszettel und liegt im Gießcenter statt einzeln unter Mehr.
- Der Gießplan ist aus dem Gießcenter heraus erreichbar und bleibt zugleich in den Werkzeugen.

---

## 2.9.25 — 30. August 2026
**Mehr, sortiert**

### Neu
- „Einstellungen“ bündelt, was die App als Ganzes betrifft: Ansicht, Kartendichte, die Heute-Zeilen, Haustiere und Rundgang. Die drei Punkte standen vorher einzeln in der Mehr-Liste.
- Kartendichte: Knapp lässt alle Abschnitte einer Pflanzenkarte zugeklappt starten, Ausführlich klappt alles auf, Normal folgt weiter dem, was du zuletzt offen hattest.
- Kennzahlen auf der Heute-Seite — Gesundheit, Gießtreue und Zuwachs im Monat. Standardmäßig aus.
- Die Wetterzeile auf Heute lässt sich abschalten. Mehr › Wetter zeigt die Vorhersage weiterhin.

### Besser
- Die Mehr-Seite ist in vier Gruppen geteilt: Sammlung, Pflege, App, Hilfe.
- Jeder Punkt trägt eine Nebenzeile mit seinem Stand — wie viele Aufgaben offen sind, wann zuletzt gesichert wurde, welcher Ort beim Wetter eingetragen ist.

---

## 2.9.24 — 30. August 2026
**Die Karte von vorn**

### Neu
- Die aufgeklappte Pflanzenkarte beginnt mit dem Profilbild in voller Breite, der Name liegt darauf. Darunter läuft ein Band mit allen Fotos dieser Pflanze — Profilbild wählen, löschen und hinzufügen funktionieren dort wie zuvor.
- Unter dem Bild steht in einer Zeile, wie es ums Gießen bestellt ist, daneben die Zeichenreihe mit Licht, Wasser, Tieren, Frost und Dünger.
- „Gießen“ ist ein breiter Knopf über die ganze Zeile. Doktor, Substrat, Vermehren und Bearbeiten stehen kleiner darunter.
- Vermehrungen stehen im Verlauf beider Pflanzen: bei der Mutter „Steckling abgenommen“, beim Ableger „Als Ableger entstanden“ — jeweils mit Sprung in die Karte der anderen. Bisher stand die Abstammung nur im Steckbrief des Ablegers, und bei der Mutter war nirgends zu sehen, dass ihr etwas abgenommen wurde.
- Über dem Zeitstrahl steht, woher eine Pflanze kommt und was von ihr abstammt, mit einem Weg in den Stammbaum.

### Besser
- Aus vier Reitern wurden drei: Pflege, Standort, Verlauf. Der Steckbrief der Art liegt jetzt in Pflege, die Notizen im Verlauf. Der Reiter „Allgemein“ entfällt — seine Inhalte standen ohnehin an drei Stellen verteilt.
- Die Fotos sind aus dem Akkordeon heraus: sie lagen zwei Ebenen tief, obwohl im Raster genau das Bild die Pflanze erkennbar macht.
- Offene Aufgaben stehen vor den Reitern statt darin versteckt.
- Die feste Knopfleiste unter dem Fenstertitel ist aufgelöst. Sie hätte das große Bild zerschnitten.

---

## 2.9.23 — 26. August 2026
**Raster repariert**

### Behoben
- In Botanisch liefen die Bilder in der Sammlung übereinander, sobald mehr als eine Gruppe zu sehen war — nur die erste Gruppe hatte ein sauberes Raster. Jetzt bekommt jede Gruppe ihre eigene Zeilenhöhe.

---

## 2.9.22 — 26. August 2026
**Nachgezogen**

### Besser
- Die Pflanzenkarten hoben sich vom neuen Salbeigrund nicht mehr ab — sie lagen auf demselben Ton wie der Hintergrund. Jetzt tragen sie dieselbe helle Fläche wie die Knöpfe.
- Bei den Werkzeugkacheln stand das Pfeilzeichen quer im Wort „Öffnen“.
- In Terrarium hatte die Sammlung wieder rechteckige Karten mit Rahmen. Jetzt leuchtet die Kristallform selbst in der Zustandsfarbe, ohne Kasten drumherum.

---

## 2.9.21 — 26. August 2026
**Alles hell**

### Neu
- Heute und Mehr bekommen ein Blattmuster als Hintergrund. In Terrarium liegt dort das dunkle Muster als Bild, mit einem Schleier darüber, damit die Schrift an jeder Stelle lesbar bleibt.
- In Terrarium leuchtet der Rand einer Pflanze grün, solange sie gesund ist — auch wenn sie heute Wasser braucht. Der Rand meldet den Zustand, das Wort daneben die nächste Aufgabe.

### Besser
- Botanisch hat keine dunklen Seiten mehr. Heute und Mehr standen auf Dunkelgrün und waren bei Sonnenlicht auf dem Balkon kaum noch zu lesen. Jetzt ist jede Seite in demselben hellen Salbeigrün, und die Schrift bleibt überall gleich.
- Gießknopf, Rundgang, Pflanzendoktor und Wetterleiste tragen dieselbe helle Karte — in ganz Botanisch, nicht nur auf Heute.

---

## 2.9.20 — 26. August 2026
**Farbe bekennen**

### Neu
- Der Punkt auf der Kachel hat jetzt sieben Töne statt zwei: leuchtendes Rot für Quarantäne, Schädlinge und Wurzelfäule, Bernstein für Durst und Hunger, Blauviolett für alles, wo man gerade nichts tun soll, Magenta für Blüte. Das Wort daneben bleibt.
- In Terrarium leuchtet der Rand jedes Tokens in der Farbe seines Zustands — so, wie es der Entwurf vorgesehen hatte.
- Der Kopf auf „Heute“ grüßt in der zweiten Zeile und sagt darunter, wie viele Pflanzen heute dran sind.

### Besser
- Die Zeichen für Licht, Wasser, Katzensicherheit, Frost und Dünger stehen wieder auf der Rasterkachel. Die Zeichenerklärung unter der Sammlung passte längst zu nichts mehr.
- In Terrarium bleibt der botanische Name unter dem Token stehen.
- Auf „Heute“ tragen Gießknopf, Rundgang, Pflanzendoktor und Wetterleiste dieselbe helle Fläche und dieselbe Schriftfarbe. Vorher standen dort drei verschiedene Knopfarten auf dem Grün.
- Das Wettersymbol darf Farbe tragen: Sonne golden, Regen blau, Schnee hell.
- Der Sicherungsstempel brach um, sobald Datum und Fassung zusammen länger wurden. Er ist kleiner geworden und steht nicht mehr an einer festen Ecke, sondern läuft rechtsbündig mit.
- Gießknopf und die beiden kleinen Knöpfe rücken auf „Heute“ weiter nach unten, dorthin, wo der Daumen liegt.

---

## 2.9.19 — 26. August 2026
**Die Kachel räumt auf**

### Besser
- Auf einer Rasterkachel stehen jetzt nur noch der Name und eine Zeile zum Stand — „Gießen: heute“, „Alles in Ordnung“ — mit farbigem Punkt davor. Kennung, botanischer Name, Standort und Feuchtebalken sind weg; sie stehen alle in der Karte selbst, und der Standort geht schon aus der Gruppierung hervor.
- Der Kartenname ist der Spitzname, wenn einer vergeben ist, sonst der botanische. Vorher standen beide aneinandergehängt in einer Zeile.

---

## 2.9.18 — 26. August 2026
**Das Raster versetzt**

### Besser
- Im Rasterblick sind die Kacheln endlich unterschiedlich hoch und stehen versetzt gegeneinander. Jede Pflanze hat schon seit 2.9.12 ein festes Format bekommen — eine ältere Regel hat es überschrieben und alle Bilder wieder quadratisch gemacht.

---

## 2.9.17 — 26. August 2026
**Kopf frei**

### Neu
- Der Sicherungsstempel nennt jetzt auch die Fassung: „Sicherung · gestern · aktuelle Fassung“. Stammt die Sicherung aus einer älteren Fassung, steht deren Nummer da — und der Stempel färbt sich, wie er es auch tut, wenn zu lange nicht gesichert wurde.

### Besser
- Der Seitenkopf trägt nur noch den Namen des Reiters, dafür groß. Der Zusatz darunter — „26 Pflanzen“, „Einstellungen“ — sagte nichts, was nicht eine Zeile weiter unten ohnehin stand.
- Der Sicherungsstempel sitzt klein in der oberen rechten Ecke statt als eigene Zeile über der Überschrift. Er führt jetzt direkt zur Sicherung statt nur nach „Mehr“.
- Die Wetterleiste auf „Heute“ hat dieselbe Schrift wie die Knöpfe darunter. Vorher war sie eine Spur größer und dunkler und sah aus wie von einer anderen Seite.

---

## 2.9.16 — 26. August 2026
**Wetter, ausgebaut**

### Neu
- Die Wetterleiste auf „Heute“ ist antippbar und führt in „Mehr › Wetter“.
- Dort steht jetzt der Tagesverlauf: jede volle Stunde bis Mitternacht mit Lage, Temperatur und Niederschlag.
- Dazu ein Ausblick über sieben Tage mit Tief, Hoch und Regenmenge.
- Geht es in den nächsten sieben Tagen unter null, sagt die App das — auf „Heute“ und im Ausblick, wo der Tag zusätzlich „Frost“ als Wort trägt.
- Die Leiste zeigt zusätzlich die Luftfeuchte und ist zweizeilig geworden: oben Ort, Temperatur und Lage, darunter die übrigen Werte.

### Besser
- Der Abruf holt alles in einer Anfrage. Er läuft weiterhin nur beim Start, nur mit eingetragenem Ort und nur, wenn der letzte Wert älter als eine Stunde ist. Übertragen werden weiterhin nur die Koordinaten.

---

## 2.9.15 — 26. August 2026
**Erst mal geradeziehen**

### Neu
- Die Wetterzeile ist eine richtige Leiste geworden: Rahmen, Zeichnung der Wetterlage und die Lage zusätzlich als Wort — klar, teils bewölkt, bedeckt, Regen oder Schnee.

### Besser
- „Heute“ lief waagerecht über den Rand hinaus, man musste herauszoomen. Der große Gießknopf stand in einer Spalte neben den beiden kleinen, statt über ihnen.
- Der Sicherungsstempel lag quer über der Überschrift und war auf dem Grün kaum zu lesen. Er steht jetzt als eigene Zeile darüber.
- Vorschaubilder werden nicht mehr in die Länge gezogen. Im Zeilenblick wurde aus einem quadratischen Foto ein schmaler Streifen, sobald die Zeile hoch war.
- Im Rasterblick stimmt die Kachelhöhe auch, bevor die Fotos geladen sind.

---

## 2.9.14 — 25. August 2026
**Eine Hauptsache**

### Neu
- „Heute“ hat jetzt einen großen Knopf und zwei kleine darunter. Gießen ist die Hauptsache und bekommt die volle Breite; Rundgang und Pflanzendoktor stehen daneben. Vorher standen zwei gleich große Knöpfe nebeneinander und stellten die Frage, was wichtiger ist.
- Der Pflanzendoktor ist von „Heute“ aus direkt erreichbar. Wenn etwas komisch aussieht, will man es sofort nachsehen und nicht erst den Reiter wechseln.

### Besser
- Steht nichts an, tritt der Gießknopf zurück statt zu leuchten. Er verschwindet nicht — gießen darf man auch dann.

---

## 2.9.13 — 25. August 2026
**Aufgeräumt**

### Neu
- „Mehr“ ist ein Menü geworden: eine Zeile je Punkt, mit Symbol und Pfeil. Vorher war jeder Eintrag so groß wie eine Kachel und man scrollte für elf Punkte über zwei Schirme. In Klartext bleiben die großen Zeilen — dort sind sie der Zweck.
- Aufgaben und Wunschliste stehen jetzt unter „Mehr“ und öffnen sich als eigenes Fenster. „Heute“ zeigt nur noch, was heute zu tun ist.
- Beim ersten Start fragt die App einmal nach der Stadt, für Temperatur, Regen und Frostwarnung. Wer ablehnt, wird nicht wieder gefragt; nachtragen geht unter „Mehr › Wetter“.
- Die Sammlung im Terrarium zeigt Pflanzen als leuchtende Kristallformen statt als Rechtecke.

### Besser
- Über der Überschrift stand der Reitername noch einmal groß daneben — auf „Werkzeuge“ zweimal dasselbe Wort. Das Etikett ist jetzt klein und gesperrt, die Überschrift sagt etwas Eigenes.
- Fließtext läuft in Botanisch und Terrarium in der Grotesk, Serifen bleiben den Überschriften. Auf dem Telefon liest sich das ruhiger.
- Die Werkzeugkacheln sind wirklich alle gleich hoch. „Räume und Grundriss“ ragte über die anderen hinaus, weil sich nur der Abschnitt streckte, nicht der Knopf darin.
- Die Sammlung steht in Botanisch und Terrarium fest im Rasterblick, und jede Pflanze bekommt ein festes Bildformat — hoch, quadratisch oder breit. Dafür wird das Foto beschnitten; in der Karte liegt es weiter in voller Größe. Die Umschaltung auf Karten und Zeilen ist in die Filterklappe gewandert.

---

## 2.9.12 — 25. August 2026
**Kacheln und Raster**

### Neu
- Jedes Werkzeug hat ein gezeichnetes Symbol und eine Zeile, die in drei Worten sagt, was es tut. Die Kacheln sind deutlich größer: zwei Spalten, drei Reihen, sechs Werkzeuge — das füllt die Seite.

### Besser
- Die Sammlung im Rasterblick misst jetzt, wie hoch eine Kachel wirklich ist, statt es aus dem Bildformat zu schätzen. Pflanzen ohne Foto rissen vorher ein Loch von einem Viertel Bildschirm, lange Namen ragten in die Kachel darunter. Die Lesefolge bleibt zeilenweise.
- Die Kacheln der Sammlung haben weichere Ecken und einen ruhigeren Schatten statt eines Rahmens.

---

## 2.9.11 — 25. August 2026
**Näher am Entwurf**

### Neu
- Über jeder Überschrift steht jetzt der Name des Reiters, auf dem man gerade ist — in Versalien, in einer Serifenschrift. In Klartext bleibt er normal geschrieben, Versalien sind dort schwerer zu lesen.
- Überschriften laufen in Botanisch und Terrarium in Newsreader statt in der Grotesk. Die Schrift war längst geladen, aber nur für den Fließtext im Einsatz.

### Besser
- Das Grün auf „Heute“ und „Mehr“ ist heller und wärmer. Der alte Ton war so dunkel, dass die Seiten schwer wirkten.
- Die beiden Startknöpfe auf „Heute“ sind cremefarbene Karten mit rundem Symbolfeld. Vorher standen sie dunkel auf dunkel und waren kaum zu lesen.
- Die Werkzeugkacheln sind alle gleich hoch und mittig gesetzt. Unter jedem Werkzeug steht „Öffnen“ statt eines Pfeils — ein Wort, das auch vorgelesen wird.

---

## 2.9.10 — 25. August 2026
**Hin statt hingewiesen**

### Neu
- „Ansehen“ in der App Tour führt jetzt in den Bereich, um den es geht: der Gießmodus startet, das Werkzeug geht auf, eine Pflanzenkarte öffnet sich. Vorher stand nur Text neben einem Schirm, auf dem nichts davon zu sehen war.
- „Noch feucht“ im Gießmodus setzt die Pflanze für heute ab. Sie kommt morgen wieder — vorher blieb sie sofort wieder auf der Liste stehen, als wäre nichts gewesen. Am Gießabstand ändert das nichts; der verschiebt sich erst, wenn die Rückmeldung mehrfach kommt.

### Besser
- Die Schnellzugriffe aus einer Pflanzenkarte — Doktor, Substrat, Vermehren, Platz — führen wieder zum Werkzeug. Sie öffneten es und schlossen es im selben Moment wieder.
- Das Doktorkapitel der Tour begann nicht mehr bei Schritt 1, sondern sprang direkt auf 3. Die ersten beiden Schritte zeigten in ein Fenster, das gar nicht offen war.
- Öffnet ein Schnellzugriff ein Werkzeug, steht es oben statt in der Mitte.

---

## 2.9.9 — 25. August 2026
**Erklärung und Karte**

### Neu
- Die App Tour liegt jetzt über den Fenstern statt darunter. „Weiter“ führt wieder zum nächsten Erklärschritt — vorher fiel der Tipp auf den Knopf dahinter durch und sprang zur nächsten Pflanze, in den Doktor oder ganz heraus.
- Der Schnellzugriff im Kartenfenster bleibt beim Blättern oben stehen.

### Besser
- Die Erklärschritte kennen die Fenster, in denen sie stehen. Wo ein Schritt früher auf einen Knopf zeigte, den es nach dem Umbau nicht mehr gibt, blieb die Tour hängen — bei „Pflanzendoktor“ etwa auf Schritt 3, ohne Weg vor oder zurück.
- Die Abhakkästchen bei den Aufgaben sind wieder quadratisch. Eine Regel für Mindestgrößen von Knöpfen hatte sie in die Länge gezogen; die Trefffläche bleibt trotzdem groß.
- „Zuklappen“ im Kartenfenster ist weg. „Fertig“ oben rechts tat dasselbe.

---

## 2.9.8 — 25. August 2026
**Wetter**

### Neu
- Unter „Mehr › Wetter“ lässt sich ein Ort eintragen. Auf „Heute“ steht dann eine Zeile mit Temperatur, Tageshoch und -tief und angesagtem Regen — plus einem knappen Hinweis, wenn er sich lohnt: bei viel Regen, bei Hitze, bei Frost.
- Die App verschiebt damit keine Gießabstände von allein. Sie sagt Bescheid, entschieden wird von dir.

### Besser
- Ohne eingetragenen Ort fragt die App nichts ab und die Zeile bleibt aus. Übertragen wird beim Suchen der Ortsname, danach nur noch die Koordinaten — nichts über dich, nichts über deine Pflanzen.
- Ohne Netz steht der letzte bekannte Wert da, ab sechs Stunden mit dem Datum dabei. Keine Fehlermeldung, kein Hänger — aber auch keine Zahl, die so tut, als wäre sie von jetzt.

---

## 2.9.7 — 25. August 2026
**Sehen, wofür man sich entscheidet**

### Neu
- Die Designwahl unter „Mehr › Ansicht“ zeigt jetzt zu jedem Design eine kleine Vorschau statt nur den Namen.

### Besser
- Die Vorschauen sind nicht gemalt, sondern aus denselben Farbwerten gebaut, die auch die App färben. Ändert sich ein Farbwert, ändert sich die Vorschau mit.

---

## 2.9.6 — 25. August 2026
**Die Sammlung**

### Neu
- Jedes Design bringt eine eigene Vorbelegung für die Sammlung mit: Botanisch und Terrarium zeigen das Raster, Klartext eine Spalte mit großem Bild und großem Namen. Die Umschaltleiste bleibt — wer einmal umschaltet, behält seine Wahl auch nach einem Designwechsel.
- Im Raster von Botanisch behält jedes Foto sein echtes Format. Ein hochkant fotografierter Bogenhanf steht hoch, eine breite Schale liegt breit.

### Besser
- Die Vorschaubilder werden erst geladen, wenn sie fast im Bild sind. Bei vierzig Pflanzen mit großen Fotos war das Scrollen auf schwachen Geräten spürbar zäh.

---

## 2.9.5 — 25. August 2026
**Eine Pflanze, ein Bildschirm**

### Neu
- Eine Pflanze antippen öffnet sie jetzt als eigenes Fenster über den ganzen Bildschirm, statt die Karte in der Liste aufzuklappen.
- Zwei Pfeile oben im Fenster führen zur vorigen und nächsten Pflanze — in der Reihenfolge, in der die Liste gerade sortiert und gefiltert ist.
- Mit angeschlossener Tastatur blättern auch die Pfeiltasten, solange man nicht gerade in einem Feld tippt.

### Besser
- In Klartext gibt es im Kartenfenster keine Reiter mehr. Pflege, Standort und Verlauf stehen untereinander, jeweils mit Überschrift.
- Der Zurück-Knopf des Handys schließt das Kartenfenster.

---

## 2.9.4 — 25. August 2026
**Werkzeuge und Mehr öffnen als Fenster**

### Neu
- Die sechs Werkzeuge liegen jetzt als Kacheln nebeneinander und öffnen sich als Fenster über den ganzen Bildschirm. Vorher klappte immer nur eines auf, und wer das zweite wollte, musste erst das erste zuklappen.
- Die elf Punkte unter „Mehr“ öffnen genauso. Kein Scrollen mehr an zugeklappten Zeilen vorbei.
- Die Erklärungstexte stehen nicht mehr im Weg, sondern hinter einem „Wozu?“-Knopf oben im Fenster.
- Der Zurück-Knopf des Handys schließt jetzt das offene Fenster, statt die App zu verlassen. Dasselbe gilt für die Wischgeste am Rand.
- Esc schließt das oberste Fenster, ein Tippen daneben ebenfalls — außer bei Gießmodus, Rundgang, Urlaubszettel, Ersteinrichtung und den Werkzeugfenstern, wo ein versehentlicher Fingertipp sonst mitten in der Arbeit alles zumacht.

### Besser
- Solange ein Fenster offen ist, scrollt die Seite dahinter nicht mehr mit weg.
- Der Hintergrund ist während eines offenen Fensters vollständig stillgelegt — nicht anklickbar, nicht per Tabulator erreichbar, für Vorlesesoftware nicht vorhanden. Bisher galt das nur für den Hauptbereich, nicht für die Reiterleiste.
- Beim Öffnen springt der Vorleser auf die Überschrift des Fensters statt auf den ersten Knopf.
- Beim Schließen kehrt der Fokus auf das Element zurück, das das Fenster geöffnet hat.
- Halb ausgefüllte Formulare bleiben beim Öffnen und Schließen erhalten — der Inhalt wird verschoben, nicht neu aufgebaut.
- „Alles auf einer Seite zeigen“ ist entfallen. Die Einstellung stammt aus der Zeit, als die Seiten kurz waren; mit Fenstern über die volle Höhe ergibt eine Endlosseite keinen Sinn mehr.

---

## 2.9.3 — 25. August 2026
**Die Designs bekommen ihre Maße**

### Neu
- Knöpfe, Auswahlfelder und Eingabefelder haben jetzt überall eine Mindestgröße. In Klartext sind das 56 Pixel — mehr als der Standard verlangt, weil man mit zittrigen Händen bei 48 nur knapp trifft.
- Klartext schreibt keine Versalien mehr und hält die Zeilen kurz genug, dass man beim Zurückspringen die nächste wiederfindet.

### Besser
- Die Ecken der Karten und Kästen folgen jetzt dem Design: Botanisch rundet deutlich weicher ab als bisher, Terrarium noch stärker, Klartext bleibt bewusst kantig — bei großer Schrift laufen weiche Ecken sonst ineinander.
- Alle Schriftgrößen hängen jetzt an der Systemschriftgröße. Wer sie im Handy hochsetzt, sieht das bis in die kleinsten Etiketten der App.
- Symbole, Fortschrittsbalken und der Urlaubszettel behalten ihre festen Maße. Ein Reitersymbol ist 20 Pixel groß — mit dem Kartenradius wäre daraus ein Klecks geworden, und der Zettel wird auf weißes Papier gedruckt.

---

## 2.9.2 — 25. August 2026
**Drei Designs**

### Neu
- Unter „Mehr › Ansicht“ steht jetzt die Designwahl. Drei Stück: **Botanisch** ist der neue Standard — wärmeres Papierweiß, und die Reiter Heute und Mehr stehen auf Dunkelgrün. **Klartext** ist für schlechte Augen, wackelige Hände und grelles Sonnenlicht gemacht: große Schrift, große Knöpfe, schwarze Kanten, keine Bewegung. **Terrarium** ist durchgehend dunkel mit einem leuchtenden Grünton.
- Die Wahl wird gemerkt und gilt sofort — ohne Neuladen und ohne Aufblitzen beim nächsten Öffnen.
- Die Statusleiste des Handys färbt sich mit. Über einer dunklen Seite steht kein cremefarbener Streifen mehr.

### Besser
- Klartext schaltet jede Animation ab, auch wenn im Betriebssystem nichts eingestellt ist. Fenster sind da oder nicht da.
- Das gewählte Design zeigt sich nicht nur an der Farbe, sondern zusätzlich am Haken und an der kräftigeren Schrift.

### Hinweis
- Die Größen — Knopfhöhen, Abstände, Kantenrundungen, Schriftgrößen — folgen noch nicht überall dem Design. Klartext hat schon die große Schrift, aber noch nicht die großen Knöpfe. Das kommt im nächsten Schritt.

---

## 2.9.1 — 25. August 2026
**Vorbereitung auf die drei Ansichten**

### Besser
- Unter der Oberfläche liegen die Farben jetzt an einer einzigen Stelle statt über die ganze Datei verstreut. Zu sehen ist davon nichts — die Darstellung ist Pixel für Pixel dieselbe. Es ist die Voraussetzung dafür, dass die App demnächst zwischen mehreren Designs umschalten kann.
- Auch die Zeichnung im Grundriss folgt jetzt denselben Farbangaben: Blattgrün, Stamm, Blüten, Wände, Fenster und Türen. Damit kann der Plan später in einem dunklen Design mitgehen, statt weiß zu bleiben.
- Der Urlaubszettel behält absichtlich feste Farben. Er wird auf weißes Papier gedruckt und soll sich nicht mit dem Design der App verändern.

---

## 2.8 — 24. August 2026
**Was die Prüfung noch gefunden hat**

### Neu
- Der Urlaubszettel führt jetzt auch die Pflanzen auf, deren Giftigkeit ungeprüft ist — unter „sicherheitshalber wie giftig behandeln“. Bisher stand da nur, was sicher giftig ist; wer die Sammlung nicht kennt, erfuhr vom Rest nichts.
- Kannenpflanzen bekommen eine eigene Substratmischung. Sie sind Karnivoren und wachsen trotzdem auf Ästen, nicht im Moor — im reinen Torfgemisch verdichtet der Ballen und die Wurzeln faulen.

### Besser
- Der Text „Kein Leitungswasser, Kalk bringt Karnivoren um“ stand bei jeder Pflanze der Gießklasse S. Das Zyperngras steht in derselben Klasse, ist aber keine Karnivore und verträgt Leitungswasser — es bekommt jetzt einen eigenen Anstau-Hinweis.
- Kommt ein Schlüsselwort in der KI-Antwort zweimal vor, steht das jetzt als Hinweis dabei, statt dass lautlos die letzte Angabe gewinnt.
- Der Kasten „Potenziell giftig — ungeprüft“ war der am schlechtesten lesbare Text der App. Die Schrift ist nachgedunkelt.
- Ein Befund, der schon in den Notizen steht, wird beim nochmaligen Einfügen nicht ein zweites Mal angehängt. Dasselbe gilt für „Nachsehen, ob sich … erholt“.
- „Passend, kein Umtopfen nötig“ landet nicht mehr als Notiz in der Karte.

### Behoben
- „Stand vor dem Laden zurückholen“ löschte sämtliche Fotos. Der beiseitegelegte Stand enthielt keine Bilder — die liegen getrennt gespeichert —, und beim Zurückholen wurde der Bildspeicher damit geleert. Wer die falsche Sicherung geladen hatte und zurückwollte, verlor alle Fotos, die eigenen wie die aus der Datei.
- Der Pflanzendoktor nannte dem Modell vierzehn Schlüsselwörter und listete fünfzehn, sobald die Topffrage entfiel. Die Zahl wird jetzt aus der Feldliste selbst gelesen.
- Ein Lithops bekam den Kopfsteckling empfohlen. Lebende Steine haben keinen Kopf, den man schneiden könnte — wer der Empfehlung folgte, halbierte die Pflanze. Dasselbe galt für die Teilung bei Kannenpflanzen und den Kopfsteckling bei der Grünlilie.
- Brach eine Antwort mitten im nächsten Schlüsselwort ab, hängte sich das Bruchstück an den botanischen Namen: „Epipremnum aureum KATZ“. Damit griff kein Bibliothekstreffer mehr.
- „Substrat nie ganz austrocknen lassen“ ergab keine Gießklasse — die Prüfung suchte nach „trocken“, im Wort steht aber „trockn“.
- Im Gießverlauf stand „1 Tage“.

---

## 2.7 — 24. August 2026
**Die Giftfrage, neu beantwortet**

### Neu
- Die Giftigkeit steht jetzt für jede der 248 Bibliotheksarten einzeln fest — nachgeschlagen für Katze, Hund, Nager und Vogel, mit Begründung und Quellenangabe. Vorher wurde sie aus der Gattung oder der Pflanzenfamilie geraten, und eine Familie kann den Oleander und die harmlose Wachsblume enthalten.
- Jede Pflanze trägt ihre Giftangabe jetzt bei sich, statt dass sie bei jeder Anzeige neu berechnet wird. Karte, Filter, Grundriss, Rundgang, Urlaubszettel und Warnkasten lesen denselben Wert — sie können gar nicht mehr auseinanderlaufen.
- Jede Angabe hat einen Stand: geprüft, ungeprüft oder strittig. Was nicht geprüft ist, fragt der Pflanzendoktor beim nächsten Besuch ab.

### Besser
- Eine KI-Antwort kann eine Pflanze nur noch als giftig eintragen, nie als unbedenklich. Eine Einschätzung am Foto ist keine Quelle für eine Entwarnung.
- Deine eigene Angabe unter „Für Katzen“ gilt jetzt für alle vier Tierarten. Was einer Katze schadet, schadet einem Wellensittich erst recht.
- Widersprechen sich zwei Angaben, gilt die strengere, und der Widerspruch steht mit dabei — statt dass eine von beiden stillschweigend gewinnt.
- Die Giftwarnung nach dem Anlegen nennt jetzt die Stufe und den Grund, statt bei jeder Pflanze denselben Satz zu zeigen.
- Foto-löschen, Giftwarnung und „Was ist neu“ sind für Tastatur und Sprachausgabe abgegrenzt wie die übrigen Vollbildfenster.

### Behoben
- Ein Palmfarn, bei dem als Familie „Palmengewächse“ eingetragen war, bekam Entwarnung für alle vier Tierarten — mit einem Text, der die Sagopalme sogar als hochgiftig erwähnte. Er ist die häufigste tödliche Zimmerpflanzenvergiftung beim Hund.
- Stand im Grund der KI-Antwort irgendwo „harmlos“ oder „unbedenklich“, kippte die ganze Aussage: „giftig für Katzen, für Menschen harmlos“ wurde als katzensicher eingetragen. Jetzt zählt, was zuerst steht.
- Der Knopf „Alles übernehmen“ im Pflanzendoktor verbuchte die KI-Antwort als deine eigene Angabe. Sie überstimmte danach jede geprüfte Quelle, und im Kasten stand „von dir eingetragen“.
- Jede aus der Bibliothek angelegte Pflanze galt als selbst eingetragen. Oleander, Palmfarn, Lilie und Kalanchoe standen danach als „giftig“ statt „stark giftig“ in der Karte, und die Begründung — bei der Lilie der Hinweis auf Nierenversagen — verschwand.
- Liebstöckel, Estragon, Zitronenverbene und Margerite standen als unbedenklich in der Bibliothek, obwohl die ASPCA sie führt. Katzenminze, Mauerpfeffer und Spinat sind jetzt als leicht giftig eingestuft, Shiso als ungeklärt.
- Der ×-Knopf am Abgleich im Pflanzendoktor war am Handy kaum zu treffen.

---

## 2.6 — 24. August 2026
**Was auf dem Foto zu sehen sein muss**

### Neu
- Die KI beurteilt jetzt verbindlich auch Topf und Platz: Größe, Material und Aufbau, Wasserablauf — dazu eine konkrete Umtopfempfehlung mit Zielgröße und bester Zeit. Sieht sie den Topf auf dem Foto nicht, sagt sie das, statt zu raten.
- Über beiden Kopierknöpfen steht jetzt, welche drei Aufnahmen die KI wirklich braucht: ganze Pflanze mit Topf und Untersetzer, Blattunterseite mit Blattachsel, und die auffällige Stelle selbst.
- Vorgeschlagene Maßnahmen stehen mit einem Haken zur Auswahl, statt ungefragt auf der Aufgabenliste zu landen. Was nicht passt, wird abgewählt. Die Umtopfempfehlung steht als eigener Punkt mit dabei.

### Besser
- Der Befund geht jetzt immer alle drei Punkte durch: Schädlinge, Mangelerscheinungen, Krankheitszeichen — jeweils mit Fundstelle. Ist etwas auf dem Foto nicht einsehbar, steht das ausdrücklich dabei, statt als Entwarnung durchzugehen.
- Der Pflanzendoktor fragt die Topfeinschätzung nicht ab, wenn die Pflanze gerade erst umgetopft wurde.
- Topfeinschätzung und Befund wandern beim Anlegen wie beim Doktor in die Notizen der Pflanze.

---

## 2.5 — 24. August 2026
**Sicherheitsnetz nachgezogen**

### Neu
- Änderst du die Raumgröße im Grundriss, gibt es jetzt für die laufende Sitzung einen Knopf „Änderung rückgängig“ — Fläche, Wände, Möbel und Stellplätze kommen zurück.
- Lädst du eine Sicherung, wird der bisherige Stand beiseitegelegt. Unter „Mehr“ holt ihn ein Knopf zurück, falls die Datei doch nicht die richtige war.
- Sicherungsdateien tragen jetzt ein Kennzeichen. Eine fremde JSON-Datei wird abgelehnt, statt deine Sammlung zu ersetzen.

### Besser
- Deine eigene Angabe unter „Für Katzen“ gilt jetzt. Bisher konnte eine Bibliotheksregel sie stillschweigend überstimmen.
- Filter „katzensicher“, Kartenmarke, Grundriss, Rundgang und Urlaubszettel benutzen dieselbe Auskunft. Vorher konnte der Filter eine Pflanze als sicher zeigen, die auf der Karte als giftig stand.
- Die Giftwarnung steht jetzt auch in der Kurzfassung des Urlaubszettels, nicht nur auf dem gedruckten Blatt.
- Der Palmfarn wird als das geführt, was er ist: hochgiftig für alle vier Tierarten, und nicht durch Teilung vermehrbar.
- Hydrokultur und Wasserkultur werden im Substratrechner sauber getrennt. Für Hydrokultur gibt es jetzt eine eigene Referenzmischung aus Blähton und Lava.
- Die Sammlung wird deutlich schneller aufgebaut: bei zweihundert Pflanzen etwa ein Sechstel des bisherigen Umfangs. Die Suche wartet kurz ab, statt bei jedem Buchstaben alles neu zu bauen.
- Nepenthes bekommt den Kopfsteckling als Weg, Lithops und Verwandte Aussaat und Teilung statt der Blattstecklinge, die dort nur faulen.
- Vollbildfenster — Gießmodus, Rundgang, Willkommen, Foto in groß — sind für Tastatur und Sprachausgabe richtig abgegrenzt. Zwölf Felder haben eine Beschriftung bekommen, Filterknöpfe und Gießplanbalken größere Tippflächen.
- Gedämpfte Nebentexte hatten keine Farbe und sahen aus wie Fließtext. Die beiden Farben der Giftkennzeichnung waren zu hell und sind nachgedunkelt.

### Behoben
- Stand im Text der KI irgendwo das Wort „sicher“ — auch in „unsicher“ oder „sicher giftig“ —, wurde die Pflanze als unbedenklich eingetragen.
- „Keinesfalls trocken werden lassen“ wurde als Kakteenmodus gelesen. Ein Farn bekam danach 17 statt 3 Tage Abstand.
- Kannenpflanzen bekamen die Anweisung zum Dauerstau. Anstau gilt jetzt nur noch für die Gießklasse S.
- „Palmfarngewächse“ fiel unter die Regel für Farngewächse und bekam Entwarnung für alle Tierarten.
- Der Knopf „Übernehmen“ bei der Raumgröße leerte den Raum auch dann, wenn sich nichts geändert hatte. Ein gezeichneter Grundriss ohne Wände galt als leer und wurde ohne Rückfrage verworfen.
- Zitronengras, Dahlie und Studentenblume standen als unbedenklich in der Bibliothek, obwohl die ASPCA sie führt. Ringelblume und Zyperngras stehen jetzt auf „ungeklärt“. Kalanchoe und Cotyledon sind als stark giftig eingestuft.
- Der Pflanzendoktor konnte eine Karnivore per KI-Antwort aus der Klasse S nehmen. Das gibt es jetzt nur noch mit Rückfrage.
- Eine Antwort, die gar keine Pflanze beschreibt, wurde beim Anlegen wortlos übernommen.
- Unvollständige Vermehrungszeilen und stehengebliebene Präfixe landeten als Vermehrungsweg in der Karte.
- Der Prompt war zu lang für die Adresszeile und wurde von den Diensten abgeschnitten, obwohl die App meldete, er stehe schon im Feld. Jetzt geht er ab einer bestimmten Länge über die Zwischenablage.
- Balkonblumen bekamen einen Zuwachszähler, obwohl die Patchnote 2.3 das Gegenteil versprach.
- Widersprüchliche Angaben zur Winterruhe bei Karnivoren: es gilt jetzt einheitlich „Untersetzer leeren, Substrat klamm halten“.
- Der Ansichtsschalter der Sammlung war nach dem Neuladen falsch beschriftet.
- „Die letzte Sicherung ist 1 Tage her.“ und „3.0 m“ statt „3 m“ im Grundriss.
- Ein Reiterwechsel während der App Tour ließ den Deckel über einem Ziel liegen, das nicht mehr zu sehen war.
- Beim Sonnenverlauf wurde bei einem diagonalen Schritt über eine Kachelecke nur eine der beiden Kanten geprüft.

---

## 2.4 — 23. August 2026
**Kleine Angleichung**

### Besser
- Der Nachfrage-Kasten im Vermehren-Werkzeug sieht aus wie der im Pflanzendoktor und wird genauso bedient: Dienst wählen, öffnen, Frage aufklappen und kopieren, Antwort einfügen, übernehmen.

### Behoben
- Im Nachfrage-Kasten fehlte der Knopf „Frage kopieren“, und die Knöpfe hatten einen anderen Stil als überall sonst.
- Auch dort gibt es jetzt „Feld leeren“.

---

## 2.3 — 23. August 2026
**Der Pflanzendoktor, neu sortiert**

### Neu
- Der Rundgang zählt jetzt das, was bei der jeweiligen Art wirklich zählt: bei der Venusfliegenfalle neue Fallen, bei Schlauchpflanzen und Kannenpflanzen neue Schläuche, bei Orchideen und Sukkulenten neue Triebe, bei Bromelien Kindel. Bei Kräutern, Gemüse und Einjährigen entfällt der Zähler — die schieben täglich Blätter, gezählt sagt das nichts.
- Im Antwortfeld des Doktors gibt es einen Knopf „Feld leeren“.

### Besser
- Auf dem KI-Weg zeigt Schritt 4 jetzt die Einschätzung aus der Antwort — Zustand, Befund, Gießhinweis, Maßnahmen — statt eines Fragebogens, der nach einer KI-Antwort nichts mehr eingrenzt. Die vier Rückfragen erscheinen dort nicht mehr.
- Der Abgleich mit der Karte steht jetzt in Schritt 4 statt versteckt in Schritt 3, und nach dem Übernehmen bleibt sichtbar, wie viele Angaben geschrieben wurden.
- Der Rundgang zeigt keinen Gießhinweis mehr. Er ist ein Kontrollgang, kein Gießgang.

### Behoben
- Auf dem KI-Weg erschien Schritt 4 zwischen Schritt 2 und Schritt 3. Die Reihenfolge im Aufbau war vertauscht.
- Wer aus dem Rundgang über „Stimmt was nicht“ in den Doktor sprang, sah Schritt 2 nicht: die Pflanze war gesetzt, der Ablauf stand aber noch auf Schritt 1.
- Der Gießmodus nahm Pflanzen mit, die erst in zwei Tagen dran sind. Er führt jetzt nur noch durch das, was heute oder überfällig ist. Die Vorwarnung auf der Karte bleibt.
- Die Lichtstufe „Schatten“ fehlte in der Zeichenerklärung.

---

## 2.2 — 23. August 2026
**Aufgeräumt, getrennt, nachgefragt**

### Neu
- Vermehrung kommt jetzt von der KI, für genau deine Pflanze. Beide Formulare — Anlegen und Pflanzendoktor — fragen nach bis zu drei Methoden mit Erfolgsaussicht, bester Jahreszeit, Medium und Bewurzelungsdauer. Die Angaben stehen im Vermehren-Werkzeug ganz oben, mit Dienst und Datum. Die Prozentzahlen sind Schätzungen und werden auf Fünferschritte gerundet — das steht auch so dabei.
- Für Pflanzen ohne solche Auskunft gibt es einen eigenen Nachfrage-Kasten: kurze Frage, Dienst öffnen, Antwort einfügen. Wird etwas ersetzt, sagt die App, wie viele Wege vorher hinterlegt waren.
- Quarantäne als eigener Zustand. Drei Wochen getrennt aufstellen ist die wirksamste Einzelmaßnahme gegen Schädlinge in einer Sammlung. Wer darin steht, läuft nicht im Rundgang mit, bekommt eigene Kontrollaufgaben und am Stichtag eine Nachfrage. Beim Anlegen wird sie angeboten, beim Schädlingsbefund schlägt der Doktor sie von sich aus vor.
- Der Zustand „Steckling“ unterscheidet Wasserglas, Substrat und Sphagnum. Jedes Medium hat eigene Pflegehinweise und eigene Aufgabenvorschläge; im Wasserglas entfällt die Fingerprobe. Ist er angewachsen, geht es weiter als „Frisch umgetopft“ statt als „gesund“ — frisch bewurzelt ist nicht eingewachsen.
- Die Sammlung hat drei Ansichten: Karten wie bisher, kompakte Zeilen und ein Raster. Die Wahl bleibt gemerkt, die Karte klappt in jeder Ansicht an Ort und Stelle auf.
- Der Gießplan ist eine Häufungsgrafik über vier Wochen: je Tag eine Säule mit der Zahl fälliger Pflanzen. Antippen zeigt, welche. Überfälliges steht als eigener Sockel darüber, damit ein Rückstand nicht wie normale Tagesarbeit aussieht.
- Die Raumgröße lässt sich jederzeit ändern — Felder für Breite und Tiefe in Metern, größer wie kleiner. Angebaut wird nach rechts und unten.

### Besser
- Vermehren, Stammbaum und Gießplan sind in die Werkzeuge gezogen. Die Sammlung ist damit nur noch die Pflanzenliste, und man scrollt nicht mehr an vierzig Karten vorbei, um zum Stammbaum zu kommen.
- Die Wunschliste steht jetzt auf Heute, unter der Aufgabenliste, und verschwindet ganz, wenn sie leer ist.
- Der Vermerk „unklar“ an Vermehrungsvorschlägen heißt jetzt „geraten“ und verweist auf die Nachfrage bei der KI. Er sagt damit, was er meint.
- Beim Ändern der Raumgröße wird die Einrichtung des Raums geleert — Fläche, Wände, Fenster, Möbel und Stellplätze. Vorher steht eine Abfrage, die aufzählt, was entfällt. Die Pflanzen selbst bleiben in der Sammlung.

### Behoben
- Der Grundriss stand nie ganz mittig. Die Begrenzung des Bildausschnitts verschob ihn um genau eine Randbreite nach links oben, und bei voller Übersicht fielen beide Grenzen zusammen, sodass die Verschiebung nicht mehr wegging. Auch „Zoom zurücksetzen“ landete deshalb nicht in der Mitte.

---

## 2.1 — 23. August 2026
**Verlässliche Zahlen, ehrliche Hinweise**

### Neu
- Wasserkultur und Hydrokultur als eigene Gießarten. Wer eine Pflanze darauf umstellt, bekommt keinen Gießrhythmus mehr, sondern einen Wechselrhythmus — sieben Tage im Sommer, zehn im Winter bei reiner Wasserkultur, zehn bis sechzehn bei Blähton oder Pon. Der Knopf heißt dann „Wasser gewechselt“ statt „Gegossen“.
- Der Substratrechner kennt beide. Für die Wasserkultur rechnet er keine Mischung, sondern nennt Gefäß, Wasserstand und Wechselrhythmus; für die Hydrokultur mischt er weiter, sperrt aber alles Organische — im stehenden Wasser verrottet es und nimmt den Wurzeln den Sauerstoff.
- Das Erinnerungsintervall für die Sicherung ist einstellbar: minus, Zahl, plus, zwischen einem und sechzig Tagen. Die Zahl lässt sich auch antippen und überschreiben.

### Besser
- Die Erklärungen heißen jetzt App Tour. „Erklärungen“ sagte nicht, wozu der Menüpunkt gut ist.
- Die App Tour erscheint sofort statt nach einer knappen Sekunde. Statt eines pauschalen Sicherheitsabstands wartet sie genau so lange, bis das Ziel wirklich auf dem Bildschirm steht.
- Der Gießhinweis wird für jede Pflanze einzeln gebildet — aus Gießklasse, Gießart, Zustand, Standort und Jahreszeit. Vorher stand bei jeder Pflanze derselbe Satz. Karnivoren bekommen jetzt den Anstau-Hinweis statt einer Fingerprobe, die bei dauerhaft nassem Substrat nichts messen kann.
- Der Rundgang zeigt denselben Hinweis. Bisher stand dort gar keiner.
- Der Pflanzendoktor führt auf dem KI-Weg bis zur Einschätzung. Bisher endete dieser Weg ohne Abschluss, egal was man tat.
- Kein Hinweis im Doktor bleibt mehr ohne Ausweg stehen — auch nicht bei leerem Feld oder wenn keine Pflanze gewählt ist.
- Ein Foto, das im Doktor hinzugefügt wird, meldet jetzt, in wessen Galerie es gelandet ist.
- Die Ansicht-Einstellungen laufen untereinander in einer Spalte, ohne die Texte, die schon hinter dem Info-Knopf stehen.
- „Wer kommt dran“ verschwindet aus den Rundgang-Einstellungen, wenn die Obergrenze auf null steht.
- „Als App installieren“ verschwindet, sobald die App installiert ist.
- Der Knopf ⤢ im Grundriss heißt jetzt „Zoom zurücksetzen“ — das ist es, was er tut.
- „Als Text anzeigen“ ist aus der Sicherung verschwunden.

### Behoben
- Zwei Pflanzen derselben Art konnten unterschiedliche Gießintervalle bekommen. Das Intervall stand als Kopie in der Pflanze und blieb stehen, wenn der Pflanzendoktor die Gießklasse änderte — die Karte zeigte dann eine Klasse, gerechnet wurde mit einer anderen. Das Intervall kommt jetzt immer aus der Gießklasse. Alte Kopien werden beim Rechnen erkannt und verworfen.
- Der Feuchtigkeitsbalken auf der Pflanzenkarte erschien doppelt. Er war in Wahrheit einer, aber so hoch wie die ganze Karte, und die Schnellleiste verdeckte seine Mitte.
- „Sicherung teilen“ blieb als Knopf stehen, auch wenn das Teilen auf dem Gerät gar nicht funktioniert. Schlägt es fehl, verschwindet er und der Weg über Herunterladen wird erklärt.
- Widersprüchliche Angaben zur Erinnerung: an zwei Stellen stand „alle zwei Wochen“, tatsächlich waren es fünf Tage.

---

## 2.0 — 22. August 2026
**Erklärungen für die ganze App**

### Neu
- Elf weitere Erklärungen, jede dort, wo sie hingehört: Gießmodus und Rundgang beim ersten Start, die drei Werkzeuge beim ersten Öffnen, dazu Pflanzendoktor, Substratrechner, Grundriss, die Zeichenfläche, die Mehr-Seite, Sicherung, Urlaubszettel und Vermehren.
- Damit ist jeder Bereich der App einmal erklärt — immer beim ersten Betreten, immer wegtippbar, nie zweimal von allein.

### Besser
- Springt man von einer Pflanzenkarte aus in ein Werkzeug, erscheint die Erklärung ausdrücklich trotzdem. Wer auf diesem Weg zum ersten Mal irgendwo landet, hat sie eher nötiger als jemand, der den Reiter absichtlich aufsucht.
- Erklärungen für Gießmodus und Rundgang erscheinen nur, wenn der Vollbildmodus wirklich aufgeht — ist gerade nichts fällig, bleibt es bei der bekannten Meldung.

### Behoben
- Der Pflanzendoktor ließ sich nicht mehr weiterbedienen, wenn die KI meldete, dass das Foto für eine sichere Bestimmung nicht reicht. Der Hinweis stand da und verlangte ein zweites Foto — obwohl Zustand, Befund und Maßnahmen längst übernommen waren. Er hat jetzt zwei Knöpfe: „Trotzdem übernehmen“ schreibt auch die offenen Steckbriefangaben in die Karte, „Hinweis ausblenden“ räumt ihn weg. Dasselbe gilt beim Anlegen einer Pflanze.
- Antwortet ein Chatdienst in freier Prosa statt im vorgegebenen Aufbau — typisch bei „das Foto reicht nicht aus“ —, fand die App keine Felder und blieb bei einer Warnung stehen. Der Text lässt sich jetzt mit einem Knopf als Befund in die Notizen der Pflanze legen, statt verloren zu gehen.

---

## 1.9 — 22. August 2026
**Erklärungen beim ersten Mal**

### Neu
- Die App erklärt sich jetzt selbst — aber nicht am Stück, sondern dort, wo man gerade steht. Beim ersten Öffnen eines Bereichs legt sich eine kurze Erklärung über die Seite: der Rest verblasst, ein Pfeil zeigt auf das, worum es geht. Danach kommt sie von allein nicht wieder.
- Der Willkommensblock endet nicht mehr im leeren Formular, sondern führt Schritt für Schritt durch das Anlegen der ersten Pflanze. Dabei ist immer nur der Knopf antippbar, um den es gerade geht — man kann sich nicht verlaufen. Wegtippen geht in jedem Schritt.
- Erklärungen für die Sammlung, die Pflanzenkarte und den Heute-Reiter. Weitere Bereiche folgen in der nächsten Fassung.
- Innerhalb einer Erklärung lässt sich zurückblättern. Ein versehentlich weggetippter Schritt ist damit nicht verloren — man muss nicht das ganze Kapitel wiederholen.
- Neuer Abschnitt „Erklärungen“ unter „Mehr“: alle Kapitel einzeln noch einmal ansehen, alle zurücksetzen oder ganz abschalten.

### Besser
- Wer die App schon benutzt, bekommt nach diesem Update keine einzige Erklärung vorgesetzt. Alle Kapitel gelten für bestehende Sammlungen als gesehen und stehen unter „Mehr“ bereit, falls man doch hineinschauen will.
- Springt man von einer Pflanzenkarte aus in ein Werkzeug, erscheint die Erklärung trotzdem. Wer auf diesem Weg zum ersten Mal irgendwo landet, braucht sie eher mehr als weniger — und ist mit einem Tipp wieder draussen.

### Behoben
- Fehlt ein Element, auf das eine Erklärung zeigen wollte — etwa der Teilen-Knopf auf einem Gerät ohne Teilen-Funktion —, wird der Schritt still übersprungen, statt ins Leere zu zeigen.

---

## 1.8 — 22. August 2026
**Gattungstabelle**

### Neu
- Neue Gattungstabelle mit rund achtzig Sammlergattungen. Sie liefert Familie, Wuchsform und Pflegeeigenschaften für Arten, die nicht in der Bibliothek stehen — Anthurium, Hoya, Dischidia, Homalomena, Labisia, Rhaphidophora, Scindapsus, Platycerium, alle Karnivorengattungen, Blattkakteen, Caudexpflanzen und mehr. Sammler kaufen Sorten, keine Arten; ein Artenverzeichnis kann das nie einholen, eine Gattung schon.
- Panaschierte Sorten werden am Namen erkannt. Weiße Blattteile haben kein Chlorophyll, brauchen deshalb mehr Licht als die grüne Form und verbrennen zugleich schneller in praller Sonne.
- Neun Pflegeeigenschaften werden pro Pflanze ermittelt, darunter bereifte Blätter, behaarte Blätter, Empfindlichkeit gegen Seifensprays, Substrat das nie abtrocknen darf, und der Unterschied zwischen Pflanzen, bei denen kein Wasser ins Herz gehört, und Bromelien, bei denen der Trichter gefüllt sein muss.

### Besser
- Giftigkeit wird jetzt auch für selbst angelegte Pflanzen ohne Bibliothekstreffer bestimmt. Bisher blieb das Familienfeld dort leer, wodurch keine einzige Familienregel griff — eine selbst angelegte Alocasia galt als unbedenklich, obwohl alle Aronstabgewächse Calciumoxalat enthalten.
- Familiennamen der Gattungstabelle folgen der Schreibweise der Bibliothek.

### Behoben
- In der Zustandsauswahl konnten Blüte und Winterruhe bei Arten, die den Code auch in der Bibliothek tragen, doppelt erscheinen. Die Liste wird jetzt entdoppelt.
- Ein von Hand bearbeiteter Sicherungseintrag mit einer Zahl statt eines botanischen Namens brachte die Artzuordnung zum Absturz.
- Hoya wurde über die Familienregel für Hundsgiftgewächse als schwer giftig eingestuft. Das trifft auf Oleander und Adenium zu, nicht auf Hoya: die ASPCA führt sie ausdrücklich als ungiftig für Katzen, Hunde und Pferde. Gattungen mit geprüfter Angabe schlagen jetzt die Familienregel. Dischidia bleibt bewusst bei unklar, weil dafür keine geprüfte Angabe vorliegt.

---

## 1.7 — 22. August 2026
**Gehärteter KI-Prompt**

### Neu
- Die Frage an die KI verlangt die Antwort jetzt in einem Codeblock. Das ist der wirksamste Schutz, den es ohne Programmierschnittstelle gibt: innerhalb eines Codeblocks setzt kein Chatdienst Fettschrift, Überschriften oder Aufzählungspunkte, und Vorwort wie Schlussfloskel bleiben draußen. Die App wertet dann nur noch den Blockinhalt aus.
- Der Prompt nennt für jedes Feld mit fester Wortliste ausdrücklich die erlaubten Wörter, zeigt eine vollständige Musterantwort, führt eine Gegenliste mit typischen Fehlern und endet mit sechs Prüffragen zum Abhaken.
- Sortenerkennung auf Sammlerniveau: Erkennt die KI eine Sorte sicher, hängt sie sie in einfachen Anführungszeichen an den botanischen Namen. Erkennt sie sie nicht sicher, muss sie sie weglassen — geratene Sortennamen sind ausdrücklich verboten, weil panaschierte Sorten am Foto oft nicht unterscheidbar sind.
- Panaschierung wird abgefragt und im Feld Wuchsform vermerkt.

### Besser
- Fehlt der Codeblock, wertet die App weiterhin den ganzen Text aus. Der Block ist eine Absicherung, keine Bedingung.
- Antwortet ein Dienst mit mehreren Codeblöcken, wird der mit den meisten Feldzeilen genommen statt einfach der erste.
- Bricht ein Dienst die Antwort ab und schließt den Codeblock nicht, wird trotzdem ausgewertet.
- Der Prompt verlangt, dass jede Zeile vorkommt — auch bei Wissenslücken, dann mit dem Wort unbekannt.

### Behoben
- Platzhalter wie unbekannt, unklar oder ein Bindestrich landeten als echter Wert im Steckbrief. Sie werden jetzt verworfen.
- Vier statt drei Backticks, Sprachangaben am Codeblock und Windows-Zeilenenden führten dazu, dass die Antwort nicht erkannt wurde.

---

## 1.6 — 22. August 2026
**Genauere KI-Bestimmung**

### Neu
- Die Frage an die KI wird beim Anlegen genauso zusammengebaut wie beim Pflanzendoktor: Raum, Stellplatz, eingetragener Lichtbedarf und der laufende Monat gehen mit. Steht die Art schon fest, kommt ihr Soll-Lichtbedarf aus der Bibliothek dazu — die KI muss den Standort dann nicht mehr aus dem Foto erraten.
- Steht eine Pflanze im Grundriss, schickt die App die tatsächlich gemessenen Sonnenstunden dieses Platzes mit. Das ist belastbarer als jede Schätzung am Bild.
- Neuer Hinweis auf der Pflanzenkarte, wenn an einem Platz deutlich mehr oder weniger Sonne ankommt, als für die Art üblich ist. Er nennt die gemessene Stundenzahl und den Sollwert, verbietet aber nichts: die Pflanze darf stehen bleiben, wo sie steht.
- Pflegehinweise lassen sich einzeln mit dem × wegklicken oder unter Mehr › Ansicht komplett abschalten. Warnungen zu Giftigkeit, Quarantäne und Wasserqualität sind davon nicht betroffen.
- Maßnahmen kommen strukturiert zurück: Auslöser, Handlung, Dringlichkeit und Wiederholung stehen getrennt. Aufgaben tragen dadurch ihren Anlass und den Wiederholungsabstand im Text, und was die KI als „sofort" einstuft, landet unter „Jetzt" statt unter „Diese Woche".
- Standardratschläge werden aussortiert, bevor sie zu Aufgaben werden. „Heller stellen" erscheint nur noch, wenn an diesem Platz tatsächlich zu wenig Sonne ankommt.

### Besser
- Die KI muss jetzt sagen, ob Blattunterseiten und Blattachseln auf dem Foto überhaupt zu erkennen waren. Waren sie es nicht, darf sie einen Schädlingsbefall nicht mehr ausschließen — bisher kam gelegentlich ein beruhigendes „keine Schädlinge" zurück, das auf nichts beruhte.
- Nennt die KI einen Schädling, muss sie die Fundstelle angeben: Blattachsel, Blattunterseite, Stängel oder Erdoberfläche. Sieht sie die Stelle nicht, muss sie den Verdacht ausdrücklich als unbestätigt kennzeichnen.
- Unscharfe, zu dunkle oder angeschnittene Fotos muss die KI als solche benennen. Der Hinweis mit dem Auftrag für die zweite Aufnahme erscheint dann wie bisher.
- Anlegen und Pflanzendoktor benutzen dieselbe Antwortstruktur. Bisher waren es zwei getrennte Listen, die sich mit der Zeit auseinandergelebt hatten.
- Die Schädlingsbehandlungen des Pflanzendoktors stehen jetzt an einer Stelle und werden von der KI-Auswertung mitbenutzt, statt doppelt gepflegt zu werden.
- Die Bibliothek hat ein Feld für artspezifische Schädlingshinweise bekommen. Wo eine Art anders behandelt werden muss als üblich, geht dieser Hinweis der Standardmaßnahme vor.

### Behoben
- Antwortete eine KI mit Überschriften statt mit Schlüsselwortzeilen — „### Zustand" statt „ZUSTAND:" —, wurde der gesamte folgende Abschnitt an das zuletzt erkannte Feld angehängt. Im botanischen Namen standen dann halbe Kapitel.
- Beschriftungen wurden nur bei wortgenauer Übereinstimmung erkannt. „Giftig für Katzen: ja" ging deshalb verloren, obwohl eindeutig war, was gemeint ist.
- Abschiedsfloskeln wie „Ich hoffe, das hilft dir weiter" landeten mit in den Maßnahmen und wurden zu einer Aufgabe.
- Mehrere Maßnahmenzeilen überschrieben sich gegenseitig; übrig blieb nur die letzte.
- Beim Anlegen wurden Maßnahmen am Halbgeviertstrich zerschnitten, wodurch Halbsätze als Aufgaben endeten.

---

## 1.5 — 22. August 2026
**Aufgeräumt**

### Neu
- Oben rechts steht klein, wann du zuletzt eine Sicherung heruntergeladen hast. Ist sie älter als fünf Tage, färbt sich die Zeile. Antippen führt zur Sicherung.
- Gruppenaufgaben lassen sich als Ganzes abhaken. Der Haken links erledigt alle Pflanzen der Gruppe auf einmal, die Zahl rechts klappt sie einzeln auf — wer nur eine Pflanze erledigen will, macht das weiterhin dort.

### Besser
- Neue Pflanzen legst du ausschließlich über den runden Knopf unten rechts an. Der Block „Pflanze hinzufügen" steht nicht mehr dauerhaft in der Sammlung herum; er erscheint erst, wenn du den Knopf drückst. Beim allerersten Start führt weiterhin der Willkommensblock hin.
- Gruppieren ist ein Auswahlfeld geworden, und beides — Gruppieren und Filter — liegt hinter dem Knopf „Filter" neben der Suche. Sind Filter gesetzt, steht ihre Zahl am Knopf. Sichtbar bleibt nur die Suche.
- Die Zeile über jeder Reiterüberschrift mit Sammlung, Pflanzenzahl und Datum ist weggefallen, ebenso der Erklärabsatz darunter.
- Die Feuchte-Skala ist verschwunden. Ab einer gewissen Zahl Pflanzen standen die Marken übereinander und die Angabe steht ohnehin auf jeder Karte. Die Zeichenerklärung bleibt.
- Die Meldung neuer Arten nennt nur noch, was die Art benennt: deutscher und botanischer Name. Standort und Anlagedatum sind raus, und ein in Klammern angehängter deutscher Name wird nicht mehr doppelt gezeigt.
- Werden in einer Fassung Arten ergänzt, stehen sie in den Änderungen als aufklappbare Liste mit Anzahl — nicht mehr einzeln ausgeschrieben.

### Behoben
- Beim Anlegen stand „über 400 Arten" in der Bibliothek. Es sind knapp 250 — die Zahl war nie angepasst worden.
- Der Knopf „Filter" neben der Suche war zweimal verdrahtet und ging beim ersten Antippen nicht auf.

### Bibliothek
Drei Arten ergänzt: Königsbegonie (Begonia rex-cultorum), Elatior-Begonie (Begonia x hiemalis), Dreifarbiger Kletterphilodendron (Philodendron hederaceum Brasil).

---

## 1.4 — 21. August 2026
**Anlegen, Pflanzendoktor und Fotos**

### Neu
- Neue Pflanzen legst du über den runden Knopf unten rechts an. Er ist in der Sammlung immer erreichbar, egal wie weit du gescrollt hast — die alten Knöpfe im Fließtext sind dafür weggefallen.
- Das Anlegen-Formular fragt jetzt zuerst, wie du vorgehen willst: Art in der Bibliothek suchen oder von einer KI bestimmen lassen. Nur der gewählte Weg wird angezeigt.
- Knopf „Formular leeren": setzt alle Felder auf Anfang zurück, wenn die eingefügte Antwort zur falschen Pflanze gehörte oder die Bestimmung daneben lag.
- Der Pflanzendoktor nimmt Fotos direkt entgegen — sie landen in der Galerie der gewählten Pflanze.
- Nach einer KI-Antwort gleicht der Doktor den Steckbrief ab und zeigt nur, was fehlt oder abweicht: Botanisch, Wuchsform, Gießklasse, Licht, Katzen, wichtiger Hinweis, Frostgrenze. Einzelne Zeilen lassen sich verwerfen, der Rest wandert auf einen Knopfdruck in die Karte.
- Sagt die KI, dass sie sich nicht sicher ist, steht jetzt da, was sie auf dem Foto nicht erkennen kann und welche zweite Aufnahme die Bestimmung sicher machen würde.
- Fotos haben ein Dreipunktmenü: eines als Profilbild festlegen oder das Bild löschen. Vor dem Löschen wird gefragt.
- Die Aufgabenliste unter „Heute" trennt jetzt „Jetzt" von „Diese Woche".

### Besser
- Ohne Spitznamen zeigt die Karte „Botanischer Name (deutscher Name)" statt der internen Kennung. Das Namensfeld bleibt frei und ist wieder das, wofür es gedacht war: für Spitznamen.
- Die Frage an die KI fragt zusätzlich nach Wuchsform, Gießklasse und Frostgrenze — bei Arten außerhalb der Bibliothek blieben diese Felder bisher leer.
- Vermehren, Stammbaum, Gießplan und Wunschliste sind in der Sammlung zu aufklappbaren Blöcken geworden, wie schon bei Werkzeuge und Mehr. Die Feuchte-Skala und die Kartenliste bleiben wie sie waren.
- Erklärtexte stehen überall hinter dem i-Knopf statt dauerhaft im Weg — auch bei der Feuchte-Skala, beim Anlegen und bei den offenen Punkten.
- Das Profilbild gilt jetzt überall gleich: auf der Kachel, im Gießmodus, im Rundgang und auf dem Urlaubszettel. Fotos aus dem Pflanzendoktor werden nie von selbst zum Profilbild, weil sie meist Schäden zeigen.
- Die App heißt überall GreenkeeperAi — auch auf dem Startbildschirm, wo bisher „Pflanzen" stand.

### Behoben
- Eine Lichtangabe „hell, indirekt" wurde als volle Sonne gelesen, weil „indirekt" das Wort „direkt" enthält. Außerdem kannte die Übernahme beim Anlegen die Stufe „Schatten" nicht und machte daraus „hell indirekt".
- Der Kasten „Kurzeintrag — diese Pflanze hast du selbst angelegt" ist verschwunden. Am Ende sind alle Pflanzen selbst angelegt, der Hinweis sagte nichts aus.
- Der Knopf „Im Raum" in der Karte ist weggefallen — das Abteil „Lage" macht dasselbe.
- Doppelte Erklärungen entfernt: der Installationstext stand in drei Fassungen da, der Hinweis unter den Rückmelde-Knöpfen wiederholte den i-Text, und das 130-cm-Fensterbeispiel stand zweimal im Grundriss.

---

## 1.3.1 — 21. August 2026
**Fehlerbehebungen**

### Besser
- Sicherungen heißen jetzt auf beiden Wegen gleich — auch beim Teilen ersetzt eine neue Sicherung die vorherige, statt sich zu stapeln.

### Behoben
- Der einfache Modus hat den Grundriss und den Blattzähler nicht ausgeblendet. Beides verschwindet jetzt tatsächlich.
- Eine unvollständige Pflanze aus einer älteren Sicherung konnte die gesamte Anzeige stilllegen — die App zeigte dann gar nichts mehr, obwohl alle anderen Pflanzen in Ordnung waren.
- Dasselbe konnte ein Gießverlauf im alten Format auslösen. Beide Fälle werden jetzt abgefangen.
- Der Bereich „Was sich geändert hat" ließ sich nicht aufklappen und sprang stattdessen zur Sicherung.

---

## 1.3 — 21. August 2026
**Sicherung, einfacher Modus und Warnungen**

### Neu
- **Einfacher Modus** unter Mehr → Ansicht: blendet Grundriss, Gießart-Auswahl und Blattzähler aus, der Rundgang läuft mit drei Knöpfen. Es geht dabei nichts verloren — abschalten und alles ist unverändert wieder da.
- **Sicherung teilen**: schickt die Sicherungsdatei in einem Schritt an WhatsApp, Drive, iCloud oder eine Mail an dich selbst.
- **Urlaubszettel teilen**: die Kurzfassung lässt sich direkt verschicken, statt sie erst zu kopieren.
- **Substrat auf die Wunschliste**: fehlende Bestandteile wandern auf Knopfdruck in die vorhandene Wunschliste.

### Besser
- Sicherungen überschreiben sich jetzt gegenseitig, statt sich als fünfzig einzelne Dateien im Download-Ordner zu stapeln. Wo der Browser es zulässt, wird einmalig ein Ordner gewählt.
- Die App bittet den Browser einmalig, die Daten dauerhaft zu behalten — dann darf er sie bei Platzmangel nicht mehr ungefragt löschen.
- Substrat-Ersatzstoffe: fehlt eine Zutat, schlägt die App vor, was stattdessen schon im Vorrat liegt. Kein Perlit, dafür Bims.
- Das Einlesen einer KI-Antwort versteht jetzt auch JSON, nicht mehr nur das Zeilenformat.
- Neuer Bereich **Was sich geändert hat** unter Mehr. Nach einem Update zeigt die App den neuesten Eintrag einmal von selbst.

### Behoben
- Ungeprüfte Tierarten wurden bisher stillschweigend übersprungen und sahen dadurch aus wie „unbedenklich". Sie stehen jetzt in einem eigenen gelben Kasten mit Suchlink zum Selbstprüfen.

---

## 1.2 — 20. August 2026
**Karten in Reiter, Räume statt Standort**

### Neu
- Die Pflanzenkarte ist in vier Reiter geteilt: Allgemein, Pflege, Lage und Geschichte.
- Raum und Stellplatz als getrennte Angaben — danach lässt sich filtern und gruppieren.
- Quarantäne: befallene Pflanzen lassen sich markieren und fallen auf der Karte sofort ins Auge.
- Rückmeldung mit vorbereiteter Mail und Knopf zum Melden auf GitHub.

### Besser
- Warnungen stehen jetzt immer ganz oben auf der Karte, nicht mehr irgendwo dazwischen.
- „Schatten" ist als Lichtangabe dazugekommen.

### Behoben
- Das alte Standort-Feld ist überall entfernt — es stand in Konkurrenz zu Raum und Stellplatz und führte zu widersprüchlichen Angaben.

---

## 1.1 — 19. August 2026
**Werkzeuge und Fotospeicher**

### Neu
- Werkzeugseite mit aufklappbaren Bereichen statt einer langen Liste.
- Urlaubszettel zum Ausdrucken.
- Substratrechner mit Vorratsverwaltung.

### Besser
- Fotos liegen jetzt im großen Browserspeicher statt im kleinen — vorher war nach etwa fünfzig Bildern Schluss.

---

## 1.0 — 18. August 2026
**Erste Fassung**

### Neu
- Pflanzenverwaltung mit Gießplan, Fotos und Notizen.
- Gießmodus und Rundgang.
- Pflanzendoktor und Giftigkeitshinweise für Haustiere.
- Läuft offline, alle Daten bleiben auf dem Gerät.

---

## Für kommende Fassungen

Beim Veröffentlichen einer neuen Fassung sind vier Stellen zu ändern:

1. In `index.html` einen neuen Eintrag **oben** in `PATCHNOTES` einfügen (den untersten streichen, es bleiben zehn) und `FASSUNG` auf dessen Nummer setzen.
2. In `sw.js` die Zahl in `VERSION` erhöhen, damit die Geräte die neue Datei auch wirklich holen.
3. In `pruef.js` die erwartete Fassung und die erwartete Nummer von `sw.js` nachziehen.
4. Hier in dieser Datei denselben Eintrag ergänzen.
