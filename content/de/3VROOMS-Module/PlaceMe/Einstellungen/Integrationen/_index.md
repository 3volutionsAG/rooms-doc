---
title: "Integrationen verbinden und überwachen"
linkTitle: "Integrationen"
weight: 30
description: 'Buchungen per SFTP exportieren, Auswahl und Felder prüfen, Übertragungen überwachen und Fehler klären'
---

Unter **Integrationen** verbinden Sie ROOMS mit anderen Systemen und überwachen die Übertragungen. Ein **Connector** ist die verfügbare Anbindungsart; eine **Integration** ist Ihre eingerichtete Verbindung. **Dateiaustausch (SFTP)** exportiert Buchungen nach Zeitplan als Datei auf einen SFTP-Server. Sie können mehrere getrennt benannte Verbindungen einrichten.

## Voraussetzung

- Globale Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26); siehe [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).
- Für SFTP: Server und Port, vorhandener beschreibbarer Zielordner, Benutzer sowie Passwort oder privater Schlüssel. Beschaffen Sie den Fingerabdruck des Server-Schlüssels beim Betreiber zum Abgleich.
- Das Betriebsteam stellt die [gemeinsame Konfiguration]({{< relref "Betrieb/Installation/Konfig-Files/_index.md" >}}), den laufenden RoomsPro Worker und den Netzwerkzugriff zum Zielserver sicher.

{{% alert title="Datenumfang mit dem Empfänger abstimmen" color="warning" %}}
Die Buchungsauswahl einer Integration ist nicht auf Ihre persönlichen Buchungs-Sichtrechte beschränkt. Begrenzen Sie die Filter und Exportspalten auf die vereinbarten Daten. **In Übersichten ansehen** zeigt dagegen nur die Buchungen, die Sie persönlich sehen dürfen, und auch bereits übertragene passende Buchungen. Diese Liste ist deshalb kein vollständiger Nachweis des nächsten Dateiinhalts.
{{% /alert %}}

## Wo finde ich die Integrationen?

Öffnen Sie **Einstellungen → Integrationen** in der Gruppe **System**, auf dem Telefon über **Mehr → Einstellungen**. Wählen Sie eine Verbindung aus. Die Register heissen **Übertragungen**, **Auswahl und Felder**, **Zeitplan**, **Datei**, **Zugangsdaten** und **Verlauf**.

Die angegebene **Zeitzone der Installation** gilt für Integrationsanzeigen, relative Filtertage wie **Heute**, Zeitpläne und die Datums-/Zeitplatzhalter im Dateinamen. Sie ist unabhängig von Ihrer Profilzeitzone. Eine ausdrücklich konfigurierte Datumsumformung kann stattdessen die Zeitzone der Ressource oder UTC verwenden.

## Dateiaustausch einrichten

Stimmen Sie Auswahl, Spalten, Dateiformat und Dateinamen zuerst mit dem Empfänger ab. Richten Sie den produktiven Zeitplan erst nach der Prüfung ein: Eine aktive Verbindung allein enthält noch keine Exportspalten und keinen Zeitplan.

1. Wählen Sie **Connector verbinden**, dann unter **Dateien und Schnittstellen** den Connector **Dateiaustausch (SFTP)**.
2. Geben Sie **Name**, **Server**, **Port** (Vorgabe `22`), **Zielordner** und **Benutzer** ein. Verwenden Sie entweder **Passwort** oder **Privater Schlüssel**, nicht beides. Ein geschützter privater Schlüssel benötigt zusätzlich die **Passphrase**.
3. Wählen Sie **Verbinden**. Vergleichen Sie bei **Diesem Server vertrauen?** den angezeigten Fingerabdruck mit der unabhängig erhaltenen Angabe des Betreibers. Bestätigen Sie erst dann **Vertrauen und verbinden**. Die Prüfung testet Anmeldung und Schreibzugriff im Zielordner. Sie schreibt eine temporäre Prüfdatei und versucht sie zu löschen, exportiert aber keine Buchungen. Bei fehlgeschlagener Bereinigung kann diese Prüfdatei liegen bleiben.
4. Legen Sie unter **Auswahl und Felder** die Buchungen und Exportspalten fest und wählen Sie **Speichern**. Beachten Sie die [Auswahlregeln](#auswahl-und-felder).
5. Stellen Sie unter **Datei** das vereinbarte Format und den Dateinamen ein und speichern Sie die Änderungen. Führen Sie einen [Probelauf](#datei-und-probelauf) aus und prüfen Sie den heruntergeladenen Ausschnitt mit dem Empfänger.
6. Legen Sie unter **Zeitplan** Abstand, tägliches Zeitfenster und Wochentage fest. Prüfen Sie die Vorschau und wählen Sie **Speichern**. Kontrollieren Sie anschliessend unter **Übertragungen** den nächsten Lauf und später das Ergebnis.

## Auswahl und Felder

Filter bestimmen, welche Buchungen passen. Ohne Filter besteht keine zusätzliche Filtereinschränkung. Personenabhängige Kriterien wie die aktuelle Person oder die eigene Teilnahme sind für Integrationen nicht zulässig.

{{< bootstrap-table "table table-striped" >}}
| Auswahl | Bedeutung |
| --- | --- |
| **Alle passenden** | Jeder Lauf überträgt sämtliche aktuell passenden Buchungen. |
| **Nur neue oder geänderte** | Der Export vergleicht die ausgewerteten Exportfelder mit seiner letzten Übertragung. Eine Änderung an einem nicht exportierten Buchungsfeld löst allein keine erneute Übertragung aus. |
{{< /bootstrap-table >}}

Legen Sie mindestens eine Spalte an und ordnen Sie die Spalten in der vom Empfänger erwarteten Reihenfolge an. Als Quelle stehen **Angabe**, **Fester Wert** und **Übersetzung** zur Verfügung. Prüfen Sie Umformungen und Beispielwerte. Legen Sie bei einer Übersetzung den Umgang mit nicht zugeordneten Werten fest: Ein Ersatzwert füllt das Feld; **Buchung überspringen** lässt die ganze Buchung aus der Datei weg.

Speichern Sie ausdrücklich mit **Speichern**. Die Auswahl- und Feldvorschau hilft beim Bearbeiten; der Dateiprobelauf verwendet dagegen den gespeicherten Stand.

## Datei und Probelauf

Unter **Datei** stellen Sie **Trennzeichen**, **Zeichenkodierung**, **Zeilenende**, die optionale **Kopfzeile mit den Namen der Spalten** und den **Dateinamen** ein. Die Vorgaben sind Semikolon, UTF-8 ohne BOM, Windows-Zeilenende (CRLF), keine Kopfzeile und `export_{Datum:yyyyMMdd}_{Zeit:HHmm}.csv`.

Wählen Sie Dateinamen passend zur Häufigkeit und zur Verarbeitung beim Empfänger. Vorhandene Zieldateien werden nicht überschrieben. Ein Name, der beim nächsten Lauf bereits vorhanden ist, kann die Zustellung blockieren.

**Probelauf** unter **Übertragungen** öffnet **Datei** und startet dort die Prüfung. Der Probelauf verwendet gespeicherte Einstellungen und Feldzuordnungen, lädt keine Buchungsdatei auf den SFTP-Server und markiert keine Buchungen als übertragen. Vorschau und Download enthalten höchstens die ersten **200 Buchungen**, gegebenenfalls mit Kopfzeile. Das ist bei grösserer Auswahl keine vollständige Exportdatei.

Existiert bereits eine offene Zustellung, zeigt der Probelauf deren vorbereitete Datei. Er berechnet dann nicht eine neue Datei mit den inzwischen geänderten Einstellungen. Der Probelauf ist kein Schalter zwischen Test- und Produktivbetrieb: Der gespeicherte Zeitplan steuert die echten Übertragungen.

## Zeitplan

Wählen Sie einen Abstand von **1 bis 1440 Minuten** oder **1 bis 24 Stunden**, ein tägliches Zeitfenster und mindestens einen Wochentag. Ein Zeitfenster über Mitternacht ist nicht zulässig. Prüfen Sie die Vorschau in der Zeitzone der Installation vor **Speichern**.

Der Worker übernimmt den gespeicherten Zeitplan. **Wird gleich eingeplant** ist noch kein bestätigter Versand. Verpasste Ausführungstermine werden nicht einzeln nachgeholt. Ist der Zeitplan ausserhalb von **Integrationen** angehalten worden oder fehlt er, verwenden Sie nach Prüfung **Zeitplan wiederherstellen** im Register **Zeitplan**.

## Betrieb und Verlauf prüfen

Unterscheiden Sie den Verbindungszustand **Aktiv** oder **Pausiert** vom Ergebnis der einzelnen Übertragung:

{{< bootstrap-table "table table-striped" >}}
| Anzeige | Bedeutung und nächster Schritt |
| --- | --- |
| **In Ordnung** | Der letzte Lauf war erfolgreich; dabei kann es auch nichts Neues zu übertragen gegeben haben. Prüfen Sie für eine tatsächlich versandte Datei zusätzlich **Zuletzt übertragen** und die Datensatzangaben. |
| **Warnung** | Beispielsweise wurden Buchungen wegen einer Wertetabelle übersprungen oder nicht darstellbare Zeichen durch `?` ersetzt. Prüfen Sie den angezeigten Grund, die Zuordnung und die Zeichenkodierung. |
| **Fehler** | Prüfen Sie den Grund, den letzten Versuch und den Zeitplan. Auch zwei geplante Läufe ohne erfolgreichen Lauf können als Fehler erscheinen. Ein alter Erfolg hebt einen aktuellen Fehler nicht auf. |
| **Unbekannt** | Beispielsweise liegt noch kein Laufergebnis vor oder die Integration ist pausiert. Das bestätigt keine erfolgreiche Zustellung. |
{{< /bootstrap-table >}}

Unter **Übertragungen** sehen Sie unter anderem **Letzter Erfolg**, **Letzter Versuch**, **Letzter Fehler**, **Fehler nacheinander** und den nächsten Lauf. **Verlauf** hilft, Fehler und Änderungen zeitlich einzuordnen. Ein erfolgreicher SFTP-Transfer bestätigt nicht, dass das Empfängersystem die Datei fachlich verarbeitet hat.

### Fehlgeschlagene oder unklare Zustellung

Eine vorbereitete Datei bleibt nach einem fehlgeschlagenen Versand erhalten. Der nächste zulässige Lauf sendet **dieselbe Datei mit demselben Namen** erneut; neue Buchungen kommen erst in eine nachfolgende Datei. Änderungen an Spalten oder Dateiformat verändern die bereits vorbereitete Datei nicht.

Kann cordivo nach einem Verbindungsabbruch nicht erkennen, ob die Datei angekommen ist, prüft es zunächst die Zustellung. Fordert die Seite eine Bestätigung, klären Sie beim Empfänger den angegebenen Dateinamen und wählen erst danach **Ist angekommen** oder **Ist nicht angekommen**. Bis zur Klärung wird nichts Weiteres gesendet. **Ist nicht angekommen** gibt die Datei zur erneuten Zustellung frei.

{{% alert title="Keine Zustellung auf Verdacht bestätigen" color="warning" %}}
Eine falsche Bestätigung kann eine benötigte Wiederholung verhindern oder eine Doppelzustellung auslösen. **Prozess ist gestoppt** beendet keinen Prozess. Bestätigen Sie dies nur, wenn das Betriebsteam geprüft hat, dass der angezeigte Prozess tatsächlich gestoppt ist.
{{% /alert %}}

Ändert sich der Server-Schlüssel, klären Sie den Wechsel mit dem Betreiber. Vertrauen Sie keinem neuen Schlüssel allein deshalb, weil ein Export fehlschlägt.

## Zugangsdaten oder Verbindung ändern

Unter **Zugangsdaten** bleibt der Benutzername lesbar. Gespeicherte Passwörter, private Schlüssel und Passphrasen können Sie nicht anzeigen lassen; die Seite zeigt stattdessen, wer sie wann gesetzt hat. Verwenden Sie **Ersetzen**, geben Sie die neuen Zugangsdaten ein und wählen Sie **Prüfen und ersetzen**. Erst eine erfolgreiche Prüfung ersetzt die bisherigen Werte. Schlägt die Anmeldung fehl, gelten die bisherigen Zugangsdaten weiter.

Verbindungseinstellungen ändern Sie über **Weitere Aktionen → Einstellungen ändern**. Ein Serverwechsel beziehungsweise ein neu bestätigter Server-Schlüssel verlangt neue Zugangsdaten.

{{% alert title="Offene Dateien vor einem Zielwechsel klären" color="warning" %}}
Pausieren Sie die Integration und prüfen Sie offene Zustellungen mit dem Empfänger, bevor Sie Server oder Zielordner ändern. Eine bereits vorbereitete Datei verwendet beim nächsten Versand das neu gespeicherte Ziel, solange ihre abschliessende Umbenennung noch nicht begonnen hat. Hat diese begonnen, wird die Zustellung am bisherigen Ziel geklärt. Eine Änderung kann eine unmittelbar bevorstehende Veröffentlichung nicht zuverlässig zurückhalten. Warten Sie deshalb laufende Schritte ab und verlassen Sie sich nicht auf einen Zielwechsel als Abbruch.
{{% /alert %}}

## Pausieren, fortsetzen oder trennen

- **Pausieren** unterbindet neue Sendeschritte und behält wartende Arbeit. Eine bereits begonnene Zustellung kann noch abgeschlossen oder geprüft werden. Pausieren ruft keine bereits versandte Datei zurück.
- **Fortsetzen** zeigt die wartende Arbeit beziehungsweise offene Datei. Sie wird beim nächsten geplanten Lauf weiterbearbeitet, nicht sofort beim Bestätigen.
- **Weitere Aktionen → Trennen** entfernt die Verbindung aus der Liste und löscht ihre Zugangsdaten. Vorbereitete, noch nicht zugestellte Dateien werden verworfen; temporäre Dateien können auf dem Zielserver verbleiben. Laufende oder ungeklärte Zustellungen können das Trennen verhindern. Die Integration wird dabei pausiert; klären Sie die Zustellung beziehungsweise warten Sie den Lauf ab und versuchen Sie das Trennen erneut.

{{% alert title="Neu verbinden beginnt eine eigene Exporthistorie" color="warning" %}}
Eine neue Verbindung zum selben Empfänger übernimmt nicht den Übertragungsstand der getrennten Integration. Bereits versandte passende Buchungen können erneut gesendet werden. Stimmen Sie die Umstellung und den Umgang mit Doppelzustellungen vorher mit dem Empfänger ab.
{{% /alert %}}

## Anbindungen des alten ROOMS ansehen

**Betreibt noch das alte Rooms** zeigt bestehende Anbindungen schreibgeschützt. Sie können dort Hinweise zu Warteschlangen, Diensten und Läufen prüfen, diese Anbindungen aber nicht als neue Connector-Verbindungen bearbeiten oder übernehmen.

**Zuletzt übertragen: Unbekannt** ist keine Aussage, dass nie etwas übertragen wurde. Ein letzter Dienstlauf oder eine leere Warteschlange ist umgekehrt kein Zustellnachweis. Outlook-Warteschlangen können über mehrere Abgleichsmodi gemeinsam gezählt sein. Verwenden Sie für die Fehlerklärung zusätzlich die zuständige Betriebsüberwachung; die Übersicht ersetzt weder eine Empfängerprüfung noch die Einrichtung der bestehenden Anbindung.
