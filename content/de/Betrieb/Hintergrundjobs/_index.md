---
title: "Hintergrundjobs prüfen"
linkTitle: "Hintergrundjobs"
weight: 30
description: "Hintergrundjobs überwachen, einzelne Läufe auslösen und Risiken von Eingriffen in die Planung beachten."
---

**RoomsPro.Worker** führt die eingerichteten Service-Sessions, wiederkehrende Hintergrundjobs und einzelne Aufträge aus. Dazu gehören Synchronisation, Subscription-Erneuerungen, Benachrichtigungen und Datenbereinigung. Betreiben Sie genau einen Worker pro Installation. Die About-Seite eignet sich für die Kontrolle und einzelne Eingriffe. Das Dashboard zeigt zusätzlich Trigger und Ausführungshistorie.

## Cordivo und ROOMS unterscheiden

Die nachfolgenden Service-Session- und About-Anweisungen gelten für **ROOMS 4.31**. **Cordivo Worker** führt keine klassischen Service-Sessions aus. Damit laufen dort weder Mailversand noch der laufende Outlook-Abgleich, Teams-Verarbeitung, Lektionsimporte oder die alten Importe und Exporte. Eine sichtbare Versandoption oder ein alter Kalenderstatus bestätigt keine Verarbeitung.

Cordivo führt seine Buchungsdienste für Ablauf, No-show und automatische Verlängerung, Aufbewahrung, Aufträge und eigene Automationen getrennt aus. Auch die Nachführung zusammengelegter Räume ist ein eigener Hintergrundjob. Kontrollieren Sie für Cordivo den [Dienst und seinen lokalen Health Check]({{< relref "Betrieb/Installation/Cordivo/_index.md#betrieb-prüfen" >}}), die Jobausführungen und das tatsächliche fachliche Ergebnis. Verwenden Sie die ROOMS-Session-Konfiguration nicht zur Aktivierung fehlender Cordivo-Funktionen.

## Voraussetzung

Für das Dashboard benötigen Sie eine Anmeldung und das globale Recht **Darf Konfiguration Datenimport verwalten** (ID 29). Dieses Recht erlaubt auch Eingriffe in die Jobplanung. Es ist kein reiner Lesezugriff.

{{% alert title="Zugriff gezielt vergeben" color="warning" %}}
Berechtigte Personen können Jobs manuell auslösen, pausieren, umplanen und löschen. Sie können auch die Daten wartender Auslöser einsehen. Diese können vertrauliche Angaben aus Synchronisationsbenachrichtigungen enthalten. Geben Sie das Recht nur Personen, die diese Betriebsaufgaben ausführen dürfen. Schwärzen Sie solche Daten in Screenshots und Support-Anfragen.
{{% /alert %}}

## Wo finde ich das Dashboard?

Öffnen Sie **`/jobs`** an der öffentlichen Adresse von RoomsPro.Web, beispielsweise `https://<roomspro-adresse>/jobs`. Gehört ein Installations-Unterpfad zur Adresse, bleibt dieser vor `/jobs` erhalten.

Das Quartz-Dashboard zeigt Jobs, ihre Auslöser (**Trigger**), Ausführungen und Worker-Knoten. Ein Trigger bestimmt, wann ein Job ausgeführt wird. Das Dashboard liest und bearbeitet die gemeinsame Planung. Den Worker können Sie dort weder starten noch herunterfahren.

## Services auf der About-Seite prüfen

Öffnen Sie in ROOMS **Einstellungen → System → About**, Abschnitt **Services**. Dafür benötigen Sie das globale Recht **Darf Konfiguration System verwalten** (ID 26). Für den Navigationspunkt **Einstellungen** ist zusätzlich **Darf Sektion 'Einstellungen' nutzen** (ID 105) erforderlich. Das Dashboard-Recht ID 29 ersetzt diese Rechte nicht.

Die Tabelle enthält Service-Sessions und wiederkehrende RoomsPro-Jobs. Die Spalten und Aktionen sind auch in der deutschen Oberfläche englisch beschriftet:

| Anzeige | Bedeutung |
|---|---|
| **Schedule** | Regulärer Zeitplan der Aufgabe. |
| **Last run** | Letzter protokollierter Lauf. Beim Darüberfahren mit der Maus erscheint dessen Zusammenfassung. Automatische Session-Prüfläufe ohne Arbeit werden nicht protokolliert. Ein alter oder leerer Wert beweist deshalb keinen Stillstand. |
| **Next run** | Nächster geplanter Lauf, gegebenenfalls auch eine zusätzliche Ausführung. |
| **Running** | Eine Ausführung läuft. |
| **Paused** | Die reguläre Ausführung ist pausiert. Die Pause bleibt nach einem Worker-Neustart erhalten. |
| **Failed** mit Zeitangabe | Der letzte protokollierte Lauf ist fehlgeschlagen und liegt weniger als 15 Minuten zurück. Beim Darüberfahren erscheint die Fehlermeldung. Das spätere Verschwinden dieser Anzeige allein bestätigt keine Fehlerbehebung. |
| **Collaboration licence missing** | Die erforderliche Collaboration-Lizenz fehlt. Die betroffene Synchronisations-Session führt ihre Arbeit nicht aus. Prüfen Sie die Lizenz und starten Sie den Worker nach einer Lizenzänderung neu. |

Mehrere Zustände können gleichzeitig angezeigt werden. Aktualisieren Sie die Seite für einen neuen Stand.

### Systemdienste

Systemdienste laufen in jeder Installation, ohne separate Aktivierung als Service-Session. Sie erledigen nur anstehende Arbeit. Auf der About-Seite steht bei diesen Aufgaben **Run now**, aber keine Aktion **Pause** zur Verfügung:

| Aufgabe | Zweck | Regulärer Zeitplan |
|---|---|---|
| **ExpireTemporaryBookingsJob** | Temporäre Buchungen nach Ablauf ihrer Bestätigungsfrist annullieren. Die Buchung bleibt mit Verlauf erhalten. | Jede Minute |
| **MarkMissedCheckInsJob** | Laufende Buchungen ohne Check-in nach der Karenzzeit als No-Show **fehlender Check-in** annullieren. Ressource und eine Gruppe der organisierenden Person müssen Check-in nutzen. | Jede Minute |
| **AutoExtendBookingsJob** | Buchungen mit eingerichteter automatischer Verlängerung verlängern; spätestens am Ende des Kalendertages oder vor der nächsten Buchung stoppen. | Jede Minute |
| **RemindMandatoryBookingQuestionsJob** | Erinnerungen an die erstellende Person für offene, bereits fällige Pflichtfragen vorbereiten, sofern die Mail- und Benachrichtigungseinstellungen dies erlauben. | Täglich um 06:00 Uhr |
| **RefreshSystemInformationJob** | Systeminformationen und Lizenzzahlen des Workers aktualisieren. | Alle fünf Minuten |
| **RefreshTimeZonesJob** | Zeitzonen und Zeitumstellungen abgleichen. | Sonntags um 04:00 Uhr |

Die Zeitangaben beziehen sich auf die Zeitzone des gespeicherten Triggers. Eine minütliche Prüfung ist keine garantierte Abschlussfrist: Worker-Ausfälle, Validierungsfehler und Wiederholungen können die Verarbeitung verzögern. Temporäre Buchungen ohne eingerichtete Bestätigungsfrist laufen nicht automatisch ab. Fällige temporäre Buchungen können auch nach längerer Unterbrechung verarbeitet werden. Dabei gelten die üblichen Annullationsfolgen, einschliesslich allfälliger Benachrichtigungen und Kalendersynchronisation; die Verarbeitung wartet nicht auf eine manuelle Freigabe im Dashboard.

Bei Serien prüfen die drei minütlichen Buchungsdienste jeden fälligen Termin einzeln: Ein verpasster Check-in annulliert nur diesen Termin, der Fristablauf nur die betreffende temporäre Buchung, und eine automatische Verlängerung ändert nur das Ende des betroffenen Termins. Andere Termine der Serie bleiben unverändert. Bei funktionierendem Outlook-Abgleich bleibt nach No-Show der Besprechungstermin ohne Raum erhalten. Eine Annullierung zum Fristablauf veranlasst dagegen die Entfernung des einzelnen Outlook-Vorkommens, sofern dieses verknüpft ist und kein Rückabgleich aussteht. Prüfen Sie den betroffenen Termin und die Raumbelegung nach der Verarbeitung. Eine fehlende Kalenderverknüpfung wird durch diese Aktionen nicht automatisch repariert.

**Automatische Verlängerung während eines Outlook-Rückabgleichs:** Werden Änderungen aus Outlook übernommen und ist dies der einzige Hinderungsgrund, wartet die automatische Verlängerung auf den Abschluss des Abgleichs. Bei einer Serie kann auch ein ausstehender Rückabgleich eines anderen Termins die Verlängerung aufhalten. Nach dem Abgleich wird nur der fällige Termin verlängert, sofern sein geplantes neues Ende noch in der Zukunft liegt. Ist dieses Ende bereits erreicht, entfällt die Verlängerung. Diese Grenze gilt auch nach einer Worker-Unterbrechung; eine vollständig vergangene Verlängerung wird nicht nachgeholt.

Wartet eine fällige Verlängerung mindestens **20 Minuten** auf den Rückabgleich, schreibt der Worker einmal pro wartender Verlängerung einen Fehler mit der Buchungs-ID ins Log. Die Meldung beendet das Warten nicht und bestätigt keine erfolgreiche Verlängerung. Läuft der mögliche Verlängerungszeitraum vorher ab, entfällt die Verlängerung mit einem Informationseintrag statt dieser Fehlermeldung. Prüfen Sie bei ausbleibender Verlängerung den Kalenderabgleich, das gespeicherte Buchungsende und die Raumbelegung; ziehen Sie bei anhaltenden Abweichungen den Support bei.

Fristablauf temporärer Buchungen und No-Show-Verarbeitung warten nicht allein wegen eines laufenden Rückabgleichs. Eine abgelaufene temporäre Buchung kann deshalb in ROOMS bereits annulliert sein, während ihre Entfernung in Outlook unterbleibt. Prüfen Sie in diesem Fall beide Systeme.

**Buchungen mit Teams-Meeting:** Auch diese Buchungen werden nach den jeweiligen Ablauf-, Check-in- und Verlängerungsregeln verarbeitet. Die Anpassung des Meetings erfolgt getrennt im Hintergrund. Bei einer mit Outlook verknüpften Buchung gelten die bestehenden Kalenderabgleichsregeln. Für ein eigenständiges Meeting ohne Outlook-Verknüpfung benötigt ROOMS einen eingerichteten und laufenden [Teams-Dienst]({{< relref "Betrieb/TeamsIntegration/_index.md#teams-ohne-exchange-synchronisation" >}}) und ein bereits vorhandenes Meeting mit gespeicherter ID. Ohne diesen Dienst kann die Buchung annulliert oder verlängert sein, während das eigenständige Meeting unverändert bleibt. Ein fehlendes Meeting wird durch diese Aktionen nicht nachträglich erstellt. Prüfen Sie deshalb Buchung und Meeting getrennt; eine gespeicherte Buchungsänderung bestätigt keine erfolgreiche Anpassung in Teams.

**Anlass- und Lektionsbuchungen sowie mobiles Equipment:** Die drei minütlichen Buchungsdienste verarbeiten auch diese Buchungen, soweit die jeweilige Aktion zulässig ist. Die Annullierung einer einzelnen Anlassbuchung annulliert weder den Anlass noch dessen übrige Buchungen oder Anmeldungen. Wird die letzte gültige Buchung einer Lektion annulliert, wird deren Raum- und Anlasszuordnung aufgehoben; die Lektion bleibt bestehen. Die automatische Verlängerung von Anlass- und Lektionsbuchungen verwendet die Rechte der beim Auftrag gespeicherten Person, ersatzweise der erstellenden Person. Lektionsvorgaben können eine Verlängerung verhindern. Bei DidacAdmin-Lektionen mit Jobmanager-Lizenz ist No-Show ausgeschlossen, auch bei fehlendem Check-in; der Fristablauf einer temporären Buchung wird getrennt geprüft. Bei mobilem Equipment stoppt die Verlängerung vor der nächsten Belegung desselben Stücks, auch wenn es dort mit einem Raum gebucht ist. Prüfen Sie nach der Verarbeitung die tatsächliche Belegung und bei Lektionen auch die Zuordnung im Jobmanager.

{{% alert title="Automatische Buchungsaktionen prüfen" color="warning" %}}
Die automatische Annullation, No-Show-Verarbeitung und Verlängerung bearbeiten nur Buchungen, die RoomsPro für die jeweilige Aktion zulässt.

Rechnungs- und Kostenstellenzahlungen können mitverarbeitet werden, wenn **Zahlungen in Cordivo** passend zur Verrechnung der Installation für den Ressourcentyp eingerichtet ist. No-Show und Fristablauf stornieren die Zahlung und können eine Gebührenzahlung erzeugen; eine exportierte Zahlung wird für die Gegenbuchung bereitgestellt. Eine automatische Verlängerung führt Preis und Zahlung wie eine Zeitänderung nach, lässt eine bereits exportierte Zahlung aber unverändert. Prüfen Sie Buchung und Zahlungsdetails getrennt; ein erfolgreicher Job bestätigt keinen abgeschlossenen Zahlungsexport. Ohne passende Einrichtung, bei externen Zahlungsdiensten oder nicht unterstützten Zahlungsexport-Erweiterungen bleiben Buchungen mit Zahlung ausgeschlossen. Buchungen aus persönlichen Ressourcenzuteilungen werden ebenfalls nicht verarbeitet.

Installationsspezifische No-show-Berechtigungsregeln können die No-Show-Verarbeitung zusätzlich verhindern. Ein laufender Job bestätigt deshalb nicht, dass jede fällige Buchung verarbeitet wurde. Prüfen Sie bei ausbleibender Verarbeitung den Buchungsstatus, die Belegung und die Ereignisanzeige und ziehen Sie den Support bei. Eine angezeigte Ablaufzeit allein bestätigt keine Freigabe der Ressource.
{{% /alert %}}

Das Dashboard kann auch Systemdienste pausieren. Verwenden Sie es nicht als Umweg zur fehlenden **Pause**-Aktion auf der About-Seite: Ohne diese Dienste können abgelaufene oder nicht genutzte Buchungen Ressourcen weiter belegen, Verlängerungen ausbleiben und Systeminformationen veralten. Stimmen Sie Eingriffe mit der Betriebsverantwortung oder dem Support ab.

### Einzelne Aufgabe steuern

1. Prüfen Sie zuerst Worker, Zeitplan, Zustand und Fehlermeldung der betroffenen Aufgabe. Beheben Sie eine erkennbare Ursache, bevor Sie Arbeit erneut auslösen.
2. Falls die reguläre Ausführung unterbrochen werden muss, wählen Sie bei der Aufgabe **Pause**, sofern verfügbar. Ein bereits laufender Auftrag wird dadurch nicht abgebrochen. **Resume** setzt die Planung fort. Bestimmte Systemaufgaben lassen sich hier nicht pausieren.
3. Falls fachlich erforderlich, wählen Sie **Run now** einmal. Damit fordern Sie einen zusätzlichen Lauf an, auch bei einer pausierten Aufgabe. Der Lauf kann beispielsweise E-Mails senden oder Daten bereinigen. Er hebt die Pause nicht auf.
4. Prüfen Sie anschliessend den protokollierten Lauf, die Ereignisanzeige und das fachliche Ergebnis. Die Bestätigung des Auslösens ist keine Abschlussbestätigung. Klicken Sie bei ausbleibender Rückmeldung nicht wiederholt auf **Run now**.

**Ignore logging** ist bei Service-Sessions verfügbar und unterdrückt deren dafür vorgesehene Logmeldungen ab dem nächsten Lauf. Die Einstellung bleibt über einen Worker-Neustart erhalten. Sie pausiert die Aufgabe nicht und ist keine Zusage, dass sämtliche Meldungen beteiligter Komponenten unterdrückt werden. Verwenden Sie sie nur abgestimmt und aktivieren Sie das Logging für die Fehlersuche wieder.

Bei einer wegen einer Ausnahme fehlgeschlagenen automatischen Polling-Session wartet der Worker fünf Minuten vor weiteren regulären Versuchen. Einzelne tolerierte SQL-Deadlocks werden zunächst als Warnung protokolliert und beim nächsten Takt erneut versucht. Bei anhaltenden Fehlern prüfen Sie die Ursache mit dem Support, statt den Worker vorsorglich wiederholt neu zu starten. **Run now** kann auch während einer solchen Wartezeit einen Lauf auslösen.

Ist **ServiceSessionSchedulingJob** fehlerhaft oder fehlt eine erwartete Session, prüfen Sie die in der Fehlermeldung genannte Konfiguration. Eine ungültige Session-Planung kann deren erstmalige Einrichtung verhindern oder den bisherigen Zeitplan bestehen lassen. Der Worker prüft die Konfiguration jede Minute erneut. JSON-Dateien und Lizenzen benötigen dagegen einen [Neustart der betroffenen Prozesse]({{< relref "Betrieb/Installation/Konfig-Files/_index.md#logging-und-lizenzen" >}}).

## Einen Job prüfen und bei Bedarf auslösen

1. Prüfen Sie, ob **RoomsPro.Worker** läuft. Eine erreichbare Dashboard-Seite allein bestätigt keine laufende Hintergrundverarbeitung.
2. Öffnen Sie den betroffenen Job. Prüfen Sie den nächsten Ausführungstermin, einen allfälligen pausierten Trigger und die vorhandenen Ausführungen samt Fehlermeldungen.
3. Beheben Sie zuerst die erkennbare Ursache, beispielsweise fehlende Zugangsdaten oder eine unterbrochene Verbindung. Verwenden Sie bei Synchronisationsproblemen die [Problembehandlung]({{< relref "Betrieb/Synchronisation/Troubleshooting/_index.md" >}}).
4. Falls ein zusätzlicher Lauf fachlich erforderlich ist, wählen Sie im Job **Trigger now** einmal. Ein manuell ausgelöster Job hat dieselben Auswirkungen wie ein regulärer Lauf. Beispielsweise kann die Datenbereinigung Daten löschen.
5. Warten Sie auf die Bestätigung und prüfen Sie anschliessend die Ausführung sowie das fachliche Ergebnis. Die Bestätigung des Auslösens bedeutet nicht, dass der Job erfolgreich abgeschlossen ist.

Bleibt die Bestätigung aus, prüfen Sie zuerst Verbindung und Ausführungen. Wiederholtes Klicken kann zusätzliche Läufe auslösen.

## Planung ändern: Auswirkungen beachten

Ändern Sie Zeitpläne oder löschen Sie Jobs nur in Abstimmung mit der Betriebsverantwortung oder dem Support.

- **Pausieren:** Der betroffene Auslöser führt seine Arbeit nicht aus. Bei einem pausierten Einzelauftrag können weitere gleichartige Synchronisationsanfragen unterdrückt werden, solange dieser Auftrag wartet. Prüfen Sie pausierte Auslöser, bevor Sie einen weiteren Auftrag anstossen. Setzen Sie einen benötigten Auftrag fort, statt ihn vorsorglich zu löschen.
- **Umplanen:** Gespeicherte Zeitpläne wiederkehrender RoomsPro-Jobs bleiben über einen Worker-Neustart erhalten. Massgeblich ist die Zeitzone des gespeicherten Triggers, nicht die Zeitzone Ihres Browsers. Neue reguläre Zeitpläne verwenden die lokale Zeitzone des Workers. Das ausgelieferte Container-Image verwendet `Europe/Zurich`. Bei Service-Sessions gleicht der Worker die Planung jede Minute mit der Konfiguration ab. Eine manuelle Abweichung kann dabei überschrieben werden. Ändern Sie deren fachliche Konfiguration statt nur den Trigger im Dashboard.
- **Löschen:** Wartende Arbeit kann verloren gehen. Ein gelöschter, vom System registrierter wiederkehrender RoomsPro-Job wird beim nächsten Worker-Start erneut angelegt. Konfigurierte Service-Session-Jobs können bereits beim nächsten minütlichen Abgleich wieder erscheinen. Löschen ist deshalb keine dauerhafte Deaktivierung.

Wartende Aufträge und Wiederholungen bleiben bei einem Worker-Neustart erhalten. Unterbrochene Jobs können erneut ausgeführt werden. Ein verpasster wiederkehrender Lauf kann nachgeholt werden. Lösen Sie deshalb nach einem Neustart nicht vorsorglich alle Jobs erneut aus.

## Ausführungshistorie und Aufbewahrung

Die Job-Ausführungshistorie reicht höchstens **30 Tage** zurück. Zusätzlich gelten Mengenlimits von **200 Ausführungen pro Job** und **20'000 Ausführungen für den gesamten Scheduler**; fehlgeschlagene Läufe zählen nicht zum 200er-Limit pro Job. Bei vielen Läufen ist der sichtbare Zeitraum entsprechend kürzer. Der globale Parameter **Aufbewahrungsdauer Betriebsdaten** steuert diese Historie nicht.

Für eine spätere Untersuchung sichern Sie relevante Fehlerangaben rechtzeitig über den vorgesehenen Support-Prozess. Eine leere Historie beweist nicht, dass ein Job nie ausgeführt wurde.

## Verbindungsprobleme oder leeres Dashboard

- **Zugriff verweigert:** Prüfen Sie die Anmeldung und das globale Recht ID 29.
- **Seite sichtbar, Aktionen reagieren nicht oder Verbindung bricht ab:** Das Dashboard benötigt eine dauerhafte SignalR-Verbindung. Der Reverse Proxy beziehungsweise Ingress muss WebSockets weiterleiten oder Long Polling zulassen. Bei mehreren RoomsPro.Web-Replikas ist Sitzungsbindung (Sticky Sessions) erforderlich. Lassen Sie diese Konfiguration durch den Betrieb prüfen.
- **Keine Jobs nach dem ersten Start:** Prüfen Sie, ob der Worker gestartet ist. Das Dashboard erkennt neu angelegte Scheduler im Abstand von zehn Sekunden. Warten Sie nach dem Worker-Start auf diese Erkennung.
- **Jobs warten trotz erreichbarem Dashboard:** Prüfen Sie Worker, pausierte Auslöser und Logs. Die Webanwendung führt die Jobs nicht selbst aus.

Bei einem hart abgebrochenen vollständigen Sync-Differenzen-Scan kann dessen Sperre bis zu zwölf Stunden bestehen bleiben. Ein erneuter Scan kann dann «bereits laufend» melden. Ziehen Sie den Support bei, statt den Scan wiederholt auszulösen.
