---
title: "Buchungsprüfungen verwalten"
linkTitle: "Prüfungen"
weight: 15
description: 'In cordivo Buchungen mit konfigurierten Bedingungen und verständlichen Meldungen ablehnen'
---

Mit Prüfregeln legen Sie fest, welche Buchungen cordivo beim Anlegen oder Ändern ablehnt. Eine passende aktive Regel verhindert das Speichern und zeigt ihre Meldung. Treffen mehrere Prüfregeln zu, zeigt cordivo alle zugehörigen Meldungen. Anders als bei [Farbregeln]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}) gewinnt nicht nur die erste passende Regel.

## Voraussetzung und Zugang

Sie sind in cordivo angemeldet und besitzen beide globalen Rechte:

- **Darf Sektion 'Einstellungen' nutzen** (105).
- **Darf Konfiguration System verwalten** (26).

Öffnen Sie **Einstellungen → Regeln → Buchungen → Prüfungen**. Prüfregeln zu einem eigenen Buchungsfeld können Sie auch direkt an diesem [Feld im Register **Regeln**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md#regeln-direkt-am-buchungsfeld-bearbeiten" >}}) bearbeiten. Beide Zugänge ändern dieselben zentralen Regeln. Die Administration vergibt die Rechte unter [Rollen und Rechte]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Rollen/RechteVerwalten/_index.md" >}}).

## Geltungsbereich festlegen

{{< bootstrap-table "table table-striped" >}}
| Einstellung | Wirkung |
| --- | --- |
| **Für** | **Alle Ressourcen** oder **Ausgewählte Ressourcen und Standorte**. Ein ausgewählter Standort schliesst seine Unterstandorte ein. |
| **beim** | **Anlegen**, **Ändern** oder beide Vorgänge. Eine Regel nur für **Anlegen** verhindert nicht das Ändern einer vorhandenen Buchung. |
| **durch** / **Wer handelt** | **Alle Benutzer**, **Nur bestimmte Gruppen** oder **Alle ausser bestimmten Gruppen**. Massgebend sind die aktuellen Gruppen der Person, die speichert, auch wenn sie für jemand anderen bucht. Nicht die organisierende Person entscheidet über diese Auswahl. |
{{< /bootstrap-table >}}

Die Prüfungen beziehen sich auf die **Hauptbuchung**. Mitgebuchte Teilräume, Zusatzressourcen und Leistungen werden nicht unabhängig anhand dieser Prüfregeln geprüft. Andere Buchungsregeln und Berechtigungen gelten weiterhin. Diese Anleitung beschreibt Buchungen in cordivo; leiten Sie daraus keine gleichartige Durchsetzung in der klassischen Oberfläche, in Outlook oder in Importen ab.

Eine neue oder geänderte Regel prüft bestehende Buchungen nicht nachträglich und annulliert sie nicht. Eine für **Ändern** geltende Regel kann aber deren nächstes Speichern verhindern.

Die Raumsuche kann einen Raum bereits ausschliessen, wenn eine Prüfung aus Zeitpunkt, Dauer, Ihren Rechten oder Ressourcenangaben sicher ablehnt. Bei flexiblen Zeiten kann sie einen späteren zulässigen Beginn anbieten. Bedingungen zu noch einzugebenden Buchungsdetails wie Titel, Status, Personenzahl oder eigenen Feldern schliessen einen Raum nicht auf dieser Grundlage aus; diese Angaben werden beim Speichern geprüft.

## Eine Prüfregel erstellen

Bearbeiten Sie die hervorgehobenen Wörter direkt in der Karte, am Computer ebenso wie auf dem Telefon. Für Mehrfachauswahlen und Eingaben mit **Übernehmen** gelten die [Hinweise zur Satzbearbeitung]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#regeln-direkt-im-satz-bearbeiten" >}}).

{{% alert title="Zentrale Regeln mit automatischer Speicherung" color="warning" %}}
Vollständige Änderungen werden automatisch gespeichert. Neue Regeln sind zunächst **Aktiv**. Schalten Sie eine neue Regel vor dem Vervollständigen auf **Inaktiv**, wenn sie noch nicht wirken soll. Auch Änderungen an einer vorhandenen aktiven Regel können das nächste Speichern von Buchungen verhindern. Stimmen Sie die Änderung mit den betroffenen Benutzenden ab.
{{% /alert %}}

1. Wählen Sie **Regel hinzufügen** und schalten Sie die neue Regel auf **Inaktiv**.
2. Geben Sie in der obersten Zeile einen aussagekräftigen **Titel** ein. Buchende sehen ihn, wenn die Prüfung ablehnt. Legen Sie Ressourcen, Vorgänge und die Gruppen der speichernden Person fest.
3. Wählen Sie unter **Wenn** ein Bedingungsfeld, den Vergleich und die nötigen Vergleichswerte. Mit **und** müssen Bedingungen gemeinsam zutreffen; **oder** beginnt eine alternative Gruppe. Eine vollständig erfüllte Gruppe genügt.
4. Erfassen Sie unter **Meldung** den Grund der Ablehnung und eine mögliche Korrektur. Optional können Sie unter **Feld markieren** den **Titel** oder **Kostenträger** hervorheben.
5. Warten Sie auf **Gespeichert**. Vervollständigen oder korrigieren Sie Eingaben mit einer Fehlermeldung. Bei Speicherfehlern und Konflikten gelten dieselben [Speicherstatus und Aktionen wie für Farbregeln]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md#speicherstatus-und-konflikte" >}}).
6. Aktivieren Sie die geprüfte Regel und warten Sie erneut auf **Gespeichert**. Kontrollieren Sie mit abgestimmten Testfällen eine passende und eine nicht passende Buchung sowie die vorgesehenen Benutzergruppen. Eine erlaubte Testbuchung wird beim Abschluss tatsächlich gespeichert.

### Bedingungen und Vergleiche

Neben **Buchungsstatus**, **Buchungsherkunft**, **Buchungsklassifikation**, **Abgleich** und verfügbaren Ressourcengliederungen stehen folgende Felder zur Verfügung:

Aktive [eigene Buchungsfelder]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Felder/_index.md" >}}) finden Sie unter **Felder der Buchung**. Die angebotenen Vergleiche passen zum Typ, beispielsweise **Ja** / **Nein**, Textvergleiche oder Zahlen- und Datumsbereiche. Die Prüfungen sehen die Werte nach einer passenden [Wertregel]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#werte-vorbelegen-oder-ableiten" >}}) und den resultierenden Buchungsstatus. Eine Ableitung oder eine Regel zum provisorischen Status kann deshalb das Prüfergebnis beeinflussen.

{{< bootstrap-table "table table-striped" >}}
| Feld | Bedeutung und Vergleiche |
| --- | --- |
| **Anzahl Personen** | Vergleicht die Personenanzahl der Hauptbuchung. |
| **Dauer in Stunden** | Vergleicht die Zeit zwischen Beginn und Ende der Hauptbuchung, ohne Vor- und Nachlaufzeit. Beispielsweise entspricht `1.5` einer Dauer von 90 Minuten. |
| **Stunden bis Beginn** | Vergleicht den Abstand vom Prüfzeitpunkt bis zum Beginn. Die Auswertung kann sich deshalb ändern, ohne dass Sie die Regel bearbeiten. |
| **Titel** | **ist**, **ist nicht**, **enthält**, **beginnt mit**, **passt auf ein Muster**, **ist leer** oder **ist nicht leer**. Textvergleiche unterscheiden nicht zwischen Gross- und Kleinschreibung. |
| **Beginn** | Vergleicht das Kalenderdatum in der Zeitzone der Ressource, nicht die Uhrzeit: **am**, **vor**, **nach**, **zwischen**, **ist leer** oder **ist nicht leer**. |
{{< /bootstrap-table >}}

Zahlen unterstützen **ist**, **ist nicht**, **grösser als**, **kleiner als**, **zwischen**, **ist leer** und **ist nicht leer**. **Grösser als**, **kleiner als**, **vor** und **nach** schliessen den Vergleichswert selbst aus. **Zwischen** schliesst beide Grenzen ein. Beide Grenzen müssen vollständig sein; die erste Zahl beziehungsweise das erste Datum darf nicht nach der zweiten Grenze liegen.

**Buchungsherkunft** bezeichnet die gespeicherte Herkunft der Buchung, nicht zwingend die Oberfläche, in der sie gerade geändert wird. **Abgleich** ist ein ermittelter Synchronisationsstand, keine Live-Prüfung der Raumdeckung in Outlook.

Verwenden Sie **passt auf ein Muster** nur für geprüfte reguläre Ausdrücke. Ungültige oder nicht unterstützte Muster werden mit einer Meldung abgewiesen und nicht gespeichert. Insbesondere sind Lookarounds und Rückverweise nicht unterstützt. Für einfache Titelvorgaben ist **beginnt mit** oder **enthält** meist ausreichend. Kann ein Muster bei einer Buchungsprüfung nicht innerhalb der vorgesehenen Zeit ausgewertet werden, wird das Speichern mit einem Hinweis auf die Regel abgelehnt.

**Beispiel:** Wählen Sie **Titel → beginnt mit → Test** und als Meldung **Bitte einen fachlichen Buchungstitel statt eines Testtitels verwenden.** Damit trifft die Bedingung auf **Testlauf Beamer** zu, nicht auf **Kurs Testen**. Begrenzen Sie Geltungsbereich und Benutzergruppen entsprechend Ihrem tatsächlichen Bedarf.

## Was sehen Buchende bei einer Ablehnung?

Bei einer Einzelbuchung verhindert eine passende Prüfregel das Speichern. Lesen Sie alle Meldungen und korrigieren Sie die Angaben. Bei einer unklaren Regel wenden Sie sich an Ihre Administration. Ein freier Raum oder ein vorheriger Suchtreffer garantiert keinen erfolgreichen Abschluss.

Bei einer neuen Serie zeigt die Vorschau abgelehnte Termine mit ihrem Grund und zählt die **buchbaren** Termine. Prüfen Sie ausgelassene Termine: Sie werden nicht gebucht. Sind keine Termine buchbar, müssen Sie Angaben, Zeit oder Wiederholung anpassen.

Bei einer Serienänderung zeigt cordivo betroffene Daten und Gründe unter **So lässt sich die Serie nicht speichern**. Warten Sie die vollständige Prüfung ab. Solange ein verbleibender Termin abgelehnt wird, bleibt das Speichern gesperrt. Das Auslassen eines Termins löst die Ablehnung nicht in jedem Fall: Bei einer Teilung können bestehende Buchungen auf ebenfalls abgelehnte Termine übergehen. Ändern Sie dann Angaben, Zeit oder Wiederholung entsprechend dem Hinweis. Wiederverwendete Buchungen werden als Änderung geprüft, zusätzliche Termine als Neuanlage.

Beim Speichern werden die geltenden Regeln erneut geprüft. Auch eine zunächst erlaubte Vorschau kann deshalb abgelehnt werden, beispielsweise nach einer zwischenzeitlichen Regeländerung. Details zum Umfang und zu den Folgen stehen unter [Serien buchen und bearbeiten]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}).

## Deaktivieren oder löschen

**Inaktiv** erhält die Regel und setzt ihre Wirkung aus. Warten Sie nach dem Umschalten auf den gespeicherten Stand.

Beachten Sie die Kennzeichnung **Ersetzt altes Plugin**: Das Ausschalten kann die im Hinweis genannten Buchungsaktionen sperren. Stimmen Sie Änderungen an solchen Regeln mit Ihrer ROOMS-Betreuung ab. Die [Anleitung zu Buchungsregeln]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#deaktivieren-und-löschen" >}}) erläutert diese Warnung.

Öffnen Sie an der Karte **Weitere Aktionen → Regel löschen** und bestätigen Sie die Rückfrage mit **Regel löschen**. Die anschliessende Meldung bietet **Rückgängig**, solange der Editor geöffnet bleibt. Damit wird der zuletzt gespeicherte Stand einschliesslich **Aktiv/Inaktiv** wiederhergestellt, nicht der ungespeicherte Entwurf. Prüfen Sie danach Speicherstatus, Aktivierung und Position. Einen nie gespeicherten Entwurf entfernen Sie mit **Regel verwerfen**; er lässt sich so nicht wiederherstellen.

Öffnen Sie ein Wort der Bedingung und wählen Sie **Bedingung entfernen**, um nur diese Bedingung zu entfernen. Mit **Mit ‹und› ergänzen** erweitern Sie dieselbe Gruppe; **+ oder** an der Karte beginnt eine Alternative. Die letzte Bedingung lässt sich nicht entfernen; löschen Sie bei Bedarf die ganze Regel. Warten Sie vor dem Neuladen oder Schliessen des Browser-Tabs auf **Gespeichert**. Das Verwerfen offener Änderungen macht bereits gespeicherte Änderungen nicht rückgängig.
