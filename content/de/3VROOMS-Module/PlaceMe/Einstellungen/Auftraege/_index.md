---
title: "Mit Regeln Aufträge aus Buchungen planen"
linkTitle: "Auftragsregeln"
weight: 45
description: 'Gerätewege und Raumeinrichtungen planen sowie Lieferteams für Catering und Services nach Ort bestimmen'
---

Unter **Einstellungen → Regeln → Aufträge** legen Sie fest, wann aus Buchungen Arbeit für Technik, Hausdienst oder Catering entsteht. **Geräte bringen** plant Bringen und Abholen mobiler Geräte. **Raum einrichten** plant den Aufbau bei einer vom Raumstandard abweichenden Bestuhlung. **Lieferungen zuteilen** bestimmt das Lieferteam eines Dienstleisters an einem Ort. Die Teams erledigen diese Arbeit unter [**Aufgaben → Aufträge**]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md" >}}).

## Voraussetzung

- Sie benötigen **Einstellungen** (105; klassisch **Darf Sektion 'Einstellungen' nutzen**) und **Systemeinstellungen** (26; klassisch **Darf Konfiguration System verwalten**).
- Das zuständige [**Serviceteam**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md" >}}) ist mit seinen Mitgliedern eingerichtet. Die Mitgliedschaft erlaubt die Arbeit am Auftrag; **Wer zuweisen darf** legt die Disposition fest. Gewöhnliche Gruppen stehen als Team nicht zur Wahl. Das Auswählen des Teams in der Regel fügt keine Mitglieder hinzu und erteilt keine Dispositionsfreigabe.
- Für **Geräte bringen** sind die mobilen Geräte und ihre Standorte eingerichtet.
- Für **Raum einrichten** hat der Raum unter **Bestuhlungen** einen bestimmbaren Standard und die gewünschte abweichende Bestuhlung. Ohne Bestuhlung oder Raumstandard entsteht daraus kein Einrichtungsauftrag.

Nur definitive Buchungen beziehungsweise Anlässe lösen die automatische Geräte- und Einrichtungsarbeit aus. Ein Preis oder Bestuhlungszuschlag ist dafür nicht erforderlich. Bei Lieferungen müssen zusätzlich die Bestellkosten freigegeben sein; provisorische oder noch nicht freigegebene Mengen sind **Erwartet**, keine ausführbaren Aufträge. Ein manueller Auftrag bleibt davon unabhängig.

## Eine Geräte- oder Einrichtungsregel vorbereiten {#eine-regel-vorbereiten}

1. Öffnen Sie **Einstellungen → Regeln → Aufträge** und wählen Sie **Geräte bringen** oder **Raum einrichten**.
2. Fügen Sie eine Regel hinzu. Neue Regeln sind zunächst ausgeschaltet. Geben Sie bei Bedarf einen eindeutigen Namen an, damit das Team die Regel später im Auftragsverlauf zuordnen kann.
3. Wählen Sie im Regelsatz die betreffenden Geräte, Räume oder Standorte und den Anlassbezug: Buchung oder Anlass, nur Anlass oder Buchung ohne Anlass. Bei Standortauswahl gilt **und darunter**. Prüfen Sie gewählte Ausnahmen.
4. Wählen Sie ausdrücklich das zuständige **Team**. Bei einer neuen Regel ist keines vorgewählt. Ergänzen Sie die Angaben der gewählten Regelart wie unten beschrieben.
5. Warten Sie auf **Gespeichert**. Vollständige Änderungen speichern automatisch; ohne erforderliche Angaben wie das Team wird die neue Regel noch nicht gespeichert. Bestätigen Sie Worteingaben mit **Übernehmen**, wo angeboten.

Warten Sie auch vor einem Bereichswechsel, Neuladen oder Schliessen des Browsers auf den Speicherabschluss. Bei einem Speicherkonflikt laden Sie den aktuellen Stand und nehmen die noch beabsichtigte Änderung erneut vor. Bereits gespeicherte Änderungen werden durch das Verwerfen einer offenen Eingabe nicht rückgängig.

### Geräte bringen

| Angabe | Wirkung |
| --- | --- |
| Geräte oder Orte | Bestimmt, für welche gebuchten mobilen Geräte die Regel gilt. |
| Team | Bringt das Gerät und holt es wieder ab. |
| Lagerort | Entweder der Standort des Geräts oder ein ausdrücklich gewählter Standort. |
| Frist vor Beginn | Bis wann das Gerät im Raum bereitgestellt sein soll. |
| Abholen frühestens | Ab Ende der Buchung oder mit einem Abstand danach. |
| Abholen spätestens | Optionale Frist nach Ende der Buchung. Sie darf nicht vor dem frühesten Abholen liegen. |
| **Bringen / Abholen → Titel** | Bezeichnung des jeweiligen Auftrags; beide Titel sind erforderlich. |
| **Vor Ort** | Anweisung für den jeweiligen Arbeitsgang. |
| **Abhaken** beim Bringen | Optionaler Prüfpunkt, beispielsweise **Bild und Ton geprüft**. |

Die Zeitabstände erlauben höchstens sieben Tage. Die Rückgabefrist plant die Arbeit, nicht die Buchbarkeit: Ein Gerät bleibt bei freien Buchungszeiten auch dann buchbar, wenn seine Rückgabe noch nicht gemeldet ist. Der nächste Bringauftrag nennt gegebenenfalls den Raum, in dem es noch steht. Stimmen Sie Rückgabe und direkte Weitergabe mit dem Team ab.

### Raum einrichten

Diese Regel greift, wenn die gebuchte Bestuhlung vom Raumstandard abweicht. Legen Sie fest, welches Team den Raum bis wie viele Minuten vor Beginn einrichtet. Der Auftrag heisst nach der Bestuhlung, beispielsweise **U-Form aufbauen**.

Unter **Material** legen Sie die benötigten Arbeiten fest:

- **ohne Anzahl**, etwa Tische in der gewünschten Form;
- **je Person** oder **je zwei Personen**, abhängig von der gebuchten Personenzahl;
- **feste Anzahl** für eine unveränderliche Menge.

Öffnen Sie die Materialbezeichnung und geben Sie die **Mehrzahl**, beispielsweise **Stühle**, sowie bei Bedarf die **Einzahl**, beispielsweise **Stuhl**, ein. Bestätigen Sie mit **Übernehmen** und warten Sie auf **Gespeichert**. Bei genau einem Stück verwenden das Beispiel und der Auftrag die Einzahl, bei anderen Mengen die Mehrzahl. Ohne Einzahl bleibt die Mehrzahl auch für ein Stück stehen; die Einzahl wird nicht automatisch gebildet.

Ergänzen Sie **Prüfungen**, beispielsweise **Durchgang prüfen**. Je Regel sind bis zu 30 Materialien und 30 zusätzliche Prüfungen möglich. Der Abschluss **Raum bereit** gehört fest zum Ablauf. Material und Prüfungen werden im Auftrag bestätigt; die Regelkarte selbst meldet keinen Raum bereit.

Ein Rückbau nach Buchungsende wird nicht automatisch geplant. Organisieren Sie nötige Rückbauarbeit separat. Bei späteren Änderungen der Personenzahl, Bestuhlung oder des Raums wird die Arbeit gemäss [Änderungsablauf im Auftrag]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#mit-änderungen-absagen-und-problemen-umgehen" >}}) nachgeführt.

## Lieferungen zuteilen

Das Standardteam pflegen Sie beim [Dienstleister unter **Team für Lieferungen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#lieferteam-und-benachrichtigungen-einrichten" >}}). Eine Lieferregel bestimmt für ausgewählte Orte ein anderes Team oder ausdrücklich kein Team. Sie kann auch den beim Dienstleister festgelegten [Abräumzeitpunkt]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md#abräumen-einrichten" >}}) ersetzen.

1. Öffnen Sie **Einstellungen → Regeln → Aufträge → Lieferungen zuteilen** und fügen Sie eine Regel hinzu.
2. Vervollständigen Sie den Satz **Lieferungen von [Dienstleister] in [Orte] übernimmt [Team]** und bei gewähltem Team **abgeräumt wird [Vorgabe]**. Prüfen Sie Ortsumfang und Ausnahmen. Wählen Sie das gewünschte Serviceteam oder ausdrücklich kein Team für eine Ausnahme ohne Lieferauftrag. Für das Abräumen wählen Sie **wie beim Dienstleister**, **nach der Buchung**, **am selben Tag**, **am nächsten Arbeitstag** oder **nicht**.
3. Warten Sie auf **Gespeichert** und schalten Sie die Regel bewusst ein. Lesen Sie den angebotenen Übernahmedialog und die Anzahl bereits bestellter kommender Lieferungen, bevor Sie zusätzliche Aufträge erstellen.
4. Prüfen Sie die entstandene Arbeit und mögliche Klärungsfälle in der Disposition. Nach einer Änderung einer aktiven Regel kann **Regel gespeichert** mit **Aufträge erstellen** angeboten werden. Dies ist eine ausdrücklich bestätigte Nachplanung, keine automatische Neuverteilung aller vorhandenen Arbeit.

Die Lieferregel bietet keine Tagesprobe **Regel prüfen**. Stimmen Sie Änderungen mit den Teams ab und gleichen Sie bereits vorbereitete Ware ab: Ein tatsächlicher Teamwechsel kann Vorbereitungsmarkierungen für noch nicht übergebene Mengen zurücksetzen.

Ohne passende aktive Lieferregel gilt das Standardteam des Dienstleisters. Bei mehreren Regeln entscheidet der nächstgelegene Ortsbezug: Ressource vor ihrem Standort, näherer Standort vor übergeordnetem Standort. Gleiche Teams auf derselben Nähe werden zusammengefasst; verschiedene Teams dort benötigen Klärung. Ohne wirksames Team entsteht kein Lieferauftrag. Eingerichtete Dienstleistermails bleiben davon unabhängig.

Für das Abräumen zählt ebenfalls die nächste passende aktive Ortsregel. Stimmen gleich nahe Abräumvorgaben nicht überein, gilt die Vorgabe des Dienstleisters. **kein Team** schliesst auch das Abräumen aus. Das Kennzeichen **Muss abgeräumt werden** am Angebot bleibt erforderlich; die Ortsregel kennzeichnet keine Artikel und erzeugt ohne bestätigte Übergabe keinen Abräumauftrag.

## Eine Geräte- oder Einrichtungsregel an einem Tag prüfen {#die-regel-an-einem-tag-prüfen}

Wählen Sie bei einer gespeicherten Regel **Regel prüfen** und den gewünschten Tag. Die Probe verwendet den gespeicherten Regelstand und erstellt oder ändert keine Aufträge. Sie ist auch für eine ausgeschaltete Regel möglich und zeigt dann das Ergebnis für deren Einschaltung.

Prüfen Sie:

- welche Aufträge mit welchem Team, Ort und welchen Zeiten entstehen würden;
- weshalb für eine Buchung kein Auftrag entsteht, etwa wegen eines provisorischen Status;
- ob Widersprüche mit anderen Regeln oder mehrere mögliche Zielräume eine Entscheidung der Disposition erfordern.

Die Probe ist keine Zusicherung, dass bereits von Hand geplante Arbeit erkannt oder ersetzt wird. Vergleichen Sie das Ergebnis mit der vorhandenen Arbeitsplanung.

## Einschalten und kommende Termine nachplanen

{{% alert title="Nachplanung mit dem Team abstimmen" color="warning" %}}
**Auch für schon gebuchte kommende Termine planen** kann unmittelbar zusätzliche Arbeit in die Auftragslisten bringen. Prüfen Sie vorher vorhandene Handaufträge und die Zuständigkeiten. Das Einschalten weist die Aufträge nicht automatisch einer bestimmten Person zu und bestätigt keine ausgeführte Arbeit.
{{% /alert %}}

Für **Geräte bringen** und **Raum einrichten** gilt:

1. Prüfen Sie den gespeicherten Regelsatz und die Tagesprobe.
2. Schalten Sie die Regel ein. Lesen Sie den Aktivierungsdialog.
3. Entscheiden Sie, ob Sie **Auch für schon gebuchte kommende Termine planen** auswählen. Die Auswahl ist zunächst ausgeschaltet. Ohne Nachplanung wird die Regel bei vorhandenen Terminen erst mit einer folgenden Buchungsänderung berücksichtigt.
4. Bestätigen Sie **Aktivieren** und prüfen Sie die entstandene Arbeit beziehungsweise **Braucht Klärung** unter **Aufgaben → Aufträge → Disposition**.

Bei Geräte- und Einrichtungsregeln gehört diese Nachplanung zum Einschalten. Das blosse Bearbeiten einer bereits eingeschalteten Regel löst dort keine solche Nachplanung aus. Für Lieferregeln gelten die oben beschriebenen eigenen Übernahmedialoge.

Buchungsänderungen werden zeitversetzt in die Aufträge übernommen. Dabei gilt der zu diesem Zeitpunkt gespeicherte Regelstand, auch wenn die Buchungsänderung vor der Regeländerung gespeichert wurde. Stimmen Sie Änderungen an aktiven Regeln deshalb mit der Disposition ab und prüfen Sie die anschliessend nachgeführten Aufträge. Dies gilt für Buchungen aus cordivo und der klassischen Oberfläche.

## Mehrere Regeln, Ausschalten und vorhandene Arbeit

Passende übereinstimmende Geräte- oder Einrichtungsregeln erzeugen für denselben Termin, dasselbe Gerät und denselben Arbeitsgang nicht mehrfach denselben automatischen Auftrag. Widersprüchliche Vorgaben und mehrere mögliche Räume werden der Disposition zur Klärung vorgelegt. Bei Lieferregeln entscheidet zuerst die oben beschriebene Ortsnähe. Die Reihenfolge der Karten ist kein Ersatz für eine eindeutige Regelgestaltung.

Das Ausschalten stoppt die Regel für weitere Auswertungen; es annulliert nicht unmittelbar bereits geplante Aufträge und bestätigt keine Geräterückgabe. Stimmen Sie Änderungen und den Geräteverbleib mit der Disposition ab und prüfen Sie bei späteren Buchungsänderungen auch die aktualisierten Aufträge. Dasselbe gilt, bevor Sie eine Regel entfernen.
