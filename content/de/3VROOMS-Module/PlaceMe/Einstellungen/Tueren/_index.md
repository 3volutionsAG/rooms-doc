---
title: "Türen am Raum zuordnen und Check-in-Regeln prüfen"
linkTitle: "Türen"
weight: 35
description: 'Türzuordnung, Regeln, Pausieren und Rückmeldungen beim Check-in mit dem Türsystem-Simulator'
---

Diese Anleitung beschreibt regelgesteuerte Türanfragen über eine Verbindung in cordivo. Eine Türzuordnung legt fest, welche Türen zu einem Raum gehören und über welche Verbindung sie angesprochen werden. Eine Regel unter **Einstellungen → Buchungen → Türen** bestimmt, bei welchem Check-in cordivo diese Türen öffnet. Ohne passende Regel öffnet dieser Ablauf keine Tür.

{{% alert title="Der Simulator öffnet keine echten Türen" color="warning" %}}
Der verfügbare Connector **Türsystem (Simulator)** dient zum Prüfen der Zuordnung, Regeln und Rückmeldungen. Auch eine Meldung wie **Eingecheckt. Haupteingang ist offen.** bestätigt beim Simulator keine physische Türöffnung. Er ersetzt keine Zutrittslösung.
{{% /alert %}}

## Voraussetzung

- Zum Öffnen des Raums: **Darf Sektion 'Einstellungen' nutzen** (105), **Darf Ressourcetyp Raum verwalten** (7) und das standortbezogene Recht **Darf Ressource bearbeiten** (1006) auf Raum oder Standort; siehe [Ressourcen verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#voraussetzung" >}}).
- Zum Ändern der Türzuordnung und der zentralen Türregeln zusätzlich **Darf Konfiguration System verwalten** (26). Ohne dieses Zusatzrecht sehen Sie am bearbeitbaren Raum Verbindung, Türnamen und Zustand, aber keine Kennungen im Türsystem.
- Eine Verbindung zum **Türsystem (Simulator)** unter [**Einstellungen → Integrationen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Integrationen/_index.md" >}}).
- Eine Raumbuchung, deren [Check-in-Voraussetzungen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#einchecken" >}}) erfüllt sind. Eine Türregel erweitert keine Check-in-Berechtigung.

Verwendet Ihre Installation eine eigene Türsteuerung, fehlt die hier beschriebene Türzuordnung in cordivo. Der zulässige Check-in wird gespeichert, die Türen bleiben jedoch geschlossen, weil cordivo diese Türsteuerung nicht bedienen kann. Die Meldung **Die Tür wurde nicht geöffnet** beziehungsweise **Die Türen wurden nicht geöffnet** erklärt dies. Wenden Sie sich für den Zutritt an den Empfang und für die Anbindung an Ihre Betreuung; wiederholen Sie den Check-in nicht auf Verdacht. Die folgenden Simulator-Schritte richten diese installationsspezifische Türsteuerung nicht ein.

## Türen zuordnen

1. Öffnen Sie **Einstellungen → Ressourcen** und wählen Sie den Raum. Die Türzuordnung steht im Abschnitt **Türen** seiner Detailseite.
2. Wählen Sie im Abschnitt **Türen** **Türen zuordnen** und die Verbindung zum Türsystem.
3. Erfassen Sie je Tür **Name** und **Kennung im Türsystem**. Der Name erscheint in Rückmeldungen; die Kennung dient der Zuordnung und wird nur in der Administration gezeigt. Mit **Tür hinzufügen** ergänzen Sie weitere Türen.
4. Prüfen Sie den Schalter **Türen öffnen** und wählen Sie **Speichern** in der gemeinsamen Leiste am Seitenende. **Pausiert** bewahrt die Zuordnung, verhindert aber das regelgesteuerte Öffnen für diesen Raum.

Für einen Kombiraum ordnen Sie die benötigten Türen direkt diesem Raum zu. Ein Check-in der Hauptbuchung verwendet nur deren Türzuordnung; er öffnet nicht zusätzlich die Türen der Ressourcen ihrer Unterbuchungen.

Pro Raum können Sie bis zu 20 Türen zuordnen. Namen müssen innerhalb des Raums eindeutig sein, auch bei unterschiedlicher Gross-/Kleinschreibung; Kennungen dürfen nicht doppelt vorkommen. Entfernen Sie die letzte Tür und speichern Sie, entfällt die Zuordnung. Pausieren erhält sie dagegen.

Warten Sie auf **Gespeichert**, bevor Sie den Raum wechseln. Bei einer zwischenzeitlichen Türänderung durch eine andere Person lädt **Neu laden** den gespeicherten Türstand und verwirft Ihren Türentwurf; sichern Sie benötigte eigene Eingaben vorher separat.

{{% alert title="Ressourcendaten und Türen können getrennt gespeichert sein" color="warning" %}}
Die gemeinsame Leiste speichert zuerst die übrigen Ressourcendaten und danach die Türen. Scheitert die Türzuordnung, können die übrigen Änderungen bereits gespeichert sein. Prüfen Sie die Meldung im Abschnitt **Türen**, den gespeicherten Ressourcenstand und den verbleibenden Entwurf, bevor Sie erneut speichern. **Verwerfen** macht eine erfolgreiche Teilspeicherung nicht rückgängig.
{{% /alert %}}

## Regel für den Check-in einrichten

1. Öffnen Sie **Einstellungen → Buchungen → Türen**, wählen Sie **Regel hinzufügen** und stellen Sie den Entwurf zunächst auf **Inaktiv**.
2. Erfassen Sie einen Titel und begrenzen Sie die betroffenen Ressourcen beziehungsweise Standorte, Benutzergruppen und Bedingungen. Für die Gruppen zählt die handelnde Person. Der angebotene Vorgang ist **Einchecken**.
3. Warten Sie auf **Gespeichert**, aktivieren Sie die geprüfte Regel und warten Sie erneut auf den Speicherabschluss. Die Regeln speichern automatisch; siehe [Regeln sicher einrichten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#regeln-sicher-einrichten" >}}).
4. Prüfen Sie mit einer abgestimmten Buchung passende und nicht passende Fälle. Kontrollieren Sie die Check-in-Rückmeldung und den **Verlauf** der Verbindung unter **Integrationen**.

Mehrere passende Regeln lösen beim selben Check-in keine mehrfachen Türanfragen aus. Kann cordivo eine Türregel nicht zuverlässig auswerten, öffnet es die Türen nicht. Im **Verlauf** der zugeordneten Verbindung nennt der Eintrag die betroffenen Regeln; prüfen Sie dort die Ursache und korrigieren Sie die Regel, bevor Sie weitere Check-ins darauf stützen. Eine Regel öffnet keine Türen rückwirkend für bereits eingecheckte Buchungen und gewährt keinen zeitgesteuerten Zutritt vor Buchungsbeginn.

## Rückmeldung beim Check-in verstehen

Die Türanfrage erfolgt erst nach dem Speichern des Check-ins. Der Check-in bleibt auch bei einem Türproblem gespeichert. Im hier beschriebenen regelgesteuerten Ablauf erscheint ohne passende Regel oder ohne zugeordnete Türen die gewöhnliche Check-in-Bestätigung ohne Türmeldung.

{{< bootstrap-table "table table-striped" >}}
| Rückmeldung | Bedeutung und nächster Schritt |
| --- | --- |
| **Eingecheckt. … ist/sind offen.** | Das Türsystem hat die angefragten Türen als geöffnet gemeldet. Beim Simulator ist dies nur ein simuliertes Ergebnis. |
| Beispielsweise **2 von 3 Türen geöffnet** | Nur ein Teil wurde als geöffnet gemeldet. Beachten Sie die genannten geschlossenen Türen. |
| **Die Tür ging nicht auf** / **Die Türen gingen nicht auf** | Das Türsystem meldet einen Fehlschlag. |
| **Ob die Tür aufging, ist unklar** / **Ob die Türen aufgingen, ist unklar** | Das Türsystem hat nicht rechtzeitig geantwortet; die Rückmeldung bestätigt weder Öffnung noch Nichtöffnung. |
| **Türöffnen pausiert** | Das Öffnen ist an diesem Raum pausiert. |
| **Die Tür wurde nicht geöffnet** / **Die Türen wurden nicht geöffnet** | Beispielsweise konnte eine Regel nicht ausgewertet werden oder die Buchung, Türzuordnung beziehungsweise Verbindung hat sich vor dem Senden geändert. |
{{< /bootstrap-table >}}

Ein wiederholter Check-in-Versuch startet keine zweite Türöffnung. Verwenden Sie Aus- und erneutes Einchecken nicht als Fehlerbehebung auf Verdacht: Ein tatsächlich neuer Check-in nach einem Auschecken kann eine neue Anfrage auslösen. Prüfen Sie bei einem Türproblem den gespeicherten Check-in und wenden Sie sich für den Zugang an den Empfang; die Administration prüft Zuordnung, Pausenzustand, Regeln und Verbindungsverlauf.
