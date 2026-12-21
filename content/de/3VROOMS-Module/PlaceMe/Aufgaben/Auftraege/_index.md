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

Ausführen und Disponieren erlauben auch das Lesen im jeweiligen Geltungsbereich. **Disponieren allein erlaubt nicht, eine Bereitstellung oder Rückgabe zu bestätigen.** Bei Gerätewegen müssen die Ausführungsrechte zu den benötigten Orten passen, etwa zum Lager und zum Zielraum. Die Administration richtet [Rollen und Zuweisungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}) entsprechend ein.

Ein Buchungsrecht ist für die Arbeit am Auftrag nicht erforderlich. Der Auftrag erteilt aber keine zusätzlichen Rechte auf die verknüpfte Buchung; Buchungsdetails und der Link dorthin bleiben von deren Sichtbarkeit abhängig.

## Wo finde ich meine Arbeit?

Öffnen Sie **Aufgaben → Aufträge**. Wenn Sie ausschliesslich Zugriff auf Aufträge haben, öffnet sich dieser Bereich direkt. **Zu bestätigen** und **Bestellungen** bleiben separate Register, soweit Sie dafür berechtigt sind.

- **Meine Arbeit** zeigt Ihre zugewiesenen Aufträge. Unter **Zum Übernehmen** stehen freie Aufträge, die Sie selbst übernehmen dürfen. Dies erlaubt die Administration je Team unter [**Freie Aufträge**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md#freie-aufträge-selbst-übernehmen" >}}).
- Mit dem Dispositionsrecht wechseln Sie zu **Disposition**. Dort sehen Sie im erlaubten Umfang auch freie und anderen Personen zugewiesene Aufträge sowie **Braucht Klärung**. Ohne Dispositionsrecht heisst die Teamansicht **Alle Aufträge**.
- Wählen Sie den **Tag** und gegebenenfalls ein **Team**. **Heute** enthält auch noch offene Aufträge früherer Tage. Eine Textsuche durchsucht die Aufträge unabhängig vom gewählten Tag; der Teamfilter bleibt wirksam. **Erledigte anzeigen** bezieht abgeschlossene Einträge ein.

Die Zeiten richten sich nach Ihrer Profilzeitzone, ersatzweise nach der Browserzeitzone. **bis** bezeichnet eine Frist, **ab** einen frühesten Beginn und **Ab sofort** einen bereits erreichten frühesten Beginn. Das ist keine automatische Erledigung.

Öffnen Sie einen Auftrag, um Ort, Team, Zuständigkeit, Hinweise, Schritte und **Verlauf** zu prüfen. Am Computer erscheint er im Seitenpanel, auf dem Telefon bildschirmfüllend. **Aufträge** oben führt zur Liste zurück. Prüfen Sie auf gemeinsam genutzten Telefonen auch das angezeigte angemeldete Konto.

Liste, geöffneter Auftrag und Aufgabenanzahl werden regelmässig nachgeladen. Wenn für den gewählten Tag nur erledigte Aufträge vorhanden sind, steht **Für diesen Tag ist nichts mehr offen.** Verwenden Sie **Erledigte anzeigen**, um die abgeschlossene Arbeit zu sehen.

## Einen Auftrag von Hand erstellen und zuweisen

Ein manueller Auftrag ist unabhängig von einer Buchung, Bestellung und Preisberechnung.

1. Wechseln Sie zu **Disposition** und wählen Sie **Auftrag erstellen**.
2. Geben Sie die **Tätigkeit** ein und wählen Sie **Team** sowie **Ort**. Ergänzen Sie bei Bedarf eine **Ortsangabe**, beispielsweise den Empfang, und **Hinweise**.
3. Wählen Sie unter **Zeitpunkt oder Frist** den Tag und eine Frist, einen frühesten Beginn oder ein Zeitfenster. Prüfen Sie **Ab** und **Bis**, soweit angeboten.
4. Wählen Sie unter **Zuständig** eine angebotene Person oder lassen Sie den Auftrag **Noch frei**. Nach einem Ortswechsel kann eine zuvor gewählte Person entfallen, wenn sie dort nicht ausführen darf.
5. Wählen Sie **Erstellen** und prüfen Sie den geöffneten Auftrag.

Über **Zuweisen** beziehungsweise die Zuständigkeitsauswahl im Auftrag ändern Sie die verantwortliche Person. Zur Auswahl stehen aktive Teammitglieder mit den passenden Ausführungsrechten. Die Disposition darf auch dann zuweisen, wenn das Team keine Selbstübernahme erlaubt. Stimmen Sie einen Wechsel während der Ausführung direkt mit den Beteiligten ab: Die neue Zuständigkeit bestätigt weder eine Gerätebewegung noch den tatsächlichen Standort.

Personen ohne Vor- und Nachnamen erscheinen mit ihrer E-Mail-Adresse, ersatzweise mit dem Anmeldenamen oder **Person ohne Namen**. Der Verlauf hält die Personenbezeichnung zum Zeitpunkt der jeweiligen Aktion fest; spätere Namensänderungen ändern vorhandene Einträge nicht.

Wer einen freien Auftrag unter **Zum Übernehmen** auswählt, verwendet **Übernehmen**, bei einer Abholung **Abholung übernehmen**. Bei gleichzeitigen Zuweisungen oder Übernahmen gilt die erste erfolgreiche Zuordnung. Meldet cordivo eine zwischenzeitliche Änderung, prüfen Sie den neu geladenen Auftrag, bevor Sie nochmals handeln.

Nach erledigter manueller Arbeit bestätigt die zuständige Person **Erledigt**. Die Disposition kann einen manuellen Auftrag über **… → Auftrag aufheben** mit einer Begründung abschliessen. Das annulliert keine Buchung.

## Ein Gerät bringen und zurück ins Lager nehmen

**Übernehmen weist nur die Arbeit zu.** Die zuständige Person meldet mit **Im Raum bereitgestellt** oder **Zurück im Lager**, dass das Gerät tatsächlich dort steht. Prüfen Sie vor der Ausführung Route, Frist und Hinweise. Der angezeigte Abholort beruht auf den bestätigten Gerätebewegungen; eine fehlende Meldung kann deshalb eine Rückfrage im Team erfordern.

Ein Gerät bleibt auch dann buchbar, wenn es noch in einem Raum steht oder seine Rückgabe nicht gemeldet wurde. Massgeblich sind die Belegungen durch Buchungen und die übrigen Buchbarkeitsregeln, nicht eine offene Abholung. Das gilt auch für Serien und die klassische Oberfläche. Eine erfolgreiche Buchung bestätigt nicht, dass das Gerät bereits im Lager liegt.

### Bringen

1. Übernehmen Sie den Auftrag oder lassen Sie ihn sich zuweisen. Übernehmen Sie offene Änderungen und lassen Sie Klärungen vor dem Geräteweg entscheiden.
2. Prüfen Sie den Abholhinweis und holen Sie das bezeichnete Gerät am angegebenen Ort. Der nächste Bringauftrag kann einen anderen Raum statt des Lagers nennen. Läuft dort noch eine Sitzung, beachten Sie deren angezeigte Endzeit und stimmen Sie eine frühere Abholung ab. Steht das Gerät bereits im Zielraum, prüfen Sie es dort.
3. Erledigen Sie die angezeigten Prüfungen unter **Vor Ort**, beispielsweise **Bild und Ton geprüft**.
4. Bestätigen Sie **Im Raum bereitgestellt**, wenn das Gerät tatsächlich im Zielraum steht, alle erforderlichen Prüfungen erledigt sind und keine Änderung oder Klärung offen ist. Damit ist das Bringen abgeschlossen und der Standort gemeldet.

### Abholen

1. Öffnen Sie den zugehörigen Abholauftrag und übernehmen Sie ihn oder lassen Sie ihn sich zuweisen. Prüfen Sie den Abholort und den frühesten Beginn. Übernehmen Sie offene Änderungen und lassen Sie Klärungen vor dem Geräteweg entscheiden.
2. Lesen Sie vor dem Abholen den Hinweis zur nächsten Sitzung. Wird das Gerät direkt weitergebracht oder bleibt es für die nächste Sitzung im Raum, stimmen Sie sich mit der zuständigen Person ab, statt es unnötig ins Lager zu tragen. Andernfalls holen Sie es am angegebenen Ort ab.
3. Ist die Rückgabe ins Lager nötig, bringen Sie das Gerät dorthin und bestätigen Sie erst dort **Zurück im Lager**. Damit sind die Rückgabe und der Abschluss der Abholung gemeldet. Bei direkter Weitergabe gilt stattdessen der folgende Ablauf.

### Direkt zur nächsten Sitzung

Ist der nächste Bringauftrag am selben Tag bereits einer Person zugewiesen, kann die offene Abholung anzeigen, wer das Gerät direkt zum nächsten Raum bringt oder dass es dort für die nächste Sitzung bleibt. Die Zuweisung allein erledigt die Abholung noch nicht und bestätigt keine Gerätebewegung.

Mit **Im Raum bereitgestellt** im nächsten Auftrag wird auch die frühere offene Abholung erledigt, sofern deren Sitzung bereits begonnen hat oder vorbei ist. Sie zeigt **Direkt weitergebracht** mit Person, Zeitpunkt und Ziel oder **Bleibt für die nächste Sitzung**. Bestätigen Sie dafür keine Rückgabe ins Lager.

Wird ein bereits bereitgestelltes Gerät für eine frühere Sitzung verwendet, bevor die ursprüngliche Sitzung begonnen hat, bleibt deren Bedarf bestehen. cordivo erstellt dafür einen neuen Bringauftrag mit derselben Frist; die zugehörige Abholung bleibt offen. Prüfen Sie diese zusätzliche Arbeit in der Disposition.

{{% alert title="Fehlende Bestätigung prüfen" color="warning" %}}
Steht **Bestätigung noch ausstehend**, ist die Antwort auf die Geräteaktion nicht angekommen. Verwenden Sie **Erneut prüfen** und prüfen Sie den gespeicherten Schritt. Eine fehlende Antwort ist weder eine bestätigte Bereitstellung noch eine bestätigte Rückgabe. Bewegen Sie das Gerät nicht ein zweites Mal nur wegen der fehlenden Antwort.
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
| **Aufgehoben** | Führen Sie den ursprünglichen Auftrag nicht weiter aus. Lesen Sie den Grund, Hinweise zum Geräteverbleib und gegebenenfalls den weiterhin offenen verknüpften Auftrag. |
| Buchung nach einer Lieferung in einen anderen Raum verlegt | Der verknüpfte Folgeauftrag bringt das Gerät vom bisherigen Standort zum neuen Ziel. Prüfen Sie die Route und melden Sie dort **Im Raum bereitgestellt**. |
| Buchung annulliert oder Gerät nicht mehr gebucht, für diesen Termin steht laut Meldungen noch kein Gerät im Raum | Bringen und Abholen werden aufgehoben. Haben Sie das Gerät bereits geholt, bringen Sie es zurück ins Lager; der Hinweis im aufgehobenen Bringauftrag erinnert die zuständige Person daran. |
| Buchung annulliert oder Gerät nicht mehr gebucht, Gerät steht bereits im Raum | Beachten Sie den offenen Abholauftrag und den tatsächlichen Standort; eine Abholung kann sofort möglich werden. Die Absage allein bestätigt keine Rückgabe. |
| Annullierte Buchung provisorisch wieder geöffnet | Bereits aufgehobene Aufträge bleiben aufgehoben. Neue Bereitstellungs- oder Einrichtungsaufträge entstehen erst mit einer erneuten definitiven Buchung. Eine weiterhin nötige Abholung bleibt davon unabhängig. |
| Einrichtungsauftrag fällt weg, Material steht bereits | Lassen Sie stehen, was bereits steht. Stimmen Sie nötiges Wegräumen mit der Disposition ab und planen Sie einen eigenen Auftrag. |

Mit **Problem melden** erfassen Sie **Grund**, **Bisheriger Stand** und **Nächste Handlung**. Das Team behält diese Angaben. **… → Auftrag abgeben** gibt die Zuständigkeit zurück, nicht die bereits bestätigte Arbeit. Es meldet auch keine Geräterückgabe. Stimmen Sie die Weiterarbeit und den tatsächlichen Geräteverbleib mit der Disposition ab.

Die Disposition kann fremd zugewiesene Schritte lesen, ohne sie anstelle der zuständigen Person abzuhaken. Der **Verlauf** zeigt Arbeitsschritte, Änderungen und bei automatisch erstellten Aufträgen die auslösende Regel. Eine Problemmeldung ist keine Erledigungsbestätigung.

## Einen Klärungsfall entscheiden

Bei widersprüchlichen Regeln oder mehreren möglichen Zielräumen erscheint in **Disposition → Braucht Klärung** ein Fall. Öffnen Sie ihn, prüfen Sie die vorgeschlagenen Teams, Orte, Fristen und Hinweise und wählen Sie die zutreffende Variante. Erst **So entscheiden** bestätigt Ihre Wahl. Ist der Stand inzwischen geändert, prüfen Sie den aktuellen Fall erneut.

Lassen Sie wiederkehrende Widersprüche durch die Administration in den [Auftragsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md" >}}) bereinigen, statt zusätzliche gleichartige Handaufträge anzulegen.
