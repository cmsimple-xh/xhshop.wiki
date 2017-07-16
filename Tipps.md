#### Auf dieser Seite:
* [Im Wiki suchen](#im-wiki-suchen)
* [Nachlässe, Rabatte &hellip; und Mindestbestellwert](#nachl%C3%A4sse-rabatte--und-mindestbestellwert)
* [Rechnungsvorlage für eigene Zwecke anpassen](#rechnungsvorlage-f%C3%BCr-eigene-zwecke-anpassen)

***
## Im Wiki suchen
Am oberen Bildschirmrand befindet sich ein Such-Eingabefeld. Gib dort deinen Suchbegriff ein und drücke `Enter`. Auf der Treffer-Seite wählst du oben `Wikis` &ndash; voilà, die Fundstellen im Wiki werden angezeigt.

## Nachlässe, Rabatte &hellip; und Mindestbestellwert
Du solltest peinlich genau darauf achten, dass die Rechnungssumme **niemals negativ oder 0 (Null)** werden kann.
Das wäre sehr ungünstig, denn **du** müsstest bezahlen.

Das heißt: Setze deinen Mindestbestellwert unbedingt höher an, als die Summe aller gewährten Nachlässe. Oder: Sorge dafür, dass der billigste Artikel immer noch teurer ist als alle möglichen Nachlässe zusammen.

[top](#auf-dieser-seite)

## Rechnungsvorlage für eigene Zwecke anpassen
Nach jeder Bestellung erhältst du eine Bestellbestätigungs-E-Mail, die auch der Kunde erhält. Bei dir ist im Anhang zusätzlich eine Rechnungsvorlage `bill.rtf`. Du kannst diese Datei als Rechnung vervollständigen und an den Kunden versenden oder als Vorlage für eine eigene Rechnung verwenden.

Die Rechnungsgestaltung ist in der Datei `billtemplate.rtf` (Rich Text Format) festgelegt, die im Ordner `xhshop/templates/frontend/confirmation_email/` liegt. Du kannst `billtemplate.rtf` beliebig umgestalten &ndash; Texte, Grafik oder Tabellen hinzufügen, formatieren, ändern oder löschen. Es ist sinnvoll, zu Beginn eine Sicherungskopie von `billtemplate.rtf` anzulegen. Das Ergebnis deiner  Änderungen in `billtemplate.rtf` siehst du nach einem Testkauf in der angehängten `bill.rtf`.

XH-Shop ersetzt bei der Rechnungsgenerierung nur die in %-Zeichen eingebetteten Platzhalter durch den richtigen Inhalt. Die `%Platzhalter%` werden also mit Inhalt gefüllt. Du kannst sie natürlich auch an andere Textstellen oder in eine selbst gestaltete Tabelle verschieben oder kopieren, oder je nach Bedarf auch löschen. 

In die Tabellenzeile mit den Platzhaltern
`%pa%	%pname% (%pvat%)	%pprice%	%psum%`
werden vom Shop die gekauften Artikel eingetragen. Für jeden Artikel wird eine neue Zeile hinzugefügt.

Du kannst die `bill.rtf` auch verwenden, um die Bestelldaten in eine eigene Kunden- oder Rechnungsverwaltung (z.B. Exel) zu importieren. Wenn die Daten in einer Tabelle stehen, kannst du die Tabellenfelder markieren und in deine Datenbank ziehen. Bei Bedarf kannst du in `billtemplate.rtf` eine eigene Tabelle entwerfen, die alle von dir benötigten Daten enthält, indem du die `%Platzhalter%` in das passende Feld kopierst. Dabei die Schreibweise und Prozentzeichen nicht verändern.

[top](#auf-dieser-seite)
