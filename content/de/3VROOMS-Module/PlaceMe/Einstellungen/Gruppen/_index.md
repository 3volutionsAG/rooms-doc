---
title: "Gruppen in cordivo verwalten"
linkTitle: "Gruppen"
weight: 15
description: 'Gruppen finden, Mitglieder zuordnen, Buchungsgrenzen einstellen und die Folgen einer Löschung prüfen'
---

Gruppen fassen Personen für Berechtigungen, das Buchen füreinander, Mitteilungen und Buchungsgrenzen zusammen. In cordivo pflegen Sie Name, Mitglieder, Verwendungszwecke und Grenzen auf einer Gruppenseite. Teams für Aufträge verwalten Sie getrennt unter [**Serviceteams**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md" >}}); sie erscheinen nicht in dieser Gruppenliste. Eine gewöhnliche Gruppe lässt sich nicht in ein Serviceteam umwandeln. Die [Benutzergruppenverwaltung der klassischen ROOMS-Oberfläche]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Benutzergruppen/_index.md" >}}) hat andere Bedienelemente und Löschregeln.

## Voraussetzung

Für **Einstellungen → Gruppen** benötigen Sie die globalen Rechte **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Benutzergruppen verwalten** (2). Ohne Gruppenverwaltungsrecht fehlt der Eintrag. Ein reines Leserecht für diese Gruppenverwaltung gibt es nicht.

Zum Bearbeiten der Mitglieder auf der Gruppenseite ist kein zusätzliches Personenverwaltungsrecht erforderlich. Der weiterführende Link **Mitglieder in «Personen»** erscheint dagegen nur, wenn Sie die [Personenliste lesen dürfen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#voraussetzung-für-die-personenverwaltung" >}}).

## Eine Gruppe finden

1. Öffnen Sie **Einstellungen → Gruppen** in der Rubrik **Menschen**; auf dem Telefon beginnen Sie mit **Mehr → Einstellungen**.
2. Wählen Sie **Alle Gruppen**, **Mit Berechtigungen**, **Buchen füreinander** oder **Aus der Schnittstelle**. Die letzte Ansicht zeigt Gruppen mit mindestens einem aus der Schnittstelle zugeordneten Mitglied, nicht ausschliesslich importierte Gruppen.
3. Suchen Sie nach dem Gruppennamen oder ergänzen Sie **+ Filter**, etwa für Mitglieder, deren Herkunft, Verwendungszweck, Buchungsgrenzen, Rolle oder Standort.
4. Öffnen Sie die Gruppe über ihren Namen oder ihre Zeile. **Gruppen** oberhalb der Seite führt zur Liste mit derselben Auswahl zurück.

Am Computer zeigt die Tabelle **Gruppe**, **Mitglieder**, **Wofür**, **Berechtigungen** und **Grenzen beim Buchen**. Die Berechtigungsangabe fasst Rolle und Geltungsbereich zusammen; sie ist kein Verzeichnis aller einzelnen Rechte. Weitere Spalten wählen Sie über die Spaltenauswahl. Auf dem Telefon sehen Sie kompakte Zeilen.

Eigene Auswahl und Spalten können Sie mit dem [Ansichtskonzept von cordivo]({{< relref "3VROOMS-Module/PlaceMe/_index.md#ansichten-speichern-und-teilen" >}}) wiederverwenden. **CSV exportieren** exportiert die passenden Treffer mit den ausgewählten Spalten, nicht nur die gerade sichtbare Seite. Behandeln Sie den Export gemäss den Datenschutzvorgaben Ihrer Organisation.

## Eine Gruppe anlegen oder ändern

Mit **Neue Gruppe** geben Sie einen **Namen** ein und wählen **Anlegen**. Die Gruppe ist damit angelegt und ihre Seite öffnet sich; Mitglieder und weitere Einstellungen ergänzen Sie dort. Beim Anlegen und Umbenennen ist ein noch nicht verwendeter Name mit höchstens 200 Zeichen erforderlich.

Die Seite gliedert sich in **Allgemein**, **Mitglieder**, **Wofür**, **Grenzen beim Buchen** und **Wo sie vorkommt**. Mit dem zusätzlichen globalen Recht **Bericht Berechtigungen** (59; klassisch **Darf Report 'Berechtigungen' sehen**) erscheint auch **Was sie darf**. Auf breiten Bildschirmen fasst **Auf einen Blick** den gespeicherten Stand zusammen, nicht Ihre noch offenen Eingaben.

### Mitglieder hinzufügen und entfernen

1. Gehen Sie zu **Mitglieder**. Mit **Mitglieder durchsuchen** suchen Sie in den gespeicherten Mitgliedern nach Name, Funktion oder Organisation.
2. Wählen Sie **Mitglieder hinzufügen**, suchen und markieren Sie die gewünschten aktiven Personen und bestätigen Sie die Auswahl mit **Hinzufügen** beziehungsweise der angezeigten Anzahl. Die neuen Einträge sind mit **Neu** gekennzeichnet.
3. Entfernen Sie eine manuell zugeordnete Person über ihr Menü **… → Entfernen**. Die Person selbst wird dadurch nicht gelöscht.
4. Wählen Sie **Speichern** am Seitenende und warten Sie auf **Gespeichert**. Hinzufügen und Entfernen gelten erst nach diesem Speichern.

Die Vorschau zeigt bis zu drei passende Mitglieder. **Alle … Mitglieder anzeigen** öffnet die vollständige Liste mit Suche, Herkunftsfilter und weiteren Seiten. Markierte Personen bleiben beim Hinzufügen über mehrere Suchanfragen ausgewählt; **Prüfen** zeigt die Auswahl vor der Übernahme. **Änderungen anzeigen** macht vorgemerkte Änderungen auch ausserhalb der aktuellen Treffer auffindbar und einzeln rückgängig. Suchen und Blättern verändern die Mitgliedschaften nicht.

**Aus der Schnittstelle** mit Schloss kennzeichnet eine importierte Mitgliedschaft. Sie lässt sich hier nicht entfernen; lassen Sie die Zuordnung im führenden System ändern. Eine importierte Gruppe ist deshalb nicht als Ganzes schreibgeschützt: Manuelle Mitglieder können Sie weiterhin hinzufügen und entfernen.

**Neue Personen kommen in diese Gruppe** legt die Gruppenzuordnung in der Vorlage für neue Personen fest. Der Schalter fügt bestehende Personen nicht nachträglich hinzu. Die Vorlage selbst erscheint weder als Mitglied noch in der Mitgliederanzahl. Fehlt eine gültige Personenvorlage, ist das Einschalten gesperrt.

Über **Mehr → Mitglieder in «Personen»** öffnen Sie mit den erforderlichen Leserechten die nach dieser Gruppe gefilterte Personenliste. Dort steht auch unabhängig davon der Filter **Gruppen** zur Verfügung. Ein Gruppenname im eigenen Profil bleibt eine Anzeige. Mit dem Gruppenverwaltungsrecht können Sie Mitgliedschaften auch auf der [administrativen Personenseite unter **Gruppen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#organisationen-und-gruppen-auf-der-personenseite" >}}) ändern; dafür benötigen Sie zusätzlich Zugang zur Personenliste.

### Wofür wird die Gruppe verwendet?

{{< bootstrap-table "table table-striped" >}}
| Auswahl | Wirkung |
| --- | --- |
| **Buchen füreinander** | Mitglieder können beim Buchen andere Personen ihrer Gruppe wählen, soweit ihre Buchungsrechte dies erlauben. Solange die Gruppe Berechtigungen hat, ist das Einschalten gesperrt. Der Schalter erteilt selbst keine zusätzlichen Buchungsrechte. |
| **Mitteilungen bekommen** | Die Gruppe steht dort zur Auswahl, wo Mails an eine Gruppe gerichtet werden. Empfängerzuweisung, Vorlagen und Versand richten Sie separat ein; der Schalter allein löst keine Mail aus. |
| **Check-in verlangen** | Für Buchungen von Mitgliedern ist ein Check-in erforderlich, wenn die Ressource einen Check-in vorsieht. |
{{< /bootstrap-table >}}

Notifikationsvorlagen und weitere hier nicht angebotene Gruppeneinstellungen lassen sich in cordivo nicht bearbeiten. **Mitteilungen bekommen** ist kein Vorlageneditor und aktiviert keinen Mailversand.

### Freie Aufträge selbst übernehmen

Diese Einstellung gehört zu den [**Serviceteams → Wer verteilt die Arbeit**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md#wer-verteilt-die-arbeit" >}}), nicht zur gewöhnlichen Gruppe. Dort legen Sie Selbstübernahme und die Personen fest, die Aufträge erstellen und zuweisen dürfen.

### Grenzen beim Buchen

Geben Sie positive ganze Zahlen ein. Ein leeres Zahlenfeld bedeutet, dass diese Gruppe für die betreffende Angabe keine Grenze setzt.

- **Gleichzeitige Buchungen** begrenzt zeitlich überlappende Buchungen, welche die Person organisiert. Eine Rolle mit **Darf die maximale Anzahl gleichzeitiger Buchungen überschreiten** kann diese Grenze übersteuern.
- Unter **Serien** wählen Sie Grenzen getrennt für tägliche, wöchentliche, monatliche und jährliche Wiederholungen. Je nach zentral eingestelltem Begrenzungsmodell zeigt die Seite eine Terminanzahl oder eine Dauer in Tagen, Wochen, Monaten beziehungsweise Jahren. Beim Anlegen einer Serie in cordivo werden die Gruppen der erstellenden Person berücksichtigt; diese kann von der organisierenden Person abweichen.
- **Stichtage** sind zusätzliche wiederkehrende Grenzen mit Tag und Monat, etwa für Semester. Der nächste zutreffende Stichtag aus allen Gruppen begrenzt die Serie zusätzlich. Prüfen Sie die angebotenen Termine und allfällige Validierungshinweise im Serienformular.

Bei Mitgliedschaft in mehreren Gruppen gelten unterschiedliche Kombinationsregeln:

| Grenze | Zusammenspiel der Gruppen |
| --- | --- |
| Gleichzeitige Buchungen | Der grösste Wert gilt. Bereits eine Gruppe mit leerem Wert hebt diese Grenze für die Person auf. |
| Tägliche, wöchentliche, monatliche oder jährliche Serie | Je Wiederholungsart gilt der grösste gesetzte Wert. Ein leerer Wert einer anderen Gruppe hebt eine gesetzte Seriengrenze nicht auf. |
| Stichtage | Die Stichtage aller Gruppen werden gemeinsam berücksichtigt; eine andere Gruppe hebt sie nicht auf. |

**Auf einen Blick** zeigt für den gespeicherten Stand, für wie viele Mitglieder die Grenzen dieser Gruppe gelten und welche anderen Gruppen grosszügigere oder keine Grenzen setzen. Prüfen Sie deshalb auch die weiteren Mitgliedschaften, wenn eine Grenze unerwartet nicht greift.

Davon getrennt begrenzt das [**Buchungsfenster**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Buchungsregeln/_index.md#buchungsfenster" >}}) unter **Regeln → Buchungen** die frühesten und spätesten Starttage. Dort gelten alle passenden Regeln gemeinsam strenger; die obige Kombination nach dem grössten Gruppenwert gilt dafür nicht.

## Was darf die Gruppe?

**Was sie darf** dient zum Lesen. Unter **Rollen** sehen Sie **Rolle**, **Wo** und **Gilt für**. **Ganze Organisation** steht oben; eine organisationsweite Zuweisung wird nicht für jeden Hauptstandort wiederholt. **Überall**, **Mit allem darunter** und **Nur hier** beschreiben den [Geltungsbereich]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md#berechtigungen-lesen-und-exportieren" >}}). Geerbte Kopien erscheinen nicht als zusätzliche direkte Zuweisungen.

**Ohne Ort** nennt die einzelnen Rechte ohne Ort mit ihren Quellen, also Rolle und Zuweisungsort. Diese Rechte gelten in der ganzen Organisation, auch wenn die Rolle nur an einem Ort vergeben ist. **Gibt nur die Rechte ohne Ort** bezeichnet eine eingeschränkte organisationsweite Zuweisung; daneben können weitere örtliche Zuweisungen derselben Rolle stehen. Eine fehlende direkte Rolle beweist deshalb nicht, dass die Gruppe keine Rechte ohne Ort hat.

Mit den passenden Änderungsrechten führt **Auf «Berechtigungen» ändern** beziehungsweise **Auf «Berechtigungen» vergeben** zur zentralen Liste mit dem Gruppenfilter. Die Gruppe ist bei **Neue Berechtigung** vorgeschlagen, bleibt dort aber änderbar. Prüfen Sie sie vor dem Hinzufügen. Auf der Gruppenseite selbst weisen Sie keine Rollen zu. Bei ausschliesslich geerbten Kopien erscheint kein Vergabe-Link; klären Sie deren Herkunft in der zentralen [Berechtigungsverwaltung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Berechtigungen/_index.md" >}}).

## Wo wird die Gruppe verwendet?

**Wo sie vorkommt** zeigt Verwendungen in **Regeln**, **Workflows**, **Mails**, **Erinnerungen**, **Dienstleistern**, **Anlassarten**, **Gliederungen** und **Klassifikationen**. Jeder Eintrag erklärt den Zweck der Zuordnung, etwa als Empfängerin oder als Ausnahme für Gruppenmitglieder. Buchungserinnerungen erscheinen zusammengefasst als Anzahl, ohne Buchungsdetails. Auch inaktive Regeln bleiben mit **(inaktiv)** sichtbar und können die Löschung verhindern.

Die Übersicht ist schreibgeschützt. Bei Regeln nennt **Ändern unter «…»** die zuständige Einstellungsseite; mit dem nötigen Zugang ist die Angabe ein Link. Die Zuordnung als Empfängergruppe eines Dienstleisters ändern Sie in cordivo unter **Catering und Services → Dienstleister → Mail an**. Weitere übernommene Verwendungen lassen sich in cordivo nicht ändern. Lesen Sie Hinweise zu fehlenden Mailvorlagen: Eine Empfängerzuordnung allein aktiviert keinen Versand. Solange eine Verwendung besteht, lässt sich die Gruppe nicht löschen.

Kostenfreigaberegeln verweisen auf **Catering und Services → Kostenfreigabe**. Die Gruppe kann auch durch offene Bestellfreigaben gebunden sein, selbst wenn deren Regel bereits entfernt ist. Prüfen Sie ausstehende Entscheidungen, bevor Sie Mitglieder entfernen oder die Gruppe löschen. Eine leere Freigabegruppe lässt offene Anfragen liegen und kann neue Bestellungen verhindern; siehe [Kostenfreigabe einrichten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#kostenfreigabe-einrichten" >}}).

## Speichern und gleichzeitige Änderungen

Änderungen an Name, Mitgliedern, Schaltern und Grenzen werden nicht automatisch gespeichert. Prüfen Sie **Geändert: …**, wählen Sie **Speichern** und warten Sie auf **Gespeichert**. **Verwerfen** nimmt nur die offenen Eingaben zurück, nicht bereits gespeicherte Änderungen. Speichern Sie vor dem Neuladen oder Schliessen des Browsers.

Bei **Inzwischen von jemand anderem gespeichert** zeigt die Seite an den betroffenen Angaben den gespeicherten Wert. **Übernehmen** setzt ihn in Ihren Entwurf. Prüfen Sie die markierten Angaben vor dem nächsten Speichern: Ohne Übernahme behalten Sie dort bewusst Ihren eigenen Wert. Unabhängige Änderungen kann die Seite zusammenführen.

{{% alert title="Rechteänderungen prüfen" color="warning" %}}
Eine geänderte Mitgliedschaft kann Berechtigungen erteilen oder entziehen. Die klassische ROOMS-Oberfläche kann bisherige Rechte weiterhin aus ihrem Zwischenspeicher verwenden. Speichern oder Neuladen ist deshalb kein Nachweis eines sofort wirksamen Rechteentzugs. Prüfen Sie die betroffenen Zugriffe und ziehen Sie bei zeitkritischen Entzügen die Administration oder den Support bei.
{{% /alert %}}

## Eine Gruppe löschen

{{% alert title="Verwendungen vor dem Löschen prüfen" color="warning" %}}
Das Löschen entfernt die Gruppe und ihre Mitgliedschaften, nicht die Personen. Damit entfallen auch die durch diese Gruppe vermittelten Einstellungen. Verweise in Regeln verhindern die Löschung, beispielsweise eine Auswahl unter **Trotzdem buchen durch**, im Buchungsfenster oder als Mail-Empfänger. Klären Sie die Wirkung der Verweise, statt sie nur zur Freigabe der Löschung zu entfernen. Bei Gruppen aus einer Schnittstelle klären Sie auch die Quelle: Liefert sie die Gruppe weiterhin, kann diese beim nächsten Abgleich wieder erscheinen.
{{% /alert %}}

1. Speichern oder verwerfen Sie offene Eingaben und prüfen Sie die Mitglieder, Einstellungen und Verwendungen der Gruppe.
2. Öffnen Sie **Mehr → Löschen**. Hat die Gruppe Berechtigungen oder wird sie in Regeln, Workflows, Mails, Erinnerungen, Dienstleistern, Anlassarten, Gliederungen oder Klassifikationen verwendet, ist das Löschen gesperrt. Der Menühinweis nennt erkannte Gründe. Klären Sie die betroffenen Zuordnungen, statt sie nur zur Freigabe der Löschung zu entfernen.
3. Lesen Sie im Bestätigungsdialog die Folgen und wählen Sie nur bei beabsichtigter Löschung **Löschen**. Nach erfolgreichem Löschen gelangen Sie zur Gruppenliste zurück.

Wird die Löschung inzwischen verweigert oder bleibt ein Grund unklar, prüfen Sie den aktuellen Stand mit der Administration. Verwenden Sie die klassische Gruppenlöschung nicht, um eine Sperre in cordivo zu umgehen: Dort können verknüpfte Daten mitgelöscht werden.
