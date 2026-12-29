# Tavern Tactics — Kampfsteuerung für SillyTavern

[English guide](../README.md) · [Installation](#installation) · [Deine erste Runde](#deine-erste-runde) · [Beispielkämpfe](#beispielkämpfe) · [2.0.0-rc.2](../CHANGELOG.md)

Mit Tavern Tactics spielst du taktische Kämpfe direkt im SillyTavern-Chat. Du bewegst deine Figuren auf der Karte, wählst Angriffe und lässt die Gegner von der eingebauten KI steuern. Die Erweiterung würfelt und verwaltet Schaden, Munition und Zustände. Auf Wunsch erzählt ein verbundenes Sprachmodell, was passiert ist.

![Lyra steht auf C4, Basalt auf G4. Grün markiert sind die erreichbaren Felder. Rechts sieht man Lyras drei Bewegungspunkte und eine Aktion.](images/quickstart/board-de.png)

*Lyra kann von hier aus schießen. Die grüne Umrandung zeigt, wie weit sie laufen kann. Ihr Bogen reicht darüber hinaus.*

## Installation

1. Öffne in SillyTavern **Erweiterungen → Erweiterung installieren** und füge diese Adresse ein.

   `https://github.com/2fat4u/sillytavern-combat-engine`

2. Installiere die Erweiterung und lade SillyTavern neu. Öffne einen Testchat und klicke auf **⚔ Kampf** oder tippe `/kampf` ein.
3. Die Bilder zeigen den Kompaktmodus. Du findest ihn unter **Oberfläche → Kompaktmodus einschalten**. Die Sprache wechselst du unter **Oberfläche → Sprache**.

Git muss auf dem Rechner installiert sein, auf dem SillyTavern läuft. [Installationshilfe von SillyTavern](https://docs.sillytavern.app/extensions/#third-party-extensions).

<details>
<summary>Du nutzt schon eine ältere ZIP-Installation?</summary>

Die bisherige ZIP-Installation hieß `sillytavern-combat`, die Git-Installation normalerweise `sillytavern-combat-engine`. Nur eine Kopie aktivieren. Vor dem Umstieg den Kampf exportieren und die alte Kopie deaktivieren. Der interne Schlüssel `deterministic_combat_v1` bleibt gleich; vorhandene Chat-Kämpfe und Vorlagen werden durch den neuen Projektnamen nicht zurückgesetzt.

Updates über die Erweiterungsverwaltung prüfen. Keine zweite aktive Installation anlegen.

</details>

## Deine erste Runde

Du steuerst Lyra, Ivo und Nadir. Auf der anderen Seite der Karte warten drei Gegner mit Advanced AI. Alle sechs Figuren stehen bereits auf dem 14 × 10 Felder großen Spielfeld.

### 1. Beispielkampf laden

**Nutze einen Testchat oder exportiere vorher deinen aktuellen Kampf.** Ein vollständiger Import ersetzt den Kampf in diesem Chat.

1. Speichere [08-Beta-Manuell-Chat.json](https://raw.githubusercontent.com/2fat4u/sillytavern-combat-engine/main/examples/beta200beta1/08-Beta-Manuell-Chat.json) als JSON-Datei. Auf der [GitHub-Dateiseite](../examples/beta200beta1/08-Beta-Manuell-Chat.json) geht das über **Download raw file**. Wenn du die ganze Webseite speicherst, bekommst du HTML.
2. Klicke oben auf **Import**, wähle die Datei und bestätige mit **Importieren**. Danach sollte oben **Figuren (6)** stehen.
3. Klicke auf **Kampf starten**. Lass **Initiative einmal würfeln** ausgeschaltet und bestätige. So bleibt die vorbereitete Reihenfolge erhalten und Lyra beginnt.

![Die Kampfsteuerung nach dem Import. Oben stehen Kampf starten und Import, darunter der Reiter Figuren mit sechs Figuren.](images/quickstart/setup-de.png)

### 2. Mit Lyra schießen

1. **Lyra (LY)** steht auf **C4**. Klicke mit der rechten Maustaste auf **Basalt (BA)** in Feld **G4**. Ein Linksklick wählt ihn standardmäßig nur aus.
2. Wähle unter **Angriffe** den ersten Eintrag **Kurzbogen**. Damit bereitest du den Schuss vor und kannst dich noch umentscheiden.
3. Prüfe, ob unter **Ziel** Basalt steht und der Schuss einen Pfeil kostet. Klicke auf **Fernangriff auswerten**. Auch bei einem Fehlschuss verbraucht Lyra den Pfeil.

![Links ist im Aktionsmenü von Basalt der Kurzbogen markiert. Rechts sind Ziel, 20 Pfeile, Kosten und Fernangriff auswerten zu sehen.](images/quickstart/attack-de.png)

### 3. Ergebnis verstehen

Unter **Würfe und Details** kannst du die Rechnung nachlesen. Im Bild hat Lyra **10 Punkte physischen Schaden** gewürfelt. Basalts Resistenz halbiert den Schaden auf 5. Er blockt weitere 2 Punkte, verliert also **3 HP** und hat noch 57. Bei dir kann der Wurf anders ausfallen.

![Das letzte Ergebnis zeigt einen Treffer mit 3 Schaden und 57 von 60 HP bei Basalt. Daneben stehen die Optionen für die Erzählung.](images/quickstart/result-de.png)

Mit einem verbundenen Sprachmodell kannst du **den Zug erzählen lassen**. Wähle unter **Erzählumfang** den Eintrag **Letzter Zug**. Klappe **Aktionsfolge** auf, prüfe die Ereignisse und klicke auf **KI erzählt**. Für mehrere KI-Züge am Stück wählst du **Letzte KI-Serie**.

### 4. Nadir helfen und die Gegner ziehen lassen

Willst du Lyra nach dem Schuss noch bewegen, wähle sie aus und klicke auf ein freies grünes Feld. Du kannst sie auch auf C4 stehen lassen. Mit **Zug beenden** übergibst du an Ivo.

- **Ivo** – Klicke mit rechts auf den verletzten **Nadir (NA)** auf **D5**. Wähle **Heilende Befreiung** und klicke auf **Fähigkeit ausführen**. Der Versuch kostet einen Manapunkt. Gelingt die Probe, heilt Ivo Nadir und entfernt den Zustand **Festgehalten**.
- **Nadir** – Beende Ivos Zug, spiele Nadirs Zug und klicke wieder auf **Zug beenden**.
- **Basalt** – Wähle **KI-Zug ausführen** für einen Gegner oder **KI-Züge bis zum manuellen Zug** für die ganze Gruppe. Fragt das Spiel nach einer Reaktion, wähle eine Antwort und klicke auf **Entscheidung übernehmen**. Dann geht es weiter.

![Links hat Ivo Nadir als Ziel der Heilenden Befreiung gewählt. Rechts stehen bei Basalt die beiden Schaltflächen für einzelne oder mehrere KI-Züge.](images/quickstart/turns-de.png)

Probier in einer späteren Runde einen **Feuerpfeil** gegen Asche aus. Selbst bei einem Treffer nimmt Asche wegen der Immunität keinen Feuerschaden. Vergleiche das im **Protokoll** mit Basalts Resistenz. Mit **Rückgängig** und **Wiederholen** kannst du den ursprünglichen Wurf noch einmal nachvollziehen.

## Beispielkämpfe

- [Die Grenzwacht](../examples/beta200beta6/) bietet einen manuellen Einstieg, einen vollständigen KI-Kampf und eine kleinere Szene für besondere Fähigkeiten. Diese Kämpfe laufen nach dem Import bereits. Dazu gibt es eine [Prüfliste für den Release-Kandidaten](BETA6-RELEASE-CHECK.de.md).
- [Sieben Kartenbeispiele](../examples/beta200beta2/) zeigen Waldwege, Lichtungen und Dungeons.
- [Weitere Beispiele](../examples/beta200beta1/) und der [Testplan Schritt für Schritt](BETA-TESTPLAN.de.md) führen dich durch zusätzliche Kampfsituationen.

Im Bereich Figuren lassen sich HP, Werte, Waffen, Fähigkeiten, Ressourcen/Zustände, Reaktionen und Aktionsbudget bearbeiten. Die Hilfe in der Oberfläche erklärt die Berechnungen und optionalen Regeln.

## Karten und Sicht

Karten bis 50×50 Felder, Hindernisse, Deckung, Höhen, Leitern und Abgründe sind verfügbar. Bewegung, Schussreichweite und optional Sichtweite haben getrennte Markierungen. Deckung für Schüsse wird aus der Schusslinie bestimmt. Zufallskarten und zufällige Aufstellung unterstützen unterschiedliche Verteilungen der Gruppen.

Unter **Spielfeld → Zufallskarte → Wald** gibt es die Auswahl **Lichter Wald**, **Baumgruppen und Lichtungen**, **Dichter Wald** und **Wald mit Weg**. Die Auswahl erscheint nur beim Kartentyp Wald. Bäume bilden Gruppen; niedrige Deckung steht sparsamer und mit Abstand. Der breite Waldweg bleibt frei und Lichtungen sind erreichbar.

Dungeon-Karten behalten auch auf kleineren Flächen mehrere Räume. Bei 30×30 Feldern entstehen mit „Große Räume und Hallen“ mehrere große Räume statt einer einzigen Halle. Deckung liegt auch im Rauminneren; Verbindungen bleiben frei. Sehr kleine Karten lassen entsprechend weniger Platz für Räume und Möbel.

Die [sieben Kartenbeispiele](../examples/beta200beta2/) können als vollständige Testkämpfe importiert werden. Gespeicherte Geländeaufteilungen bleiben erhalten; die Anpassungen gelten beim Erzeugen einer neuen Karte. Derselbe Seed bleibt mit gleichen Einstellungen und Figurenpositionen in dieser Version reproduzierbar.

Mit aktivierter Sichtweite können unbekannte Gegner aus Karte, Initiative und Figurenübersicht ausgeblendet werden. Die Spielleiterkorrektur kann sie zum Bearbeiten einblenden. Angriffe benötigen weiterhin eigene Reichweite und Sicht.

## Figurensteuerung und Reaktionen

- **Manuell:** Du entscheidest über Bewegung und Aktionen.
- **Basic:** einfache automatische Kampfführung.
- **Advanced:** gewichtete Ziele, beobachtete Bedrohungen/Immunitäten, Unterstützung, Suche, Revierbindung, Alarm und situativer Rückzug.
- **DM:** bestätigungspflichtige Modellvorschläge; experimentell.

Unter Advanced-Optionen können Figuren warten, patrouillieren oder suchen. Gemeinsame Suche in kleinen Gruppen ist optional. Ein Boss kann im eigenen Revier bleiben; ein freier Sucher darf weitere Bereiche erkunden. Wissen entsteht aus Beobachtungen. Bereits als tot/kampfunfähig erkannte Kontakte und erledigte Hinweise halten die Suche nicht dauerhaft auf.

„Wie Figurensteuerung“ reagiert bei Basic/Advanced automatisch. Ausdrücklich „Immer nachfragen“, „Automatisch“ und „Aus“ haben Vorrang. Eigene Reaktionen mit berechneten Wirkungen benötigen Vorher/Nachher. Eine Nachher-Reinigung erstattet keinen bereits erlittenen Schaden. Aktions-/Reaktionsbudgets und Vorräte gelten weiter.

## Regeln und eigene Fähigkeiten

Regeln werden pro Kampf gespeichert. Treffer, Schaden, Heilung, Mana/Munition, Zustandsdauer, Schilde, Resistenzen und Immunitäten werden durch den Code berechnet. Zustandsimmunität und Schadensimmunität sind getrennt: Immunität gegen Brennen verhindert nicht automatisch den eigentlichen Feuerschaden.

Eigene DC-Proben und gespeicherte Fähigkeiten können optionale Schadens-/Heilungswürfel und eine Zustandswirkung enthalten. Eine gemeinsame Probe und einmalige Kosten pro Versuch. Weitere erzählerische Folgen spielt der Nutzer bei Bedarf selbst aus. Die eigene Fähigkeit kann auf sich selbst oder ein zulässiges gewähltes Ziel wirken, abhängig von ihrer Konfiguration.

Wiederbeleben, Toten erheben, Beherrschen, Stabilisieren, Rettung am Abgrund und das gemeinsame Bergen von Verbündeten sind vorhanden. Im Fähigkeiteneditor sind Kosten, Reichweite, Probe und Dauer konfigurierbar.

## Chat, Modell und TTS

Die Engine liefert den aktuellen verbindlichen Kampfkontext an SillyTavern. Nach einer Aktion kannst du im letzten Ergebnis auf „KI erzählt“ klicken. Unter **Erzählumfang** lassen sich letzter Zug, letzte KI-Serie oder letztes Einzelergebnis auswählen. Automatisch wird die letzte gültige KI-Serie verwendet, sonst der letzte Zug. Der aufklappbare Bereich **Aktionsfolge** zeigt die ausgewählten Ereignisse. Das Modell erzählt diese Ergebnisse mit den ursprünglichen ausführenden Figuren; Würfe/HP/Zustände bleiben verbindlich im Code. Für den sonstigen Kampfkontext sind standardmäßig acht relevante Ereignisse eingestellt; diese Anzahl lässt sich unter Oberfläche ändern.

Hat das Modell eine Aktion bereits erzählt, bekommt es beim Zugende nur neue Ereignisse zur Erzählung, etwa eine Giftwirkung. Sobald der Kampf endet oder du ihn stoppst, fügt die Erweiterung normalen Chatnachrichten keinen Kampfkontext mehr hinzu. Chatverlauf und Kampfprotokoll bleiben erhalten. Mit **KI erzählt** kannst du dir den Abschluss erneut erzählen lassen.

Technische CombatEngine-Notizen sollen nicht als zusätzliche TTS-Figur vorgelesen werden. Die praktische Live-Anbindung hängt vom SillyTavern-/Modell-/TTS-Aufbau ab und gehört zu den manuellen Tests für den Release-Kandidaten. Zuverlässige JSON-DM-Vorschläge sind noch nicht zugesagt.

## Speichern und korrigieren

Der Zustand liegt in den Metadaten des jeweiligen Chats. Export/Import sichert komplette Kämpfe; Karten, Figurenprofile und Regeln können getrennt übertragen werden. **Rückgängig / Undo** nimmt Änderungen zurück; **Wiederholen / Redo** stellt zurückgenommene Schritte samt ursprünglichem Wurf wieder her. Eine neue Änderung nach Rückgängig verwirft den alten Wiederholen-Zweig. Das rollierende Protokoll ist keine unbegrenzte Kampfchronik.

Bei Kampfunfähigkeit der ganzen Gruppe endet der Kampf. Bewusstlose und stabilisierte Figuren werden nicht pauschal als tot ausgegeben. Rettungsfristen pausieren nach dem Kampf und können manuell weitergeführt werden.

## Beta und weitere Entwicklung

**2.261 automatisierte Tests in 86 Dateien** bestanden. Die Chat-Tests simulieren SillyTavern. Die Erzählung mit einem verbundenen Modell und die Sprachausgabe müssen noch im Spiel getestet werden. [Veröffentlichte Versionen und Hinweise](https://github.com/2fat4u/sillytavern-combat-engine/releases). Texturen und DM-Modellvorschläge bleiben experimentell. Szenarioziele wie „Ausgang erreichen und Hebel betätigen“, verdeckte Fallen und frei definierbare Attribute sind spätere Ideen.

Für lokale Entwicklung: Node.js 24, `npm test`. Die modulare Offline-Vorschau startet mit `node preview-server.mjs` auf `http://127.0.0.1:8775/demo.html`. Sie hat keine Chat-/Modellverbindung.

Lizenz: [MIT](../LICENSE), ursprünglicher Hinweis in [NOTICE](../NOTICE).

Der [Komfort-Testplan für Beta 3](COMFORT-TEST.de.md) enthält eine kleine Szene für gemeinsame Vorräte, aufklappbare Ressourceneinträge, „nur andere“ und Voraussetzungen eigener Fähigkeiten.

Beta 4: [Wurfgegenstände und Optimierungsprüfung](THROWING-ITEMS.de.md).


## Beta 5: Versteckt und Gelegenheitsangriffe

Unter **Ressourcen & Zustände → Versteckt** lassen sich Verstecken und die Dauer direkt bearbeiten. Das ist eine manuelle Korrektur ohne Aktionskosten; die bestehende Verstecken-Fähigkeit führt weiterhin ihre Probe und Kosten aus.

**Regeln → Gelegenheitsangriffe · experimentell** ist normalerweise ausgeschaltet. Bei aktiver Regel und verfügbaren Reaktionen kann freiwilliges Verlassen der Nahkampfreichweite einen Nahkampfangriff auslösen. **Sicher lösen / Disengage** unter Fähigkeiten verhindert dies bis zum Ende des eigenen Zuges. Weitere Einzelheiten und ein kleiner Test sind im [Beta-5-Testplan](BETA5-EXPERIMENT.de.md) beschrieben.


## Alarmieren / Alert

Unter Fähigkeiten „Alarmieren“ hinzufügen. Der Ruf kostet eine normale oder passende Fähigkeiten-Zusatzaktion und optional Vorrat. Radius, Cooldown und Gültigkeit des Sammelpunkts sind einstellbar. Mit Gegnerhinweis nähert sich Basic AI mit normaler Bewegung erlaubten Feldern nahe der gemeldeten Position; ohne Hinweis bleibt der feste Rufpunkt beim Rufenden. Eigener Kontakt zu irgendeinem Gegner beendet die Annäherung; manuelle Empfänger behalten ihre Steuerung. Bereits verständigte Gruppen verhindern wiederholte Rufe. Bei Advanced AI steuert „Automatisch alarmieren“ die selbstständige Nutzung; eine neue freigegebene Alarmfähigkeit liefert ihre eigenen Werte. [Anleitung und kleine Testszenen](ALERT-APPROACH-BETA5HF11.de.md).

## Entwicklung

**Entwicklung:** Projektleitung, Spielentscheidungen und manuelle Spieltests von **[2fat4u](https://github.com/2fat4u)**. Große Teile der Programmierung, Fehlersuche, automatisierten Tests und Dokumentation wurden mit **ChatGPT/Codex (OpenAI)** entwickelt. [Vollständige Credits](../CREDITS.md).
