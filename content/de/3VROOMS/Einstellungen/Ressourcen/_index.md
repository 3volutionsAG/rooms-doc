---
title: "Ressourcen"
linkTitle: "Ressourcen"
weight: 6
description: 'In diesem Bereich speichern und bearbeiten Sie die Ressourcen. Sie erstellen Ressourcenlisten, fügen neue Ressourcen hinzu oder bearbeiten bestehende Ressourcen.'
---
Diese Anleitung beschreibt die klassische ROOMS-Oberfläche. In cordivo verwenden Sie die separate Anleitung [Ressourcen verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md" >}}), insbesondere für Anlegen, Buchbarkeit, Outlook-Abgleich und die dort eingeschränkte Löschaktion.

## Ansicht Ressourcen

Im linken Sidepanel können Sie nach bestimmten Ressourcen suchen und die Filterkriterien hierfür einstellen.

Im rechten Bereich sehen Sie die Ressourcenliste. Je nachdem, welche Ressourcenart Sie im linken Filterkriterium angegeben haben, wird Ihnen diese Liste angezeigt.

{{< imgproc Ressourcen_bearbeiten_erstellen Resize "960x" >}}
Ansicht und Überblick über Ressourcen
{{< /imgproc >}}

Beispiel: Wählen Sie im linken Sidepanel unter Ressourcenart _Equipment_ aus und drücken Sie auf finden, werden Ihnen alle Equipmenttypen in der Liste angezeigt.


### Ressourcen suchen

Im linken Menü finden Sie unter der Kategorie _Ressourcen_ eine Suchfunktion, mit deren Hilfe Sie nach einer Ressource suchen können. Sie können hierbei nach folgenden Kriterien suchen:

* Ressourcenart (Drop-down)
* Gespeicherte Listen einsehen
* Standort (Plus Zeichen): Auswählen aus allen eingespeicherten Standorten

{{% alert color="primary" title="Als Favorit speichern" %}}
Wird eine Liste als Favorit definiert, wird diese standardmässig angezeigt. Ansonsten ist die Liste leer.

Nach einem Wechsel des Eintrages, wird das Sidepanel und der Inhaltsbereich automatisch neu geladen.

**Achtung**: Damit eine Liste gespeichert wird, muss der `Finden` Button geklickt werden, um alle Kriterien anzuwenden.
{{% /alert %}}

#### Weitere Suchkriterien

Im selben Bereich können Sie zusätzlich nach den folgenden Kriterien suchen:

* Ressourcen ID/Bezeichnung
* Ressourcenpicker (Plus Zeichen) : Der Ressourcenpicker zeigt alle Ressourcen - unabhängig davon was im Feld "Ressourcenart" selektiert worden ist
* Status: Wählen aus Alle, Inaktiv oder Aktiv
* Verantwortliche Person

#### Suchen über die Gliederung

Die Suchfunktionen erweitern Sie über den Drop-Down des Menü-Punktes `Gliederung`. Es werden alle Gliederungstypen der gewählten `Ressourcenart` angezeigt. Bei Ressourcenart `alle` werden alle Gliederungstypen aller Ressourcenarten aufgelistet. Es werden nur die Gliederungen (eines Gliederungstyps) angezeigt, für welche Sie auch Rechte haben.
Hierbei können Sie nach den folgenden Kriterien suchen:

* Raum: Raumtyp (Plus Zeichen: hinzufügen)
* Equipmemt: Equipmenttyp (Plus Zeichen: hinzufügen)

### Gliederungen in der Ressourcenliste anzeigen

Gliederungen wie **Raumtyp** oder **Raumlabel** können in der Ressourcenliste als eigene Spalten angezeigt werden. Die Spaltennamen entsprechen den in ROOMS erfassten Gliederungstypen.

Für die gewählte Ressourcenart benötigen Sie das entsprechende globale Verwaltungsrecht, zum Beispiel **Darf Ressourcetyp Raum verwalten** für Räume. In der Spaltenauswahl stehen nur sichtbare Gliederungstypen zur Verfügung, auf die Sie Zugriff haben.

1. Öffnen Sie `Einstellungen` → `Ressourcen`.
2. Wählen Sie die Ressourcenart und klicken Sie auf **Finden**.
3. Öffnen Sie unten rechts **Spaltenauswahl und -reihenfolge**.
4. Aktivieren Sie die gewünschten Gliederungstypen und ordnen Sie die Spalten bei Bedarf neu an.
5. Klicken Sie auf **Übernehmen**.

Die Liste zeigt pro Ressource die zugeordneten Gliederungen. Sind einer Ressource mehrere Einträge desselben Gliederungstyps zugeordnet, werden diese durch Kommas getrennt angezeigt. Ohne Zuordnung bleibt die Zelle leer. Die zusätzlichen Gliederungsspalten können nicht zur Sortierung verwendet werden.

Weitere Informationen zum Ein- und Ausblenden sowie zum Speichern von Spalten finden Sie unter [Listenansicht anpassen](/3vrooms/generell/grundlegendefunktionen/listenansichtanpassen/).

### Löschen von Ressourcen

Mit **Entfernen** löschen Sie Ressourcen endgültig. Verwenden Sie diese Funktion nur, wenn die Ressource und ihre Buchungsdaten nicht mehr benötigt werden. Zum Löschen benötigen Sie die entsprechenden standortabhängigen Rechte, insbesondere das Datenrecht **Darf Ressource bearbeiten**.

{{% alert title="Ressourcen nach Möglichkeit deaktivieren" color="warning" %}}
Beim endgültigen Löschen werden die Buchungen der ausgewählten Ressourcen, davon abhängige Buchungen und Ressourcenzuordnungen unwiderruflich gelöscht. Bei kalendersynchronisierten Ressourcen entfernt ROOMS auch die zugehörigen Outlook-Termine.

Soll eine Ressource nur nicht mehr buchbar sein, deaktivieren Sie stattdessen unter **Bearbeiten** in den [Stammdaten der Ressource]({{< relref "3VROOMS/Einstellungen/Ressourcen/_index.md#stammdaten-der-ressource-bearbeiten" >}}) den **Status** und speichern Sie die Änderung. Bestehende Buchungen und die Historie bleiben in ROOMS erhalten. Alle zugehörigen Reservationen mit Exchange-Synchronisation werden jedoch von der Synchronisation abgekoppelt. Inaktive Ressourcen zählen nicht zum Ressourcen-Lizenzlimit.
{{% /alert %}}

Hinweise zur Auswahl und Bestätigung finden Sie unter [Ressourcenliste → Entfernen]({{< relref "3VROOMS/Listen/RessourcenSuchen/Anzeigenbereich/Schaltflaechen/_index.md#entfernen" >}}). Bestätigen Sie nur, wenn die genannten Daten endgültig gelöscht werden sollen.

### Daten einsehen

Klicken Sie auf den Namen einer Ressource in der Liste, gelangen Sie zur Übersicht der gespeicherten Daten und der Historie der Ressource.

{{< imgproc Ressource_Daten_einsehen Resize "960x" >}}
Daten einer Ressource einsehen
{{< /imgproc >}}

Aus diesem Modus können Sie ebenfalls die ausgewählte Ressource bearbeiten. Dazu klicken Sie auf den untenstehenden Button _Bearbeiten_. Über den Button _Abbrechen_ gelangen Sie wieder zur Übersicht im View Modus.

## Ressource neu erstellen

Eine neue Ressource erstellen Sie über den untenstehenden Button _Erstellen_. Über den Drop Down Pfeil können Sie untenstehend auswählen, welchen Ressourcentyp Sie neu erstellen wollen. Sie können wählen zwischen Raum, Arbeitsplatz, Parkplatz, Equipment, Fahrzeug oder Benutzerdefinierten Ressourcen. Je nachdem, welchen Ressourcentyp Sie neu erstellen, stehen Ihnen verschiedene Daten zur Verfügung.

In dem Feld, welches sich öffnet, legen Sie folgende Daten fest

* die Stammdaten
* Spezifische Daten
* Medien und Beilagen
* Fixes Equipment
* Bestuhlung
* Virtuelle Räume
* Sperrzeiten
* Berechtigungen
* Feiertage

Die neu eingetragenen Daten speichern Sie über den untenstehenden Button _Speichern_.

{{< imgproc Ressource_neu_erstellen Resize "960x" >}}
Benötigte Daten für die Erstellung einer neuen Ressource
{{< /imgproc >}}

Haben Sie eine Ressource neu erstellt und gespeichert, aktualisiert sich die Liste automatisch. Ihre eingetragene Ressource sehen Sie nun im View Modus.


Nach dem Speichern erscheint die neue Ressource in der aktualisierten Liste.


## Ressource bearbeiten

Eine bestehende Ressource bearbeiten Sie, indem Sie auf das Stift Icon "Bearbeiten" neben der jeweiligen Ressource in der Ressourcenliste klicken. In dem Feld, welches sich öffnet, ändern Sie die gleichen Daten fest, wie bei einer neu erstellten Ressource.

Die geänderten Daten speichern Sie über den untenstehenden Button `Speichern``.

### Stammdaten der Ressource bearbeiten

Die folgenden Stammdaten können Sie ändern und bearbeiten:

{{< bootstrap-table "table table-striped" >}}
| Feld                                             | Funktion                                                          |
| ------------------------------------------------ | ----------------------------------------------------------------- |
| Ressourcen ID                                    | Pflichtfeld für die systemweit eindeutige fachliche Kennung der Ressource, z.B. Raum- oder Flächencode. Die Eindeutigkeit wird beim Speichern geprüft. Wird in Suchen, Listen und Kalendern angezeigt und ist danach filterbar. Die API gibt die Ressourcen ID als `name` aus. |
| Bezeichnung                                      | Mehrsprachiger Anzeigename der Ressource. Erfassung muss in allen aktivierten Sprachen erfolgen. Die API gibt die Bezeichnung als `title` aus. |
| Beschreibung                                     | Die Ressource beschreiben                                         |
| Fehlermeldung                                    | Fehlermeldung eintragen, die angezeigt werden soll. Diese übersteuert die globale Fehlermeldung bei Buchungsproblemen. Erfassung in mehreren Sprachen möglich. |
| External Identifier                              | Optionales Freitextfeld für Kennungen aus Fremdsystemen bei kundenspezifischen Integrationen, z.B. Türsteuerung, Sensorik/Workspace-Systeme oder Exporte in Drittsysteme. Die Standard-Logik von ROOMS verwendet es nicht. Eindeutigkeit wird nicht geprüft. Nicht für Exchange/Outlook oder Terminanfragen. Wird aktuell nicht über die API ausgegeben. Siehe [Glossar](/glossary/#e). |
| Standort                                         | Standort über das "Plus-Zeichen" hinzufügen Bsp: Bern. Es werden nur die Standorte zur Verfügung gestellt, an welchen der Benutzer auch Schreibrechte hat. Datenrecht Ressource bearbeiten. |
| Ressourcenart                                    | Nur Bezeichnungsfeld (nicht editierbar)                           |
| Status                                           | Ankreuzen, wenn zutreffend. Standard = inaktiv. Nur aktive Ressourcen erscheinen grundsätzlich in den Buchungssuchen (zusätzlich relevant ist das entsprechende Standortbezogene Recht. Wird eine Ressource auf inaktiv gesetzt, werden alle zugehörigen Reservationen mit Exchange Synchronisation von der Synchronisation abgekoppelt. |
| Checkin aktiviert                                | Diese Option schaltet die Check-in-Funktion auf dem Türschild ein. Durch die Benutzergruppe wird entschieden, ob ein Check-in für die Benutzende notwendig ist oder nicht. [Benutzergruppen](/3vrooms/einstellungen/sicherheitsdaten/benutzergruppen/#checkin-einzelbuchungen). |
| NoShow Delay                                     | Minuten auswählen. Definiert nach wie vielen Minuten ohne Checkin der Raum wieder freigegeben wird. Standardwert = 15 Minuten |
| Tarifkategorie                                   | Es muss keine [Tarifkategorie](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/tarife/) gewählt werden. Falls keine Tarifkategorie gewählt wurde, erfolgt keine Preisberechnung auf der Ressource. Standard = leer (keine Selektion). Ressourcen innerhalb derselben Gliederung müssen jedoch dasselbe Tarifmodell verwenden. Beim Speichern der Ressource prüft das System diese Regel und zeigt bei Abweichungen eine Validierungsmeldung an. |
| Info Url                                         | Übersetzungseintrag _Alias für InfoURL_ muss erstellt werden. Ist der Übersetzungseintrag nicht übersetzt (leer), werden die effektiven URL’s der Ressourcen angezeigt. Ist die Übersetzung nicht leer, wird der Text der Übersetzung in der entsprechenden Benutzersprache übernommen. Die Implementation erfolgt im Sidepanel (Reservationsdetail) und im View Mode der Ressource. |
| E-Mail                                           | SMTP-Adresse der Raum-Mailbox in Exchange/M365. Im Bereich _Synchronisation_ nur bei aktiver Synchronisation sichtbar. Die Verknüpfung mit der Outlook-Ressource erfolgt ausschliesslich über dieses Feld. Dazu gehören _Sync. Modus_ und der Frei/Gebucht-Status. |
| Sync. Modus                                      | Über das Drop-Down auswählen |
| Verantwortliche Person                           | Intelibox mit allen aktiven verfügbaren Personen. Verantwortliche Person aus dem System eintragen oder suchen. |
| Minimale Buchungsdauer                           | Eingabe in Minuten. Falls die Minimalreservationsdauer unterschritten wird, erfolgt im Reservationsprozess die Ausgabe einer Fehlermeldung. |
| Maximale Buchungsdauer                           | Eingabe in Minuten. Falls die Mindestdauer der Reservation unterschritten wird, erfolgt im Reservationsprozess die Ausgabe einer Fehlermeldung. |
| Vorlaufdauer                                     | Puffer in Minuten, der die Ressource direkt vor einer Buchung blockiert. Zur Berechnung und zum Vorrang manueller Werte siehe [Vorlauf- und Nachlaufzeit](/3vrooms/buchen/buchungerstellen/detailbuchung/allgemein/#vorlauf-und-nachlaufzeit). Nicht zu verwechseln mit der [Vorbereitungszeit der Gliederung](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#vorbereitungszeit). |
| Nachlaufdauer                                    | Puffer in Minuten, der die Ressource direkt nach einer Buchung blockiert. Es gelten dieselben Berechnungsregeln wie für die Vorlaufdauer, jeweils mit den Nachlaufwerten. |
| Priorisierung                                    | Rangfolge der Ressource innerhalb der Ressourcenart. [^1]|
| Automatische Verlängerung                        | Aktivierung der automatischen Verlängerung erfolgt durch die Eingabe eines Wert grösser 0  ( >0 ). Ist der Wert 0, dann ist die automatische Verlängerung ausgeschaltet. Die Prüfung erfolgt auf Ganzzahlen: Feldvalidierung (siehe 000.001 Globale Funktionen). Weitere Regeln: Das Ausführungsdatum ist Reservationsende - 5 Minuten. Eine automatische Verlängerung löst keine E-Mail Notifikationen aus. Synchronisierte Buchungen werden im Outlook nachgetragen OHNE MeetingUpdate für die Teilnehmer. Eine Buchung mit automatischer Verlängerung endet bei Checkout, Konflikt mit der nächsten Reservation oder am Ende des Kalendertages. |
| No Slot Buchungen zulässig                       | Bei Selektion kann Ressource nur als Slot gebucht werden (vordefinierter Zeitraum). Ankreuzen wenn zutreffend. |
| Online Ressource                                 | Bei Selektion kann Ressource immer verwendet werden, unabhängig davon, ob es zu einem bestimmten Zeitpunkt bereits verwendet wird. |
| Schnellbuchungen deaktivieren                    | Somit kann diese Ressource auch über eine Schnellbuchung mit entsprechendem Recht gebucht werden. ankreuzen wenn zutreffend. |
| TMS System ID                                    | Feld nur verfügbar bei der Ressourcenart _Equipment_. Nur Ressourcen mit einer Angabe in diesem Feld werden mit dem VC System synchronisiert und im VC Prozess gelistet. |
| Beim Speichern Notifikation an Betroffene senden | Beim Abschluss der Buchung wird eine Email Notifikation an die ausgewählten Personen versendet. Ankreuzen, wenn zutreffend. |
{{< /bootstrap-table >}}

Die geänderten Daten speichern Sie über den untenstehenden Button _Speichern_.

{{% alert color="info" title="Validierung auf Ressource" %}}
Wenn eine Ressource bereits einer Gliederung zugeordnet ist, prüft das System beim Speichern der Ressource, ob das Tarifmodell zur Gliederung passt. Ressourcen derselben Gliederung können nicht mit unterschiedlichen Tarifmodellen gespeichert werden.
{{% /alert %}}

{{< imgproc Ressourcen_Stammdaten_bearbeiten Resize "960x" >}}
Stammdaten der Ressourcen bearbeiten
{{< /imgproc >}}

### Spezifische Daten der Ressource bearbeiten

Legen Sie für die ausgewählte Ressource spezifische Daten fest, indem Sie im Reitermenü auf _Spezifische Daten_ gehen. Folgende Daten können Sie für die ausgewählte Ressource bearbeiten:

{{< bootstrap-table "table table-striped" >}}
| Feld                                 | Funktion                                                                                                   |
| ------------------------------------ |----------------------------------------------------------------------------------------------------------- |
| Workflow                             | Über Drop-Down wählen Sie den definierten [Workflow](/3vrooms/einstellungen/basisdatenfuerressourcen/workflows/) aus. |
| Plan Label                           | Gewünschtes Plan Label eintragen |
| Reminder für provisorische Buchungen | Verschickt einen zusätzlichen Reminder auf allen provisorischen Buchungen auf dieser Ressource in Minuten vorher (sofern Wert > 0 ist) Standardwert = leer. Die Notifikation wird an dieselbe Benutzergruppe verschickt, welche bereits beim Statuswechsel (in Status _prov. Buchung_) informiert wurde. Diese muss also vorgängig als [Workflow](/3vrooms/einstellungen/basisdatenfuerressourcen/workflows/) konfiguriert werden. Über die Pfeiltasten (oben/unten) die gewünschte Minutenanzahl auswählen. |
| Equipment Equipmenttyp               | Über das _Plus-Zeichen_ den gespeicherten Equipmenttyp auswählen |
| Telefonnummer                        |Telefonnummer des Raumes. Wird auch im View Modus angezeigt. Anzeige im Reservationsdetail (Sidepanel und Summary Page) nur wenn Inhalt vorhanden ist, ansonsten ist Nummer UND Label nicht sichtbar. |
| Alarmierung in Status                | Erscheint nur bei Ressourcenart _Raum_. Dropdown zeigt alle erfassten Status (unabhängig vom Status der Ressource). Es muss der Status erfasst werden, bei welchem das Alarmierungspopup angezeigt werden soll (siehe UC xxx ) in Kombination mit dem _Dauer nach Statuswechsel_. |
| Dauer nach Statuswechsel             | Erscheint nur bei Ressourcenart _Raum_. Angabe in Minuten. 0 oder leer = deaktiviert. Löst Event _Alarmierungspopup_ nach Ablauf der erfassten Minutenzahl aus, wenn der unter _Alarmierung in Status_ definierte Status eintrifft. |
| Alarmierung bei Folgebuchung         | Erscheint nur bei Ressourcenart _Raum_. Angabe in Minuten. Die Minuten beziehen sich auf den Reservationsstart ohne Vorlauf. 0 oder leer = deaktiviert. Löst Event _Alarmierungspopup_ nach Ablauf der erfassten Minutenzahl aus, falls zum aktuellen Zeitpunkt eine Reservation besteht und sich auf der Ressource eine Reservation in Zukunft befindet. Beispiel Reservation startet um 11:00, Alarmierung beträgt 60. Eine vorgängige Reservation dauert von 08:00 bis 10:30 - so erscheint das Popup zwischen 10:00 und 10:30. |
{{< /bootstrap-table >}}

Die geänderten Daten speichern Sie über den untenstehenden Button _Speichern_.

Die Farbe zur Kennzeichnung einer Ressource verwalten Sie in PlaceMe unter **Einstellungen → Farben → Ressourcenfarben**. Verwenden Sie eine [Ressourcenfarbregel]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}) für die gewünschte Ressource oder Gliederung. Die Farbe eines Buchungsblocks wird separat durch Buchungsfarbregeln bestimmt.

### Medien und Beilagen der Ressource bearbeiten

Fügen Sie Medien und Beilagen zur bestehenden Ressource hinzu, indem Sie den untenstehenden Button _Hinzufügen_ auswählen. Folgende Daten können Sie der Ressource hinzufügen:

{{< bootstrap-table "table table-striped" >}}
| Feld                 | Funktion                                      |
| -------------------- | --------------------------------------------- |
| Bezeichnung          | Bezeichnung der ausgewählten Datei hinzufügen |
| Bild/Datei auswählen | Maximale Dateigrö0e 5MB                       |
{{< /bootstrap-table >}}


{{< imgproc Ressourcen_Medien_hinzufügen Resize "960x" >}}
Medien und Beilagen einer Ressource hinzufügen
{{< /imgproc >}}

### Sperrzeiten der Ressource bearbeiten

Fügen Sie entweder eine Sperrzeitserie oder eine einzelne Sperrzeit zur Ressource hinzu.
Dazu klicken Sie auf den untenstehenden Button _Hinzufügen_. Es öffnet sich ein neues Feld, in welchem Sie die geforderten Daten eingeben.


Wählen Sie dazu die Sperrzeit (Von/Bis) aus und beschreiben Sie diese im Feld _Bezeichnung_. Mittels Datumspicker können Sie das gewünschte Datum auswählen.

{{< imgproc Ressourcen_Sperrzeiten_hinzufügen Resize "960x" >}}
Sperrzeiten einer Ressource hinzufügen
{{< /imgproc >}}


#### Sperrzeitserie

Eine Sperrzeitserie fügen Sie über den untenstehenden Button _Sperrzeitserie hinzufügen_. Sie können hierbei zwischen verschiedenen Wiederholungen wählen:

* täglich
* wöchentlich
* monatlich

{{< imgproc Ressourcen_Sperrzeitserie_hinzufügen Resize "960x" >}}
Sperrzeitserie hinzufügen
{{< /imgproc >}}

### Berechtigungen der Ressource bearbeiten

Fügen Sie Berechtigungen hinzu oder entfernen Sie diese. Beim Betätigen des untenstehenden Button _Hinzufügen_ wählen Sie eine der bereits gespeicherten Berechtigungen aus z.B. Admin.


Sie können eine oder mehrere Berechtigungen auswählen. Aktivieren Sie dafür die Checkbox. Speichern Sie Ihre Auswahl über den Button _Speichern_.

{{< imgproc Ressourcen_Berechtigungen_hinzufügen Resize "960x" >}}
Berechtigungen einer Ressource hinzufügen
{{< /imgproc >}}

Mehr Information zum Thema Berechtigungen finden Sie hier: [Benutzergruppen](/3vrooms/einstellungen/sicherheitsdaten/benutzergruppen/)

### Feiertage der Ressource bearbeiten

Sie können einen der bereits gespeicherten Feiertage (z.B. Weihnachten) der Ressource zuordnen. Dazu klicken Sie auf den untenstehenden Button _Hinzufügen_. In dem Feld, welches sich öffnet, wählen Sie einen oder mehrere Feiertage über das linke Kästchen aus.


{{< imgproc Ressourcen_Feiertage_hinzufügen Resize "960x" >}}
Einer Ressource einen Feiertag zuweisen
{{< /imgproc >}}

Speichern Sie Ihre Auswahl über den untenstehenden Button _Speichern_. Die Liste aktualisiert sich automatisch und die ausgewählten Feiertage erscheinen in der Liste.


Mehr über Feiertage erfahren Sie hier: [Feiertage](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/feiertage/)

### Türschild der Ressource bearbeiten

Für das Türschild wählen Sie den Konfigurationsbenutzer aus und aktivieren das Türschild.


### Mobiles Equipment einrichten

Mobiles Equipment wird bei Bedarf zu einer Raumbuchung hinzugebucht. Erfassen Sie es als eigene Ressource der Ressourcenart _Equipment_. Ordnen Sie es nicht unter _Fixes Equipment_ einem Raum zu, sonst steht es nicht als mobiles Equipment zur Auswahl.

#### Standort des mobilen Equipments

Ausgangspunkt ist der Standort des gebuchten Raums. ROOMS berücksichtigt mobiles Equipment auf:

* demselben Standort
* allen darunterliegenden Standorten
* allen übergeordneten Standorten bis zur Wurzel des Standortbaums

Benachbarte Zweige werden nicht einbezogen. Beispiel: Sind _2. OG_ und _3. OG_ demselben Gebäude untergeordnet, steht Equipment auf _2. OG_ einem Raum auf _3. OG_ nicht zur Verfügung. Equipment auf dem gemeinsamen Gebäudestandort kann dagegen in beiden Stockwerken genutzt werden.

Erfassen Sie gemeinsam genutztes Equipment deshalb auf dem Standort der betreffenden Räume oder auf einem gemeinsamen übergeordneten Standort, etwa dem Gebäude oder Areal. Die Zuordnung zur [Verfügbarkeit einer Gliederung](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#verfügbarkeit) erweitert diesen Standortbereich nicht.

#### Kurzanleitung für mobiles Equipment

1. Erfassen und aktivieren Sie die Equipment-Ressource auf dem passenden Standort, ohne sie als fixes Equipment zuzuordnen. Vergeben Sie die benötigten lokalen Buchungsrechte. Für die Auswahl muss die buchende Person am Equipment mindestens _Darf prov. Reservationen buchen_ oder _Darf def. Reservationen buchen_ besitzen.
2. Erstellen Sie einen [Gliederungstyp](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#neuen-gliederungstyp-erstellen), beispielsweise _Equipmenttyp_, mit _Ressourcenart_ = _Equipment_ und _Aggregiert für_ = _Raum_. Aktivieren Sie _Ist sichtbar_, damit der Typ in der aggregierten Ansicht erscheint.
3. Legen Sie pro Equipmentart eine Gliederung an, beispielsweise _Beamer_ oder _Flipchart_. Ordnen Sie die Equipment-Ressourcen im Reiter _Ressource_ zu. Ressourcen derselben Gliederung müssen dasselbe Tarifmodell verwenden.
4. Ordnen Sie im Reiter [Gruppe](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#gruppe) die Benutzergruppen zu, welche die Gliederung in der aggregierten Ansicht sehen sollen. Über [Verfügbarkeit](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#verfügbarkeit) können Sie die Nutzung auf bestimmte Räume beschränken.

Die globalen Rechte für die Einzel- beziehungsweise aggregierte Ansicht sind unter [Equipment zur Buchung hinzufügen](/3vrooms/buchen/buchungerstellen/detailbuchung/ressourcen/) beschrieben.

Damit das Equipment angeboten wird, muss es im benötigten Zeitraum frei sein. Sperrzeiten, Feiertage und eine allfällige [Vorbereitungszeit](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/gliederung/#vorbereitungszeit) werden ebenfalls berücksichtigt.

Für die Bereitstellung nutzen Sie die bestehende [Arbeitsliste für mobiles Equipment](/3vrooms/listen/buchungensuchen/erweitertesuche/dienstleisterspezifischekriterien/#buchungen-mit-mobilem-equipment-finden).

#### Benachrichtigung bei mobilem Equipment

Wird mobiles Equipment zu einer Raumbuchung hinzugebucht, benachrichtigt ROOMS die [Angebotszonen](/3vrooms/einstellungen/cateringservices/angebotszonen/angebotszonebearbeiten/) des gebuchten Raums. Die Notifikation _Equipment - Neu & Anpassung_ geht an die _Gruppe für Notifikationen_ jeder dieser Angebotszonen, sofern der Gruppe eine Vorlage für diese Notifikation zugewiesen ist. Angebotszonen, denen das Equipment selbst zugeordnet ist, werden bei einer Raumbuchung nicht benachrichtigt. Sie erhalten die Notifikation nur, wenn das Equipment ohne Raum gebucht wird.

Soll ein Dienstleister, beispielsweise die IT, auch über Equipment in Raumbuchungen informiert werden, ordnen Sie die betreffenden Räume im Reiter [Ressourcen](/3vrooms/einstellungen/cateringservices/angebotszonen/angebotszonebearbeiten/#ressourcen-hinzufügen) seiner Angebotszone zu. Seine Gruppe erhält dann bei jeder Buchung dieser Räume mit mobilem Equipment eine Notifikation, unabhängig davon, welches Equipment gebucht ist.

ROOMS versendet die Notifikation, wenn eine Raumbuchung mit mobilem Equipment erstellt, definitiv oder annulliert wird, wenn mobiles Equipment hinzugefügt oder entfernt wird und wenn sich Zeit oder Raum einer solchen Buchung ändern. Den Zeitpunkt steuert _Versand Notifikation in Tagen vorher_ der Angebotszone.

### Fixes Equipment der Ressource bearbeiten

Wenn Sie die Ressourcenart _Raum_ bearbeiten, können Sie diesem fixes Equipment zuordnen.


Sollten Sie eine neue Ressource erstellen oder weiteres Equipment hinzufügen, klicken Sie auf den untenstehenden Button _Equipment hinzufügen_. Es öffnet sich ein Feld, in welchem Sie ein oder mehrere Equipments auswählen können über die Aktivierung der Checkbox.

{{< imgproc Ressourcen_fixes_Equipment_hinzufügen Resize "960x" >}}
Fixes Equipment zuordnen und hinzufügen
{{< /imgproc >}}

Speichern Sie Ihre Auswahl über den Button _Speichern_. Die Liste aktualisiert sich automatisch und Sie sehen das hinzugefügte Equipment.


#### Equipment Schnellerfassung

Sie haben die Möglichkeit über die Equipment Schnellerfassung. Dazu klicken Sie auf den gleichnamigen untenstehenden Button. Es öffnet sich ein Feld und Sie können dort die zur Verfügung stehenden Equipmenttypen mittels der Plus-Auswahl hinzufügen. Speichern Sie Ihre Eingabe ebenfalls über den Button _Speichern_.

{{< imgproc Ressourcen_Schnellzugriff_Equipment Resize "960x" >}}
Schnellerfassung von Equipment
{{< /imgproc >}}


### Bestuhlung der Ressource bearbeiten

Wenn Sie die Ressourcenart _Raum_ bearbeiten, können Sie diesem eine oder mehrere Bestuhlungsmöglichkeiten zuordnen. Bereits bestehende und gespeicherte Bestuhlungen sehen Sie in der Liste.

{{< imgproc Ressourcen_Bestuhlung Resize "960x" >}}
Bestuhlung zu einer Ressource hinzufügen
{{< /imgproc >}}

Wollen Sie der Ressource neue Bestuhlungen hinzufügen, klicken Sie auf den untenstehenden Button _hinzufügen_. Es öffnet sich ein Feld, in welchem Sie durch Aktivieren der Checkbox den Bestuhlungstyp auswählen können.


#### Informationen zur Bestuhlung

Eine Ressource kann ohne Bestuhlung gespeichert werden. Diese Ressourcen können anschliessend nur gebucht werden wenn der entsprechende User über das Recht `Darf Reservationen ohne Bestuhlung erstellen` verfügt. Die Funktionalität der Bestuhlung wird somit deaktiviert.

Eine weitere Option ist, die Ressource ohne Standard-Bestuhlung zu erstellen. Bei einer Suche nach freien Ressourcen werden dann die Kapazitäten aller Bestuhlungen beachtet. Bei Räumen mit einer Standard-Bestuhlung wird jeweils nur die Standard-Bestuhlung beachtet, sofern die Filter-Option `Alle Bestuhlungen` nicht angewählt ist.

Mehr Information über die Bestuhlung finden Sie hier: [Bestuhlung](/3vrooms/einstellungen/basisdatenfuerressourcen/bestuhlung/)

### Virtuelle Räume der Ressource bearbeiten

Im Kapitel virtuelle Räume werden diese genauer beschreiben.

[^1]: Die Priorisierung wird in den Daten der Ressource hinterlegt. Bei einer automatischen Vergabe der Ressourcen zu einer Buchung, wird die Ressource mit der obersten Priorisierung, beginnend mit 1, vergeben.
