## Voraussetzungen
Für einen erfolgreichen Einsatz des **XH-Shops** müssen folgende Mindestvoraussetzungen erfüllt sein:
* CMSimple_XH ≥ 1.6.3
* PHP ≥ 5.3.0
* Plugin [FA_XH](http://3-magi.net/?CMSimple_XH/Fa_XH) (ist ab CMSimple_XH 1.7.0 schon dabei)
* Die Installation des Plugins [FancyBox](http://cmsimple.holgerirmler.de/?Plugins:FancyBox_f%26uuml%3Br_CMSimple) wird empfohlen – ist aber **nicht zwingend** erforderlich. ([Tipp](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#hi_fancybox--gr%C3%B6%C3%9Fere-bilder-bei-klick))

[top](#)

## Installation
1. Fertige eine Sicherheitskopie deiner CMSimple_XH-Installation an.
2. Lade dir die aktuellste XH-Shop-Version [hier](https://github.com/cmsimple-xh/xhshop/releases) herunter.
3. Entpacke das heruntergeladene ZIP-Archiv auf deinem Computer.

Nach dem Entpacken findest du 3 Ordner vor: `content`, `plugins` und `userfiles`. Diese Ordner repräsentieren die **Ziel**ordner deiner CMSimple_XH-Installation &ndash; das heißt, die Inhalte dieser Ordner müssen in die entsprechenden Ordner deiner CMSimple_XH-Installation kopiert werden.

**Der Ordner `content`**<br>
Kopiere den darin enthaltenen Ordner `xhshop` komplett in den Ordner `content` deiner CMSimple_XH-Installation.<br>
Der Ordner `xhshop` enthält die `catalog.php` mit allen Daten aller Shop-Artikel und Kategorien, die zur Demonstration ausgeliefert werden. Die Speicherung im Content-Ordner hat den Vorteil, dass die Daten bei einer Neuinstallation oder einem Update des Shops erhalten bleiben. Außerdem enthält dieser Ordner einen weiteren: `tmp_orders`, der zur Zwischenspeicherung temporärer Daten von PayPal-Bestellungen dient.

**Der Ordner `plugins`**<br>
Kopiere den darin enthaltenen Ordner `xhshop` komplett in den Ordner `plugins` deiner CMSimple_XH-Installation.<br>

4. Lade das gesamte Verzeichnis `xhshop/` auf deinen Server in das CMSimple_XH-Verzeichnis `plugins/`. (catalog.php!)
5. Sorge für Schreibrechte (0755) für die Unterverzeichnisse `config/`, `css/`, ~~`data/`~~ und `languages/`. ~~Falls du eine Bezahlung über PayPal ermöglichen willst, dann muss das Verzeichnis `classes/paymentmodules/paypal/tmp_orders/`ebenfalls Schreibrechte erhalten.~~

Im Download-Paket sind einige Beispielartikel mit Bildern enthalten. ~~Die Bilder für den Shop befinden sich im Ordner `userfiles/images/shop/`. Es empfiehlt sich, diese Bilder zunächst ebenfalls in den gleichen Ordner deiner CMSimple_XH-Installation zu kopieren.~~ Später – wenn du deine eigenen Artikel eingepflegt hast – kannst du diese Beispielbilder löschen.

***
Weiter mit [[Start|Start]]