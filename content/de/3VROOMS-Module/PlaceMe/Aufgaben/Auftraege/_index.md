---
title: "Aufträge in cordivo planen und vor Ort erledigen"
linkTitle: "Aufträge"
weight: 20
description: 'Arbeit im Team zuweisen, Geräte bringen und zurücknehmen sowie Räume einrichten'
---

Unter **Aufgaben → Aufträge** bearbeiten Technik und Hausdienst ihre Arbeit vor Ort. Die Disposition erstellt und verteilt Aufträge. [Auftragsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}) können aus definitiven Buchungen Gerätebereitstellungen und Raumeinrichtungen planen. Ein Auftrag ist keine Bestellung und keine Buchungsbestätigung.

## Voraussetzung

Sie sind in cordivo angemeldet und Mitglied der Gruppe, die im Auftrag als **Team** steht. Zusätzlich benötigen Sie die passenden örtlichen Rechte für den Standort beziehungsweise die Ressource:

| Recht im Bereich **Aufträge** | Wozu dient es? |
| --- | --- |
| **Aufträge sehen** (1019) | Aufträge der eigenen Teams lesen. |
| **Aufträge ausführen** (1020) | Zugewiesene Arbeit erledigen, Schritte bestätigen und Probleme melden. Freie Aufträge selbst übernehmen, wenn das Team dies erlaubt. |
| **Aufträge disponieren** (1021) | Aufträge erstellen, zuweisen, neu zuteilen und Klärungsfälle entscheiden. |

Ausführen und Disponieren erlauben auch das Lesen im jeweiligen Geltungsbereich. **Disponieren allein erlaubt keine Geräteausgabe oder Lagerfreigabe.** Bei Gerätewegen müssen die Ausführungsrechte zu den benötigten Orten passen, etwa zum Lager und zum Zielraum. Die Administration richtet [Rollen und Zuweisungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}) entsprechend ein.

Ein Buchungsrecht ist für die Arbeit am Auftrag nicht erforderlich. Der Auftrag erteilt aber keine zusätzlichen Rechte auf die verknüpfte Buchung; Buchungsdetails und der Link dorthin bleiben von deren Sichtbarkeit abhängig.

## Wo finde ich meine Arbeit?

Öffnen Sie **Aufgaben → Aufträge**. Wenn Sie ausschliesslich Zugriff auf Aufträge haben, öffnet sich dieser Bereich direkt. **Zu bestätigen** und **Bestellungen** bleiben separate Register, soweit Sie dafür berechtigt sind.

- **Meine Arbeit** zeigt Ihre zugewiesenen Aufträge. Unter **Zum Übernehmen** stehen freie Aufträge, die Sie selbst übernehmen dürfen. Dies erlaubt die Administration je Team unter [**Freie Aufträge**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md#freie-aufträge-selbst-übernehmen" >}}).
- Mit dem Dispositionsrecht wechseln Sie zu **Disposition**. Dort sehen Sie im erlaubten Umfang auch freie und anderen Personen zugewiesene Aufträge sowie **Braucht Klärung**. Ohne Dispositionsrecht heisst die Teamansicht **Alle Aufträge**.
- Wählen Sie den **Tag** und gegebenenfalls ein **Team**. **Heute** enthält auch noch offene Aufträge früherer Tage. Eine Textsuche durchsucht die Aufträge unabhängig vom gewählten Tag; der Teamfilter bleibt wirksam. **Erledigte anzeigen** bezieht abgeschlossene Einträge ein.

Die Zeiten richten sich nach Ihrer Profilzeitzone, ersatzweise nach der Browserzeitzone. **bis** bezeichnet eine Frist, **ab** einen frühesten Beginn und **Ab sofort** einen bereits erreichten frühesten Beginn. Das ist keine automatische Erledigung.

Öffnen Sie einen Auftrag, um Ort, Team, Zuständigkeit, Hinweise, Schritte und **Verlauf** zu prüfen. Am Computer erscheint er im Seitenpanel, auf dem Telefon bildschirmfüllend. **Aufträge** oben führt zur Liste zurück. Prüfen Sie auf gemeinsam genutzten Telefonen auch das angezeigte angemeldete Konto.

## Einen Auftrag von Hand erstellen und zuweisen

Ein manueller Auftrag ist unabhängig von einer Buchung, Bestellung und Preisberechnung.

1. Wechseln Sie zu **Disposition** und wählen Sie **Auftrag erstellen**.
2. Geben Sie die **Tätigkeit** ein und wählen Sie **Team** sowie **Ort**. Ergänzen Sie bei Bedarf eine **Ortsangabe**, beispielsweise den Empfang, und **Hinweise**.
3. Wählen Sie unter **Zeitpunkt oder Frist** den Tag und eine Frist, einen frühesten Beginn oder ein Zeitfenster. Prüfen Sie **Ab** und **Bis**, soweit angeboten.
4. Wählen Sie unter **Zuständig** eine angebotene Person oder lassen Sie den Auftrag **Noch frei**. Nach einem Ortswechsel kann eine zuvor gewählte Person entfallen, wenn sie dort nicht ausführen darf.
5. Wählen Sie **Erstellen** und prüfen Sie den geöffneten Auftrag.

Über **Zuweisen** beziehungsweise die Zuständigkeitsauswahl im Auftrag ändern Sie die verantwortliche Person. Zur Auswahl stehen aktive Teammitglieder mit den passenden Ausführungsrechten. Die Disposition darf auch dann zuweisen, wenn das Team keine Selbstübernahme erlaubt. Während ein Gerät im Auftrag unterwegs ist, sind Neuzuweisung und **Auftrag abgeben** gesperrt; klären Sie zuerst den Geräteverbleib und den regulären Abschluss oder die zulässige Lagerfreigabe.

Personen ohne Vor- und Nachnamen erscheinen mit ihrer E-Mail-Adresse, ersatzweise mit dem Anmeldenamen oder **Person ohne Namen**. Der Verlauf hält die Personenbezeichnung zum Zeitpunkt der jeweiligen Aktion fest; spätere Namensänderungen ändern vorhandene Einträge nicht.

Wer einen freien Auftrag unter **Zum Übernehmen** auswählt, verwendet **Übernehmen**, bei einer Abholung **Abholung übernehmen**. Bei gleichzeitigen Zuweisungen oder Übernahmen gilt die erste erfolgreiche Zuordnung. Meldet cordivo eine zwischenzeitliche Änderung, prüfen Sie den neu geladenen Auftrag, bevor Sie nochmals handeln.

Nach erledigter manueller Arbeit bestätigt die zuständige Person **Erledigt**. Die Disposition kann einen manuellen Auftrag über **… → Auftrag aufheben** mit einer Begründung abschliessen. Das annulliert keine Buchung.

## Ein Gerät bringen und zurück ins Lager nehmen

**Übernehmen weist nur die Arbeit zu. Es bestätigt noch keine Geräteausgabe.** Prüfen Sie vor der Ausführung die aktuelle Route, Frist und Hinweise.

### Bringen

1. Übernehmen Sie den Auftrag oder lassen Sie ihn sich zuweisen.
2. Nehmen Sie das bezeichnete Gerät am Lagerort und bestätigen Sie **Aus Lager nehmen**. cordivo prüft dabei die aktuelle Buchung. Bei einer abgewiesenen Ausgabe führen Sie die Lieferung nicht auf Grundlage eines alten Auftragsstands aus.
3. Erledigen Sie die angezeigten Prüfungen unter **Vor Ort**, beispielsweise **Bild und Ton geprüft**.
4. Bestätigen Sie **Im Raum bereitgestellt**, wenn das Gerät tatsächlich im Zielraum steht und alle erforderlichen Prüfungen erledigt sind.

Ab der bestätigten Ausgabe bleibt dieses Gerät für weitere Buchungen gesperrt, bis seine Rückgabe oder eine zulässige Lagerfreigabe bestätigt ist. Die Erledigung des Bringens allein hebt diese Sperre nicht auf.

### Abholen

1. Öffnen Sie den zugehörigen Abholauftrag und prüfen Sie den tatsächlichen Abholort sowie den frühesten Beginn. Eine laufende Rücknahme oder ein geänderter Auftrag kann andere Schritte verlangen.
2. Bestätigen Sie **In [Raum] abgeholt**, wenn Sie das Gerät dort abgeholt haben.
3. Bringen Sie es zum angegebenen Lager und bestätigen Sie erst dort **Zurück im Lager**. Damit endet die Ausgabesperre; die übrigen Buchbarkeitsprüfungen gelten weiterhin.

### Eine Ausgabe im Lager freigeben

**… → Gerät im Lager freigeben** ist für eine bestätigte Ausgabe vorgesehen, bei der das Gerät das Lager nicht verlassen hat. Sie benötigen **Aufträge ausführen** am Lagerort. Die Aktion ersetzt keine reguläre Rücknahme eines bereits bewegten oder bereitgestellten Geräts.

Prüfen Sie vor **Gerät freigeben** beide Voraussetzungen im Dialog: Das Gerät ist im Lager, und die zuständige Person hat auf die Abholung verzichtet oder kann es nachweislich nicht mehr abholen. Geben Sie an, wie dies sichergestellt wurde. Die Freigabe hebt die Sperre dieser Ausgabe auf und hält die Begründung fest. Bei weiterhin bestehendem Buchungsbedarf kann erneut Arbeit geplant werden; die Freigabe annulliert die Buchung nicht.

{{% alert title="Fehlende Bestätigung prüfen" color="warning" %}}
Steht **Bestätigung noch ausstehend** oder **Freigabe noch nicht bestätigt**, ist die Antwort auf die Geräteaktion nicht angekommen. Verwenden Sie **Erneut prüfen** und prüfen Sie den gespeicherten Schritt. Eine fehlende Antwort ist weder eine bestätigte Rückgabe noch eine bestätigte Freigabe. Bewegen Sie das Gerät nicht ein zweites Mal nur wegen der fehlenden Antwort.
{{% /alert %}}

## Einen Raum einrichten

Ein Einrichtungsauftrag zeigt unter **Aufbau** die gewünschte Bestuhlung und den Raumstandard. Material ohne Stückzahl wird entsprechend der gewünschten Form angeordnet; gezähltes Material zeigt die benötigte Menge.

1. Übernehmen Sie den Auftrag oder lassen Sie ihn sich zuweisen. Prüfen Sie Raum, Bestuhlung, Personenzahl und Frist.
2. Stellen Sie das Material gemäss den offenen Zeilen auf und bestätigen Sie die erledigten Arbeiten.
3. Führen Sie die zusätzlichen Prüfungen aus, sobald das Material vollständig steht.
4. Prüfen Sie den Aufbau und bestätigen Sie **Raum bereit**. Das ist erst möglich, wenn alle erforderlichen Schritte erledigt sind und keine Buchungsänderung mehr übernommen werden muss.

Bei geänderter Personenzahl bleibt bereits bestätigtes Material berücksichtigt. Die offenen Zeilen verlangen die Differenz, beispielsweise **2 weitere Stühle stellen** oder das Wegräumen überzähliger Stücke. Materialänderungen öffnen die Prüfungen erneut. Eine andere Bestuhlungsform zeigt, was bereits steht und was neu gebraucht wird.

Für den Bedarf zählt die letzte definitive Fassung der Buchung. Wird die Buchung danach provisorisch, bleibt dieser Bedarf im Auftrag erhalten; der Verlauf zeigt **Buchung nicht mehr definitiv**. Stimmen Sie die weitere Ausführung mit der Disposition ab. Die provisorische Fassung ist keine Absage und ersetzt den zuletzt definitiven Aufbau nicht.

Bei **Die Buchung wurde inzwischen geändert. Bitte kurz aktualisieren.** aktualisieren Sie den Auftrag und prüfen die nachgeführten Mengen und offenen Schritte. Bestätigen Sie **Raum bereit** erst gegen diesen Stand, auch wenn bereits eine spätere provisorische Fassung der Buchung angezeigt wird.

Nach **Raum bereit** führen weitere Änderungen an Raum, Form oder Material zu einem verknüpften Folgeauftrag. Die Fertigmeldung im ursprünglichen Auftrag bleibt im Verlauf. Ein automatischer Rückbau nach Ende der Buchung ist nicht Teil dieses Ablaufs; planen Sie nötige Rückbauarbeit separat.

## Mit Änderungen, Absagen und Problemen umgehen

| Anzeige oder Situation | Was tun? |
| --- | --- |
| **Noch frei**, **Übernommen**, **In Arbeit**, **Erledigt** | Zeigt die Zuständigkeit beziehungsweise den Arbeitsstand. Lesen Sie zusätzlich offene Schritte und Hinweise. |
| **Geändert** mit **Änderung übernehmen** | Vergleichen Sie bisherige und neue Angaben. Bestätigen Sie die Änderung und arbeiten Sie nach den aktualisierten Schritten weiter. Freie Arbeit wird automatisch nachgeführt; bereits übernommene oder begonnene Arbeit benötigt gegebenenfalls diese Bestätigung. |
| **Aufgehoben** | Dieser Auftrag verlangt keine weitere Ausführung. Lesen Sie den Grund und gegebenenfalls den weiterhin offenen verknüpften Auftrag. |
| Buchung nach einer Lieferung in einen anderen Raum verlegt | Der verknüpfte Folgeauftrag holt das Gerät am bisherigen Standort und bringt es zum neuen Ziel. Geben Sie dasselbe Gerät nicht nochmals aus dem Lager aus. |
| Buchung annulliert oder Gerät nicht mehr gebucht | Vor der Ausgabe können die Aufträge entfallen. Ist das Gerät bereits ausgegeben oder bereitgestellt, beachten Sie den offenen Rücknahmeauftrag und den tatsächlichen Standort; eine Abholung kann sofort möglich werden. Die Absage allein bestätigt keine Rückgabe. |
| Einrichtungsauftrag fällt weg, Material steht bereits | Lassen Sie stehen, was bereits steht. Stimmen Sie nötiges Wegräumen mit der Disposition ab und planen Sie einen eigenen Auftrag. |

Mit **Problem melden** erfassen Sie **Grund**, **Bisheriger Stand** und **Nächste Handlung**. Das Team behält diese Angaben. **… → Auftrag abgeben** gibt die Zuständigkeit zurück, nicht die bereits bestätigte Arbeit oder eine Geräteausgabe. Ein noch ausgegebenes Gerät bleibt deshalb gesperrt. Stimmen Sie die Weiterarbeit mit der Disposition ab.

Die Disposition kann fremd zugewiesene Schritte lesen, ohne sie anstelle der zuständigen Person abzuhaken. Der **Verlauf** zeigt Arbeitsschritte, Änderungen und bei automatisch erstellten Aufträgen die auslösende Regel. Eine Problemmeldung ist keine Erledigungsbestätigung.

## Einen Klärungsfall entscheiden

Bei widersprüchlichen Regeln oder mehreren möglichen Zielräumen erscheint in **Disposition → Braucht Klärung** ein Fall. Öffnen Sie ihn, prüfen Sie die vorgeschlagenen Teams, Orte, Fristen und Hinweise und wählen Sie die zutreffende Variante. Erst **So entscheiden** bestätigt Ihre Wahl. Ist der Stand inzwischen geändert, prüfen Sie den aktuellen Fall erneut.

Lassen Sie wiederkehrende Widersprüche durch die Administration in den [Auftragsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}) bereinigen, statt zusätzliche gleichartige Handaufträge anzulegen.
