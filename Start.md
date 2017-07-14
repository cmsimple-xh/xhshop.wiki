Was benötigen wir für einen Shop? &ndash; Klar, eine Shop-Seite! Also fangen wir an.

## Shop-Seiten anlegen

Logge dich in CMSimple_XH ein und erstelle mit dem Pagemanager (`Adminmenü ⇒ Seiten`) eine neue Seite `Shop`.

> **Hinweis:** Lege den Shop möglichst nicht als Startseite an. Beachte [dieses Problem](https://github.com/cmsimple-xh/xhshop/wiki/Bekannte-Probleme#startseite-ohne-warenkorb-button).

Da du gerade im Pagemanager bist, kannst du auch gleich noch zwei weitere Seiten anlegen &ndash; nämlich `AGB` und `Versandkosten`. Diese Seiten wirst du in Deutschland und den meisten anderen Ländern auf jeden Fall benötigen. Oft ist es praktisch, wenn diese Seiten Unterseiten von `Shop` sind.

> **Hinweis:** Es ist empfehlenswert, die hier vorgeschlagenen Seitennamen vorerst zu übernehmen. Die kannst du später beliebig ändern. Die gelieferte Beispiel-Konfiguration des Shops nutzt aber genau diese Namen, um überhaupt zu funktionieren.

Fertig? Gut. Gehe nun in den Bearbeitungsmodus und wechsle auf die neu angelegte Seite `Shop`. Auf dieser Seite gibst du jetzt den Pluginaufruf ein. Der „normale“ Aufruf für den XH-Shop lautet:

`{{{display_shop();}}}`

> **Hinweis:** Wenn du den Code von hier kopierst, dann musst du im Editor vor dem Einfügen „Als Text einfügen“ wählen. Am Ende sollte der Aufruf in der html-Ansicht des Editors so aussehen:

`<div>{{{display_shop();}}}</div>`

Es ist problemlos möglich oberhalb und/oder unterhalb dieses Aufrufes andere Elemente auf der Shop-Seite zu platzieren.

Nach dem Speichern der Shop-Seite haben wir nun schon einige grundlegende Sachen erledigt. Bevor wir den neuen Shop bewundern können, prüfen wir zunächst, ob alle Voraussetzungen für einen erfolgreichen Shop-Betrieb gegeben sind.

## Alles in Ordnung?
Rufe die System-Prüfung auf: `Admin-Menü ⇒ Plugins ⇒ xhshop`

Wenn du hier nur "grün" zu sehen bekommst, ist alles in Ordnung. Falls nicht, musst du dich jetzt um die Beseitigung der Fehlermeldungen und/oder Warnungen kümmern.

Geschafft? Okay, dann schauen wir uns mal den Shop an. Schalte auf `Vorschau` und rufe deinen neuen `Shop` auf.

***
Weiter mit [[Shop konfigurieren|Konfiguration]]