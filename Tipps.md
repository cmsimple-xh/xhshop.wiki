#### Auf dieser Seite:
* [Nachlässe, Rabatte &hellip; und Mindestbestellwert](#nachl%C3%A4sse-rabatte--und-mindestbestellwert)
* [template.rtf für eigene Zwecke anpassen](#templatertf-f%C3%BCr-eigene-zwecke-anpassen)

***
## Nachlässe, Rabatte &hellip; und Mindestbestellwert
Du solltest peinlich genau darauf achten, dass die Rechnungssumme **niemals negativ oder 0 (Null)** werden kann.
Das wäre sehr ungünstig, denn **du** müsstest bezahlen.

Das heißt: Setze deinen Mindestbestellwert unbedingt höher an, als die Summe aller gewährten Nachlässe. Oder: Sorge dafür, dass der billigste Artikel immer noch teurer ist als alle möglichen Nachlässe zusammen.

[top](#auf-dieser-seite)

## template.rtf für eigene Zwecke anpassen
Die Bestellbestätigungs-E-Mail, die der Shopbetreiber erhält, enthält im Anhang eine Rechnungsvorlage `bill.rtf`. Im günstigsten Fall kannst du diese Datei sogar als Rechnung versenden.

Die Rechnungsgestaltung ist in der Datei `template.rtf` (Rich Text Format) festgelegt, die im Ordner `xhshop/bills/` liegt. Du kannst `template.rtf` beliebig umgestalten &ndash; Texte, Grafik oder Tabellen hinzufügen, formatieren, ändern oder löschen. Es ist sinnvoll, zu Beginn eine Sicherungskopie von `template.rtf` anzulegen. Das Ergebnis deiner  Änderungen in `template.rtf` siehst du nach einem Testkauf in der `bill.rtf`.

XH-Shop ersetzt bei der Rechnungsgenerierung nur die in %-Zeichen eingebetteten Platzhalter durch den richtigen Inhalt. Die `%Platzhalter%` werden also mit Inhalt gefüllt. Du kannst sie natürlich auch an andere Textstellen oder in eine selbst gestaltete Tabelle verschieben oder kopieren, oder je nach Bedarf auch löschen. Eine Tabelle (oder mehrere) bietet sich an, wenn du die Daten aus der `bill.rtf` in eine eigene Kunden- oder Rechnungsverwaltung (z.B. Exel) importieren willst. Du brauchst dann nur die Tabellenfelder zu markieren und ziehst sie in deine Datenbank.

[top](#auf-dieser-seite)
