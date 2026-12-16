---
title: "Tarife"
linkTitle: "Tarife"
weight: 3
description: 'Tarife, Rabatte und Annullierungsbedingungen in cordivo als Preisregeln verwalten'
---

## Preise verwalten

Tarife, Rabatte und Annullierungsbedingungen verwalten Sie in **cordivo → Einstellungen → Regeln → Preise**. Dafür benötigen Sie **Darf Sektion 'Einstellungen' nutzen** (105) und **Darf Konfiguration System verwalten** (26). Die klassische Tarifkategorienverwaltung ist kein Preiseditor.

Die Anleitung [Preise in cordivo festlegen und prüfen]({{< relref "3VROOMS-Module/PlaceMe/Einstellungen/Preise/_index.md" >}}) erklärt:

- die getrennten Listen **Tarife**, **Rabatte** und **Annullierung** und deren Reihenfolge;
- Ressourcen-, Organisations-, Bestuhlungs- und Artikelregeln;
- Stundenpreise, Pauschalen, Personenpreise, Dauerstufen und Zeitfenster;
- automatische Speicherung und bewusstes Einschalten der zunächst ausgeschalteten Regeln;
- **Preis prüfen**, Berechnungserklärung und Annullierungsvorschau.

## Tarifberechnung bei Buchungen

Pro Position gilt die erste passende aktive Tarifregel. Danach wird höchstens eine passende Rabattregel angewendet. Organisationen erhalten besondere Preise durch den Geltungsbereich einer Regel, nicht durch eine der Ressource übergeordnete Tarifkategorie. Die Preisregeln gelten auch in der klassischen Buchungsoberfläche.

Ohne aktiven Tarif im örtlichen Geltungsbereich einer Ressource wird kein Ressourcenpreis berechnet. Existiert dort ein aktiver Tarif, passt aber keiner zur Buchung, fehlt der Preis und der Abschluss ist gesperrt. Eine nicht abgedeckte Zeit gilt nicht als gratis. Für eine ausdrücklich kostenlose Ausnahme verwenden Sie eine passende Regel **Kostenlos**.

Eine bestehende Buchung behält ihre vereinbarten Preise und Annullierungsbedingungen bei späteren Regeländerungen. Änderungen an preisrelevanten Buchungsangaben können dagegen eine neue Berechnung auslösen. Prüfen Sie die Kosten vor dem Speichern; eine reine Titeländerung allein berechnet den Preis nicht neu.

## Annullierungskosten {#stornierungsregeln}

Die vereinbarten Bedingungen bestimmen je Position die Gebühr zum Zeitpunkt der Annullierung. Ein prozentualer Betrag wird auf den Preis **nach Rabatt** angewendet. Ohne passende Annullierungsregel fällt keine Gebühr an. Die erste passende Regel hat Vorrang; es wird nicht automatisch die höchste Gebühr gewählt.

Prüfen Sie vor der Bestätigung den angezeigten Betrag und die Folgen für Bestellungen und Zusatzressourcen. Das Recht **Darf Reservationen mit Kosten editieren** (61) erlaubt, soweit die Aktion dies anbietet, die Auswahl zwischen normalen Annullierungskosten, allen Kosten oder keinen Kosten. Es ersetzt weder das Annullierungsrecht noch **Darf Kosten sehen** (154).
