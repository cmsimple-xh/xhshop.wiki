#### Auf dieser Seite:
* [Im Wiki suchen](#im-wiki-suchen)
* [Online-Shopping ist gefährlich](#online-shopping-ist-gef%C3%A4hrlich)
* [Datenschutz](#datenschutz-cookies--co)
* [Wartungsmodus](#wartungsmodus)
* [hi_Fancybox](#hi_fancybox--gr%C3%B6%C3%9Fere-bilder-bei-klick)
* [Fehler beim Mail-Versand aufspüren](#fehler-beim-mail-versand-aufsp%C3%BCren)
* [Nachlässe, Rabatte &hellip; und Mindestbestellwert](#nachl%C3%A4sse-rabatte--und-mindestbestellwert)
* [Erforderliche Felder markieren](#erforderliche-felder-markieren)
* [E-Mail-Anhänge](#e-mail-anh%C3%A4nge)
    * [RTF-Datei für eigene Zwecke anpassen](#rtf-datei-f%C3%BCr-eigene-zwecke-anpassen)
    * [CSV-Datei für eigene Zwecke anpassen](#csv-datei-f%C3%BCr-eigene-zwecke-anpassen)
    * [Die EML-Datei](#die-eml-datei)

***
## Im Wiki suchen
Am oberen Bildschirmrand befindet sich ein Such-Eingabefeld. Gib dort deinen Suchbegriff ein und drücke `Enter`. Auf der Treffer-Seite wählst du oben `Wikis` &ndash; voilà, die Fundstellen im Wiki werden angezeigt.

[top](#)

## Online-Shopping ist gefährlich
Das ist natürlich Quatsch. Diese provokative Überschrift soll dich aber daran erinnern, dass das Betreiben eines Online-Shops allgemein strengen Regeln unterliegt. In der Europäischen Union und speziell in Deutschland, gibt es eine Unzahl an Regularien, die vor allem dem Käuferschutz, dem Datenschutz &ndash; aber auch dem Schutz des Verkäufers dienen. Es ist bestimmt eine gute Idee, wenn du dich **vor Eröffnung** deines Shops auf den neuesten Stand diesbezüglich bringst. Außerdem solltest du dich ständig über eventuelle neue Regelungen informieren. Bei der Ausarbeitung deiner Allgemeinen Geschäftsbedingungen wäre eine professionelle Rechtsberatung bestimmt kein Fehler.

[top](#)

## Datenschutz, Cookies & Co
Vielleicht ist es für die Ausarbeitung deiner Datenschutzerklärung wichtig: Alle während eines Bestellvorgangs erfassten Daten werden in einem Session-Cookie gespeichert. Beim Kauf-Abschluss werden diese Daten gelöscht. Beim Schließen des Browsers (oder beim Löschen der History) erlischt das Session-Cookie komplett. Die Daten existieren allerdings weiterhin in den erzeugten E-Mails. Außerdem wird die erfasste E-Mail-Adresse des Bestellers in das CMS-Logfile geschrieben. Das sind die technischen Hintergründe. Wie du mit den Daten in den Mails und im Logfile umgehst, ist deine Sache. Das solltest du vielleicht in deiner Datenschutzerklärung bzw. deinen AGB offenlegen.

[top](#)

## Wartungsmodus
Bitte bedenke, dass in deinem Shop jederzeit Bestellungen ausgeführt werden könnten &ndash; sofern er online ist. Falls du vorhast irgendwelche schwerwiegenden Einstellungen zu verändern, solltest du **vorher den Shop in den Wartungsmodus versetzen** und damit Bestellungen zeitweise verhindern. Außerdem werden dadurch alle gerade aktiven Warenkörbe ungültig gemacht. Das verhindert Überschneidungen mit deinen Änderungen. Wenn du lediglich einen Tippfehler korrigieren oder nur einen neuen Artikel anlegen willst, ist das nicht nötig.

[top](#)

## hi_fancybox &ndash; Größere Bilder bei Klick
Wenn du bei einem Artikel [`Vorschaubild`](https://github.com/cmsimple-xh/xhshop/wiki/Artikel-bearbeiten#artikel-bearbeiten) und [`Bild`](https://github.com/cmsimple-xh/xhshop/wiki/Artikel-bearbeiten#artikel-bearbeiten) festgelegt hast, wird auf den Detailseiten zunächst die Vorschau-Version angezeigt. Bei Klick darauf zeigt der Browser die größere Version an. Man muss dann den zurück-Button des Browsers bemühen, um zum Shop zurückzukehren.

**Das geht besser:** Installiere dir das Plugin [hi_fancybox](http://cmsimple.holgerirmler.de/?Plugins:FancyBox_f%26uuml%3Br_CMSimple:Download). Behalte die dort standardmäßig festgelegten Klassen `zoom`, `zoom_g` und `zoom_i` bei. **XH-Shop** ist darauf vorbereitet und wird ab sofort die Groß-Ansichten der Bilder auf den Detailseiten schön animiert in der Fancybox darstellen. Außerdem werden die AGB in Schritt 2 einer Bestellung sowie die Versandkostenseite bei den Links: `zzgl. Versandkosten` ebenfalls in einer Fancybox angezeigt.

[top](#)

## Fehler beim Mail-Versand aufspüren
Mitunter (hoffentlich selten) kann es vorkommen, dass der Mailversand nach einer Bestellung nicht funktioniert. Das könnte zum Beispiel passieren, wenn du vergessen hast in der [Shop-Konfiguration](https://github.com/cmsimple-xh/xhshop/wiki/Konfiguration#abschnitt-contact) deine E-Mail-Adresse (`Order email`) einzutragen und du den Plugin-Systemcheck ignoriert hast. Es gibt aber auch noch andere Ursachen.<br>
**Der Tipp dazu lautet:** Schaue von Zeit zu Zeit in das CMSimple_XH-Logfile um solche Fehler aufzuspüren. Das Logfile findest du unter `Adminmenü ⇒ Einstellungen ⇒ Log-Datei`. Die betreffenden Einträge erkennst du an den Textbestandteilen `xhshop` und `mail`.

[top](#)

## Nachlässe, Rabatte &hellip; und Mindestbestellwert
Du solltest peinlich genau darauf achten, dass die Rechnungssumme **niemals negativ oder 0 (Null)** werden kann.
Das wäre sehr ungünstig, denn **du** müsstest bezahlen.

Das heißt: Setze deinen Mindestbestellwert unbedingt höher an, als die Summe aller gewährten Nachlässe. Oder: Sorge dafür, dass der billigste Artikel immer noch teurer ist als alle möglichen Nachlässe zusammen. (Beachte in diesem Zusammenhang auch [`Artikel bearbeiten/ Einzelpreis`](https://github.com/cmsimple-xh/xhshop/wiki/Artikel-bearbeiten#artikel-bearbeiten)).

[top](#)

## Erforderliche Felder markieren
Bei der Erfassung der Kunden-Daten (Schritt 2 einer Bestellung) sind die meisten Felder Pflichtfelder. Diese sind nicht besonders gekennzeichnet, weil der Browser das Formular bei Ungültigkeit nicht abschickt (bzw. nicht abschicken sollte). Die Erklärungstexte (Labels) zu diesen erforderlichen Feldern haben alle eine CSS-Klasse: `xhsRequired`, sodass es einfach ist eine optische Hervorhebung zu erreichen (ab Version 1.0rc1). Im Plugin-Stylesheet ist diese Klasse schon angelegt &ndash; ohne Eintrag `label.xhsFormLabel.xhsRequired {}`. Du könntest dort also Farben oder was auch immer angeben. Möchtest du evtl. das klassische Sternchen `*` vor den Labels haben, dann müsstest du hinzufügen:
```css
label.xhsFormLabel.xhsRequired::before {
    content: "* ";
}
```

[top](#)

## E-Mail-Anhänge
Nach jeder Bestellung erhältst du eine E-Mail von deinem Shop, die alle für den Versand erforderlichen Daten enthält. Du hast die Möglichkeit, zusammen mit dieser Mail verschiedene Anhänge zu verschicken, die du eventuell für eine Weiterverarbeitung mit anderen Programmen benötigst. Zurzeit werden 3 Dateiformate unterstützt: `RTF` (_Rich Text Format_), `CSV` (_Comma-separated values_ oder _Character-separated values_) und `EML` (_email_).

Welche Daten in den Dateien enthalten sein sollen und wie sie gestaltet sind, kannst du völlig frei nach deinen Bedürfnissen anpassen. Dazu gibt es jeweils eine Vorlagendatei im Verzeichnis `plugins/xhshop/templates/frontend/confirmation_email/`. Die Dateinamen enthalten zur besseren Unterscheidung jeweils ein `.tpl`. Die mitgelieferten Beispieldateien (die wirklich nur zu Demonstrationszwecken geeignet sind) heißen also: `bill.tpl.rtf`, `bill.tpl.csv` und  `bill.tpl.eml`. Es ist durchaus möglich noch weitere Dateien anzulegen. Wichtig ist dabei nur, dass es eine Vorlagendatei (in einem der drei Formate) im genannten Ordner gibt &ndash; zum Beispiel: `daten.tpl.csv` &ndash; und der entsprechende Eintrag unter [Sprache: Email bills](https://github.com/cmsimple-xh/xhshop/wiki/Sprache#abschnitt-config) vorgenommen wird. Der Beispiel-Eintrag hieße dann dort: `daten.csv`. Im Folgenden werden die Möglichkeiten der einzelnen Datei-Formate näher beschrieben.

[top](#)

### RTF-Datei für eigene Zwecke anpassen
Die RTF-Datei ist in erster Linie dazu gedacht, eine Art Rechnung oder Lieferschein zu erhalten, die du an den Kunden versenden kannst oder für deine eigene Buchhaltung ablegst.

Die Rechnungsgestaltung ist in der Datei `bill.tpl.rtf` (Rich Text Format) festgelegt, die im Ordner `xhshop/templates/frontend/confirmation_email/` liegt. Du kannst `bill.tpl.rtf` beliebig umgestalten &ndash; Texte, Grafik oder Tabellen hinzufügen, formatieren, ändern oder löschen. Es ist sinnvoll, zu Beginn eine Sicherungskopie von `bill.tpl.rtf` anzulegen. Das Ergebnis deiner  Änderungen in `bill.tpl.rtf` siehst du nach einem Testkauf in der angehängten `bill.rtf`.

XH-Shop ersetzt bei der Rechnungsgenerierung nur die in %-Zeichen eingebetteten Platzhalter durch den richtigen Inhalt. Die `%Platzhalter%` werden also mit Inhalt gefüllt. Du kannst sie natürlich auch an andere Textstellen oder in eine selbst gestaltete Tabelle verschieben oder kopieren, oder je nach Bedarf auch löschen. 

In die Tabellenzeile mit den Platzhaltern `%pa%	| %pname% (%pvat%) | %pprice% | %psum%` werden vom Shop die bestellten Artikel eingetragen. Für jeden Artikel wird eine neue Zeile hinzugefügt.

Du kannst die `bill.rtf` auch verwenden, um die Bestelldaten in eine eigene Kunden- oder Rechnungsverwaltung (z.B. Excel) zu importieren. Wenn die Daten in einer Tabelle stehen, kannst du die Tabellenfelder markieren und in deine Datenbank ziehen. Bei Bedarf kannst du in `billtemplate.rtf` eine eigene Tabelle entwerfen, die alle von dir benötigten Daten enthält, indem du die `%Platzhalter%` in das passende Feld kopierst. Dabei die Schreibweise und Prozentzeichen nicht verändern!

Die verfügbaren Platzhalter findest du in der Datei `xhshop/classes/FrontEndController.php` ab folgender Zeile:
```php
$replacements = array( ...
```

[top](#)

### CSV-Datei für eigene Zwecke anpassen
**CSV** (_Comma-separated values_ oder _Character-separated values_) Dieser Mail-Anhang ist vor allem dazu gedacht, Daten in andere Programme zu übernehmen. Enthalten sind so ziemlich alle Daten, die während eines Bestellvorgangs erfasst wurden. Der einfachste Weg ist, den CSV-Mail-Anhang direkt in einer Tabellenkalkulation (Excel, Calc oder Ähnliches) zu öffnen. Von dort können die Zelleninhalte leicht per Copy&Paste in andere Programme übertragen werden. Die meisten Buchhaltungs- oder Warenwirtschaftssysteme haben aber auch einen CSV-Import-Filter, mit dem ein Direktimport noch komfortabler ist. Es ist ein Leichtes, die Vorlage für den Versand dieser Datei zu verändern und an deine speziellen Bedürfnisse/ dein Weiterverarbeitungsprogramm anzupassen.

Die Vorlage für den CSV-Dateianhang heißt `bill.tpl.csv` und befindet sich im Ordner `xhshop/templates/frontend/confirmation_email/`. Es handelt sich um eine Textdatei in einem bestimmten Format mit einer bestimmten Kodierung (utf-8).
Deshalb solltest du zum Bearbeiten unbedingt einen Editor verwenden, der mit verschiedenen Kodierungen umgehen kann (Tipp: notepad++).

Die mit dem Shop ausgelieferte Vorlage hat die Kodierung `utf-8 (with BOM)`. Der Grund dafür ist simpel: Der Mail-Anhang lässt sich dadurch ohne weitere Konvertierung direkt in Excel (ab Version 2010) öffnen.

Es steht dir völlig frei diese Vorlagendatei beliebig zu ändern. Du kannst die Kodierung auch ändern, falls du ein anderes Format für den Import in ein anderes Programm benötigst.

Besonders zu beachten ist die Zeile:<br>
`%pa%;%pname%;%pvat%;%pprice%;%psum%`<br>
Diese Zeile enthält die bestellten Artikel. Sie wird solange wiederholt, bis alle bestellten Artikel aufgelistet sind.

Die verfügbaren Platzhalter findest du in der Datei `xhshop/classes/FrontEndController.php` ab folgender Zeile:
```php
$replacements = array( ...
```

[top](#)

### Die EML-Datei
Diese Datei ist dazu gedacht, eine komplett fertige E-Mail verfügbar zu haben um sie zum Beispiel als Versandbestätigung an den Kunden zu senden. Zur weiteren Verwendung benötigst du ein Mail-Programm, das eml-Dateien öffnen oder importieren kann. Aktuelle Mail-Programme, wie z.B. Thunderbird oder Outlook, sollten dazu in der Lage sein.

Also, nachdem du die bestellten Artikel zum Versand gegeben hast, öffnest du diesen Anhang. Es erscheint in deinem Mailprogramm eine Mail, als ob du sie ganz normal erhalten hättest. Jetzt wählst du im Mail-Programm "Nachricht als neu bearbeiten". In Thunderbird funktioniert das mit `Strg-E`. Damit hast du eine versandfertige E-Mail mit allen erforderlichen Daten, die du abschicken kannst.

Wie auch bei den anderen beschriebenen Formaten, kannst du Inhalt und Gestaltung dieser Mail leicht anpassen. Die Vorlage für den EML-Dateianhang heißt `bill.tpl.eml` und befindet sich im Ordner `xhshop/templates/frontend/confirmation_email/`. Bis auf die erste Zeile handelt es sich um eine einfache html-Datei. Die erste Zeile wird als **Betreff** verwendet. Bearbeiten kannst du diese Vorlagendatei am besten mit einem geeigneten Textediteor. Die Kodierung sollte in utf-8 (ohne BOM) erfolgen.

Die verfügbaren Platzhalter findest du in der Datei `xhshop/classes/FrontEndController.php` ab folgender Zeile:
```php
$replacements = array( ...
```

[top](#)