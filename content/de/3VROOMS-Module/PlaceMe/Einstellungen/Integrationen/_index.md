---
title: "Verbindungen, Exportdateien und Automationen verwalten"
linkTitle: "Integrationen"
weight: 30
description: 'Verbindungen verwalten, Buchungsdateien per SFTP versenden und simulierte Erstattungen prüfen'
---

Für einen Dateiversand richten Sie drei getrennte Bausteine ein. Mehrere Automationen können dieselbe Verbindung und dieselbe Exportdatei verwenden.

{{< bootstrap-table "table table-striped" >}}
| Bereich unter Einstellungen | Wozu dient er? |
| --- | --- |
| **Integrationen** | Eine **Verbindung** beschreibt das erreichbare System, beispielsweise SFTP-Server, Benutzer, Zugangsdaten und vertrauenswürdigen Server-Schlüssel. Ein **Connector** ist die Anbindungsart. |
| **Exportdateien** | Eine **Exportdatei** legt Buchungsauswahl, Spalten und Dateiformat fest. Sie lässt sich ohne Verbindung oder Automation prüfen und herunterladen. |
| **Automationen** | Eine Automation vom Typ **Datei senden** verschickt eine Exportdatei über eine Verbindung. Sie hat einen eigenen Zielordner, Dateinamen, Versandmodus, Zeitplan, Pausenzustand und Verlauf. |
{{< /bootstrap-table >}}

Eine Verbindung kann auch einem anderen Zweck dienen. Für [Türregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md" >}}) steht **Türsystem (Simulator)** zur Verfügung; es öffnet keine echten Türen. **Zahlungsanbieter (Simulator)** dient zum Prüfen von Erstattungen vorausbezahlter Buchungen und bewegt kein echtes Geld.

## Voraussetzung

- Globale Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26); siehe [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).
- Für die Zahlungsverbindung zusätzlich **Darf Zahlungprovider verwalten** (174). Deren Verlauf und Trennungsübersicht zeigen Beträge unabhängig vom Buchungsrecht **Darf Kosten sehen**.
- Für SFTP: Server und Port, Benutzer sowie Passwort oder privater Schlüssel. Beschaffen Sie den Fingerabdruck des Server-Schlüssels beim Betreiber zum Abgleich. Für jede sendende Automation benötigen Sie einen vorhandenen, beschreibbaren Zielordner.
- Für den geplanten Versand stellt das Betriebsteam die [gemeinsame Konfiguration]({{< relref "Betrieb/Installation/Konfig-Files/_index.md" >}}), den laufenden RoomsPro Worker und den Netzwerkzugriff zum Zielserver sicher.

{{% alert title="Datenumfang mit dem Empfänger abstimmen" color="warning" %}}
Die Buchungsauswahl einer Exportdatei ist nicht auf Ihre persönlichen Buchungs-Sichtrechte beschränkt. Begrenzen Sie Filter und Exportspalten auf die vereinbarten Daten. **In Übersichten ansehen** zeigt dagegen nur die Buchungen, die Sie persönlich sehen dürfen, unabhängig vom Übertragungsstand einer Automation. Diese Liste ist kein vollständiger Nachweis des nächsten Dateiinhalts.
{{% /alert %}}

## Wo finde ich die Bereiche?

Öffnen Sie **Einstellungen** und wählen Sie in der Gruppe **Austausch** **Integrationen**, **Exportdateien** oder **Automationen**. Auf dem Telefon beginnen Sie unter **Mehr → Einstellungen**. Die SFTP-Verbindung zeigt ihre Automationen sowie **Zugangsdaten** und **Verlauf**; die Versandsteuerung liegt bei der jeweiligen Automation.

An einer Verbindung zeigt **Automationen** zunächst bis zu drei passende Einträge. **Automation suchen**, **Braucht dich** und **Pausiert** grenzen die Anzeige ein; **Alle … Automationen anzeigen** öffnet die vollständige Liste. Beim Öffnen einer Automation führt der Rückweg zur Verbindung mit derselben Listenauswahl zurück. Das Durchsuchen startet keinen Versand.

Die angegebene **Zeitzone der Installation** gilt für Integrationsanzeigen, relative Filtertage wie **Heute**, Zeitpläne und die Datums-/Zeitplatzhalter im Dateinamen. Sie ist unabhängig von Ihrer Profilzeitzone. Eine ausdrücklich konfigurierte Datumsumformung kann stattdessen die Zeitzone der Ressource oder UTC verwenden.

## SFTP-Verbindung einrichten

1. Wählen Sie unter **Integrationen** **Connector verbinden**, dann unter **Dateien und Schnittstellen** **Dateiaustausch (SFTP)**.
2. Erfassen Sie **Name**, **Server**, **Port** (Vorgabe `22`) und **Benutzer**. Verwenden Sie entweder **Passwort** oder **Privater Schlüssel**, nicht beides. Ein geschützter privater Schlüssel benötigt zusätzlich die **Passphrase**.
3. Wählen Sie **Verbinden**. Vergleichen Sie bei **Diesem Server vertrauen?** den angezeigten Fingerabdruck mit der unabhängig erhaltenen Angabe des Betreibers. Bestätigen Sie erst dann **Vertrauen und verbinden**.

Die Verbindungsprüfung prüft Anmeldung und Server-Schlüssel, nicht den Zielordner einer Automation. Eine Verbindung allein versendet keine Buchungsdateien.

## Exportdatei vorbereiten

1. Wählen Sie unter **Exportdateien** **Neue Exportdatei** und geben Sie einen Namen ein.
2. Legen Sie unter **Welche Buchungen** den Filter fest. Er entspricht dem Filter in **Übersichten**, ohne personenbezogene Kriterien wie **Meine Buchungen** und **Ich nehme teil**. Ohne Filter besteht keine zusätzliche Filtereinschränkung.
3. Fügen Sie mindestens eine Spalte hinzu und ordnen Sie die Spalten in der vom Empfänger erwarteten Reihenfolge an. Als Quelle stehen **Angabe**, **Fester Wert** und **Übersetzung** zur Verfügung. Prüfen Sie Umformungen und Beispielwerte. Bei einer Übersetzung füllt ein Ersatzwert das Feld; **Buchung überspringen** lässt die ganze Buchung aus der Datei weg.
4. Stellen Sie **Trennzeichen**, **Zeichenkodierung**, **Zeilenende** und die optionale **Kopfzeile mit den Namen der Spalten** ein. Prüfen Sie die Vorschau und wählen Sie **Speichern**.

Die Formatvorgaben sind Semikolon, UTF-8 ohne BOM, Windows-Zeilenende (CRLF) und keine Kopfzeile. Den Dateinamen für den Versand stellen Sie an der Automation ein.

### Angaben und Auswahlwerte zuordnen

Die angebotenen Angaben verwenden dieselben Feldbezeichnungen wie Regeln, Filter und Listen. Wählen Sie die Quelle nach ihrer Bedeutung: **Beginn** enthält Datum und Uhrzeit, **Beginndatum** nur den Kalendertag am Ressourcenstandort. **Dauer** liefert die Zeit zwischen Beginn und Ende als Dezimalstunden, beispielsweise `1.5` für eineinhalb Stunden, ohne Vor- und Nachlauf. Das ist ein anderes Format als `h:mm` beim CSV-Download aus **Übersichten**.

Bei Auswahlfeldern wie **Status** oder **Standort** legen Sie unter **Senden als** die Form fest:

{{< bootstrap-table "table table-striped" >}}
| Form | Inhalt |
| --- | --- |
| **Schlüssel** | Der technische Schlüssel des gewählten Werts, beispielsweise die Status-ID. Verwenden Sie ihn, wenn das Zielsystem diesen Schlüssel erwartet. |
| **Bezeichnung** | Der lesbare Text in der Übertragungssprache, beispielsweise die Statusbezeichnung. |
| **Pfad** | Bei hierarchischen Auswahlen wie dem Standort die übersetzte Hierarchie, beispielsweise **Bern, 2. OG**. Diese Form steht nur bei dafür geeigneten Angaben zur Verfügung. |
{{< /bootstrap-table >}}

Die Auswahl zeigt für eine vorhandene Vorschaubuchung Beispielwerte. Prüfen Sie die erwartete Form mit dem Empfänger und kontrollieren Sie auch die Vorschau nach Umformungen oder einer **Übersetzung**. Ihre selbst vergebenen Spaltennamen und die optionale Kopfzeile richten sich nach der Exportdatei, nicht nach der Spaltenauswahl unter **Übersichten**.

Eine **Übersetzung** zeigt zunächst bis zu drei Werte. **Alle … Werte anzeigen** öffnet die vollständige Wertetabelle mit **Alle Werte**, **Ohne Übersetzung** und **Mit Problem**. Ein Hinweis auf ausgeblendete Probleme führt mit **Anzeigen** zu den betroffenen Zeilen. Prüfen Sie auch **Für alle anderen Werte**: Ein aufgeführter Wert ohne eigene Übersetzung verwendet diese Vorgabe. Änderungen speichern Sie mit der Exportdatei.

### Vorschau, Download und Änderungen

Die Vorschau berücksichtigt die aktuellen Eingaben und zeigt bis zu **fünf Buchungen** sowie die ersten Dateizeilen. Sie berücksichtigt keinen Übertragungsstand einer Automation. Bei aufwendigeren Auswahlen oder Wertetabellen kann die Prüfung begrenzt sein; beachten Sie Hinweise wie **mindestens** bei den Anzahlen.

**Jetzt herunterladen** erstellt die Datei aus dem gespeicherten Stand mit der aktuellen Auswahl, unabhängig von einer Automation. Speichern Sie deshalb vorher Ihre Änderungen. Der Download markiert keine Buchungen als übertragen und umfasst höchstens **50'000 Buchungen**; bei grösserer Auswahl wird er abgelehnt. Begrenzen Sie dann den Filter.

Verwenden Automationen die Exportdatei, nennt die Speicherbestätigung diese Automationen und die Folgen der Änderung:

- Eine Änderung an Anzahl oder Reihenfolge der Spalten kann bei **Nur neue und geänderte** alle passenden Buchungen erneut versenden.
- Geänderte ausgegebene Werte können die betreffenden Buchungen erneut versenden.
- Eine Filteränderung kann neue Buchungen einschliessen. Buchungen, die nicht mehr passen, nimmt cordivo beim Empfänger nicht zurück.
- Eine reine Formatänderung löst für sich keinen erneuten Versand im Änderungsmodus aus. **Immer alle** verwendet beim nächsten Lauf das neue Format.

Eine bereits vorbereitete Datei bleibt unverändert. Löschen können Sie die Exportdatei erst, wenn keine Automation sie verwendet.

## Automation für den Versand anlegen

{{% alert title="Der Zeitplan steuert den echten Versand" color="warning" %}}
Stimmen Sie Auswahl, Spalten, Format und Dateinamen zuerst mit dem Empfänger ab. Ein Probelauf schaltet eine aktive Automation nicht in einen Testbetrieb um.
{{% /alert %}}

1. Öffnen Sie die gespeicherte Exportdatei und wählen Sie **Weitere Aktionen → Automation anlegen**.
2. Geben Sie den Namen der Automation an und wählen Sie unter **Welche Buchungen** den Versandmodus: **Nur neue und geänderte** vergleicht die ausgegebenen Exportfelder mit dem eigenen Übertragungsstand dieser Automation; **Immer alle** sendet bei jedem Lauf sämtliche passenden Buchungen. Änderungen an nicht exportierten Feldern lösen allein keinen erneuten Versand im Änderungsmodus aus.
3. Wählen Sie die Verbindung, den **Ordner** und den **Dateinamen**. Die Vorgabe für den Dateinamen ist `export_{Datum:yyyyMMdd}_{Zeit:HHmm}.csv`. Wählen Sie ihn passend zur Häufigkeit: Vorhandene Zieldateien werden nicht überschrieben und können den Versand blockieren.
4. Legen Sie Abstand, tägliches Zeitfenster und Wochentage fest. Möglich sind **1 bis 1440 Minuten** oder **1 bis 24 Stunden** und mindestens ein Wochentag. Ein Zeitfenster über Mitternacht ist nicht zulässig. Prüfen Sie die Vorschau in der Zeitzone der Installation.
5. Wählen Sie **Automation anlegen**. cordivo prüft Verbindung und Ordner. Die Ordnerprüfung schreibt eine temporäre Prüfdatei und versucht sie zu löschen; bei fehlgeschlagener Bereinigung kann sie liegen bleiben.
6. Kontrollieren Sie den nächsten Lauf und später das Ergebnis unter **Automationen**. Der Worker übernimmt den Zeitplan; **Wird eingeplant** bestätigt noch keinen Versand. Verpasste Ausführungstermine werden nicht einzeln nachgeholt.

Exportdatei und Verbindung bleiben an der Automation fest zugeordnet. Für eine andere Zuordnung legen Sie eine neue Automation an. Ordner, Dateiname, Versandmodus und Zeitplan ändern Sie an der bestehenden Automation und speichern sie ausdrücklich. Ist ihr Zeitplan gestört, prüfen Sie die Ursache und verwenden Sie **Zeitplan wiederherstellen**.

### Probelauf der Automation

**Weitere Aktionen → Probelauf** zeigt, was diese Automation mit den gespeicherten Einstellungen senden würde, ohne eine Buchungsdatei hochzuladen oder Buchungen als übertragen zu markieren. Vorschau und Download enthalten höchstens die ersten **200 Buchungen**, gegebenenfalls mit Kopfzeile; sie sind bei grösserer Auswahl kein vollständiger Export.

Existiert bereits eine offene Zustellung, verwendet der Probelauf deren vorbereitete Datei statt einer Neuberechnung. Das unterscheidet ihn von Vorschau und **Jetzt herunterladen** an der Exportdatei.

## Betrieb und Verlauf prüfen

Unter **Automationen** sehen Sie die einzelnen Zustände. Die Zahl am Navigationseintrag zählt Automationen, die Aufmerksamkeit benötigen, nicht alle eingerichteten Automationen. Öffnen Sie die betroffene Automation und beachten Sie den angezeigten Grund und ihren **Verlauf**.

- **Aktiv** ist kein Nachweis einer fachlich verarbeiteten Datei. Auch ein erfolgreicher Lauf kann nichts Neues gefunden haben. Prüfen Sie für den Dateiversand zusätzlich die Übertragungsangaben.
- Ein Warnhinweis kann einen einzelnen frischen Fehllauf, übersprungene Buchungen oder durch `?` ersetzte Zeichen betreffen. Prüfen Sie Zuordnungen und Zeichenkodierung.
- **Fehler** kann nach zwei Fehlläufen nacheinander, bei einem länger als eine Stunde bestehenden einzelnen Fehllauf, bei ausgebliebenen Läufen oder gestörtem Zeitplan erscheinen. Ein alter Erfolg hebt den aktuellen Fehler nicht auf.
- Beachten Sie auch **Pausiert**, eine unvollständige Exportdatei, eine getrennte Verbindung und **Trennung ausstehend**. Diese Zustände sind keine Zustellbestätigung.

### Verlauf eingrenzen

Der Verlauf von Verbindungen, Automationen und Exportdateien beginnt mit **Letzte 7 Tage**. Das gilt auch für die kurze Verlaufsvorschau an einer Automation oder Exportdatei. **In diesem Zeitraum gibt es keine Einträge.** bedeutet deshalb nicht, dass noch nie etwas geschehen ist.

Öffnen Sie für ältere Einträge den **Verlauf** beziehungsweise **Ganzer Verlauf**. Auch **Ganzer Verlauf** beginnt mit den letzten sieben Tagen. Wählen Sie **Letzte 30 Tage**, **Letzte 90 Tage** oder **Alle Einträge** und bei Bedarf **Alle**, **Fehler** oder **Änderungen**. **Alle Einträge** umfasst nur die noch aufbewahrten Einträge. Bei vielen Treffern blättern Sie im Verlauf weiter. Die Auswahl bleibt auch bei leerem Zeitraum erreichbar.

### Fehlgeschlagene oder unklare Zustellung

Eine vorbereitete Datei bleibt nach einem fehlgeschlagenen Versand erhalten. Der nächste zulässige Lauf verwendet **dieselbe Datei mit demselben Namen**; neue Buchungen kommen erst in eine nachfolgende Datei. Änderungen an Spalten oder Format verändern die vorbereitete Datei nicht.

Kann cordivo nicht erkennen, ob die Datei angekommen ist, prüft es die Zustellung. Fordert die Seite eine Bestätigung, klären Sie beim Empfänger den angegebenen Dateinamen und den angezeigten ursprünglichen Zielort. Wählen Sie erst danach **Ist angekommen** oder **Ist nicht angekommen**. Bis zur Klärung wird keine weitere Datei gesendet. **Ist nicht angekommen** gibt die Datei zur erneuten Zustellung frei.

{{% alert title="Keine Zustellung auf Verdacht bestätigen" color="warning" %}}
Eine falsche Bestätigung kann eine benötigte Wiederholung verhindern oder eine Doppelzustellung auslösen. **Prozess ist gestoppt** beendet keinen Prozess. Bestätigen Sie dies nur, wenn das Betriebsteam geprüft hat, dass der angezeigte Prozess tatsächlich gestoppt ist.
{{% /alert %}}

## Zugangsdaten oder Ziel ändern

Unter **Zugangsdaten** an der Verbindung bleibt der Benutzername lesbar. Gespeicherte Passwörter, private Schlüssel und Passphrasen können Sie nicht anzeigen lassen; die Seite zeigt stattdessen, wer sie wann gesetzt hat. Verwenden Sie **Ersetzen** und **Prüfen und ersetzen**. Erst eine erfolgreiche Prüfung ersetzt die bisherigen Werte.

Verbindungseinstellungen ändern Sie an der Verbindung über **Server → Ändern**. Ein Serverwechsel beziehungsweise ein neu bestätigter Server-Schlüssel verlangt neue Zugangsdaten. Klären Sie Schlüsselwechsel mit dem Betreiber; vertrauen Sie keinem neuen Schlüssel allein wegen eines fehlgeschlagenen Exports.

{{% alert title="Gemeinsame Verbindung und offene Dateien beachten" color="warning" %}}
Eine Verbindungsänderung betrifft alle darauf laufenden Automationen. Pausieren Sie die betroffenen Automationen und klären Sie offene Zustellungen mit dem Empfänger, bevor Sie Server, Benutzer oder den Ordner einer Automation ändern. Vor Beginn der abschliessenden Veröffentlichung kann eine vorbereitete Datei das neu gespeicherte Ziel verwenden. Hat die Veröffentlichung begonnen, bleibt die Klärung an den ursprünglichen Ort gebunden; nach einem Server- oder Kontowechsel kann eine Empfängerbestätigung erforderlich sein. Warten Sie laufende Schritte ab. Pausieren und Zielwechsel sind kein zuverlässiger Rückruf.
{{% /alert %}}

## Pausieren, löschen oder trennen

- **Pausieren** an einer Automation unterbindet neue Sendeschritte und behält wartende Arbeit. Andere Automationen derselben Verbindung laufen weiter. Eine begonnene Zustellung kann noch abgeschlossen oder geprüft werden; Pausieren ruft keine versandte Datei zurück.
- **Fortsetzen** zeigt die wartende Arbeit. Die Automation bearbeitet sie beim nächsten geplanten Lauf, nicht sofort beim Bestätigen.
- **Automation löschen** betrifft nur diese Automation. Prüfen Sie die Bestätigung auf vorbereitete Dateien, die dabei verworfen werden. Laufende oder ungeklärte Zustellungen müssen zuerst beendet beziehungsweise geklärt werden.
- **Trennen** an der Verbindung betrifft alle ihre Automationen. Die Bestätigung nennt sie und die vorbereiteten Dateien, die verworfen werden. Temporäre Dateien können auf dem Server verbleiben. Bei einer laufenden oder ungeklärten Zustellung bleibt die Verbindung auf **Trennung ausstehend**. Sie lässt keine neuen Dateien zu, kann die begonnene Zustellung aber noch am ursprünglichen Ort klären. Klären Sie die angezeigten Verpflichtungen und führen Sie danach **Trennen** erneut aus.

{{% alert title="Neue Automation hat einen eigenen Übertragungsstand" color="warning" %}}
Eine neue Automation übernimmt nicht den Übertragungsstand einer anderen Automation, auch nicht bei derselben Exportdatei und Verbindung. Bereits versandte passende Buchungen können erneut gesendet werden. Stimmen Sie Umstellungen und den Umgang mit Doppelzustellungen vorher mit dem Empfänger ab.
{{% /alert %}}

## Zahlungsverbindung und Erstattungen prüfen

Unter **Einstellungen → Austausch → Integrationen** öffnen Sie die Verbindung **Zahlungsanbieter (Simulator)**. Zum Verbinden steht sie unter **Connector verbinden** zur Auswahl. Eine Verbindung allein erzeugt keine bezahlte Buchung; das Bezahlen beim Buchen und echte Zahlungsanbieter werden durch diesen Simulator nicht eingerichtet.

- **Verlauf** zeigt die gespeicherten Anfragen zur Erstattung und ihre Ergebnisse. Wiederholte Anfragen zur Klärung einer offenen Erstattung sind nicht gleichbedeutend mit mehrfacher Erstattung. Prüfen Sie zusätzlich den [Erstattungs- und Buchungsstand]({{< relref "3VROOMS-Module/PlaceMe/_index.md#erstattungsstand-und-nächste-aktion" >}}).
- **Trennen** annulliert keine Buchungen und erstattet nicht automatisch. Solange noch eine Zahlung erstattbar oder eine Erstattung offen ist, bleibt die Verbindung auf **Trennung ausstehend**. Sie nimmt keine neuen Zahlungen an, ermöglicht aber weiterhin die Erstattung beim Annullieren der betreffenden Buchung.
- Eine frühere Änderung von Typ oder Vorauszahlungseinstellung des Zahlungsanbieters hebt dessen bestehende Zahlungsverpflichtungen nicht auf. Für über diese Verbindung bezahlte Buchungen bleibt die ursprüngliche Verbindung für die Erstattung und die ausstehende Trennung massgebend. Prüfen Sie den gespeicherten Zahlungsweg statt allein die heutige Anbieterart; ändern Sie die Zuordnung nicht als Wiederholungsversuch.
- **Noch erstattbar** und **Erstattung offen** zeigen Anzahl und Beträge je Währung. Klären Sie offene Fälle an der jeweiligen Buchung. Bleibt eine bereits erstattete Buchung wegen einer Änderung im alten ROOMS gesperrt, hält sie auch die Trennung auf; ziehen Sie den Support bei.
- Sobald die letzte Erstattung mit ihrer Annullierung abgeschlossen ist und nichts mehr offen oder erstattbar ist, wird die reine Zahlungsverbindung automatisch getrennt. Wird danach weiterhin **Trennen** angeboten, führen Sie die Aktion erneut aus und prüfen den Zustand **Getrennt**.

{{% alert title="Simulator ist kein Zahlungsdienst" color="warning" %}}
Erfolgsmeldungen, Beträge und Verlauf dieses Connectors beschreiben nur den simulierten Ablauf. Sie bestätigen weder eine echte Zahlung noch eine Geldgutschrift. Verwenden Sie sie nicht als Beleg gegenüber Kundinnen und Kunden.
{{% /alert %}}

## Anbindungen des alten ROOMS ansehen

**Betreibt noch das alte Rooms** zeigt bestehende Anbindungen schreibgeschützt. Sie können dort Hinweise zu Warteschlangen, Diensten und Läufen prüfen, diese Anbindungen aber nicht als neue Connector-Verbindungen bearbeiten oder übernehmen.

**Zuletzt übertragen: Unbekannt** bedeutet nicht, dass nie etwas übertragen wurde. Ein letzter Dienstlauf oder eine leere Warteschlange ist umgekehrt kein Zustellnachweis. Outlook-Warteschlangen können über mehrere Abgleichsmodi gemeinsam gezählt sein. Verwenden Sie zusätzlich die zuständige Betriebsüberwachung; die Übersicht ersetzt weder eine Empfängerprüfung noch die Einrichtung der bestehenden Anbindung.
