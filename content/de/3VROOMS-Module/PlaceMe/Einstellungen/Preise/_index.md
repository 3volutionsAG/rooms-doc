---
title: "Preise in cordivo festlegen und prüfen"
linkTitle: "Preise"
weight: 8
description: 'Tarife, Rabatte und Annullierungsbedingungen als Regeln pflegen und an einer Beispielbuchung prüfen'
---

Preisregeln bestimmen die Kosten für Ressourcen, zusätzliche Ressourcen, Bestuhlung, Catering und Services sowie Lieferpauschalen. Pro Position gilt jeweils die **erste passende aktive Regel** für Tarif, Rabatt und Annullierung. Die drei Regelarten haben getrennte Reihenfolgen. Dieselben Preisregeln gelten auch für Buchungen in der klassischen ROOMS-Oberfläche.

## Voraussetzung

- Zum Öffnen von **Einstellungen** benötigen Sie **Darf Sektion 'Einstellungen' nutzen** (105).
- Zum Lesen, Prüfen und Ändern der Preisregeln benötigen Sie zusätzlich **Darf Konfiguration System verwalten** (26). Ein Recht zum Verwalten einer Ressource oder Organisation allein zeigt deren Preisregeln nicht an.
- Zum Anzeigen der Kosten beim Buchen benötigen Sie **Darf Kosten sehen** (154). Dieses Recht erlaubt nicht das Verwalten der Preisregeln. Bei gespeicherten Buchungen benötigen Sie auch Zugriff auf die vollständigen Buchungsdetails.

## Wo finde ich die Preise?

Öffnen Sie **Einstellungen → Regeln → Preise**, auf dem Telefon zuerst **Mehr → Einstellungen**. Wählen Sie **Tarife**, **Rabatte** oder **Annullierung**. Mit **Regeln suchen** und der Positionsauswahl grenzen Sie die Anzeige ein. Zum Ändern der Reihenfolge verwenden Sie die vollständige Liste; **Zum Sortieren alle Regeln zeigen** hebt die Filter auf.

Auf den Seiten einer **Ressource**, **Bestuhlung**, **Organisation** oder eines **Artikels** führen die angezeigten Preisregeln zum selben Editor. **Preisregel hinzufügen** beginnt dort mit einem auf den betreffenden Eintrag eingeschränkten, ausgeschalteten Entwurf. Das ist keine separate Preiskopie. Änderungen gelten überall, wo diese Regel passt. Der Rückweg nennt die Ressource, Organisation oder den Artikel.

## Welche Regel gilt?

| Bereich | Wirkung |
| --- | --- |
| **Tarife** | Bestimmt den Preis der Position, zum Beispiel pro Stunde, pauschal oder pro Person. Eine besondere Organisationsregel muss vor einer allgemeinen Regel stehen, wenn sie Vorrang haben soll. |
| **Rabatte** | Zieht den Prozentsatz der ersten passenden Rabattregel ab. Mehrere passende Rabatte werden nicht addiert. Fristen beziehen sich beim Raum auf den Beginn, bei Services auf die Lieferung. |
| **Annullierung** | Bestimmt je Position, ab wann welcher Betrag beim Annullieren anfällt. Möglich sind **Anteil am Preis**, **Fester Betrag** und **Nichts**. Ein prozentualer Betrag bezieht sich auf den vereinbarten Preis **nach Rabatt**. Ohne passende Regel fallen keine Annullierungskosten an. |

Bedingungen können beispielsweise Organisationen, interne oder externe Personen, Ressourcen und Standorte, Zeiten oder aktive eigene Buchungsfelder einschränken. Innerhalb einer Bedingungsgruppe müssen alle Bedingungen passen; alternative Gruppen sind mit **oder** verbunden.

Ein unbeantwortetes Ja/Nein-Feld ist nicht gleich **Nein**. Verwenden Sie für eine ausdrückliche Ausnahme wie einen kostenlosen internen Anlass beispielsweise **ist Ja** und ordnen Sie die Ausnahme vor der allgemeinen Regel ein. Prüfen Sie auch den Fall ohne Antwort.

### Kostenlos und fehlender Preis sind verschieden

- Gibt es für eine Ressource beziehungsweise zusätzliche Ressource in ihrem örtlichen Geltungsbereich **keinen aktiven Tarif**, wird sie ohne Kosten berechnet.
- Gibt es einen solchen Tarif, passt aber keiner zur Organisation, Zeit oder den übrigen Bedingungen der Buchung, **fehlt der Preis**. Die Buchung kann so nicht abgeschlossen werden. Eine Lücke ist keine kostenlose Zeit.
- Soll eine Ausnahme ausdrücklich kostenlos sein, verwenden Sie einen passenden Tarif **Kostenlos** vor der allgemeinen Regel.
- Für eine Bestuhlung ohne passende Regel fällt kein Zuschlag an. Für Catering und Services gilt ohne passende Tarifregel der **Grundpreis am Artikel**; ein fehlender Grundpreis ist kein Nullpreis.
- Eine fehlende oder widersprüchliche Währung beziehungsweise Mehrwertsteuerzuordnung kann die Berechnung ebenfalls verhindern.

{{% alert title="Ausschalten kann Buchungen kostenlos machen" color="warning" %}}
Prüfen Sie vor dem Ausschalten oder Löschen eines Tarifs die Folgen. Entfällt der letzte aktive Tarif einer Ressource, bleibt sie grundsätzlich buchbar, aber ohne berechneten Ressourcenpreis. Schränken Sie dagegen einen verbleibenden Tarif ein, können Buchungen ohne passenden Preis gesperrt sein. Eine Änderungswarnung ersetzt nicht die Preisprüfung Ihrer typischen Buchungen und Grenzfälle.
{{% /alert %}}

## Eine Preisregel erfassen oder ändern

Vollständige Regeländerungen speichern **automatisch**, unabhängig von **Speichern** auf einer dahinterliegenden Ressourcen-, Organisations- oder Artikelseite. Das Verwerfen des Seitenentwurfs macht bereits gespeicherte Regeln nicht rückgängig.

1. Öffnen Sie den passenden Preisbereich und wählen Sie **Regel hinzufügen** beziehungsweise am Stammdateneintrag **Preisregel hinzufügen**. Der Entwurf beginnt **ausgeschaltet**.
2. Geben Sie einen aussagekräftigen Namen ein. Klicken Sie im Satz auf die hervorgehobenen Wörter und wählen Sie Position, Geltungsbereich und Betrag beziehungsweise Berechnung. Ergänzen Sie Bedingungen nur, wenn sie benötigt werden. Eingabefenster mit **Übernehmen** bestätigen Sie zuerst; **Abbrechen** verwirft nur diese Worteingabe.
3. Prüfen Sie die Berechnung und Einschränkungen. Bei Tarifen können Sie eine Mehrwertsteuerzuordnung und, wo angeboten, Mindest- und Höchstbeträge ergänzen. Warten Sie auf **Gespeichert**. Eine unvollständige Regel lässt sich nicht einschalten.
4. Zeigen Sie zum Sortieren alle Regeln und setzen Sie besondere Fälle vor allgemeinere. Prüfen Sie Hinweise zu verdeckten Regeln oder Preissprüngen. **Vorrangige Regel zeigen** führt zur Regel, die eine andere verdeckt.
5. Schalten Sie die fertige Regel bewusst ein. Lesen Sie allfällige Folgen und bestätigen Sie nur die gewünschte Änderung. Bei fehlgeschlagener Folgenprüfung sind die Auswirkungen unbekannt; brechen Sie im Zweifel ab. Warten Sie erneut auf **Gespeichert** und prüfen Sie die betroffenen Beispiele mit **Preis prüfen**.

Auch Änderungen an aktiven Regeln, ihrer Reihenfolge und ihrem Geltungsbereich können sofort wirksam werden. Ein Bestätigungsdialog erscheint bei erkannten Folgen, nicht bei jeder Änderung. Regeln löschen Sie über deren Menü und die anschliessende Bestätigung. Prüfen Sie nach einer Ablehnung oder gleichzeitigen Änderung zuerst den neu geladenen Stand, statt eine fremde Änderung ungeprüft zu überschreiben.

Warten Sie vor Neuladen, Schliessen oder Verlassen auf den Speicherabschluss. Eine Browserwarnung ist keine Speicherung. Das Verwerfen noch offener Eingaben nimmt bereits gespeicherte Änderungen nicht zurück.

### Die passende Tarifberechnung wählen

Die Auswahl hängt von der Position ab:

| Position | Angebotene Berechnungen |
| --- | --- |
| Ressource oder zusätzliche Ressource | **Pro Stunde, minutengenau**, **Pro angefangene Stunde**, **Pauschal**, **Nach Dauerstufe**, **Zeitblöcke kombinieren**, **Nach Zeitfenster**, **Pro Person**, **Kostenlos** |
| Bestuhlung | **Pro Buchung**, **Pro Person**, **Pro Stunde, minutengenau**, **Kostenlos** |
| Catering und Services | **Pro Stück**, **Pauschal**, **Pro Person**, **Kostenlos** |
| Lieferpauschale | **Pro Bestellung**, **Kostenlos** |

Bei Dauerstufen, Zeitblöcken und Zeitfenstern erfassen Sie die angebotenen Zeilen mit ihren Grenzen und Beträgen. Prüfen Sie insbesondere angebrochene Einheiten, Übergänge zwischen Stufen, Mitternacht und kürzere gegenüber längeren Buchungen. Eine fehlende Abdeckung wird nicht als kostenlose Restzeit behandelt.

Bestuhlung ist eine eigene Position **zusätzlich zum Raumpreis**. Eine Regel kann eine benannte Bestuhlung, den Standard des jeweiligen Raums oder eine Abweichung davon betreffen. Ohne bekannten Standard nimmt cordivo keine Abweichung an.

### Einen Tarifwechsel vorbereiten

**Tarifwechsel** am Tarif erstellt einen ausgeschalteten Nachfolger vor dem bisherigen Tarif. Prüfen Sie Datum, Betrag, Reihenfolge und ob für die Gültigkeit **Der Beginn des Termins** oder **Das Erstellen der Buchung** zählt. Bis Sie den Nachfolger einschalten, gilt der bisherige Tarif. Das Einschalten verändert bestehende Preisvereinbarungen nicht pauschal.

## Einen Preis prüfen, ohne zu buchen

Die Preisprüfung verwendet **gespeicherte Angaben und aktive Regeln**. Sie erstellt keine Buchung und speichert keine Preisvereinbarung. Ein ausgeschalteter Entwurf oder ein noch nicht gespeicherter Artikelgrundpreis wird dadurch nicht getestet.

1. Öffnen Sie **Preis prüfen** zentral unter **Preise** oder am berechtigten Stammdateneintrag. Wählen Sie **Buchung** oder **Bestellung ohne Buchung**, soweit angeboten. An einer Ressource ist die Prüfung auf deren Buchung ausgerichtet.
2. Ergänzen Sie Ressource, organisierende Person, Datum, Zeiten, Personenanzahl, Bestuhlung und Bestellungen, soweit für Ihr Beispiel benötigt. Die Prüfung fragt auch eigene Buchungsfelder ab, die aktive Preisregeln verwenden.
3. Prüfen Sie die Positionen und das Total. **Berechnung erklären** zeigt Berechnungsschritte, angewandte Regeln und Gründe, warum andere Regeln nicht passen. Über einen Regellink öffnen Sie die betreffende Regel.
4. Wählen Sie für ein Buchungsbeispiel bei Bedarf **Annullierung prüfen** und setzen Sie **Annulliert am**. Prüfen Sie den Betrag und die Frist. Für eine **Bestellung ohne Buchung** wird keine Annullierungsvereinbarung geprüft.

Fehlt ein Preis, korrigieren Sie die genannte Zeit, Auswahl, Bedingung oder Tarifabdeckung. Bei einem Ladefehler verwenden Sie **Nochmals versuchen**, soweit angeboten. Prüfen Sie mehrere typische Organisationen, Zeiten und Feldantworten. Die Probe ist weder eine Verfügbarkeitszusage noch ein Nachweis des vereinbarten Preises einer bestehenden Buchung.

## Den Artikelgrundpreis pflegen

Unter **Einstellungen → Ressourcen → Catering und Services** öffnen Sie den Dienstleister und suchen das Angebot. Dafür benötigen Sie zusätzlich zum Einstellungszugang **Catering und Services verwalten** (35). Auf der Artikelseite bearbeiten Sie **Grundpreis → Preis in [Währung] pro Stück** und wählen **Speichern**. **Verwerfen** nimmt den offenen Grundpreisentwurf zurück. Bei **Inzwischen von jemand anderem gespeichert** prüfen Sie den gespeicherten Wert vor einer erneuten Speicherung.

Preisregeln und **Preis prüfen** auf dieser Seite benötigen zusätzlich Recht **26**. Sie speichern unabhängig von den Angebotsangaben. Wollen Sie den neuen Grundpreis prüfen, speichern Sie ihn zuerst. Die [Kataloganleitung]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/CateringServices/_index.md" >}}) beschreibt weitere Angaben, Pakete und Verfügbarkeitsregeln.

Eine **Lieferpauschale** zählt je Buchung und Dienstleister einmal. Ein Rabatt auf diese Pauschale senkt nicht den Bestellwert, der für Mindestwertbedingungen des Dienstleisters geprüft wird. Prüfen Sie Pauschale und Artikelpositionen getrennt.

## Was passiert mit bestehenden Buchungen?

Eine Buchung hält die vereinbarten Preise, Rabatte und Annullierungsbedingungen fest. Spätere Änderungen an Regeln oder Grundpreisen berechnen sie nicht pauschal neu. Änderungen an preisrelevanten Angaben wie Ressource, Zeitraum, organisierender Person, Personenanzahl, Bestuhlung oder einem von aktiven Preisregeln verwendeten Buchungsfeld können neue Preise und Bedingungen auslösen. Eine reine Titel- oder Bemerkungsänderung allein setzt den Preis nicht neu fest.

Bei einer erhöhten Bestellmenge behält die bisherige Menge ihre Vereinbarung; die zusätzliche Menge erhält ihren eigenen Preis und Bestellzeitpunkt. Deshalb können auch für denselben Artikel unterschiedliche Annullierungsbedingungen gelten.

Prüfen Sie beim Erstellen, Ändern oder Annullieren die angezeigten Beträge. Ändert sich das Angebot vor dem Speichern, verlangt cordivo mit Kostenleserecht eine erneute Bestätigung. Dabei können auch geänderte Positionen oder Annullierungsbedingungen relevant sein, obwohl das Total gleich bleibt. Ohne Bestätigung wird die betreffende Aktion nicht abgeschlossen. Weitere Hinweise: [Kosten beim Buchen]({{< relref "3VROOMS-Module/PlaceMe/_index.md#pflichtangaben-kosten-und-kostenträger" >}}) und [Serien]({{< relref "3VROOMS-Module/PlaceMe/Serien/_index.md" >}}).
