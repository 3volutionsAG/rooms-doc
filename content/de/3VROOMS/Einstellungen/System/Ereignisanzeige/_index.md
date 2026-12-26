---
title: "Ereignisanzeige"
linkTitle: "Ereignisanzeige"
weight: 8
description: 'Protokollierte Meldungen suchen, Diagnosedaten einsehen und Logeinträge löschen'
---

## Voraussetzung und Zugriff

Sie finden die Ereignisanzeige unter **Einstellungen → System → Ereignisanzeige**. Zum Anzeigen der Liste und einzelner Einträge sowie zum Löschen benötigen Sie das globale Recht **Darf das Eventlog verwalten** (ID 47). Dieses Recht ist kein reiner Lesezugriff. Vergeben Sie es nur an Personen, die diese Diagnosedaten benötigen.

Die Ereignisanzeige enthält die Meldungen, die gemäss der wirksamen Logging-Konfiguration gespeichert wurden, nicht jeden Vorgang im System. Im linken Sidepanel sehen Sie die Filterfunktionen, rechts die Ereignisliste.

{{< imgproc Ereignisanzeige_durchsuchen Resize "960x" >}}
Ereignisliste durchsuchen
{{< /imgproc >}}

## Ereignisanzeige durchsuchen

Im linken Sidepanel grenzen Sie die Suche mit folgenden Kriterien ein:

{{< bootstrap-table "table table-striped" >}}
| Feld | Funktion |
|---|---|
| Quelle | Sucht über einen bestimmten Bereich. Die Service-Sessions des Workers verwenden die Quelle `RoomsPro.Worker`. |
| Ereignistyp | Filtert nach den gewählten Typen: **Kritisch**, **Fehler**, **Information**, **Ausführlich** oder **Warnung**. Mehrfachselektion ist möglich. Die Auswahl schliesst andere Typen nicht automatisch ein. Mit **Alle** schränken Sie den Typ nicht ein. Für Debug-Einträge gibt es keine eigene Auswahl; verwenden Sie **Alle**. |
| Zeitstempel | Grenzt den Zeitraum ein. Ohne Zeitfilter werden alle gespeicherten Zeitpunkte berücksichtigt. |
| Applikationskontext | Sucht im technischen Kontext einer Meldung, beispielsweise `PersonController.RequestPayload`. |
| Meldungen | Sucht im Meldungstext. |
| Benutzername | Sucht nach der protokollierten Benutzerzuordnung. |
| Servername | Sucht nach dem protokollierten Server. |
{{< /bootstrap-table >}}

## Daten einsehen {#ereignisanzeige-daten-einsehen}

Klicken Sie auf den verlinkten Zeitstempel eines Eintrags, um dessen Details zu öffnen. Dort sehen Sie unter anderem Quelle, Ereignistyp, Applikationskontext und Meldung. Die Ansicht ist nicht bearbeitbar.

### Personenupdates untersuchen

Für die Diagnose von Personenupdates kann das Betriebsteam gezielt die [Request-Protokollierung konfigurieren]({{< relref "Betrieb/Installation/Konfig-Files/_index.md#personenupdates-gezielt-protokollieren" >}}). Auf Information-Stufe enthält der zusätzliche Eintrag Methode, Route und Antwortstatus. Bei aktivierter Debug-Protokollierung enthält er zusätzlich gefilterte Eingangsdaten, beispielsweise Firma und Abteilung. Diese Eingangsdaten bestätigen nicht, dass die Änderung gespeichert wurde; prüfen Sie auch den Antwortstatus und den gespeicherten Datensatz.

Wählen Sie **Alle** als Ereignistyp und suchen Sie im **Applikationskontext** nach `PersonController.RequestPayload`. Die entsprechenden RoomsPro-Kontexte sind `RoomsPro.Web.Api.Users.CreateUser.RequestPayload` und `RoomsPro.Web.Api.Users.UpdateUser.RequestPayload`. Ein Wechsel des Suchfilters aktiviert keine zusätzliche Protokollierung und ergänzt keine Daten zu früheren Einträgen. Nicht jede fehlgeschlagene Anfrage erzeugt einen solchen Eintrag; insbesondere werden mit `401` oder `403` abgewiesene Anfragen von dieser Request-Protokollierung ausgelassen.

{{% alert title="Diagnosedaten geschützt behandeln" color="warning" %}}
Die zusätzliche Request-Protokollierung lässt Passwörter, PINs, Tokens, Secrets, API-Schlüssel sowie weitere geschützte und freie Datenfelder aus. Verbleibende Werte können dennoch Personendaten enthalten. Geben Sie Logauszüge nur im erforderlichen Umfang an berechtigte Empfänger weiter und prüfen Sie sie vor dem Versand. Diese Filterung ist keine Zusage, dass sämtliche anderen Logmeldungen frei von vertraulichen Daten sind.
{{% /alert %}}

## Einträge löschen

Markieren Sie die benötigten Einträge über ihre Checkboxen und wählen Sie **Löschen**. Prüfen Sie die Auswahl vor der Bestätigung. Gelöschte Einträge stehen für die weitere Diagnose in der Ereignisanzeige nicht zur Verfügung. Sichern Sie benötigte Nachweise vorher gemäss den internen Datenschutz- und Aufbewahrungsregeln.
