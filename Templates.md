#### Auf dieser Seite:
* [Shop-Templates ändern](#shop-templates-%C3%A4ndern)
    * [Der Warenkorb-Button](#der-warenkorb-button)
        * [Den Warenkorb-Button an anderer Stelle anzeigen](#den-warenkorb-button-an-anderer-stelle-anzeigen)
    * [Die Kategorie-Auswahl](https://github.com/cmsimple-xh/xhshop/wiki/Templates#die-kategorie-auswahl)
        * [Alternatives Kategorie-Menü auf allen CMS-Seiten](#ein-alternatives-kategorie-men%C3%BC-auf-allen-cms-seiten)
        * [Alternatives Kategorie-Menü nur auf der Shop-Seite](#ein-alternatives-kategorie-men%C3%BC-nur-auf-der-shop-seite)
* [Template-Designer](#template-designer)

***

# Shop-Templates ändern

Die html-Ausgabe des XH-Shops wird komplett über Templates gesteuert. Diese sind zu finden im Plugin-Ordner `xhshop/templates/`.

Wenn du lieber die Originaldateien nicht verändern möchtest – und das solltest du wirklich nur mit äußerster Vorsicht tun –, dann kopiere einfach die gewünschten Dateien (zum Beispiel für das Frontend) in den Ordner `xhshop/theme/frontend/`. Mit diesen Dateien kannst du gefahrlos experimentieren. Der XH-Shop wird bei jedem Aufruf schauen, ob Dateien in diesem Ordner vorhanden sind. Falls ja, wird er diese Dateien vorrangig für die Ausgabe verwenden. Ist etwas schief gegangen, kannst du deine veränderten Dateien umbenennen oder entfernen – der XH-Shop wird dann wieder die Original-Dateien verwenden. Das ist doch beruhigend &ndash; oder?

[top](#)

## Der Warenkorb-Button
Werden Waren in den Warenkorb gelegt, erscheint auf allen CMS-Seiten oberhalb des Seiteninhalts, ein Button mit der Anzahl der bereits bestellten Artikel. Der Button ist ein Link direkt zum Warenkorb.

Das Aussehen des Buttons wird im Template `xhshop/templates/frontend/cartPreview.tpl` festgelegt. Willst du diesen Button verändern, dann kopiere diese Originaldatei &ndash; wie oben besprochen &ndash; in den Ordner `xhshop/theme/frontend/`. Hier kannst du dich beim Verändern austoben.

### Den Warenkorb-Button an anderer Stelle anzeigen
Es könnte sein, dass dir die festgelegte Position des Warenkorb-Buttons nicht gefällt. Okay. Dann positioniere ihn doch einfach woanders! Das geht so:

Füge in deinem Haupt-Template (gemeint ist das Template, welches für deine gesamte Website zuständig ist) an der gewünschten Stelle ein:

```php
<?php echo $xhsCartPreview; ?>
```

Bäng! Schon erscheint zukünftig der Warenkorb-Button an der von dir festgelegten Stelle.

Es ist nicht zwingend notwendig, aber um doppelte Aufrufe zu vermeiden solltest du nun noch in der Datei `xhshop/index.php` folgenden Code entfernen oder auskommentieren:

```php
if (!strpos(file_get_contents($pth['file']['template']), '$xhsCartPreview')) {
    $c[$s] = $xhsController->cartPreview() . $c[$s];
}
```

[top](#)

## Die Kategorie-Auswahl
> Dieses Kaptitel musst du nur lesen, wenn du deine Artikel _Gruppen zugehörig_ &ndash; das heißt in Kategorien &ndash; anbieten willst und eine alternative Kategorieauswahl wünschst. Wie man Kategorien anlegt und verwaltet, wird [hier](https://github.com/cmsimple-xh/xhshop/wiki/Kategorien) besprochen.

Normalerweise wird auf der Shop-Startseite, auf der alle Artikel in einer Übersicht aufgelistet sind, am oberen Rand eine Selectbox zur Auswahl der Kategorien angezeigt. Gut. Vielleicht möchtest du aber lieber ein „richtiges“ Kategorie-Menü? Und vielleicht auch noch an einer anderen Stelle? Alles möglich. Lies weiter:

### Ein alternatives Kategorie-Menü auf allen CMS-Seiten
Finde in deinem Haupt-Template einen passenden Platz (in einer Newsbox, in einem Co-Content &hellip; oder anderswo) und trage dort ein:
```php
<?php echo $xhsController->shopToc(); ?>
```
An dieser Stelle wird ein Menü mit all deinen Kategorien (eine Liste, ähnlich der von CMSimple_XH) erscheinen. Und zwar auf **allen** CMS-Seiten. Mit CSS kannst du das Menü nach deinen Wünschen gestalten.

### Ein alternatives Kategorie-Menü nur auf der Shop-Seite
Falls deine Website eigentlich viele andere Themen behandelt und der Shop _nur ein Teil_ davon ist, möchtest du vielleicht gar nicht, dass die Kategorien auf **allen** CMS-Seiten zu sehen sind, sondern nur dann, wenn die Seite `Shop` gewählt wurde. Klar doch. Geht auch.

Verfahre genau so, wie oben beschrieben. Nur der einzufügende Code sieht anders aus:
```php
<?php
    if($su == XHS_URL){
        echo $xhsController->shopToc();
    }
?>
```

[top](#)

## Template-Designer
Mit den obigen Erläuterungen dürfte es ein Leichtes sein, einen völlig anders aussehenden Shop zu gestalten. Auch das Zusammenspiel mit einem eigens für einen Shop gestalteten Haupt-Template ist hervorragend realisierbar. Wir freuen uns auf eure Ideen! Bis dann im Forum ;-)

[top](#)
