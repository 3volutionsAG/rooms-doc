---
title: "Serien in cordivo buchen und verwalten"
linkTitle: "Serien"
weight: 20
description: 'Wiederkehrende Buchungen erstellen, einzelne oder folgende Termine ändern, Termine annullieren und ergänzen'
---

Eine Serie verbindet wiederkehrende Buchungen. In cordivo können Sie die Termine gemeinsam prüfen und festlegen, ob eine Änderung nur für einen Termin oder auch für folgende Termine gilt. Die [allgemeinen Buchungsregeln, Zusatzleistungen und Grenzen von cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md" >}}) gelten weiterhin.

## Voraussetzung

- Zum Erstellen einer Serie und für **Dieser und alle folgenden** benötigen Sie das globale Recht **Darf Reservationen als Serie buchen** (ID 45).
- Zum Ergänzen benötigen Sie **Darf Reservationen als Serie ergänzen** (ID 54). Eine mit Outlook verknüpfte Serie lässt sich auf diesem Weg nicht ergänzen.
- Für jeden betroffenen Termin gelten die jeweiligen Lese-, Buchungs-, Bearbeitungs- beziehungsweise Annullierungsrechte auf der Ressource und im gewählten Zeitraum. Ein Recht für einen Termin erteilt nicht automatisch Rechte für alle Termine.

Die Administration verwaltet diese Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}). Benutzergruppen können die Länge oder Anzahl der Serientermine begrenzen. Auch feste Seriengrenzen und die Buchungsregeln des Raums gelten.

## Wo finde ich meine Serien und ihre Termine?

Unter **Start → Serien** sehen Sie ROOMS-Serien, bei denen Sie als organisierende Person der Serie eingetragen sind und noch mindestens einen kommenden, nicht annullierten Termin mit vollständigen Detailrechten sehen dürfen. Die Liste zeigt Wiederholung, nächsten Termin und verbleibende Anzahl. Sie ist keine Liste aller Serien, zu denen Sie eingeladen sind.

Öffnen Sie eine Serie dort oder bei einem gespeicherten Serientermin **Alle Termine**. Die Termine sind nach Monaten gruppiert:

- **Alle** zeigt die aktiven Termine, **Abweichend** die vom üblichen Serienzeitpunkt oder Raum abweichenden Termine.
- **Annulliert** zeigt die annullierten Termine separat. Sie sind nicht aus dem Verlauf gelöscht.
- Öffnen Sie einen Monat und dann den gewünschten Termin. Sichtbare Angaben und Aktionen richten sich weiterhin nach Ihren Rechten.
- Bei geteilten Serien führen **Folgt auf die Serie bis …** und **Geht weiter ab dem …** mit **Zeigen** zum anderen Teil.

Bei einzeln aus Outlook übernommenen Serienterminen kann nur **Termin einer Serie** statt einer vollständigen ROOMS-Serienübersicht erscheinen. Das Wiederholungssymbol allein garantiert keine gemeinsam bearbeitbare ROOMS-Serie.

## Eine Serie buchen

1. Wählen Sie unter **Buchen** Raum, ersten Tag und Zeitfenster. Ergänzen Sie Titel, Personen und weitere benötigte Angaben wie bei einer Einzelbuchung.
2. Öffnen Sie **Wiederholung** in der Kalenderzeile beziehungsweise im Erstellbereich oder auf der vollständigen Buchungsseite. Wählen Sie beispielsweise die wöchentliche Wiederholung. Unter **Eigene Wiederholung …**, auf dem Telefon **Eigene Wiederholung**, wählen Sie tägliche, wöchentliche oder monatliche Abstände, Wochentage oder das monatliche Datum beziehungsweise den entsprechenden Wochentag im Monat. **Nur Werktage, Montag bis Freitag** ist eine eigene tägliche Auswahl.
3. Prüfen Sie **Endet**. Unter **Eigene Wiederholung** können Sie zwischen **Am Tag** und **Nach Anzahl** wählen. Beachten Sie **Gekürzt** und das tatsächlich ermittelte Ende: Ihre Gruppen- oder Vorausbuchungsgrenze kann die Serie verkürzen. Eine feste Seriengrenze erfordert eine Korrektur der Eingabe.
4. Warten Sie die Prüfung aller Termine ab. Die Zusammenfassung zeigt vor allem Termine mit Konflikten, Abweichungen oder Hinweisen. **Alle Termine** und **Alle … zeigen** öffnen die ausführliche Auswahl. Prüfen Sie auch fehlendes Equipment und die Kosten.
5. Korrigieren Sie nicht buchbare Termine mit den angebotenen Aktionen, beispielsweise **Wählen**, **Freie Räume suchen** oder einer anderen Zeit. **Auslassen** beziehungsweise **Ausgelassen** bedeutet, dass dieser Termin nicht gebucht wird. Nicht jede Raumregel erlaubt Auslassen. Prüfen Sie die verbleibende Anzahl und die Hinweise zu **Ohne Raum**.
6. Prüfen Sie Status, Versandoptionen, Enddatum und die Anzahl in der Buchungsaktion. Erst die abschliessende Buchungsaktion erstellt die Serie. Prüfen Sie danach die Erfolgsmeldung und die gespeicherten Termine über **Alle Termine**.

### Preise je Termin prüfen

Die Kostenvorschau zeigt die Positionen und Annullierungsbedingungen je Termin sowie die Gesamtsumme. Unterschiedliche Daten, Organisationen, Bestuhlungen oder Bedingungen können zu unterschiedlichen Preisen führen. Prüfen Sie die Einzeltermine, nicht nur die Summe. Ein erforderlicher, aber fehlender Preis ist keine kostenlose Buchung.

Bestehende Termine behalten ihre vereinbarten Preise bei späteren Regeländerungen. Preisrelevante Buchungsänderungen können neue Preise und Bedingungen auslösen. Verlangt cordivo vor dem Speichern eine erneute Preisbestätigung, prüfen und bestätigen Sie das aktualisierte Angebot; ohne Bestätigung wird die Aktion nicht abgeschlossen. Siehe [Kosten beim Buchen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#pflichtangaben-kosten-und-kostenträger" >}}).

### Catering und Equipment je Termin prüfen

Die Vorschau nennt je Termin Bestellungen und Paketbestandteile, die am gewählten Ort oder zur Lieferzeit nicht verfügbar sind. Prüfen Sie die betroffenen Daten, Mengen und verbleibenden Preise vor der Buchungsaktion. Ein Paket kann ohne einzelne Teile mitgehen. Ist ein Angebot an keinem Termin bestellbar, muss die Auswahl korrigiert werden.

Neue oder ergänzte Termine erhalten Bestellungen und Equipment des als Vorlage verwendeten Termins. Nicht lieferbare Bestellungen beziehungsweise Teile und nicht verfügbares Equipment können entfallen, ohne dass deshalb die Raumbuchung entfällt. Die Vorschau und die Rückmeldung nach dem Speichern nennen diese Einschränkungen. Kontrollieren Sie danach den Inhalt der betroffenen Termine; eine gespeicherte Serie garantiert nicht alle Zusatzleistungen. Eine abgelaufene Bestellfrist allein entfernt eine vorhandene Position beim Verschieben nicht.

### Ablehnung durch konfigurierte Prüfungen

[Prüfregeln Ihrer Organisation]({{< relref "3VROOMS-Module/PlaceMe/Pruefungen/_index.md" >}}) können Termine unabhängig von einer freien Raumbelegung ablehnen, beispielsweise aufgrund des Titels. Die Vorschau nennt den Grund und zählt die **buchbaren** Termine. Prüfen Sie bei einer neuen Serie auch ausgelassene Termine; diese werden nicht gebucht.

Bei einer Änderung zeigt **So lässt sich die Serie nicht speichern** die betroffenen Daten und Gründe. Warten Sie die vollständige Prüfung ab und korrigieren Sie Angaben, Zeit oder Wiederholung. Das Auslassen löst nicht jede Ablehnung: Bei einer Teilung können bestehende Buchungen auf ebenfalls abgelehnte Termine übergehen. Solange verbleibende Termine abgelehnt werden, bleibt das Speichern gesperrt. Wiederverwendete Buchungen werden als Änderung geprüft, zusätzliche Termine als Neuanlage. Beim Speichern gelten die dann aktuellen Regeln, auch wenn die Vorschau zuvor erlaubt war.

### Outlook-Regeln und fehlende Raumdeckung

cordivo führt keinen Outlook-Abgleich aus. Die folgenden Angaben beschreiben vorhandene Verknüpfungen und deren Bearbeitungsgrenzen; Speichern, Teilen oder Annullieren sendet keine Outlook-Einladungen oder Absagen. Prüfen und koordinieren Sie bestehende Kalendertermine separat. Eine wartende Synchronisation wird durch erneutes Speichern nicht abgeschlossen.

Ein synchronisierter Raum kann Serien verbieten, nur bis zu einem bestimmten Tag buchbar sein oder die Anzahl belegter Termine begrenzen. Die Prüfung nennt den Raum und die passende Regel. Verwenden Sie die angebotene Kürzung **Bis … kürzen** oder wählen Sie einen anderen Raum. Bei einer Konfliktgrenze des Serienraums können ausgelassene oder verschobene Termine weiterhin als belegt zählen; das Auslassen allein löst diese Ablehnung nicht.

{{% alert title="Ohne Raum ist keine Raumbuchung" color="warning" %}}
**Ohne Raum** bedeutet bei einer von Outlook teilweise angenommenen Serie: Der Besprechungstermin besteht, aber für dieses Datum ist der betreffende Raum nicht gebucht. Verkürzen Sie die Serie oder wählen Sie einen anderen Raum, wenn jedes Datum Raumdeckung benötigt. Weder die gespeicherte Serie noch die Anzeige **Abgeglichen** bestätigt vollständige Raumdeckung. Prüfen Sie die betroffenen Termine und Raumkalender getrennt; cordivo führt keinen Abgleich aus.
{{% /alert %}}

## Einen Termin oder diesen und folgende ändern

Öffnen Sie den gewünschten Termin und wählen Sie **Bearbeiten**. Bei einer unterstützten ROOMS-Serie wählen Sie den Umfang:

| Auswahl | Wirkung |
| --- | --- |
| **Nur dieser Termin** | Ändert die geöffnete Buchung. Ausnahme: Als serienweit gekennzeichnete eigene Felder können auch folgende, noch nicht begonnene Termine ändern; siehe den Hinweis unten. Verschieben im Kalender und die einzelnen Check-in-, Bestätigungs- oder No-show-Aktionen erweitern den Umfang nicht automatisch. |
| **Dieser und alle folgenden** | Bezieht den geöffneten Termin und die danach liegenden Termine ein. Vorherige Termine bleiben unverändert. Beginnen Sie beim ersten Termin, um die Serie ab ihrem Anfang zu ändern. |

1. Wählen Sie den Umfang, bevor Sie die Änderung abschliessen. Prüfen Sie Datum und Raum des geöffneten Termins.
2. Ändern Sie die gewünschten Angaben. Unter **Termine, die mitgehen** prüfen Sie die einbezogenen Termine. Mit **Auswahl ändern** kontrollieren Sie die Monate und die einzelnen Häkchen. Abweichende Termine sind zunächst ausgenommen; beziehen Sie sie nur bewusst ein. Gesperrte, nicht erlaubte oder gerade anderweitig bearbeitete Termine können nicht mitgehen.
3. Prüfen Sie vor dem Speichern die angekündigten Folgen: neue Status beziehungsweise Bestätigungen, entfallende Leistungen, Kosten, Annullierungen und Outlook-Einladungen. Raum und Zeit werden nicht allein durch die Übernahme anderer Angaben bei allen abweichenden Terminen vereinheitlicht.
4. Prüfen Sie die Aktion, beispielsweise **… Termine speichern** oder **Ab … neu anlegen**, und führen Sie sie erst danach aus. Kontrollieren Sie die Erfolgsmeldung, ausgelassene Termine und die gespeicherte Auswahl. Ein Teilerfolg ist keine Bestätigung jeder vorgesehenen Änderung.

{{% alert title="Eigene Felder mit Wirkung auf folgende Termine" color="warning" %}}
Die Administration kann für ein [eigenes Buchungsfeld]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md" >}}) **Gilt für die ganze Serie** festlegen. Ändern Sie dessen Wert, gilt die Änderung auch bei **Nur dieser Termin** für folgende, noch nicht begonnene Termine. Unverändert gelassene Felder behalten dort ihre eigenen Werte. Verwendet eine aktive Preisregel dieses Feld, können dadurch auch Preise und Annullierungsbedingungen dieser Folgetermine neu berechnet werden. Prüfen Sie vor dem Speichern die betroffenen Termine und Beträge. Nicht erlaubte oder nicht bepreisbare Folgetermine können ausgelassen werden; kontrollieren Sie die Rückmeldung und die gespeicherten Termine.
{{% /alert %}}

**Anlass- und Lektionsbuchungen:** Ab einem damit verknüpften Termin ist **Dieser und alle folgenden** ausgeschlossen. Verknüpfte folgende Termine können auch bei einem anderen Starttermin nicht mitgehen. Bearbeiten Sie die einzelne Buchung im erlaubten Umfang; eine gemeinsame Änderung ist in cordivo nicht möglich. Ziehen Sie bei Bedarf die Betreuung bei. Beim Annullieren gelten stattdessen die Rechte je Termin, einschliesslich der zusätzlichen Rechte für importierte Lektionen; siehe [Anlass- und Lektionsbuchungen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#eine-buchung-eines-anlasses-oder-einer-lektion-bearbeiten" >}}).

### Neue Zeit, neues Muster oder anderes Ende

Ein neues Wiederholungsmuster, ein anderes Ende oder eine neue regelmässige Zeit kann die Serie ab dem gewählten Termin teilen. Frühere Termine bleiben im bisherigen Teil; der spätere Teil wird als eigene, verknüpfte Serie geführt. Eine reine Zeitänderung am ersten Termin kann die regelmässige Zeit in derselben Serie ändern. Die Vorschau erklärt den tatsächlichen Umfang. Bei einer Muster- oder Endänderung können zusätzliche Termine entstehen oder überschüssige Termine annulliert werden; dabei können Annullierungskosten anfallen.

{{% alert title="Serienänderungen aktualisieren Outlook nicht" color="warning" %}}
Die Vorschau kann Absagen und neue Einladungen ankündigen. cordivo führt diese Übertragung nicht aus. Prüfen Sie die Vorschau vor dem Abschluss und koordinieren Sie die bestehenden Kalendertermine separat, auch wenn Sie nur die Uhrzeit ändern. Eine Änderung der organisierenden Person bleibt bei einer mit Outlook verknüpften ROOMS-Serie gesperrt.
{{% /alert %}}

Wird die Serie zwischen Vorschau und Speichern geändert, ist der Abschluss gesperrt. Laden Sie die Termine über die angebotene Aktion neu und prüfen Sie die aktualisierte Auswahl und Folgen. Bei diesem reinen Serienkonflikt bleiben Ihre Feldeingaben erhalten. Zeigt cordivo dagegen einen Konflikt der geöffneten Buchung mit **Aktuelle Version laden**, ersetzt das Laden deren ungespeicherte Eingaben wie bei einer Einzelbuchung.

## Termine annullieren

Öffnen Sie **Alle Termine → Termine annullieren …** oder beim Serientermin **Weitere Aktionen → Annullieren …**. Welche Auswahl verfügbar ist, hängt von Ihren Rechten und den betroffenen Terminen ab.

1. Prüfen Sie **Was annullieren?** und wählen Sie **Nur diesen Termin**, **Alle kommenden Termine** oder **Termine auswählen …**. **Alle kommenden Termine** meint noch nicht begonnene Belegungen einschliesslich Vorlaufzeit ab jetzt, nicht erst die Termine ab der geöffneten Buchung.
2. Bei **Termine auswählen …** grenzen **Von** und **Bis** die Auswahl einschliesslich beider Tage in der Serienzeitzone ein. Prüfen und ändern Sie die Häkchen je Monat und Termin. **… Termine wählen** übernimmt nur die Auswahl in die Rückfrage; es annulliert noch nichts.
3. Prüfen Sie die Anzahl, nicht annullierbare Termine und die angekündigten Folgen für Raum, Catering und mitgebuchte Ressourcen. Falls **Kosten** angeboten wird, prüfen Sie die gewählte Option: **Annullierungskosten verrechnen**, **Alle Kosten verrechnen** oder **Keine Kosten verrechnen**. Die Auswahl benötigt das globale Recht **Darf Reservationen mit Kosten editieren** (ID 61). Ohne diese Auswahl gelten die normalen Annullierungskosten.
4. Prüfen Sie **Mails zur Annullierung verschicken**. Die Auswahl betrifft die Planung von Mitteilungen an buchende und organisierende Personen sowie Verantwortliche. Sie aktiviert weder Mailversand noch Outlook-Absagen oder Dienstleistermails. Informieren Sie Betroffene direkt.
5. Bestätigen Sie erst danach **… Termine annullieren**. **Behalten** schliesst ohne Annullierung. Prüfen Sie anschliessend die Rückmeldung und die verbleibenden Termine.

{{% alert title="Auswahl und Ergebnis prüfen" color="warning" %}}
Annullieren gibt Räume und Zusatzressourcen frei und annulliert zugehörige Bestellungen; Gebühren können entstehen. Die Buchungen bleiben mit annulliertem Status erhalten. Nicht erlaubte, gesperrte oder auf Outlook wartende Termine können bestehen bleiben, während andere annulliert werden. Prüfen Sie deshalb die tatsächliche Ergebnisliste. Bei einer Datumsbereichsauswahl zählt der beim Ausführen aktuelle Terminstand: Auch ein inzwischen in diesen Bereich verschobener Termin kann dazugehören. Eine gespeicherte Annullierung ist kein Zustellnachweis der Absagen.
{{% /alert %}}

Termine mit Zahlungen sind von **Dieser und alle folgenden** ausgeschlossen. Die Serienannullierung verarbeitet sie ebenfalls nicht, auch nicht mit **Nur diesen Termin** im Dialog **Was annullieren?**. Bei einer gemischten Auswahl können andere Termine annulliert werden, während Termine mit Zahlung bestehen bleiben. Die [Zahlungseinrichtung für einzelne Buchungsaktionen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#buchungen-mit-rechnung-oder-kostenstellenzahlung" >}}) hebt diese Seriengrenzen nicht auf.

**Einzelner vorausbezahlter Termin über den Simulator:** Öffnen Sie diesen Termin und wählen Sie **Weitere Aktionen → Termin annullieren**. Damit verwenden Sie die separate [Annullierung mit Erstattung]({{< relref "3VROOMS-Module/PlaceMe/_index.md#vorausbezahlte-buchung-annullieren-und-erstatten" >}}), nicht den Dialog **Was annullieren?**. Prüfen Sie die Erstattung und den gespeicherten Terminstatus. Klären Sie andere nicht unterstützte Zahlungsaktionen mit Ihrer Betreuung; eine offene Erstattung darf nicht umgangen werden.

## Einen Termin ergänzen

Öffnen Sie **Alle Termine → Termin ergänzen**. Der Vorschlag folgt dem Serienmuster nach dem letzten aktiven Termin und kann über das bisher gespeicherte Ende hinausreichen. Er bestätigt keine Verfügbarkeit.

1. Prüfen oder ändern Sie **Tag**, **Zeit** und **Raum**. Titel, Personen und weitere Angaben werden aus der Serie übernommen.
2. Warten Sie die Verfügbarkeitsprüfung ab. Wählen Sie bei Belegung einen anderen Raum oder Zeitpunkt. Ein Termin vor dem ersten aktiven Serientermin oder ein zweiter aktiver Termin am selben Tag wird abgewiesen.
3. Prüfen Sie vor **Ergänzen** die Hinweise auf entfallende Bestellungen, Paketbestandteile und fehlendes Equipment. Wählen Sie erst danach **Ergänzen** und kontrollieren Sie die Erfolgsmeldung und verbleibenden Leistungen. **Öffnen** zeigt den ergänzten Termin.

Bei einer Outlook-Verknüpfung, einer extern verwalteten Serienkennung oder ausstehendem Kalenderabgleich kann Ergänzen gesperrt sein. Beginnt der Outlook-Abgleich während der Eingabe, schliessen Sie den Dialog; **Ergänzen** ist dann nicht verfügbar. Die Aktion fügt einen Termin zur vorhandenen Serie hinzu und ist keine allgemeine Verlängerung aller Wiederholungen.
