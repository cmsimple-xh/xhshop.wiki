## Die Sprach-Datei

`Adminmenü ⇒ Plugins ⇒ xhshop ⇒ Sprache`

Sämtliche Texte, die durch das Plugin im Frontend, im Backend oder in den Mails ausgegeben werden, sind hier zu finden und können – abhängig von der gerade verwendeten Sprache – geändert werden. Das erklärt sich eigentlich alles von selbst. Der erste Abschitt `CONFIG` ist allerdings so wichtig für deinen Shop, dass wir die einzelnen Punkte hier mal zusammen durchgehen werden.

### Abschnitt: CONFIG
Zur Erinnerung: Es könnte ja sein, dass du deinen Shop in zwei oder mehr Sprachen anbieten willst. Es wird also nötig, bestimmte Einstellungen, die du eigentlich unter `Konfiguration` erwartest hier in der Sprachdatei festzulegen &ndash; also _sprachabhängige Einstellungen_.

- `Shop page` &ndash; Das ist die Startseite deines Shops. Voreinstellung: `?Shop`<br>
Beispiele: französisch `?Boutique`, russisch `?Магазин` &hellip;
- `Cos page` &ndash; Link zur AGB-Seite. Voreinstellung: `?Shop/AGB`
- `Shippingcosts page` &ndash; Link zur Seite Versandkosten. _-noch nicht implementiert-_
- `Decimal separator` &ndash; Das Zeichen, mit dem Dezimalstellen abgetrennt werden. Das wird in verschiedenen Ländern sehr unterschiedlich gehandhabt. Voreinstellung: `,` (Komma).
- `Thousands separator` &ndash; Das Zeichen, mit dem Tausenderstellen markiert werden. Voreinstellung: `.` (Pumkt)<br>
Beispiele: Deutschland 1.234.567,00 | USA 1,234,567.00 | Schweiz 1'234'567.00
- `Shipping unit` &ndash; 
- `Bill dateformat` &ndash; Das Datums-Format, wie es auf der Rechnung `bill.rtf` erscheinen soll. Wähle hier ein Format, wie es in deinem Land üblich ist. Voreinstellung: `d.m.Y`