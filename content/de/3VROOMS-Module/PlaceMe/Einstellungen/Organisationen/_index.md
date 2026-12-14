---
title: "Organisationen in cordivo verwalten"
linkTitle: "Organisationen"
weight: 3
description: 'Organisationen pflegen, Personen zuordnen und Zugehörigkeiten beenden sowie Kosten, Rabatte und das Löschen prüfen'
---

Organisationen sind Firmen, Ämter und Abteilungen, denen Personen zugeordnet sind. Sie beeinflussen unter anderem die Einstufung als intern oder extern, Preise, Rabatte und die Kostenträgerauswahl. Organisationen sind von [Gruppen für Berechtigungen und Buchungsgrenzen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md" >}}) zu unterscheiden.

## Voraussetzung

Sie benötigen Zugang zu **Einstellungen** (globales Recht 105) und mindestens eines dieser Verwaltungsrechte. In cordivo heissen die Rechte:

{{< bootstrap-table "table table-striped" >}}
| Recht | Wirkung |
| --- | --- |
| **Interne Organisationen verwalten** (3) | Interne Organisationen finden, anlegen, ändern und nach Prüfung löschen. |
| **Externe Organisationen verwalten** (22) | Entsprechende Verwaltung externer Organisationen. |
| Zusätzlich **Personen zuordnen** (65) | Zugehörigkeitszeiträume lesen und für die erlaubte Organisationsart Personen zuordnen, Zeiträume ändern, laufende Zugehörigkeiten beenden und geplante zurücknehmen. |
| Zusätzlich **Rabatte von Organisationen** (114) | Den Abschnitt **Rabatte** lesen und bearbeiten. |
{{< /bootstrap-table >}}

Die Liste, ihre Zähler, Suche und CSV-Ausgabe berücksichtigen nur die Organisationsarten, die Sie verwalten dürfen. Für den Wechsel zwischen **Intern** und **Extern** benötigen Sie **beide Verwaltungsrechte 3 und 22**. Recht 65 oder 114 allein öffnet die Organisationsverwaltung nicht. Die Administration vergibt die Rechte unter [Berechtigungen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}).

## Wo finde ich die Organisationen?

Öffnen Sie **Einstellungen → Menschen → Organisationen**; auf dem Telefon zuerst **Mehr → Einstellungen**. Klicken Sie auf den Namen oder die Zeile einer Organisation. **Organisationen** oberhalb der geöffneten Seite führt zur Liste mit derselben Ansicht, Suche, denselben Filtern und derselben Seite zurück.

### Finden, Ansichten und Export

- Wählen Sie **Alle**, **Intern**, **Extern** oder **Nicht verifiziert**. Die Ansicht der jeweils nicht erlaubten Art fehlt. Ohne eigene Standardansicht beginnt die Liste mit **Alle**.
- Suchen Sie nach Name, Abteilung, E-Mail, Kostenstelle oder deren Bezeichnung, Organisationsnummer oder externer ID. Mit **+ Filter** schränken Sie die Auswahl beispielsweise nach Art, Verifizierung, **Kostenstelle**, **Bezeichnung der Kostenstelle**, **Organisationsnummer**, **Externe ID**, Person oder Personenzahl ein. Der Personenfilter berücksichtigt aktuelle Zugehörigkeiten.
- Die Tabelle zeigt **Organisation** mit einer vorhandenen Abteilung darunter, **Art**, **Personen**, **E-Mail**, **Kostenstelle**, **Bezeichnung der Kostenstelle** und **Status**. Kostenstellencode und Bezeichnung sind getrennte Spalten. Auf dem Telefon erscheinen kompakte Zeilen. Die Personenzahl zählt aktuell zugehörige Personen einmal, nicht ihre einzelnen Zugehörigkeitszeiträume.
- Nutzen Sie die [Ansichten und Spaltenauswahl]({{< relref "3VROOMS-Module/PlaceMe/_index.md#ansichten-speichern-und-teilen" >}}), um die Auswahl wiederzuverwenden. **Aktualisieren** liest die Liste und ihre Zähler neu.
- **CSV exportieren** exportiert die passenden Treffer mit den gewählten Spalten und der Sortierung, nicht nur die sichtbare Seite. Bewahren Sie den Export gemäss den Datenschutzvorgaben Ihrer Organisation auf.

## Eine Organisation anlegen

1. Wählen Sie **Neue Organisation**.
2. Geben Sie den **Namen** ein und prüfen Sie **Art**. Mit nur einem Verwaltungsrecht ist die erlaubte Art fest gewählt; mit beiden wählen Sie **Intern** oder **Extern** selbst.
3. Wählen Sie **Anlegen**. Das legt die Organisation bereits an und öffnet ihre Seite. Neue Organisationen sind als **Verifiziert** markiert.
4. Ergänzen Sie die weiteren Angaben und speichern Sie diese mit **Speichern** am Seitenende.

**Verwerfen** auf der geöffneten Seite verwirft nur offene Änderungen. Es entfernt nicht die bereits angelegte Organisation.

## Angaben ändern und speichern

Die Abschnitte **Allgemein**, **Adressen**, **Kosten** und, mit den zusätzlichen Rechten, **Rabatte** teilen einen Entwurf. Die Seite speichert nicht automatisch. Unter **Allgemein** stehen **Name**, **Abteilung**, **Organisationsnummer**, **E-Mail**, **Art** und **Verifiziert**.

1. Öffnen Sie die Organisation und ändern Sie die gewünschten Angaben. **Name** ist erforderlich. **E-Mail** bezeichnet die allgemeine Adresse der Organisation, nicht die einer Person. **Verifiziert** bedeutet, dass die Existenz und Angaben geprüft wurden.
2. Bestätigen Sie Eingaben in Adress- oder Rabattdialogen mit deren Abschlussaktion. Sie gehören damit erst zum Seitenentwurf.
3. Prüfen Sie **Geändert: …** am unteren Rand und wählen Sie **Speichern**. Warten Sie auf **Gespeichert**; angezeigte Feldfehler müssen Sie zuerst korrigieren.

**Verwerfen** nimmt die noch nicht gespeicherten Eingaben zurück, nicht bereits gespeicherte Änderungen. Beim Verlassen innerhalb von cordivo fragt die Seite bei offenen Änderungen nach. Speichern Sie vor dem Neuladen oder Schliessen des Browsers; ein Entwurf ist keine gesicherte Wiederherstellungskopie.

### Gleichzeitige Änderungen

Unabhängige Änderungen können zusammengeführt werden. Bei abweichenden Änderungen am selben Feld erscheint **Inzwischen von jemand anderem gespeichert** mit dem gespeicherten Wert. Prüfen Sie beide Werte: **Übernehmen** setzt den gespeicherten Wert in Ihren Entwurf. Wenn Sie Ihren Wert behalten wollen, prüfen beziehungsweise bearbeiten Sie ihn und speichern Sie erneut bewusst.

Bei **Adressen** oder **Rabatten** ersetzt **Übernehmen** Ihre Änderungen an der betreffenden Liste durch die gespeicherte Liste. Wurde ein von Ihnen bearbeiteter Eintrag inzwischen entfernt, ist er entsprechend markiert. Prüfen Sie, ob Sie ihn tatsächlich wieder hinzufügen wollen, bevor Sie erneut speichern.

## Adressen pflegen

Unter **Adressen** verwenden Sie **Adresse hinzufügen** oder bearbeiten eine vorhandene Adresse. Geben Sie Strasse mit Hausnummer oder Postfach, PLZ, Ort und Land an; zusätzliche Adresszeilen sind optional. Bestätigen Sie den Dialog und speichern Sie anschliessend die Organisation.

Die erste hinzugefügte Adresse wird zur **Standardadresse**. Wenn Sie mehrere Adressen bearbeiten, muss eine Standardadresse gewählt sein. Mit **Als Standard festlegen** wechseln Sie die Auswahl. Entfernen Sie die Standardadresse, wird die erste verbleibende Adresse bereits im Entwurf als Standard markiert. Prüfen Sie diese Auswahl vor **Speichern**.

## Personen und Zugehörigkeiten verwalten

Mit Recht **Personen zuordnen** (65) zeigt **Personen** zunächst bis zu drei aktuelle Einträge. Suchen Sie nach Name oder E-Mail und wählen Sie bei Bedarf unter **Zeitraum** **Aktuell**, **Früher**, **Künftig** oder **Alle**. **Alle … anzeigen** öffnet die vollständige Liste mit Sortierung und weiteren Seiten. Auch ohne aktuelle Personen bleiben andere Zeiträume erreichbar. **Aktuell** zählt Personen einmal, andere Zeitraumauswahlen zählen Zugehörigkeitszeiträume. Eine Person kann deshalb mehrere Zeilen haben.

Für Änderungen benötigen Sie Recht **65** und das Verwaltungsrecht für die betreffende Organisationsart (**3** intern beziehungsweise **22** extern). Beim Wechsel sind auch die Rechte für die verlassene Organisation erforderlich. Ein zusätzliches Personenänderungsrecht ist für diese Zugehörigkeitsaktionen nicht erforderlich. Personenlinks und der Link zur gefilterten Personenliste benötigen dagegen den Zugang zur Personenverwaltung.

### Vorhandene oder neue Personen zuordnen

1. Wählen Sie **Personen hinzufügen**. Prüfen Sie **Gültig ab** und **Endet am**. Ohne Beginn gilt die neue Zuordnung ab sofort, ohne Ende unbefristet. Am unter **Endet am** gewählten Tag gehört die Person bereits nicht mehr dazu; die Datumswahl richtet sich nach Ihrer Profilzeitzone.
2. Suchen Sie vorhandene Personen nach Name oder E-Mail und wählen Sie die gewünschten Einträge. Die Auswahl bleibt über mehrere Suchanfragen erhalten; **Prüfen** zeigt die ausgewählten Personen. Gesperrte Einträge nennen den Grund.
3. Prüfen Sie Organisation und Zeitraum und wählen Sie **… Personen zuordnen**. Das speichert die Zuordnungen unmittelbar, unabhängig vom offenen Organisationsentwurf.
4. Falls eine andere Zugehörigkeit enden müsste, prüfen Sie **Wechsel bestätigen**: welche Organisation wann verlassen wird, welche Personen nicht zugeordnet werden können und wer ohne Wechsel hinzukommt. Erst **Wechsel bestätigen** speichert die angebotenen Zuordnungen; abgewiesene Personen bleiben ausgeschlossen.

Mit zusätzlichem Recht **Darf Personen erstellen** (1) öffnet **Neue Person anlegen** einen Anlegedialog mit dieser Organisation und dem gewählten Zeitraum. **Anlegen** speichert die Person und ihre erste Zuordnung zusammen sofort. Andere bereits ausgewählte Personen warten weiterhin auf **… Personen zuordnen**. Das Abbrechen des Auswahldialogs entfernt eine so bereits angelegte Person nicht.

### Einen Zeitraum ändern, beenden oder zurücknehmen

Öffnen Sie **…** an der betroffenen Zugehörigkeit:

- **Zeitraum ändern:** Prüfen Sie **Gültig ab** und **Endet am** und wählen Sie **Speichern** im Dialog. Das Ende muss nach dem Beginn liegen. Würde eine aktuelle Zugehörigkeit dadurch bereits jetzt wegfallen, verlangt **Speichern und beenden** eine zusätzliche Bestätigung.
- **Zugehörigkeit beenden:** Beendet eine laufende Zugehörigkeit mit **Beenden** ab sofort. Der frühere Zeitraum bleibt sichtbar; die Person und andere Zugehörigkeiten werden nicht gelöscht.
- **Geplante Zuordnung zurücknehmen:** Entfernt einen noch nicht begonnenen Zeitraum mit **Zurücknehmen** vollständig.

Ein Wiedereintritt wird als neuer Zeitraum zugeordnet. Neue oder geänderte Zeiträume dürfen sich nicht mit anderen Zugehörigkeiten der Person überschneiden. Ein ausdrücklich bestätigter Wechsel kann eine frühere Zuordnung am Beginn der neuen beenden. **Aus der Schnittstelle** mit Schloss schützt importierte Zugehörigkeiten; diese ändern Sie im führenden System.

{{% alert title="Zugehörigkeitsaktionen gelten sofort" color="warning" %}}
Zuordnen, Wechseln und die bestätigten Aktionen im Zeilenmenü warten nicht auf **Speichern** am Seitenende. **Verwerfen** der Organisationsseite macht sie nicht rückgängig. Ein Wechsel kann interne/externe Einstufung, Tarife, Rabatte und Kostenstellenauswahl ändern; Telefon und Fax der bisherigen Zuordnung bleiben dort. Ohne aktuelle Organisation entscheidet **Personen ohne Organisation gelten als extern** (Parameter 165) über die Einstufung. Bestehende Buchungen werden durch die Zugehörigkeitsaktion nicht pauschal neu berechnet. Prüfen Sie die Folgen vor der Bestätigung.
{{% /alert %}}

Bei inzwischen geänderten Personendaten wird die Aktion abgewiesen und die Liste aktualisiert. Prüfen Sie den neuen Stand und wählen Sie die betroffenen Personen beziehungsweise Zeiträume erneut. Dieselben Zugehörigkeiten verwalten Sie mit den passenden Rechten auf der [administrativen Personenseite unter **Organisationen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#organisationen-und-gruppen-auf-der-personenseite" >}}), nicht im eigenen Profil.

**Auf einen Blick** zeigt unter anderem Art, aktuelle und ehemalige Personen sowie die Anzahl eigener Tarife. Der Buchungslink öffnet **Übersichten** mit laufenden und zukünftigen Hauptbuchungen der aktuell zugehörigen Personen, soweit Ihre Buchungsrechte reichen. Die Zahl ist keine vollständige Buchungshistorie der Organisation.

## Kostenstelle und Kostenträger pflegen

Unter **Kosten** bearbeiten Sie **Kostenstelle** und **Bezeichnung der Kostenstelle**. Mit **Hinzufügen** bei **Kostenträger** suchen Sie nach Nummer, Beschreibung oder Geschäftsbereich. Angeboten werden heute gültige Kostenträger ohne Organisationszuordnung. Vorhandene abgelaufene oder künftige Zuordnungen bleiben mit dem entsprechenden Hinweis sichtbar.

- Ein Kostenträger kann höchstens einer Organisation zugeordnet werden. Gehört eine Auswahl beim Speichern inzwischen einer anderen Organisation, wird sie markiert. Entfernen Sie die betroffene Auswahl und speichern Sie den verbleibenden Entwurf erneut.
- **Durch Import zugeordnet** mit Schloss schützt die vom Import verwaltete Zuordnung. Sie lässt sich hier nicht entfernen. Ein importierter Kostenträger mit einer manuell erstellten Zuordnung ist davon zu unterscheiden.
- Über das **×** entfernen Sie eine manuelle Zuordnung im Entwurf. Unter **Gerade entfernt** können Sie sie vor dem Speichern wieder hinzufügen, auch wenn sie abgelaufen oder erst künftig gültig ist.
- Speichern Sie die Organisation, damit die geänderten Zuordnungen gelten. Der persönliche Standardkostenträger wird dadurch nicht automatisch gesetzt.

{{% alert title="Entfernen kann die Auswahl erweitern" color="warning" %}}
Die Buchungsauswahl in cordivo berücksichtigt organisationsgebundene Kostenträger anhand der **aktuell gültigen** Zuordnungen des Organisators und bietet zusätzlich gültige Kostenträger **ohne Organisation** an. Entfernen Sie die Organisationszuordnung, löschen Sie den Kostenträger nicht: Er kann danach auch Personen anderer Organisationen angeboten werden. Prüfen Sie die gewünschte Freigabe vor dem Speichern. Zusätzliche Rechte zum Buchen für andere können die Organisationseinschränkung ebenfalls aufheben; eine Zuordnung ist keine allgemeine Zugriffssperre.
{{% /alert %}}

## Rabatte nach Zeitraum pflegen

Mit zusätzlichem Recht **Rabatte von Organisationen** (114) verwenden Sie unter **Rabatte** die Aktion **Rabatt hinzufügen**. Einen vorhandenen Zeitraum öffnen Sie über sein Menü **… → Ändern**. Ohne dieses Recht fehlt der Abschnitt.

1. Prüfen Sie **Gültig ab** und **Gültig bis**. Ein leeres Feld lässt die jeweilige Grenze offen; beide leer bedeuten **Unbefristet**.
2. Geben Sie die Sätze für **Ressourcen**, **Catering**, **Equipment** und **Auf alles** ein: jeweils 0 bis 100 % mit höchstens zwei Nachkommastellen. Ein leeres Prozentfeld entspricht 0.
3. Wählen Sie **Übernehmen** und speichern Sie anschliessend die Organisation mit **Speichern**.

Über **… → Entfernen** am betreffenden Rabatt öffnen Sie die Rückfrage. Auch eine bestätigte Entfernung betrifft zunächst nur den Entwurf; der Rabatt entfällt erst mit **Speichern** der Organisation.

Bei überlappenden Zeiträumen gilt **je Rabattart der höchste Satz**, nicht die Summe der Sätze dieser Art. **Auf alles** ist ein zusätzlicher Rabatt auf die rabattfähigen Grundkosten, nicht auf den nach den anderen Rabatten verbleibenden Rest. Massgebend ist der Zeitpunkt der Preisberechnung, nicht allein das Datum der Buchung. Prüfen Sie die berechneten Buchungskosten; das Speichern der Organisation ist keine Bestätigung einer Neuberechnung aller bestehenden Buchungen.

Neu gewählte Datumsgrenzen beziehen sich auf Ihre Profilzeitzone und schliessen den letzten gewählten Tag ein. Unveränderte Datumswerte behalten dagegen ihre gespeicherten genauen Zeitpunkte, auch wenn Sie nur Prozente ändern. Ein angezeigtes Ende **00:00 Uhr** liegt am Anfang dieses Tages, nicht an dessen Ende. Ändern Sie den Zeitraum nur, wenn auch diese Grenze geändert werden soll.

## Eigene Tarife, Präferenzen und Raumzutritt

Diese Angaben verwalten Sie in der klassischen ROOMS-Oberfläche, nicht auf der cordivo-Organisationsseite: [Tarife]({{< relref "3VROOMS/Einstellungen/ErweiterteBasisdatenfuerRessourcen/Tarife/_index.md" >}}) sowie [Präferenzen und weitere Organisationsangaben]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/OEFirmen/_index.md" >}}). Die Anzeige eigener Tarife unter **Auf einen Blick** ist kein Tarifeditor. Neue Kostenträger legen Sie in der [Kostenträgerverwaltung]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Kostentraeger/_index.md" >}}) an; hier ordnen Sie vorhandene Kostenträger zu.

## Eine Organisation löschen

{{% alert title="Zugehörigkeitsverlauf und Adressen gehen verloren" color="warning" %}}
**Löschen** entfernt die Organisation, alle ihre Adressen und sämtliche Personenzuordnungen, auch frühere und künftige Zeiträume. Die Personen selbst und ihre Zuordnungen zu anderen Organisationen bleiben erhalten. Prüfen Sie vor der Bestätigung, ob Sie diese Daten noch benötigen. Für Personen ohne verbleibende aktuelle Organisation entscheidet **Personen ohne Organisation gelten als extern** (Parameter 165) über die interne oder externe Einstufung; damit können sich auch Preise ändern.
{{% /alert %}}

Vorhandene **Rabatte**, **Kostenträgerzuordnungen**, **eigene Tarife**, **Präferenzen** oder **Raumzutritt** sperren das Löschen. Das gilt auch für abgelaufene Einträge. Das Menü **…** nennt die Gründe einzeln. Fehlende Bearbeitungsrechte für einen solchen Eintrag heben die Sperre nicht auf. Entfernen Sie benötigte Zuordnungen nicht nur, um das Löschen freizugeben; klären Sie die Folgen mit der zuständigen Administration.

1. Öffnen Sie die Organisation und prüfen Sie ihre Angaben, Zugehörigkeiten und allfällige Gründe im Menü **…**.
2. Wenn **Löschen** verfügbar ist, öffnen Sie die Aktion. Lesen Sie die Bestätigung und die Zahl der Personen, die dadurch ihre letzte aktuelle Organisationszuordnung verlieren.
3. Bestätigen Sie **Löschen** nur, wenn diese Folgen beabsichtigt sind. Nach erfolgreichem Löschen erscheint die Organisationsliste.

Bei einer Ablehnung bleiben offene Eingaben erhalten. Prüfen Sie die aktuellen Angaben und die Gründe im Menü, bevor Sie erneut löschen oder Ihren Entwurf speichern. Verwenden Sie die klassische Oberfläche nicht zum Umgehen einer cordivo-Löschsperre.
