---
title: "Buchungsregeln und allgemeine Vorgaben verwalten"
linkTitle: "Buchungsregeln"
weight: 16
description: 'Genehmigung, Feldwerte, Statuswahl, gesperrte Aktionen und Mails regeln sowie allgemeine Buchungsvorgaben finden'
---

Unter **Einstellungen → Regeln → Buchungen** legen Sie fest, wie cordivo Buchungen verarbeitet. Wählen Sie **Buchungsfenster**, **Genehmigung**, **Prüfungen**, **Werte**, **Gesperrte Aktionen**, **Mails** oder **Türen** nach dem gewünschten Ergebnis. Die [eigenen Felder]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md" >}}) verwalten Sie unter **System → Felder**, allgemeine Vorgaben unter **System → Allgemein**.

## Voraussetzung

Sie benötigen beide globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26).

Diese Anleitung beschreibt die Regeln für Buchungen in cordivo. Sie ersetzt keine kundenspezifische Erweiterungsdokumentation. Das **Buchungsfenster** gilt auch beim Speichern über die klassische Oberfläche und Outlook. Daraus folgt keine gleiche Durchsetzung der übrigen Regelarten in allen Oberflächen und Importen. Sperrzeiten, Feiertage und Öffnungszeiten verwalten Sie separat unter [Zeiten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/_index.md" >}}).

## Die passende Regelart wählen

{{< bootstrap-table "table table-striped" >}}
| Bereich | Wirkung | Wenn mehrere Regeln passen |
| --- | --- | --- |
| **Buchungsfenster** | Frühesten und spätesten Starttag einer Buchung festlegen. | Die kleinste Grenze bei **höchstens**, die grösste bei **mindestens** gilt. |
| **Werte** | Ein eigenes Feld beim Anlegen vorbelegen oder beim Anlegen und Ändern aus anderen Angaben ableiten. | Die erste passende Regel **je Feld** gilt. |
| **Prüfungen** | Die Buchung mit einer Meldung ablehnen. | Alle passenden Prüfungen lehnen ab; cordivo zeigt ihre Meldungen. |
| **Genehmigung → Bestätigung verlangen** | Eine neue oder geänderte Buchung zur Bestätigung auf provisorisch setzen, nie automatisch definitiv bestätigen. | Die erste passende Regel gilt. |
| **Genehmigung → Wählbare Status** | Bestimmte Status aus der Auswahl entfernen. | Alle passenden Regeln schränken die Auswahl ein. |
| **Gesperrte Aktionen** | Annullieren, Freigeben, Beenden oder **Als nicht erschienen melden** unter Bedingungen sperren. | Jede passende Regel kann die Aktion sperren. |
| **Mails** | Eine Mail ergänzen, eine Standardmail ersetzen oder unterdrücken; eine Änderungsmail durch eine Regel auslösen. | Jede ergänzte Mail wird eingeplant. Je Standardmail entscheidet die erste passende Regel, die sie sendet, ersetzt oder unterdrückt. |
| **Türen** | Beim Check-in die am Raum zugeordneten Türen ansprechen; siehe [Türzuordnung und Simulator]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Tueren/_index.md" >}}). | Mehrere passende Regeln führen zu einer gemeinsamen Türanfrage. Eine nicht zuverlässig auswertbare Türregel verhindert das Öffnen. |
{{< /bootstrap-table >}}

Wo die erste passende Regel entscheidet, ordnen Sie spezielle Fälle oberhalb allgemeiner Regeln an. Eine neue Regel prüft oder verändert bestehende Buchungen nicht rückwirkend; ihre Wirkung zeigt sich beim nächsten passenden Vorgang.

**Genehmigung** zeigt beide Teile auf einer Seite, jeweils mit eigener Reihenfolge und **Regel hinzufügen**. Wer eine Buchung bestätigt, legen Sie weiterhin im Workflow der Ressource fest. Gespeicherte Produktlinks zu den früheren Einzelbereichen öffnen den zugehörigen Teil; Links zu **Felder** oder **Allgemein** führen zu deren Verwaltung unter **System**.

## Buchungsfenster

Unter **Buchungsfenster** legen Sie pro Regel **höchstens** eine Anzahl Tage im Voraus oder **mindestens** eine Anzahl Tage Vorlauf fest. Es zählen **Kalendertage ab heute in der Zeitzone der Ressource**, nicht volle 24-Stunden-Abstände. Geprüft wird der **Beginn** der Buchung, nicht deren Ende.

- **mindestens 2 Tage** bei einer Buchung am Montag erlaubt den Beginn ab Mittwoch 00:00.
- **höchstens 30 Tage** erlaubt den Beginn bis zum Ende des 30. Tags nach heute.
- Ohne passende Regel setzt diese Regelart keine Grenze. Andere Rechte, Vorbereitungsfristen, Gruppen-Seriengrenzen und Exchange-Buchungsregeln gelten zusätzlich.

1. Wählen Sie **Regel hinzufügen** und stellen Sie den Entwurf auf **Inaktiv**, wenn er noch nicht wirken soll.
2. Wählen Sie Ressourcen oder Standorte, die betroffenen Benutzergruppen sowie **höchstens** oder **mindestens** und eine ganze Zahl von **0 bis 3650** Tagen.
3. Prüfen Sie das angezeigte Datumsbeispiel und warten Sie auf die automatische Speicherung. Eine Regel benötigt keine zusätzlichen **Wenn**-Bedingungen.
4. Aktivieren Sie die geprüfte Regel und testen Sie Grenztage mit den betroffenen Gruppen und Ressourcen.

Mehrere passende Regeln werden **gemeinsam strenger**, nicht durch ihre Reihenfolge oder die grosszügigste Gruppe ersetzt. Soll eine Gruppe weiter voraus buchen dürfen, nehmen Sie sie mit **Alle ausser** aus den strengeren Regeln aus und geben ihr bei Bedarf eine eigene Grenze. Massgebend sind die Gruppen der handelnden Person. **Was ausserdem begrenzt** unterscheidet davon die angezeigten Rollen- und Exchange-Vorgaben.

Cordivos Raumsuche und Datumsauswahl berücksichtigen das Buchungsfenster auch für mitgebuchte Ressourcen. Beim Speichern wird erneut geprüft. Eine bestehende Buchung wird für diese Grenze nicht nochmals geprüft, wenn **Beginn, Ressource und Status unverändert** bleiben; eine Änderung nur des Endes löst diese Prüfung nicht aus. Annullieren ist davon nicht blockiert, Wiederaktivieren wird geprüft. Fixes Equipment hat kein eigenes Buchungsfenster.

## Regeln sicher einrichten

Die Karten lassen sich am Computer und auf dem Telefon [direkt über ihre hervorgehobenen Wörter bearbeiten]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#regeln-direkt-im-satz-bearbeiten" >}}). Mehrfachauswahlen und Eingaben mit **Übernehmen** müssen Sie zuerst bestätigen; erst danach kann die vollständige Regel automatisch speichern. Das gilt auch für die Tageszahl im Buchungsfenster.

{{% alert title="Automatische Speicherung und unmittelbare Wirkung" color="warning" %}}
Vollständige Änderungen an Regeln speichern automatisch. Neue Regeln sind zunächst **Aktiv**. Schalten Sie einen neuen Entwurf vor dem Vervollständigen auf **Inaktiv**, wenn er noch nicht wirken soll. Auch eine Änderung an einer vorhandenen aktiven Regel wirkt nach erfolgreicher Speicherung. Testen Sie mit abgestimmten Buchungen und Empfängern; gespeicherte Testbuchungen sind keine Simulation. Mailregeln planen Nachrichten, versenden sie aber nicht.
{{% /alert %}}

1. Öffnen Sie den gewünschten Bereich unter **Einstellungen → Regeln → Buchungen**, wählen Sie **Regel hinzufügen** und stellen Sie den Entwurf auf **Inaktiv**. Unter **Genehmigung** wählen Sie die Aktion im gewünschten Teil.
2. Falls die Karte einen **Titel** anbietet, erfassen Sie ihn in der obersten Zeile. Bei **Prüfungen**, **Bestätigung verlangen**, **Wählbare Status** und **Gesperrte Aktionen** sehen Buchende ihn, wenn die Regel etwas verhindert. Benennen Sie den Grund verständlich.
3. Begrenzen Sie die Ressourcen und Standorte sowie die angebotenen Vorgänge und Benutzergruppen. Für Gruppen zählt die **handelnde Person**, nicht automatisch die organisierende Person einer Buchung. Ausgewählte Standorte schliessen ihre Unterstandorte ein.
4. Legen Sie unter **Wenn** die Bedingungen fest. **und** verbindet gemeinsam erforderliche Bedingungen; **oder** beginnt eine Alternative. Eine vollständig erfüllte Gruppe genügt. Unter **Felder der Buchung** stehen aktive eigene Felder mit typgerechten Vergleichen zur Verfügung. Wert- und Mailregeln dürfen ohne Bedingung für den gesamten gewählten Geltungsbereich gelten. Dann zeigt die Karte **Bedingung hinzufügen**; damit schränken Sie die Regel bei Bedarf ein.
5. Vervollständigen Sie das Ergebnis, beispielsweise Zielfeld und Wert, gesperrten Status oder Mailvorlage und Empfänger. Warten Sie auf **Gespeichert**. Prüfen Sie Reihenfolge und [Speicherstatus, Wiederholen und Konflikte]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#speicherstatus-und-konflikte" >}}).
6. Aktivieren Sie die geprüfte Regel, warten Sie erneut auf **Gespeichert** und testen Sie passende und nicht passende Fälle sowie die betroffenen Benutzergruppen. Prüfen Sie beim Buchen Status, Meldungen und tatsächlich gespeicherte Werte; bei Mailregeln die vorgesehenen Empfänger. Eine Zustellung erfolgt nicht.

Die Vorschau oder das Statusangebot ersetzt die Prüfung beim Speichern nicht. Eine zwischenzeitliche Regeländerung kann einen zuvor erlaubten Abschluss verhindern.

### Beginn, Beginndatum und Dauer unterscheiden

Wählen Sie die angebotenen Felder nach ihrer Bedeutung. Die Bezeichnungen entsprechen denen in Filtern, Listen und Exportzuordnungen; je nach Regelart steht nur ein Teil der Felder zur Verfügung. Eine Beziehung nennt die betroffene Angabe, beispielsweise **Organisiert von** oder **Ressource: Kurzname**.

- **Beginn** ist Datum und Uhrzeit der Buchung. In Regeln wird der eingegebene Vergleichswert mit der Uhrzeit am Ressourcenstandort verglichen, nicht automatisch mit Ihrer Profilzeitzone. Prüfen Sie Regeln für Ressourcen in unterschiedlichen Zeitzonen besonders sorgfältig.
- **Beginndatum** ist nur der Kalendertag des Buchungsbeginns am Ressourcenstandort. Eine Buchung kurz vor Mitternacht kann deshalb zu einem anderen Tag gehören als in UTC oder in Ihrer Profilzeitzone.
- **Dauer** ist die Zeit zwischen Beginn und Ende ohne Vor- und Nachlauf. Erfassen Sie den Vergleichswert in den im Editor angegebenen **Stunden**.

Prüfen Sie die Regel vor der Aktivierung mit passenden und nicht passenden Zeitpunkten, bei Datumsgrenzen auch mit einer Buchung nahe Mitternacht.

### Werte vorbelegen oder ableiten

**belege vor** setzt beim Anlegen einen konstanten Wert, wenn das betreffende Feld im Vorschlag leer ist. Eine vorhandene Eingabe bleibt erhalten.

**leite ab** übernimmt den Wert aus einer angebotenen passenden Quelle, etwa einem anderen eigenen Feld der Buchung oder der organisierenden Person. Das abgeleitete Feld ist für Benutzende schreibgeschützt. Verwenden Sie nur die angebotenen Quellen; daraus folgt keine allgemeine Übernahme sämtlicher Anlass- oder Personendaten.

Soll ein Feld bei jeder passenden Buchung vorbelegt oder abgeleitet werden, können Sie die letzte Bedingung einer Wertregel entfernen. Ressourcen, Vorgänge und Benutzergruppen begrenzen die Wirkung weiterhin. Prüfen Sie dabei die Reihenfolge: Eine allgemeine Regel oberhalb spezieller Regeln kann deren Wirkung für dieses Feld verhindern. Am [gespeicherten Buchungsfeld im Register **Regeln**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md#regeln-direkt-am-buchungsfeld-bearbeiten" >}}) können Sie dieselben Wertregeln bearbeiten.

### Status und Aktionen begrenzen

**Wählbare Status** nimmt **Provisorisch**, **Temporär** oder **Definitiv** aus der erlaubten Auswahl. Es erteilt kein Buchungsrecht. Bleibt kein zulässiger Status übrig, kann die Buchung nicht abgeschlossen werden.

**Bestätigung verlangen** ist davon getrennt: Eine passende Regel führt die Buchung in den provisorischen Anfangsstatus des Ressourcenworkflows. Fehlt ein solcher Status, wird der Vorgang mit einem Hinweis abgelehnt. Prüfen Sie deshalb den Workflow, nicht nur das Statusmenü. Folgen wie Kosten, Bestellungen und weitere Prüfungen richten sich nach dem resultierenden Status.

**Gesperrte Aktionen** schränkt bestehende Rechte ein und kann sie nie erweitern. Die Entscheidung bezieht sich auf die gespeicherte Buchung und die handelnde Person. Eine gesperrte Aktion wird in cordivo nicht angeboten; eine Regel, die eine Aktion erlaubt erscheinen lässt, ersetzt deren sonstige Voraussetzungen nicht.

### Mails gezielt steuern

Diese Regeln speichern die vorgesehenen Vorlagen und Empfänger. cordivo führt den Mailversand nicht aus. **ergänze**, **ersetze**, **unterdrücke** und **sende** beschreiben die Mailplanung, keine zugestellten Nachrichten. Prüfen Sie benötigte Benachrichtigungen mit Ihrer Betreuung und informieren Sie Betroffene direkt.

- **ergänze**: Wählen Sie eine Vorlage und die gewünschten Empfänger. Jede passende Ergänzungsregel kann eine eigene Mail einplanen. Bei einer gemeinsamen Serienspeicherung wird dieselbe Ergänzungsregel nur einmal eingeplant.
- **ersetze**: Wählen Sie die Standardmail sowie die neue Vorlage und deren Empfänger. Ersetzt wird eine Standardmail, die nach den übrigen Versandvorgaben tatsächlich anstehen würde. Die Regel erzwingt keine ansonsten ausbleibende Standardmail.
- **unterdrücke**: Verhindert die ausgewählte Standardmail, beispielsweise **Bestätigung** oder **Buchung geändert**, nicht sämtliche Benachrichtigungen und keine Outlook-Einladungen. Andere Mails wie Dienstleister-, Tages- oder Teilnehmendenmeldungen folgen ihren eigenen Vorgaben.
- **sende**: Ist für **Buchung geändert** beim Vorgang **Geändert** vorgesehen. Damit kann beispielsweise die Änderung eines eigenen Felds als Anlass einer gewöhnlichen Änderungsmail zählen. Persönliche Versandvorgaben und die übrigen Versandbedingungen bleiben massgebend.

Als Empfänger stehen **Ersteller**, **Organisator**, **Verantwortlich**, Gruppen und einzeln eingegebene Mailadressen zur Verfügung. Kontrollieren Sie Vorlage, Adressen und sensible Feldinhalte vor der Aktivierung. Eine gespeicherte Regel oder erfolgreich gespeicherte Buchung beweist keine Zustellung. Diese Regeln betreffen **Angelegt**, **Geändert** und **Annulliert**, nicht den Check-in oder eine automatische Verlängerung.

## Deaktivieren und löschen

**Inaktiv** erhält eine Regel, setzt aber ihre normale Wirkung aus. Zum Löschen öffnen Sie an der Karte **Weitere Aktionen → Regel löschen** und bestätigen die Rückfrage mit **Regel löschen**. Bei den allgemeinen Buchungsregeln kann die anschliessende Meldung den zuletzt gespeicherten Stand mit **Rückgängig** wiederherstellen, solange der Editor geöffnet bleibt. Prüfen Sie danach Aktivierung, Position und Speicherstatus. Ungespeicherte Eingaben werden dadurch nicht wiederhergestellt. Einen nie gespeicherten Entwurf entfernen Sie mit **Regel verwerfen**.

{{% alert title="Hinweis «Ersetzt altes Plugin» beachten" color="warning" %}}
Das Ausschalten einer so gekennzeichneten Regel kann die im Hinweis genannten Buchungsaktionen sperren, statt nur eine Einschränkung zu entfernen. cordivo fragt vor dem Ausschalten nach. Für solche Regeln ist **Regel löschen** nicht verfügbar. Stimmen Sie das Ausschalten mit Ihrer ROOMS-Betreuung ab. Ändern Sie diese Vorgaben nicht als Umgehung einer Sperre.
{{% /alert %}}

## Allgemeine Vorgaben für Beenden und Bestellungen

Öffnen Sie **Einstellungen → System → Allgemein**. Die Vorgabe zum **Beenden** liegt in der Kategorie **Buchungen**, **Dienstleister bei provisorischen Buchungen informieren** unter **Catering & Bestellungen**. Diese Vorgaben gelten unabhängig von einzelnen Regeln. Wählen Sie nach einer Änderung ausdrücklich **Speichern** und prüfen Sie **Keine ungespeicherten Änderungen**. Bei einem Konflikt vergleichen Sie den gespeicherten Stand, bevor Sie Ihre Änderung erneut erfassen und speichern.

{{< bootstrap-table "table table-striped" >}}
| Einstellung | Wirkung |
| --- | --- |
| **Beenden** | **Zwischen Beginn und Ende** begrenzt das Terminieren auf die Buchungszeit. **Auch in Vor- und Nachlauf** erweitert es auf die belegte Vor- und Nachlaufzeit. Die erforderlichen Terminierungsrechte bleiben nötig; die Einstellung erweitert nicht das Freigeben. |
| **Dienstleister bei provisorischen Buchungen informieren** | Speichert, ob Bestellinformationen bereits für provisorische Buchungen vorgesehen sind. Diese Vorgabe aktiviert in cordivo keinen Mailversand. Informieren Sie Dienstleister direkt. |
{{< /bootstrap-table >}}

Stimmen Sie die Lieferanteneinstellung mit den betroffenen Dienstleistern ab. Sie ist keine Zusage, dass jede einzelne Änderung einer provisorischen Buchung sofort eine eigene Mail erzeugt. Die [Hinweise zu Bestellgenehmigung und Versand]({{< relref "3VROOMS-Module/PlaceMe/_index.md#dienstleister-über-den-bestellstand-informieren" >}}) gelten weiterhin.

Beim **Beenden im Vorlauf** findet die Buchung nicht statt; die Ressource wird ab jetzt ohne Nachlauf frei. Beim **Beenden im Nachlauf** bleiben Beginn und Ende der eigentlichen Buchung erhalten, und der Nachlauf endet jetzt oder zum gewählten zulässigen Zeitpunkt. Prüfen Sie immer die konkrete Rückfrage. Einzelheiten und Rechte stehen unter [Freigeben oder terminieren]({{< relref "3VROOMS-Module/PlaceMe/_index.md#freigeben-oder-terminieren" >}}).
