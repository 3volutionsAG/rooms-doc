---
title: "Ressourcen"
linkTitle: "Ressourcen"
weight: 6
description: 'Ressourcenlisten und ergänzende Angaben in der klassischen Oberfläche; gemeinsame Ressourcenangaben in cordivo verwalten'
---
Diese Anleitung beschreibt die klassische ROOMS-Oberfläche. Gemeinsame Ressourcenangaben werden hier schreibgeschützt angezeigt. Wählen Sie **In Cordivo öffnen**, um sie in [cordivo zu verwalten]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md" >}}). Dort legen Sie Ressourcen an, ändern Buchbarkeit und Outlook-Abgleich und prüfen die Voraussetzungen zum Löschen. Die hier beschriebenen ergänzenden klassischen Funktionen bleiben bearbeitbar.

Steht beim Cordivo-Hinweis kein Link, lassen Sie die Administration die hinterlegte Cordivo-Adresse und den Zugang prüfen. Der Hinweis allein schaltet keine klassische Bearbeitung der gemeinsamen Angaben frei.

## Ansicht Ressourcen

Im linken Sidepanel können Sie nach bestimmten Ressourcen suchen und die Filterkriterien hierfür einstellen.

Im rechten Bereich sehen Sie die Ressourcenliste. Je nachdem, welche Ressourcenart Sie im linken Filterkriterium angegeben haben, wird Ihnen diese Liste angezeigt.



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

Die klassische Ressourcenliste verweist mit **In Cordivo öffnen** auf cordivo. Dort ist [endgültiges Löschen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#endgültig-löschen" >}}) nur ohne gespeicherte Buchungsreferenzen und sperrende Verknüpfungen möglich. Das betrifft auch vergangene Buchungen.

Soll eine Ressource für neue Buchungen gesperrt werden, verwenden Sie [**Deaktivieren** in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#deaktivieren-und-wieder-aktivieren" >}}). Vorhandene Buchungen bleiben bestehen; prüfen und bearbeiten Sie diese separat. Inaktive Ressourcen zählen nicht zum Ressourcen-Lizenzlimit.

### Daten einsehen

Klicken Sie auf den Namen einer Ressource in der Liste, gelangen Sie zur Übersicht der gespeicherten Daten und der Historie der Ressource.

{{< imgproc Ressource_Daten_einsehen Resize "960x" >}}
Daten einer Ressource einsehen
{{< /imgproc >}}

Aus diesem Modus können Sie ebenfalls die ausgewählte Ressource bearbeiten. Dazu klicken Sie auf den untenstehenden Button _Bearbeiten_. Über den Button _Abbrechen_ gelangen Sie wieder zur Übersicht im View Modus.

## Ressource neu erstellen

Wählen Sie **In Cordivo öffnen** und dort **Neue Ressource**. Folgen Sie der Anleitung [Eine neue Ressource anlegen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#eine-neue-ressource-anlegen" >}}). Die klassische Ressourcenliste bietet keine eigene Erfassung oder Schnellerfassung. Die unten beschriebene **Equipment Schnellerfassung** an einem bestehenden Raum ist davon zu unterscheiden.


## Ressource bearbeiten

Öffnen Sie eine bestehende Ressource über das Stiftsymbol **Bearbeiten**. Die gemeinsamen Angaben erscheinen als Text. Über **In Cordivo öffnen** ändern Sie unter anderem Bezeichnung, Standort, Aktivstatus, Buchbarkeit und Ausstattung. Speichern Sie offene klassische Eingaben vor dem Wechsel.

Die verbleibenden Eingabefelder speichern Sie mit **Speichern**. Dabei werden die schreibgeschützten gemeinsamen Angaben nicht aus dem klassischen Formular übernommen.

### Stammdaten der Ressource bearbeiten

Die Tabelle unterscheidet klassische Eingabefelder von Angaben, die Sie in cordivo ändern:

{{< bootstrap-table "table table-striped" >}}
| Feld                                             | Funktion                                                          |
| ------------------------------------------------ | ----------------------------------------------------------------- |
| Ressourcen ID, Bezeichnung, Beschreibung | Schreibgeschützt; in cordivo unter **Allgemein** ändern. Die Ressourcen-ID heisst dort **Kurzname**. |
| Fehlermeldung                                    | Fehlermeldung eintragen, die angezeigt werden soll. Diese übersteuert die globale Fehlermeldung bei Buchungsproblemen. Erfassung in mehreren Sprachen möglich. |
| External Identifier                              | Eindeutige Kennung der Ressource für externe Systeme oder Integrationen, z.B. eine E-Mail-Adresse für Terminanfragen. Siehe [Glossar](/glossary/#e). |
| Standort | Schreibgeschützt; in cordivo unter **Ort** ändern. Am Zielstandort benötigen Sie **Darf Ressource bearbeiten**. |
| Ressourcenart                                    | Nur Bezeichnungsfeld (nicht editierbar)                           |
| Status | Schreibgeschützt; in cordivo über **Mehr → Deaktivieren** beziehungsweise **Aktivieren** ändern. |
| Checkin aktiviert, NoShow Delay | Schreibgeschützt; in cordivo unter **Buchbarkeit** ändern. Die [Check-in-Einstellungen der Gruppen]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/Benutzergruppen/_index.md#checkin-einzelbuchungen" >}}) bleiben zusätzlich relevant. |
| Tarifkategorie                                   | Es muss keine [Tarifkategorie](/3vrooms/einstellungen/erweitertebasisdatenfuerressourcen/tarife/) gewählt werden. Falls keine Tarifkategorie gewählt wurde, erfolgt keine Preisberechnung auf der Ressource. Standard = leer (keine Selektion). Ressourcen innerhalb derselben Gliederung müssen jedoch dasselbe Tarifmodell verwenden. Beim Speichern der Ressource prüft das System diese Regel und zeigt bei Abweichungen eine Validierungsmeldung an. |
| Info Url, Verantwortliche Person | Schreibgeschützt; auf der Ressourcenseite in cordivo ändern. |
| Sync. Modus | Schreibgeschützt; in cordivo unter **Outlook** einrichten. |
| Minimale/Maximale Buchungsdauer, Vorlaufdauer, Nachlaufdauer | Schreibgeschützt; in cordivo unter **Buchbarkeit** ändern. Bei Outlook-Abgleich werden Vor- und Nachlauf nicht als zusätzliche Belegungszeit angewendet. |
| Priorisierung                                    | Rangfolge der Ressource innerhalb der Ressourcenart. [^1]|
| Automatische Verlängerung | Schreibgeschützt; in cordivo unter **Buchbarkeit → Verlängern** ändern. |
| No Slot Buchungen zulässig                       | Bei Selektion kann Ressource nur als Slot gebucht werden (vordefinierter Zeitraum). Ankreuzen wenn zutreffend. |
| Online Ressource | Schreibgeschützt; in cordivo unter **Buchbarkeit → Mehrfach buchbar** ändern. |
| Schnellbuchungen deaktivieren                    | Somit kann diese Ressource auch über eine Schnellbuchung mit entsprechendem Recht gebucht werden. ankreuzen wenn zutreffend. |
| TMS System ID                                    | Feld nur verfügbar bei der Ressourcenart _Equipment_. Nur Ressourcen mit einer Angabe in diesem Feld werden mit dem VC System synchronisiert und im VC Prozess gelistet. |
| Beim Speichern Notifikation an Betroffene senden | Beim Abschluss der Buchung wird eine Email Notifikation an die ausgewählten Personen versendet. Ankreuzen, wenn zutreffend. |
{{< /bootstrap-table >}}

Die geänderten Daten speichern Sie über den untenstehenden Button _Speichern_.

{{% alert color="info" title="Validierung auf Ressource" %}}
Wenn eine Ressource bereits einer Gliederung zugeordnet ist, prüft das System beim Speichern der Ressource, ob das Tarifmodell zur Gliederung passt. Ressourcen derselben Gliederung können nicht mit unterschiedlichen Tarifmodellen gespeichert werden.
{{% /alert %}}



### Spezifische Daten der Ressource bearbeiten

Legen Sie für die ausgewählte Ressource spezifische Daten fest, indem Sie im Reitermenü auf _Spezifische Daten_ gehen. Folgende Daten können Sie für die ausgewählte Ressource bearbeiten:

{{< bootstrap-table "table table-striped" >}}
| Feld                                 | Funktion                                                                                                   |
| ------------------------------------ |----------------------------------------------------------------------------------------------------------- |
| Workflow | Schreibgeschützt; den zugewiesenen Workflow ändern und seine Schritte prüfen Sie [in cordivo unter **Workflow**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#ablauf-wählen-und-prüfen" >}}). Die Definition des Workflows selbst bleibt in der klassischen Workflowverwaltung. |
| Plan Label                           | Gewünschtes Plan Label eintragen |
| Verfall und Erinnerungen | Schreibgeschützte Minutenwerte; ändern Sie diese [in cordivo unter **Workflow → Erinnern und verfallen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#erinnerungen-und-verfall-einstellen" >}}). Bei anderen Ressourcenarten steht nur die Erinnerung für provisorische Buchungen zur Verfügung. |
| Equipment Equipmenttyp | Schreibgeschützte Ausstattungszuordnung; in cordivo unter **Ausstattung** ändern. Nicht mit dem Register **Fixes Equipment** verwechseln. |
| Telefonnummer | Schreibgeschützt; auf der Ressourcenseite in cordivo ändern. |
| Alarmierung in Status                | Erscheint nur bei Ressourcenart _Raum_. Dropdown zeigt alle erfassten Status (unabhängig vom Status der Ressource). Es muss der Status erfasst werden, bei welchem das Alarmierungspopup angezeigt werden soll (siehe UC xxx ) in Kombination mit dem _Dauer nach Statuswechsel_. |
| Dauer nach Statuswechsel             | Erscheint nur bei Ressourcenart _Raum_. Angabe in Minuten. 0 oder leer = deaktiviert. Löst Event _Alarmierungspopup_ nach Ablauf der erfassten Minutenzahl aus, wenn der unter _Alarmierung in Status_ definierte Status eintrifft. |
| Alarmierung bei Folgebuchung         | Erscheint nur bei Ressourcenart _Raum_. Angabe in Minuten. Die Minuten beziehen sich auf den Reservationsstart ohne Vorlauf. 0 oder leer = deaktiviert. Löst Event _Alarmierungspopup_ nach Ablauf der erfassten Minutenzahl aus, falls zum aktuellen Zeitpunkt eine Reservation besteht und sich auf der Ressource eine Reservation in Zukunft befindet. Beispiel Reservation startet um 11:00, Alarmierung beträgt 60. Eine vorgängige Reservation dauert von 08:00 bis 10:30 - so erscheint das Popup zwischen 10:00 und 10:30. |
{{< /bootstrap-table >}}

Die geänderten Daten speichern Sie über den untenstehenden Button _Speichern_.

Die Farbe zur Kennzeichnung einer Ressource verwalten Sie in PlaceMe unter **Einstellungen → Farben → Ressourcenfarben**. Verwenden Sie eine [Ressourcenfarbregel]({{< relref "3VROOMS-Module/PlaceMe/Farben/_index.md" >}}) für die gewünschte Ressource oder Gliederung. Die Farbe eines Buchungsblocks wird separat durch Buchungsfarbregeln bestimmt.

### Medien und Beilagen der Ressource bearbeiten

Fotos und Dokumente fügen Sie in [cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#fotos-und-dokumente-pflegen" >}}) hinzu oder entfernen sie dort. Auch Reihenfolge und externe Sichtbarkeit verwalten Sie dort. In der klassischen Oberfläche bearbeiten Sie weiterhin die Bezeichnung und die zugeordneten Notifikationstypen bestehender Beilagen. Die Datei wird hier nur angezeigt.

### Sperrzeiten der Ressource bearbeiten

Eigene Sperrzeiten bearbeiten Sie auf der [Ressourcenseite in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#bestuhlungen-und-sperrzeiten-pflegen" >}}). Für gemeinsame Regeln und Wiederholungen verwenden Sie [**Einstellungen → Zeiten → Sperrzeiten**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Sperrzeiten/_index.md" >}}). Die klassische Ressourcenseite verweist dorthin; hier werden keine Sperrzeiten erfasst. Dafür benötigen Sie **Zeiten verwalten** (1018) zusätzlich zum jeweiligen Zugang.

#### Sperrzeitserie

Wiederholungen richten Sie am Zeitfenster der zentralen Sperrzeitregel mit **Wiederholen** ein. Auf der Ressourcenseite betrifft die Bearbeitung eines Vorkommens nur dessen einzelnen Tag, nicht das ganze Muster.

### Berechtigungen der Ressource bearbeiten

Das Register zeigt vorhandene Berechtigungen schreibgeschützt. Direkte Zuweisungen verwalten Sie unter [Berechtigungen an der Ressource in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#berechtigungen-an-der-ressource-verwalten" >}}). Dort sind die zusätzlichen Rechte und die getrennt gespeicherten Zuweisungsaktionen beschrieben.

### Feiertage der Ressource bearbeiten

Feiertage verwalten Sie unter [**Einstellungen → Zeiten → Feiertage** in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Zeiten/Feiertage/_index.md" >}}). Wählen Sie dort den Standortzweig oder die Ressource im Geltungsbereich. Öffnungszeiten pflegen Sie ebenfalls unter **Zeiten**. Die klassische Ressource hat dafür keinen eigenen Zuordnungsdialog.

### Türschild der Ressource bearbeiten

Für das Türschild wählen Sie den Konfigurationsbenutzer aus und aktivieren das Türschild.


### Fixes Equipment der Ressource bearbeiten

Das Register zeigt bestehende Gerätezuordnungen schreibgeschützt. Verwenden Sie **In Cordivo öffnen** und dort [**Fixes Equipment**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#fixes-equipment-zuordnen-oder-lösen" >}}), um bestehende Geräte hinzuzufügen oder zu lösen. Beachten Sie die dort beschriebenen Rechte und Folgen für Berechtigungen, Preise und geplante Buchungen. Die klassische **Equipment Schnellerfassung** für neue Geräte mit Kopien bleibt davon getrennt.


#### Equipment Schnellerfassung

Sie haben die Möglichkeit über die Equipment Schnellerfassung. Dazu klicken Sie auf den gleichnamigen untenstehenden Button. Es öffnet sich ein Feld und Sie können dort die zur Verfügung stehenden Equipmenttypen mittels der Plus-Auswahl hinzufügen. Speichern Sie Ihre Eingabe ebenfalls über den Button _Speichern_.

{{< imgproc Ressourcen_Schnellzugriff_Equipment Resize "960x" >}}
Schnellerfassung von Equipment
{{< /imgproc >}}


### Bestuhlung der Ressource bearbeiten

Bestuhlungen, Standardbestuhlung und Gültigkeit verwalten Sie [an der Ressource in cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#bestuhlungen-und-sperrzeiten-pflegen" >}}). Die klassische Liste zeigt diese Zuordnungen schreibgeschützt. Kosten, Annullierungskosten und Mehrwertsteuer bleiben hier bearbeitbar; speichern Sie diese Änderungen mit **Speichern**.


#### Informationen zur Bestuhlung

Eine Ressource kann ohne Bestuhlung gespeichert werden. Diese Ressourcen können anschliessend nur gebucht werden wenn der entsprechende User über das Recht `Darf Reservationen ohne Bestuhlung erstellen` verfügt. Die Funktionalität der Bestuhlung wird somit deaktiviert.

Eine weitere Option ist, die Ressource ohne Standard-Bestuhlung zu erstellen. Bei einer Suche nach freien Ressourcen werden dann die Kapazitäten aller Bestuhlungen beachtet. Bei Räumen mit einer Standard-Bestuhlung wird jeweils nur die Standard-Bestuhlung beachtet, sofern die Filter-Option `Alle Bestuhlungen` nicht angewählt ist.

Mehr Information über die Bestuhlung finden Sie hier: [Bestuhlung](/3vrooms/einstellungen/basisdatenfuerressourcen/bestuhlung/)

### Virtuelle Räume der Ressource bearbeiten

Das Register **Virtuelle Räume** zeigt bestehende Teilraumzuordnungen schreibgeschützt. Hinzufügen und Entfernen erfolgt [in cordivo unter **Teilräume**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Ressourcen/_index.md#teilräume-verwalten" >}}). Prüfen Sie vor dem Speichern die Folgen für bestehende Belegungen.

[^1]: Die Priorisierung wird in den Daten der Ressource hinterlegt. Bei einer automatischen Vergabe der Ressourcen zu einer Buchung, wird die Ressource mit der obersten Priorisierung, beginnend mit 1, vergeben.
