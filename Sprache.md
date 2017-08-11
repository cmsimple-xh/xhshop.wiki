## Die Sprach-Datei

`Adminmenü ⇒ Plugins ⇒ xhshop ⇒ Sprache`

Sämtliche Texte, die durch das Plugin im Frontend, im Backend oder in den Mails ausgegeben werden, sind hier zu finden und können – abhängig von der gerade verwendeten Sprache – geändert werden. Das erklärt sich eigentlich alles von selbst. Der erste Abschitt `CONFIG` ist allerdings so wichtig für deinen Shop, dass wir die einzelnen Punkte hier mal zusammen durchgehen werden.

### Abschnitt: CONFIG
Zur Erinnerung: Es könnte ja sein, dass du deinen Shop in zwei oder mehr Sprachen anbieten willst. Es wird also nötig, bestimmte Einstellungen, die du eigentlich unter `Konfiguration` erwartest hier in der Sprachdatei festzulegen &ndash; also _sprachabhängige Einstellungen_.

- `Shop page` &ndash; Das ist die Startseite deines Shops. Voreinstellung: `?Shop`
    - Beispiele: französisch `?Boutique`, russisch `?Магазин` &hellip;
- `Gtc page` &ndash; (GTC = _General Terms & Conditions_) Link zur AGB-Seite. Voreinstellung: `?Shop/AGB`
- `Shipping costs page` &ndash; Link zur Seite Versandkosten. Voreinstellung: `?Shop/Versandkosten`
- `Decimal separator` &ndash; Das Zeichen, mit dem Dezimalstellen abgetrennt werden. Das wird in verschiedenen Ländern sehr unterschiedlich gehandhabt. Voreinstellung: `,` (Komma).
- `Thousands separator` &ndash; Das Zeichen, mit dem Tausenderstellen markiert werden. Voreinstellung: `.` (Punkt)
    - Beispiele: Deutschland 1.234.567,00 | USA 1,234,567.00 | Schweiz 1'234'567.00
- `Shipping unit` &ndash; Voreinstellung `kg`. Die Versandeinheit deiner Shop-Artikel. Wenn du also Artikel als Stück verkaufst, dann trägst du hier in Deutsch `Stück` ein &ndash; entsprechend in Englisch `Piece`. Soweit klar. Ein Stück ist ein Stück ist ein Piece. Das Gleiche bei _Flaschen_: engl. _Bottle_, franz. _Bouteille_ usw.<br>
Es gibt aber einen kleinen Stolperstein: Angenommen, du verwendest für Deutsch und andere europäische Sprachen die Einheit `kg`. Willst du nun zum Beispiel auf dem amerikanischen Markt aktiv werden, kommst du vielleicht auf die Idee: Aha, die Amis rechnen doch immer mit Pfund und solchen Sachen. Da nehme ich als Einheit `lb` oder `pd`. Das solltest du nicht tun. Ein Kilogramm ist immer und überall 1000g &ndash; aber nicht gleich ein Pfund (lb)! Also: Entweder in allen Sprachen Kilogramm **oder** Pfund. Spätestens bei den Versandkosten käme es sonst zu Differenzen `kg ≠ lb`.
- `Shipping countries` &ndash; Eine Liste mit den Ländern, in die du liefern möchtest.<br>
Beispiel:
    ````
    DE=Deutschland
    AT=Österreich
    CH=Schweiz
    FR=Frankreich
    ````
  Dem Land wird jeweils ein Landeskürzel und ein Gleichheitszeichen vorangestellt.<br>
  Die Ländernamen (ohne Kürzel) werden im Schritt 2 einer Bestellung, bei der Adress-Erfassung, in einer Auswahlliste 
  angeboten.<br>
  Die Länderkürzel kannst du frei wählen. Sie werden für dich wichtig, wenn du die [Versandkosten]
  (https://github.com/cmsimple-xh/xhshop/wiki/Konfiguration#abschnitt-shipping) und deren Staffelung festlegen willst.
- `Bill dateformat` &ndash; Das Datums-Format, wie es auf der Rechnung in `bill.rtf` erscheinen soll (siehe dazu auch [Bill format](https://github.com/cmsimple-xh/xhshop/wiki/Konfiguration#abschnitt-shop)). Wähle hier ein Format, wie es in dem jeweiligen Land/ der Sprache üblich ist. Voreinstellung: `d.m.Y` (Hilfe zu [Datumsformaten](http://php.net/manual/de/function.date.php#refsect1-function.date-parameters)).
- `Email bills` &ndash; Voreinstellung `bill.csv;bill.rtf;bill.eml`. Eine durch Semikolon `;` getrennte Liste mit Dateinamen, die an die E-Mail an den Shop-Betreiber angehängt werden können. Die Dateien müssen im Ordner `xhshop/templates/frontend/confirmation_email/` vorhanden sein.

Nach jeder Bestellung erhältst du eine E-Mail von deinem Shop, die alle für den Versand erforderlichen Daten enthält. Du hast die Möglichkeit, zusammen mit dieser Mail verschiedene Anhänge zu verschicken, die du eventuell für eine Weiterverarbeitung mit anderen Programmen benötigst. Die mit dem Shop ausgelieferten Dateien sind _nur zur Demonstration_ gedacht, damit du eine grobe Vorstellung davon bekommst, was möglich ist. Das Feld kann auch leer sein, falls du diese Funktion nicht benötigst. Eine ausführliche Beschreibung _Was? Wie? Wo?_ findest du unter [Tipps](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#e-mail-anh%C3%A4nge).
- `Email attachment` &ndash; Mit dieser Funktion kannst du zusätzliche Informationen als Anhang zusammen mit der Bestätigungsmail an deine Kunden versenden. Das könnte zum Beispiel ein PDF mit deinen AGB oder auch andere Informationen sein. Trage hier einfach nur den Namen der Datei ein (ohne Pfadangabe). Die zu verschickende Datei muss im Ordner `xhshop/templates/frontend/confirmation_email/` vorhanden sein. Es können hier also sprachabhängige Dateien angehängt werden. Voreinstellung `leer` (kein Eintrag).

[top](#)