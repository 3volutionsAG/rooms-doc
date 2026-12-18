---
title: "Anwendungen für die Anmeldung verwalten"
linkTitle: "Anwendungen"
weight: 20
description: 'Eigene Anwendungen zulassen, Rückleitungsadressen und Berechtigungen festlegen, Geheimnisse erneuern und den Zugang sperren'
---

Unter **Anwendungen** verwalten Sie, welche Anwendungen sich bei cordivo anmelden dürfen. Eine eigene Anwendung kann beispielsweise ein Intranet sein, in dem sich Personen mit ihrem ROOMS-Konto anmelden. Die Liste zeigt auch die Anwendungen, welche die Installation mitbringt.

Diese Verwaltung ist von den [Personenkonten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md" >}}) getrennt. Sie richtet weder ein Microsoft-Entra-Konto noch einen externen Anmeldeanbieter ein.

## Voraussetzung

- Sie sind in cordivo angemeldet und besitzen die globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26).
- Für eine neue eigene Anwendung kennen Sie deren vollständige Rückleitungsadresse und die benötigten Berechtigungen. Klären Sie beides mit der für diese Anwendung verantwortlichen Person.
- Die eigene Anwendung muss ein Geheimnis sicher aufbewahren können. Eine reine Browser-Anwendung ohne Geheimnis können Sie über **Anwendung hinzufügen** nicht anlegen. Der Dialog legt Anwendungen an, bei denen sich Personen anmelden, keine Systeme ohne angemeldete Person.

## Wo finde ich die Anwendungen?

Öffnen Sie **Einstellungen → Anwendungen** in der Gruppe **Austausch**. Auf dem Telefon gelangen Sie über **Mehr → Einstellungen** dorthin. Wählen Sie eine Anwendung, um ihre Angaben zu öffnen; am Computer stehen sie neben der Liste, bei wenig Platz in einem eingeblendeten Panel.

Die Liste ist in **Eigene** und **Mitgeliefert** gegliedert:

- **Eigene** enthält die von der Installation angelegten Anwendungen. Bei einer selbst angelegten Anwendung können Sie Rückleitungsadressen und Berechtigungen ändern, das Geheimnis erneuern sowie den Zugang sperren oder entsperren.
- **Mitgeliefert** enthält die Anwendungen der Installation, beispielsweise **Cordivo**, **Altes Rooms**, **Outlook-Add-in**, **Türschilder** oder **API-Dokumentation**. Hier können Sie bei Anwendungen für Personen zusätzliche Rückleitungsadressen hinterlegen. Die festen Angaben, Berechtigungen und Geheimnisse lassen sich auf dieser Seite nicht ändern; auch Sperren ist hier nicht vorgesehen.

Zu jeder Anwendung sehen Sie den Namen und die **Client-ID**, die **Art**, Angaben zum **Geheimnis** und den **Zustand**. **Personen melden sich an** unterscheidet sich von **Ein System meldet sich an**. **Aktiv** bedeutet, dass die Anwendung nicht gesperrt ist; es ist kein Verbindungstest. **Gesperrt** verhindert neue Anmeldungen.

**Gehört zu einer Integration** kennzeichnet beispielsweise den Systemzugang der [SCIM-Provisionierung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md#personen-und-gruppen-provisionieren" >}}). Er entsteht beim Verbinden unter **Integrationen**, nicht über **Anwendung hinzufügen**. Seine Berechtigung gehört zur Integration; zum Wechsel der Zugangsdaten verwenden Sie einen Nachfolger.

## Eine eigene Anwendung hinzufügen

1. Wählen Sie **Anwendung hinzufügen**.
2. Geben Sie unter **Name (Pflicht)** einen eindeutigen, verständlichen Namen mit höchstens 200 Zeichen ein. Darunter erscheint die daraus erzeugte **Client-ID**. Sie bleibt nach dem Anlegen unverändert.
3. Tragen Sie unter **Rückleitungsadresse (Pflicht)** die vollständige Adresse ein, an die cordivo nach der Anmeldung zurückschickt, einschliesslich des benötigten Pfads. Verwenden Sie `https://` und kein `#`. Nur für lokale Tests auf dem eigenen Computer ist auch `http://localhost`, `http://127.0.0.1` oder `http://[::1]` mit dem passenden Port und Pfad zulässig.
4. Prüfen Sie die **Berechtigungen**. Im neuen Dialog sind alle ausgewählt. Lassen Sie nur diejenigen ausgewählt, welche die Anwendung tatsächlich benötigt.
5. Wählen Sie **Anlegen**. Die Anwendung steht ohne Neustart zur Verfügung; das zugehörige Geheimnis erscheint einmalig.
6. Kopieren Sie das Geheimnis und hinterlegen Sie es zusammen mit der angezeigten **Client-ID** sicher in der anderen Anwendung. Schliessen Sie den Dialog erst danach mit **Ich habe es kopiert** und testen Sie die Anmeldung in der anderen Anwendung.

{{% alert title="Geheimnis sicher hinterlegen" color="warning" %}}
cordivo zeigt das Geheimnis nach dem Anlegen oder Erneuern nur dieses eine Mal. Es lässt sich später nicht anzeigen. Geben Sie es nicht in Tickets, E-Mails oder Screenshots weiter. Falls es verloren geht, müssen Sie es erneuern und das neue Geheimnis in der anderen Anwendung hinterlegen.
{{% /alert %}}

### Was erlauben die Berechtigungen?

Diese Auswahl gilt für eigene Anwendungen, bei denen sich Personen anmelden. Sie legt fest, was die Anwendung anfordern darf; sie erweitert nicht die Rechte der angemeldeten Person.

{{< bootstrap-table "table table-striped" >}}
| Berechtigung | Wirkung |
| --- | --- |
| **Name und Profil** | Die Anwendung darf Vorname, Nachname und Sprache der Person erhalten. Dies gibt nicht das gesamte Personenprofil mit Telefonnummer, Adressen oder Kostenstellen frei. |
| **E-Mail-Adresse** | Die Anwendung darf die E-Mail-Adresse der Person erhalten. |
| **Angemeldet bleiben** | Die Anwendung darf die Anmeldung erneuern, ohne erneut nachzufragen. |
| **Cordivo im Namen der Person verwenden** | Die Anwendung darf ansehen, buchen und ändern, was die angemeldete Person in cordivo darf. |
{{< /bootstrap-table >}}

Wenn Sie später eine Berechtigung entfernen und speichern, werden die bisherigen Anmeldungen dieser Anwendung widerrufen. Planen Sie ein, dass sich Personen in der Anwendung erneut anmelden müssen.

## Rückleitungsadressen oder Berechtigungen ändern

Öffnen Sie die eigene Anwendung. Mit **Adresse hinzufügen** erfassen Sie weitere Rückleitungsadressen, mit **Adresse entfernen** entfernen Sie eine Zeile. Mindestens eine Rückleitungsadresse muss bleiben. Passen Sie bei Bedarf die Berechtigungen an.

Bei einer mitgelieferten Anwendung stehen die festen Rückleitungsadressen mit einem Schloss da. Ergänzen oder entfernen Sie nur die Adressen unter **Zusätzlich für diese Installation**. Diese Ergänzungen und die selbst angelegten Anwendungen bleiben bei einem Neustart oder Update erhalten.

{{% alert title="Nur vertrauenswürdige Adressen zulassen" color="warning" %}}
Eine zusätzliche Rückleitungsadresse einer Anwendung für Personen erlaubt auch Browseranfragen an die API von ihrer Herkunft, also Protokoll, Host und Port. Diese Freigabe ist nicht auf den eingetragenen Rückleitungspfad beschränkt. Tragen Sie nur Adressen ein, die Sie kontrollieren und für die Anmeldung freigeben möchten. Der API-Zugriff benötigt weiterhin eine gültige Anmeldung und die entsprechenden Rechte.
{{% /alert %}}

Änderungen an Adressen und Berechtigungen gelten erst nach **Speichern** am unteren Rand des Panels. **Geändert: …** nennt die offenen Abschnitte. **Verwerfen** verwirft die noch nicht gespeicherten Eingaben, nicht bereits gespeicherte Änderungen. Speichern Sie vor dem Schliessen des Panels, dem Wechsel zu einer anderen Anwendung oder dem Neuladen der Seite.

Wenn direkt nach einem Speichern noch die alten Angaben erscheinen, laden Sie die Liste beziehungsweise Seite neu und prüfen Sie den gespeicherten Stand, bevor Sie die Änderung wiederholen.

### Wenn jemand anderes inzwischen gespeichert hat

Bei **Inzwischen von jemand anderem gespeichert** bleiben Ihre bearbeiteten Abschnitte sichtbar. Darunter zeigt cordivo den aktuell gespeicherten Wert. Unbearbeitete Abschnitte übernehmen den gespeicherten Stand.

- Wählen Sie **Übernehmen**, wenn Sie für den betreffenden Abschnitt den gespeicherten Wert behalten möchten.
- Prüfen Sie die übrigen Eingaben und wählen Sie **Speichern**, wenn Ihre eigenen Werte gelten sollen. Damit ersetzen Sie für diese Abschnitte die inzwischen gespeicherten Werte.

### Viele Rückleitungsadressen prüfen

Das Panel zeigt zunächst bis zu drei passende Adressen. Suchen Sie nach einer Adresse oder öffnen Sie **Alle … Adressen anzeigen**. Bei gemischten Adressen können Sie nach Herkunft filtern; mitgelieferte Adressen bleiben gesperrt. Ein Speicherfehler an einer ausgeblendeten Adresse führt mit **Ändern** zur betroffenen Eingabe. Auch in der vollständigen Liste gelten **Speichern** und **Verwerfen** des Anwendungspanels.

## Das Geheimnis einer selbst angelegten Anwendung erneuern

{{% alert title="Wechsel mit der anderen Anwendung abstimmen" color="warning" %}}
Nach dem bestätigten **Erneuern** ist das bisherige Geheimnis sofort ungültig. Die andere Anwendung kann sich damit nicht mehr neu anmelden. Bereiten Sie das Hinterlegen des neuen Geheimnisses vor; für selbst angelegte Anwendungen gibt es keine Übergangsfrist mit beiden Geheimnissen.
{{% /alert %}}

1. Öffnen Sie die selbst angelegte Anwendung und wählen Sie unter **Geheimnis** die Aktion **Erneuern**.
2. Lesen Sie die Rückfrage und bestätigen Sie mit **Erneuern**.
3. Kopieren Sie das einmalig angezeigte neue Geheimnis und hinterlegen Sie es in der anderen Anwendung. Die **Client-ID** bleibt gleich.
4. Schliessen Sie mit **Ich habe es kopiert** und prüfen Sie die Anmeldung in der anderen Anwendung.

Das Erneuern ist eine eigene Aktion und wartet nicht auf **Speichern** für Adressen oder Berechtigungen. Es ist kein Ersatz für das Sperren eines Zugangs.

## Zugang einer Integration erneuern

Für eine Anwendung mit **Gehört zu einer Integration** erneuern Sie den Zugang über **Nachfolger anlegen**. Anders als beim sofortigen Erneuern einer selbst angelegten Personenanwendung erhält der Nachfolger eine **eigene Client-ID** und ein **eigenes Geheimnis**.

1. Öffnen Sie die Anwendung der Integration und wählen Sie unter **Geheimnis** **Nachfolger anlegen**.
2. Kopieren Sie die einmalig angezeigten Zugangsdaten sicher. Hinterlegen Sie im anderen System **beide** neuen Werte, nicht nur das Geheimnis.
3. Prüfen Sie im anderen System, dass es sich mit dem Nachfolger anmeldet und die gewünschte Übertragung funktioniert. Die bisherige Anwendung gilt nur bis zum angezeigten Ende, höchstens 30 Tage weiter; planen Sie den Wechsel vor diesem Zeitpunkt.
4. Öffnen Sie den Nachfolger und wählen Sie erst nach erfolgreicher Umstellung **Wechsel bestätigen**. Der bisherige Zugang wird damit beendet. Prüfen Sie anschliessend die Übertragung erneut.

Soll der Wechsel nicht stattfinden, stellen Sie sicher, dass das andere System noch den bisherigen Zugang verwendet, und wählen Sie am Nachfolger **Nachfolger verwerfen**. Der Nachfolger ist danach nicht mehr nutzbar. Diese Aktionen wirken sofort und warten nicht auf **Speichern**. Zum vollständigen Beenden der Anbindung verwenden Sie **Trennen** an der zugehörigen Integration; das ist kein Zugangsdatenwechsel.

## Den Zugang sperren oder entsperren

Öffnen Sie eine eigene Anwendung, wählen Sie unter **Zugang** die Aktion **Sperren** und bestätigen Sie die Rückfrage. Die Anwendung erhält keine neuen Anmeldungen mehr; auch die bisherigen Möglichkeiten zur Erneuerung der Anmeldung werden widerrufen.

{{% alert title="Bereits ausgestellte Zugriffstokens laufen aus" color="warning" %}}
Bereits ausgestellte Zugriffstokens bleiben bis zu ihrem Ablauf gültig, höchstens eine Stunde. Sperren beendet daher nicht sofort jeden bereits möglichen Zugriff.
{{% /alert %}}

Das Panel zeigt, wann und durch wen gesperrt wurde, soweit diese Angaben verfügbar sind. Mit **Entsperren** lassen Sie neue Anmeldungen wieder zu. Die vor der Sperre widerrufenen Anmeldungen werden dadurch nicht wiederhergestellt; Personen müssen sich erneut anmelden. Sperren und Entsperren wirken als eigene Aktionen, unabhängig von **Speichern** für Adressen und Berechtigungen.
