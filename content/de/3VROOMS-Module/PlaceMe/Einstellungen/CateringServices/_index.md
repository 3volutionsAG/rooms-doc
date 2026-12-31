---
title: "Catering und Services einrichten"
linkTitle: "Catering und Services"
weight: 32
aliases:
  - /3vrooms/einstellungen/cateringservices/angebotszonen/
  - /3vrooms/einstellungen/cateringservices/angebotszonen/angebotszonebearbeiten/
  - /3vrooms/einstellungen/cateringservices/angebotszonen/angebotszoneerstellen/
description: 'Dienstleister, Angebote und Pakete pflegen, Bestellbarkeit mit Regeln festlegen und Lieferteams zuordnen'
---

Unter **Einstellungen → Ressourcen → Catering und Services** verwalten Sie Dienstleister, Kategorien, Angebote und Pakete. **Verfügbarkeitsregeln** bestimmen, was es an welchem Ort, für welche Personen und zu welcher Lieferzeit gibt. **Preisregeln** bestimmen davon getrennt die Kosten. Für die Ausführung können Sie Lieferungen einem Serviceteam zuordnen.

## Voraussetzung

- Zum Öffnen der Einstellungen benötigen Sie **Einstellungen** (105; klassisch **Darf Sektion 'Einstellungen' nutzen**).
- Für Dienstleister, Kategorien, Angebote, Verfügbarkeitsregeln und **Kostenfreigabe** benötigen Sie **Catering und Services verwalten** (35). Mit diesem Recht bestimmen Sie somit auch, wer Bestellkosten freigibt.
- **Preisregeln** und **Preis prüfen** benötigen zusätzlich **Systemeinstellungen** (26; klassisch **Darf Konfiguration System verwalten**).
- Zum Einrichten der [Serviceteams]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Serviceteams/_index.md" >}}) benötigen Sie zusätzlich **Darf Benutzergruppen verwalten** (2). Ortsbezogene Lieferteamregeln pflegen Sie mit Recht 26 unter [**Regeln → Aufträge → Lieferungen zuteilen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md#lieferungen-zuteilen" >}}).

## Einen Dienstleister und seine Angebote anlegen

1. Öffnen Sie **Catering und Services** und wählen Sie **Neuer Dienstleister**. Geben Sie eine **Bezeichnung** ein und bestätigen Sie **Anlegen**. Damit ist der Dienstleister gespeichert.
2. Ergänzen Sie unter **Allgemein** die Beschreibung und gegebenenfalls **Mail an**, **Erinnerung**, **Hinweis für Anfragen** und **Team für Lieferungen**. Speichern Sie die Angaben mit **Speichern** am Seitenende.
3. Legen Sie unter **Angebote** mit **Neue Kategorie** eine Gliederung an. **Gehört zu** bestimmt die übergeordnete Kategorie; leer bedeutet Hauptkategorie. **Anlegen** speichert die Kategorie.
4. Wählen Sie **Neues Angebot → Angebot** oder **Paket**, geben Sie Bezeichnung und Kategorie an und wählen Sie **Anlegen**. Ergänzen Sie anschliessend die Angebotsangaben und speichern Sie diese ausdrücklich.
5. Erfassen Sie die passende **Verfügbarkeit**, warten Sie auf **Gespeichert** und prüfen Sie mit **Für eine Person prüfen** ein typisches Beispiel. Prüfen Sie danach auch den Preis und eine Bestellung in der Buchung.

{{% alert title="Ohne Regel keine Bestellung" color="warning" %}}
Ein gespeichertes Angebot mit Preis ist noch nicht bestellbar. Ohne passende Verfügbarkeitsregel lässt sich nichts online bestellen. Prüfen Sie auch Ausnahmen, Feiertage, Fristen und eigene Regeln an Kategorien oder einzelnen Angeboten.
{{% /alert %}}

### Was wird wann gespeichert?

Dienstleister- und Angebotsangaben speichern Sie mit **Speichern**; **Verwerfen** nimmt offene Stammdateneingaben zurück. Das gilt auch für Angebotsfotos, Dokumente und Paketinhalt. Kategorieänderungen haben ihre eigene Speicheraktion.

Vollständige **Verfügbarkeitsregeln** und **Preisregeln** speichern dagegen automatisch und unabhängig vom Stammdatenentwurf. In Worteingaben bestätigen Sie zuerst **Übernehmen** und warten anschliessend auf **Gespeichert**. Das Verwerfen der Dienstleister- oder Angebotsseite macht bereits gespeicherte Regeln nicht rückgängig. Warten Sie vor Browser-Neuladen oder Schliessen auf den Speicherabschluss. Bei einer zwischenzeitlichen Änderung prüfen Sie den neu geladenen Stand, bevor Sie nochmals speichern.

## Lieferorte ohne Buchung einrichten

Unter **Catering und Services → Lieferorte ohne Buchung** legen Sie fest, wohin Personen [ohne Raumbuchung bestellen]({{< relref "3VROOMS-Module/PlaceMe/Bestellen/_index.md" >}}) können. Dafür benötigen Sie **Catering und Services verwalten** (35) und den Zugang zu den Einstellungen. Solange die Liste leer ist, erscheint **Etwas bestellen** für niemanden.

1. Prüfen Sie die Verfügbarkeitsregeln der Dienstleister für den gewünschten Standort. Eine Regel nur für einen Raum macht dessen Standort nicht automatisch bestellbar.
2. Wählen Sie **Lieferort hinzufügen**, markieren Sie die gewünschten Standorte und bestätigen Sie das Hinzufügen. Jeder gewählte Standort gilt einzeln; Unterstandorte werden nicht automatisch mit eingetragen. Die Aktion speichert sofort, unabhängig von anderen Stammdatenentwürfen.
3. Prüfen Sie die Liste und eine Bestellung als betroffene Person. **Dienstleister mit einer Regel für diesen Ort** nennt passende aktive Regeln, bestätigt aber weder deren Eignung für jede Person und Zeit noch einen vollständigen Artikelpreis. Ohne einen für die Person verfügbaren Lieferort bleibt **Etwas bestellen** ausgeblendet.

Über **… → Entfernen** nehmen Sie einen Lieferort nach Bestätigung aus der Auswahl für neue Bestellungen. Bestehende Bestellungen bleiben erhalten und dürfen ihren bisherigen Lieferort behalten; ihre übrigen Änderungsfristen und Regeln gelten weiter. Das Entfernen ist keine Absage und löscht den Standort nicht. Das [Löschen eines Standorts]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Standorte/_index.md#einen-standort-löschen" >}}) ist ein anderer Vorgang und kann durch kommende Bestellungen gesperrt sein.

## Kostenfreigabe einrichten

Unter **Catering und Services → Kostenfreigabe** legen Sie fest, welche Gruppe Bestellungen ab welchem Betrag freigibt. Die Regeln gelten für Raumbuchungen in cordivo und der klassischen Oberfläche sowie für Bestellungen ohne Raum. Ohne passende aktive Regel ist keine regelbasierte Freigabe nötig. Kostenfreigabe ersetzt weder die Buchungsbestätigung noch den Lieferauftrag.

1. Prüfen Sie die aktiven Mitglieder der gewünschten [Gruppe]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Gruppen/_index.md" >}}). Eine Person genügt. Jedes aktive Mitglied darf entscheiden, auch über eigene Bestellungen. Bestellende Mitglieder geben mit dem Bestellen bereits frei.
2. Wählen Sie **Regel hinzufügen**. Der Entwurf beginnt **Inaktiv**. Ergänzen Sie den Ort, den Betrag mit Währung und die Gruppe, etwa: «Bestellungen in Bern und darunter ab CHF 500 gibt die Gruppe Finanzen frei.» Orte können Räume, Standorte mit dem gewählten Geltungsbereich und Ausnahmen oder die ganze Organisation sein.
3. Bestätigen Sie Worteingaben mit **Übernehmen** und warten Sie auf **Gespeichert**. Vollständige Regeln speichern automatisch; sie haben keinen zusätzlichen Seiten-Speicherknopf. Unvollständige Entwürfe gelten noch nicht.
4. Prüfen Sie die Regel und schalten Sie sie bewusst aktiv. Eine leere Gruppe verhindert das Aktivieren. Für denselben Ort, Betrag und dieselbe Währung können keine zwei Regeln gleichzeitig aktiv sein. Warten Sie erneut auf **Gespeichert**.
5. Prüfen Sie eine Bestellung knapp unter und genau ab dem Betrag, einmal als Nichtmitglied und einmal als Mitglied der Freigabegruppe. Prüfen Sie auch Rabatte und Lieferkosten. Die Vorschau nennt die zuständige Gruppe; die Entscheidung finden Sie unter **Aufgaben → Bestellungen**.

### Welche Regel gilt?

Es zählt die Bestellsumme einschliesslich Lieferpauschalen und Rabatten, getrennt pro Währung und bei Serien pro Termin. Die Summe muss den Regelbetrag erreichen oder überschreiten. Von allen passenden aktiven Regeln gewinnt zuerst der höchste erreichte Betrag, erst bei gleichem Betrag der genauere Ort: Raum vor näherem Standort vor ganzer Organisation. Eine allgemeinere Regel mit höherem Betrag kann deshalb eine örtliche Regel übersteuern. Währungen werden nicht umgerechnet; bei gleichem Betrag und gleicher Ortsnähe entscheidet die alphabetische Reihenfolge des Währungscodes.

Für eine Raumbuchung zählt deren Raum, ohne Raumbuchung der Lieferstandort. Eine Regel nur für einen Raum deckt eine Bestellung an dessen Standort ohne Raumbuchung nicht ab. Bedingungen für einzelne Dienstleister, Kategorien, Personen oder Zeiten sind in diesen Freigaberegeln nicht vorgesehen.

### Offene Freigaben und leere Gruppen

Eine offene Anfrage bleibt bei ihrer gespeicherten Gruppe, auch wenn Sie die Regel ändern, deaktivieren oder löschen. Die Mitgliedschaft wird dagegen aktuell geprüft. Neue aktive Mitglieder können offene Aufgaben übernehmen; ausgetretene Mitglieder verlieren diesen Zugang. Regeln zu ändern verteilt offene Aufgaben nicht automatisch neu. Prüfen Sie betroffene Bestellungen und deren Vorschau separat.

Leert sich eine bereits verwendete Gruppe, zeigt die Regel eine Warnung. Neue freigabepflichtige Bestellungen werden abgewiesen; offene Anfragen bleiben offen. Fügen Sie aktive Mitglieder hinzu und prüfen Sie die Aufgaben. Ein automatischer Raum- oder Zeitwechsel ohne Bestellformular, etwa aus Outlook, kann die Buchung trotzdem speichern und die Bestellung auf die leere Gruppe warten lassen. Eine gespeicherte Buchungsverschiebung bestätigt deshalb keine Kostenfreigabe.

Über das Aktionsmenü können Sie eine Regel löschen; prüfen Sie vor der Bestätigung, welche neuen Bestellungen dadurch ohne diese Freigabe möglich werden. **Inaktiv** setzt die Regel für neue Auswertungen ausser Kraft. Beides widerruft keine bereits getroffene Entscheidung. Für die [Freigabe und Stellvertretung]({{< relref "3VROOMS-Module/PlaceMe/_index.md#cateringbestellung-freigeben-oder-ablehnen" >}}) gelten eigene Beteiligungsgrenzen.

## Angebote und Pakete pflegen

| Angabe | Bedeutung |
| --- | --- |
| **Grundpreis** | Preis ohne passende Tarifregel. Ein fehlender Preis ist kein Nullpreis. Speichern Sie den Grundpreis vor einer Preisprüfung. |
| **MwSt.-Satz** | Mehrwertsteuerzuordnung des Angebots. Ohne Zuordnung lässt sich das Angebot nicht bestellen. Ein Paket hat einen gemeinsamen Satz, keine getrennte Besteuerung seiner Teile. |
| **Im Angebot ab / Im Angebot bis** | Zeitliche Gültigkeit des Angebots. Sie ersetzt die Verfügbarkeitsregel nicht. |
| **Nach Verbrauch verrechnen** | Bestellmenge steht noch nicht als verbrauchte Menge fest. Kennzeichnen Sie solche Artikel nicht als bereits gezählte Produktionsmenge. |
| **Auch einzeln bestellbar** | Erlaubt, einen Paketbestandteil unabhängig vom Paket anzubieten. Ausschalten entfernt beim Speichern seine eigenen Verfügbarkeitsregeln; für die Bestellung im Paket gelten die Paketregeln. |
| **Beim Buchen automatisch dazu** | **Nein**, **Als Vorschlag** oder **Als fester Teil**. Feste Teile sind in der Buchung nicht frei entfernbar. Bei Bestellungen ohne Buchung werden diese Leistungen nicht automatisch hinzugefügt. |
| **Bereit** | Bei einem Einzelangebot die benötigte Vorbereitungszeit: leer oder 1 bis 1440 Minuten vor der Lieferung. Pakete haben keine eigene Vorbereitungszeit. Diese Frist ist nicht die Bestellfrist. |
| **Muss abgeräumt werden** | Kennzeichnet ein Einzelangebot für einen Abräumauftrag nach der Übergabe. Bei Paketen zählen die gekennzeichneten Bestandteile; das Paket hat keinen eigenen Schalter. Zusätzlich muss beim Dienstleister oder in einer Ortsregel ein Abräumzeitpunkt gelten. |
| **Fotos / Dokumente** | Titelbild für Listen und Bestellauswahl sowie Unterlagen für Bestellende. Beachten Sie die angezeigten Dateitypen und Grössengrenzen Ihrer Installation. |

Ein Paket besteht aus bestehenden Angeboten desselben Dienstleisters, nicht aus weiteren Paketen. Ein Bestandteil darf nur einmal vorkommen. Wählen Sie die Bestandteile, ordnen Sie diese und pflegen Sie deren Preise im Paket. Ein eigener Paketgrundpreis kommt zum gewählten Inhalt hinzu. Beim Bestellen können einzelne Teile weggelassen werden; prüfen Sie deshalb den resultierenden Preis und Inhalt statt nur den Paketnamen.

## Verfügbarkeit mit Regeln festlegen

Beim Dienstleister öffnen Sie **Verfügbarkeit**, bei einer Kategorie oder einem Angebot die dortigen Regeln. Ein Regelsatz verbindet:

- **Angebote:** alle Angebote des Dienstleisters, ausgewählte Kategorien oder einzelne Angebote;
- **Orte:** Ressourcen oder Standorte mit dem gewählten Geltungsbereich und Ausnahmen;
- **Personen:** **Alle**, **Bestimmte Gruppen** oder **Alle ausser**;
- **Lieferzeiten:** wöchentliche Tage und Zeitfenster in der Zeitzone des Raums beziehungsweise des Lieferorts ohne Buchung;
- **Bestellfrist:** bis wann online bestellt werden darf;
- optional **Menge** und **Bestellwert** als Mindest- oder Höchstbedingungen.

Neue Regelsätze beginnen als aktive Entwürfe. Ergänzen Sie die erforderlichen Orte und Werte; unvollständige Entwürfe speichern noch nicht. Prüfen Sie vor der Vervollständigung, ob die Regel aktiv gelten soll, und warten Sie nach der Eingabe auf **Gespeichert**.

### Welche Ebene entscheidet?

Es gilt die genaueste Ebene, an der Regeln vorhanden sind:

1. das einzelne Angebot;
2. seine nächste Kategorie mit eigenen Regeln, danach deren übergeordnete Kategorien;
3. alle Angebote des Dienstleisters.

Die entscheidende Ebene ersetzt die allgemeineren Regeln vollständig. Sie ergänzt sie nicht nur um einzelne Ausnahmen. Innerhalb dieser Ebene genügt eine vollständig passende Regel; bei mehreren passenden Möglichkeiten gilt die späteste erlaubte Bestellfrist. Ein Paket wird nach seinen eigenen Regeln beurteilt, nicht nach den Regeln seiner einzeln bestellbaren Teile.

**Eigene Regeln festlegen** übernimmt vorhandene allgemeinere Regeln als gespeicherte Kopie, einschliesslich deren Aktivzustand. Weitere Änderungen an der Vorlage ändern diese Kopie nicht. Ohne Vorlage entsteht ein neuer Entwurf.

{{% alert title="Inaktiv stellt die Vererbung nicht wieder her" color="warning" %}}
Auch inaktive eigene Regeln bestimmen die entscheidende Ebene. Sind dort alle Regeln inaktiv, kann das Angebot nicht bestellt werden; die allgemeinere Regel springt nicht ein. Prüfen Sie **Eigene Regeln zurücksetzen**, wenn wieder die allgemeinere Ebene gelten soll. Das entfernt die eigenen Regeln und kann die Bestellbarkeit sofort ändern.
{{% /alert %}}

### Lieferzeiten und Bestellfristen

Die Lieferzeit muss in ein Wochenfenster passen. Ein Fenster darf bis zum Folgetag reichen. Verwenden Sie mehrere Fenster für getrennte Lieferzeiten.

| Bestellfrist | Wirkung |
| --- | --- |
| **Zur Lieferung** | Onlinebestellung bis zur Lieferzeit. |
| **Stunden vorher** | Zeitabstand vor der Lieferung; Wochenenden laufen mit. |
| **Arbeitstage vorher** | Anzahl vorheriger Liefertage der Regel mit Uhrzeit. Feiertage am Raum beziehungsweise am Lieferort ohne Buchung werden ausgelassen; persönliche Feiertagsausnahmen machen daraus keinen Arbeitstag. Der Liefertag selbst zählt nicht mit. |
| **Nur auf Anfrage** | Keine Onlinebestellung. Das Angebot kann mit dem **Hinweis für Anfragen** des Dienstleisters sichtbar bleiben. Klären Sie die Bestellung direkt mit ihm. |

Eine zeitlich abgelaufene Onlinebestellmöglichkeit kann ebenfalls mit dem Anfragehinweis sichtbar bleiben. Ein sichtbares Angebot ist deshalb keine Bestellzusage.

Das Recht **Ohne Bestellfrist** (96) kann Lieferzeitfenster und Frist ausser Betracht lassen. Es ersetzt keine passende Regel für Ort und Person und hebt **Nur auf Anfrage** nicht auf. Für Änderungen zählt die handelnde Person, auch wenn sie für eine andere Person bucht.

### Mindestmengen und Bestellwerte

Bedingungen können **Menge** oder **Bestellwert** mit **mindestens** oder **höchstens** einschränken. Mit **und** müssen alle Bedingungen passen, mit **oder** genügt eine Alternative. Mehrere Alternativen können getrennte Mengenbereiche erlauben.

**Menge** bezieht sich auf das betreffende Angebot; Paketbestandteile zählen nicht als eigene Einzelbestellung dazu. **Bestellwert** bezieht sich auf die Positionen desselben Dienstleisters, vor Rabatt und ohne Lieferpauschale, in der angegebenen Währung. Nach Verbrauch verrechnete Positionen liefern dafür keinen bereits feststehenden Bestellwert. Prüfen Sie solche Kombinationen ausdrücklich.

Diese Bedingungen werden beim Hinzufügen oder Erhöhen geprüft, nicht als Zwang, eine vorhandene Bestellung bei einer Reduktion wieder aufzufüllen. Die Bestellauswahl zeigt fehlende Voraussetzungen und erlaubte Mengenbereiche. Eine andere Bestellung oder ein anderer Dienstleister erfüllt die Mindestanforderung nicht automatisch.

## Für eine Person prüfen

1. Speichern Sie die Stammdaten und warten Sie bei den Regeln auf **Gespeichert**. Die Prüfung verwendet den gespeicherten Stand.
2. Öffnen Sie **Für eine Person prüfen**. Wählen Sie Angebot, Person, Raum, **Lieferung am** und **Um**. Auf der Angebotsseite ist das Angebot bereits festgelegt.
3. Lesen Sie das Ergebnis und die entscheidende Regel. Prüfen Sie Ort, Personengruppen, Lieferzeit und Frist. Mengen- und Wertbedingungen erscheinen als Anforderungen; die Probe bestätigt keinen vollständigen Warenkorb.
4. Prüfen Sie weitere typische Fälle, insbesondere eigene Kategorie-/Angebotsregeln, Feiertage und Personen ohne Sonderrecht. Verwenden Sie für Beträge zusätzlich [**Preis prüfen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md#einen-preis-prüfen-ohne-zu-buchen" >}}).

Die Prüfung erstellt keine Buchung und keine Lieferung. Eine erfolgreiche Prüfung ist weder eine Liefergarantie noch eine bestätigte Bestellung.

## Lieferteam und Benachrichtigungen einrichten

cordivo verarbeitet Lieferaufträge über Serviceteams, verschickt aber keine Dienstleistermails. **Mail an**, **Erinnerung** und Vorlagen sind gespeicherte Vorgaben, kein aktiver Versandweg. Stimmen Sie neue Bestellungen, Änderungen und Absagen direkt mit dem Dienstleister ab.

Beim Dienstleister wählen Sie **Team für Lieferungen** und **Speichern**. **Kein Team** bedeutet kein Standardteam; eine passende Regel unter **Lieferungen zuteilen** kann trotzdem ein Team bestimmen oder die Teamausführung für einen Ort ausschliessen. Ohne wirksames Team entsteht kein Lieferauftrag; die eingerichtete Dienstleistermail bleibt davon unabhängig.

Erscheint **Auch bestehende Lieferungen übernehmen?**, prüfen Sie die genannte Anzahl und entscheiden Sie bewusst, ob Sie für schon bestellte kommende Lieferungen Aufträge erstellen. Stimmen Sie die Übernahme mit dem Team ab. Die Wahl eines Teams fügt keine Mitglieder hinzu und weist die Arbeit nicht persönlich zu. Ein tatsächlicher Teamwechsel kann Vorbereitungsmarkierungen offener Mengen zurücksetzen; gleichen Sie bereits vorbereitete Ware ab, statt nochmals zu produzieren.

**Mail an** wählt die Empfängergruppe, **Erinnerung** den Vorlauf für die Dienstleisterbenachrichtigung. Zusätzlich sind passende Mailvorlagen erforderlich. Die Vorgabe **Dienstleister bei provisorischen Buchungen informieren** liegt unter **System → Allgemein → Catering & Bestellungen**. Sie ist keine Freigabe zur Vorbereitung erwarteter Mengen. Siehe [Bestellstand und Mails]({{< relref "3VROOMS-Module/PlaceMe/_index.md#dienstleister-über-den-bestellstand-informieren" >}}) und [Lieferungen vorbereiten und übergeben]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#cateringlieferungen-vorbereiten-und-übergeben" >}}).

## Abräumen einrichten

1. Öffnen Sie das Einzelangebot und schalten Sie unter **Allgemein** **Muss abgeräumt werden** ein. Wählen Sie **Speichern**. Kennzeichnen Sie nur die Positionen, die das Team tatsächlich abräumen soll, bei einem Paket dessen betreffende Bestandteile.
2. Öffnen Sie beim Dienstleister **Allgemein**, wählen Sie **Team für Lieferungen** und unter **Abräumen** eine der folgenden Vorgaben. Wählen Sie **Speichern**.
3. Prüfen Sie ortsabhängige Ausnahmen unter [**Regeln → Aufträge → Lieferungen zuteilen**]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Auftraege/_index.md#lieferungen-zuteilen" >}}). Ohne wirksames Lieferteam entsteht kein Abräumauftrag.
4. Stimmen Sie den Ablauf mit dem Team ab und prüfen Sie nach einer bestätigten Übergabe den Auftrag [**Abräumen**]({{< relref "3VROOMS-Module/PlaceMe/Aufgaben/Auftraege/_index.md#nach-einer-lieferung-abräumen" >}}). Das blosse Ändern der Einstellungen erzeugt keine Abräumaufträge für bereits übergebene Lieferungen.

| Vorgabe **Abräumen** | Geplante Arbeit |
| --- | --- |
| **Nach der Buchung** | Ab dem Abholzeitpunkt der betroffenen Bestellpositionen, ersatzweise dem Buchungsende, mit einem Zeitfenster von einer Stunde. Bei Bestellungen ohne Raumbuchung gilt stattdessen **Am selben Tag** ab Lieferzeit. |
| **Am selben Tag** | Ab Buchungsende beziehungsweise bei Bestellungen ohne Raumbuchung ab Lieferzeit bis zum Ende des örtlichen Kalendertags, nicht bis Betriebsschluss. |
| **Am nächsten Arbeitstag** | Am nächsten Arbeitstag gemäss örtlichen Öffnungszeiten und Feiertagen. Ohne Öffnungszeitenregel gilt grundsätzlich Montag bis Freitag ab 08:00 Uhr. Das Fenster reicht bis zum Tagesende. |
| **Nicht** | Kein Abräumauftrag für diese Lieferung. Das Kennzeichen am Angebot allein genügt nicht. |

Eine verspätete Übergabe plant Abräumen nicht vor der tatsächlichen Übergabe; bei **Am nächsten Arbeitstag** zählt dann der nächste Arbeitstag nach diesem Zeitpunkt. Die Zeiten planen die Ausführung und bestätigen keine erledigte Arbeit. Bereits bestehende Abräumaufträge werden durch das blosse Ändern dieser Vorgaben nicht pauschal neu geplant.

## Löschen oder Angebot beenden

Bereits bestellte Angebote und Dienstleister lassen sich nicht löschen. Begrenzen Sie stattdessen die Gültigkeit des Angebots und prüfen Sie die Folgen für kommende Bestellungen. Eine Kategorienlöschung betrifft den ganzen Unterbaum und dessen Regeln; solange dort Angebote liegen, ist sie gesperrt. Entfernen Sie Zuordnungen nicht nur, um eine Löschung zu erzwingen.
