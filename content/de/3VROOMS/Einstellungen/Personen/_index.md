---
title: "Personen"
linkTitle: "Personen"
weight: 3
description: 'In diesem Bereich speichern und ändern Sie die Mitarbeiterdaten zu einer Person und erstellen Personenlisten. Zu den persönlichen Einstellungen gehören Personen-Informationen, die Stammdaten, die Navigation, Firmen- und Gruppen-Informationen, Logons sowie zugewiesene Ressourcen.'
---
## Ansicht

Im rechten Feld sehen Sie die klassische Personenliste. Die gemeinsamen Personenangaben ändern Sie in [cordivo]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md" >}}). Die klassische Oberfläche bietet ergänzende Funktionen und das endgültige Löschen einer Person mit den erforderlichen Rechten.

Im linken Feld sehen Sie das Sidepanel mit Suchfunktion.

{{< imgproc Personen_Ansicht Resize "960x" >}}
Kapitel Person Ansicht
{{< /imgproc >}}

### Person suchen

Im linken Menü finden Sie unter der Kategorie *Person* eine Suchfunktion, mit dessen Hilfe Sie nach einer Person suchen können. Sie können hierbei nach folgenden Kriterien suchen:

* Nachname/Vorname
* E-mail
* Sync. Modus
* Sync. Deaktiviert
* Telefon (Intern/Extern)

{{< imgproc Personenliste_bearbeiten_suchen Resize "320x" >}}
Personenlisten bearbeiten und durchsuchen
{{< /imgproc >}}

### Suchen durch Erweiterte Kriterien

Die Suchfunktionen erweitern Sie über den Drop Down des Menü-Punktes *Erweiterte Kriterien*.
Hierbei können Sie nach den folgenden Kriterien suchen:

* Personalnummer
* Status (Aktiv/Inaktiv)
* Ist Formular erstellt
* Art (Intern/Extern)
* E-Mail bestätigt
* Standard Standort
* Sprache

Unter *Organisationsspezifische Kriterien* suchen Sie nach Organisation, Abteilung, Kostenstellencode und Kostenstellenname.

Das Ergebnis der Suche wird Ihnen in der Liste angezeigt, nachdem Sie auf den Button _Finden_ geklickt haben.


## Personenlisten bearbeiten

Öffnen Sie die Person über das Stiftsymbol **Bearbeiten**. Gemeinsame Angaben wie Name, E-Mail, Organisation, Sprache und Outlook-Abgleich erscheinen schreibgeschützt. **In Cordivo öffnen** führt zur betreffenden Person in cordivo. Speichern Sie offene klassische Eingaben vor dem Wechsel.

Weitere klassische Funktionen wie Logins, Stellvertretungen, zugewiesene Ressourcen und Kostenträgeraufteilungen bleiben mit den jeweiligen Rechten verfügbar. Die verbleibenden Eingabefelder speichern Sie mit **Speichern**; schreibgeschützte gemeinsame Angaben werden dabei nicht aus dem klassischen Formular übernommen.

Fehlt der Link beim Cordivo-Hinweis, lassen Sie die Administration die hinterlegte Cordivo-Adresse und den Zugang prüfen. Das macht die gemeinsamen Angaben nicht zu klassischen Eingabefeldern.

Eine genaue Beschreibung der Daten, die Sie bearbeiten können, finden Sie hier: [Persönliche Einstellungen](/3vrooms/einstellungen/pers%C3%B6nlicheeinstellungen/)

### Organisation nach Bezeichnung oder Abteilung auswählen

Bei einer bestehenden Person wird die Organisation hier nur angezeigt. Öffnen Sie die Person über **In Cordivo öffnen** und ändern Sie die Zuordnung dort unter **Organisation**. Beachten Sie die [zusätzlichen Rechte für die Organisationszuordnung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#voraussetzung-für-die-personenverwaltung" >}}) und speichern Sie die Änderung ausdrücklich.

Die Abteilung stammt aus den [Stammdaten der Organisation]({{< relref "3VROOMS/Einstellungen/Sicherheitsdaten/OEFirmen/_index.md" >}}). Sie wählen eine vorhandene Organisation aus; im Personendetail wird keine separate Abteilung erfasst.

## Person neu hinzufügen

Neue Personen legen Sie in [cordivo unter **Einstellungen → Personen → Neue Person**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Personen/_index.md#eine-neue-person-anlegen" >}}) an. Fehlt eine gültige Vorlage für neue Personen, steht mit **Darf Personen erstellen** weiterhin die klassische Erfassung über **Neu** zur Verfügung.


## Person: Daten einsehen

Wenn Sie die gespeicherten Daten nur einsehen wollen, fahren Sie mit dem Mauszeiger über den Namen der Person und klicken Sie auf diesen. Es öffnet sich eine Zusammenfassung der eingetragenen und gespeicherten Daten zu dieser Person.

Dort sehen Sie die

* Personen-Information
* Mails: gesendete Mails und Notifikationen zu Buchungen
* Meine Arbeit: Verlauf der ausgeführten Buchungen und Stornierungen
* Historik: kompletter Verlauf der ausgeführten Aktivitäten in Rooms

{{< imgproc Personendaten_einsehen Resize "960x" >}}
Personen Informationen einsehen und bearbeiten
{{< /imgproc >}}

Über den untenstehenden Button `Bearbeiten` können Sie diese Daten auch aus dem Feld heraus bearbeiten, löschen oder drucken. Mit dem Zurück-Button gelangen Sie zurück zur Personenliste.


{{< imgproc Person_Daten_Historie Resize "960x" >}}
Personendaten zur Historik einsehen
{{< /imgproc >}}

{{< imgproc Person_Daten_Mails Resize "960x" >}}
Personendaten zu Mails einsehen
{{< /imgproc >}}

