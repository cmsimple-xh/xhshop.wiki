#### Auf dieser Seite:
* [Der Shop im Auslieferungszustand](#der-shop-im-auslieferungszustand)
* [Den Shop konfigurieren](#den-shop-konfigurieren)
    * [Abschnitt: Shop](#abschnitt-shop)
    * [Abschnitt: Contact](#abschnitt-contact)
    * [Abschnitt: Taxes](#abschnitt-taxes) (Steuern)
    * [Abschnitt: Shipping](#abschnitt-shipping) (Versandkosten)
    * [Bezahl-Arten](#bezahl-arten)
    * [Abschnitt: Categories](#abschnitt-categories)
* [System-Prüfung durchführen](#system-pr%C3%BCfung-durchf%C3%BChren)

***

## Der Shop im Auslieferungszustand
**Upps,** das war wohl nichts. Mit Sicherheit siehst du den Shop noch gar nicht, sondern einen Hinweis darauf, dass sich der Shop gerade in Bearbeitung befindet. Und &ndash; das ist gut so! Ab hier müssen wir unterscheiden, ob du die Einrichtung des Shops direkt **online** auf deinem Server vornimmst, oder ob du es in einer lokalen Testumgebung (wie z.B. xampp) tust. Beides ist möglich &ndash; es gibt aber einiges zu bedenken.

Der Shop befindet sich noch in seinem Auslieferungszustand &ndash; mit Beispielartikeln, Preisen, Versandkosten usw., die mit deinem zukünftigen Shop nichts oder nur wenig zu tun haben. Wird der Shop veröffentlicht (`published`), ist er sofort funktionsfähig und es _könnten_ Bestellungen getätigt werden. Das wäre zum jetzigen Zeitpunkt aber gar nicht gut. Aus diesem Grunde wird der Shop im Wartungsmodus ausgeliefert. Logisch &ndash; oder?

Also, was tun? Bist du **online** auf deinem Server, solltest du den Shop &ndash; bis zum Abschluss der Konfiguration und bis du die Beispielartikel durch eigene ersetzt hast &ndash; für Besucher deiner Website _nicht auffindbar_ machen. Das heißt, gehe im Bearbeitungsmodus auf die neu angelegte Seite `Shop`, wähle den Reiter `Seite` und entferne den Haken bei `In der Navigation anzeigen?`. Speichern nicht vergessen. Damit ist gewährleistet, dass ein zufälliger Besucher nicht deinen Shop entdeckt und fröhlich die Beispielartikel bestellt. Im Bearbeitungsmodus kannst du nun in aller Ruhe alle Einstellungen vornehmen.

Alle, die sowieso lokal arbeiten, können diesen eben beschriebenen Schritt überspringen. Wir wollten ja nun endlich mal sehen, wie der Shop aussieht. Das können wir tun, indem wir den Shop veröffentlichen. Gleich am Beginn des nächsten Kapitels steht, wie das geht.

[top](#)

## Den Shop konfigurieren
`Adminmenü ⇒ Plugins ⇒ xhshop ⇒ Konfiguration`

Wie bei CMSimple_XH üblich, werden die Einstellmöglichkeiten in Abschnitte unterteilt. Fast immer gibt es einen Erklärungstext zu den einzelnen Punkten, wenn man mit der Maus über das Fragezeichen (?) fährt.

> **Hinweis:** Gehe hier bitte sehr sorgfältig vor. Alles, was du hier tust, hat schwerwiegende Auswirkungen auf deinen Shop. Die Beispielkonfiguration solltest du in jedem Fall mit deinen eigenen Daten überschreiben. Gehe Punkt für Punkt **alles** durch.

### Abschnitt: SHOP
Hier werden allgemeine Shop-Einstellungen vorgenommen.
- `Published` &ndash; Wie eben beschrieben. `Haken an` bedeutet, dass der Shop veröffentlicht ist. `Haken aus` versetzt den Shop in den Wartungsmodus. Die Besucher erhalten einen entsprechenden Hinweis, sehen aber keine Artikel und können nichts bestellen.
- `Minimum order` &ndash; Hier legst du fest, ab welchem Mindestbestellwert du Bestellungen entgegennimmst. Der Mindestbestellwert entspricht dem Warenwert (Summe) der bestellten Artikel.
Eingabe: Zahl mit Dezimalpunkt (Beispiel: 20.00). "Leer" oder "0" bedeutet **kein** Mindestbestellwert.
- `Default currency` und `Currency code` &ndash; Achtung! Diese beiden Werte müssen zueinander passen. Im ersten Feld gibst du das Währungssymbol für deinen Shop ein (€, $, £, ¥&nbsp;&hellip;) &ndash; im zweiten muss der dazu passende Währungscode nach ISO 4217 stehen (EUR, USD, GBP, JPY&nbsp;&hellip;). Der 3-stellige Code wird z.B. für die PayPal-Abwicklung benötigt.
- `Image folder` &ndash; Ein Ordner relativ zum Bilderordner von CMSimple_XH, in dem die Artikel-Bilder gespeichert werden. Leer lassen, um den Bilderordner selbst zu verwenden. Standard: `shop/`
- `Preview folder` &ndash; Ein Ordner relativ zum Bilderordner von CMSimple_XH, in dem die Vorschau-Bilder gespeichert werden. Kann von `Image Folder` abweichen. Leer lassen, um den Bilderordner selbst zu verwenden. Standard: `shop/`
- `Bill format` &ndash; Voreinstellung `CSV`. Ein sehr interessanter Punkt. Werden im Shop Bestellungen ausgelöst, erhält der Kunde und natürlich auch der Shop-Betreiber eine Bestätigungsmail. An die Mail für den Betreiber wird eine weitere Datei angehängt. Diese Datei kann (zurzeit) zwei verschiedene Formate haben.
    - **`RTF`** (_Rich Text Format_): Wählst du dieses Format, dann erhältst du (als Shop-Betreiber) einen Mail-Anhang, der weitgehend einer Rechnung oder einem Lieferschein entspricht. Wie du beeinflussen kannst, was und in welcher Form diese Datei enthält, wird [hier beschrieben](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#rechnungsvorlage-f%C3%BCr-eigene-zwecke-anpassen). Da das RTF-Format einige Probleme aufweist und nicht sonderlich flexibel für eine Datenübernahme in andere Programme ist, wurde ein zweites Datenformat eingeführt.
    - **`CSV`** (_Comma-separated values_ oder _Character-separated values_) Dieser Mail-Anhang ist vor allem dazu gedacht, Daten in andere Programme zu übernehmen. Enthalten sind so ziemlich alle Daten, die während eines Bestellvorgangs erfasst wurden. Der einfachste Weg ist, den CSV-Mail-Anhang direkt in einer Tabellenkalkulation (Excel, Calc oder Ähnliches) zu öffnen. Von dort können die Zelleninhalte leicht per Copy&Paste in andere Programme übertragen werden. Die meisten Buchhaltungs- oder Warenwirtschaftssysteme haben aber auch einen CSV-Import-Filter, mit dem ein Direktimport noch komfortabler ist. Es ist ein Leichtes, die Vorlage für den Versand dieser Datei zu verändern und an deine speziellen Bedürfnisse/ dein Weiterverarbeitungsprogramm anzupassen. Wie? Das kannst du [hier](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#csv-datei-f%C3%BCr-eigene-zwecke-anpassen) erfahren.

[top](#)

### Abschnitt: CONTACT
Deine und die Kontaktdaten deines Shops werden hier festgelegt.
- `Order email` &ndash; **`WICHTIG!`** Hierhin gehört die E-Mail-Adresse, an die die Bestellungen gehen sollen. Ohne die wirst du niemals erfahren, ob oder was jemand bestellt hat!
- `Company name` &ndash; Natürlich trägst du hier den Shop-Namen oder den Namen deiner Firma ein.
- `Name` &ndash; Sieht unscheinbar aus , ist aber auch wichtig. Hier kommt dein Name hin. Dieser Name wird zum Beispiel als Unterschrift für die Bestätigungsmail an den Kunden verwendet. Es könnte also auch dort stehen "XYZ-Shop-Team".
- `Street`, `Zip code` und `City` &ndash; Straße, Postleitzahl und Ort beziehen sich auf die Shop-Adresse.

[top](#)

### Abschnitt: TAXES
In diesem Abschnitt werden die aktuell gültigen Steuersätze angegeben.
- `Vat full` &ndash; Der aktuelle Standard-Steuersatz in Prozent. Nur Zahleneingabe, wenn nötig mit Dezimalpunkt. Voreinstellung: `19`
- `Vat reduced` &ndash; Der aktuelle ermäßigte Steuersatz in Prozent. Nur Zahleneingabe, wenn nötig mit Dezimalpunkt. Voreinstellung: `7`
- `Vat default full` &ndash; Wenn angehakt, wird der Standard-Steuersatz als Vorgabe für neue Artikel verwendet.
- `Dont deal with taxes` &ndash; Wenn angehakt, wird für deine verkauften Artikel keine MwSt. berechnet/ausgewiesen. In Deutschland trifft das für Kleinunternehmer nach §19 UStG. zu. Es wird in diesem Fall ein Hinweistext unter die Zusammenfassung einer Bestellung (Step 3) und in der Bestätigungsmail angezeigt. Dieser Text kann in der Sprach-Konfiguration unter `Taxes dont deal with taxes` geändert werden.

[top](#)

### Abschnitt: SHIPPING
Hier geht es um die Versandkosten, an denen du deine Kunden beteiligen kannst &ndash; oder nicht.
- `Charge for shipping` &ndash; Voreinstellung `an`. Sollen im Shop Versandkosten berechnet werden?
- `Forwarding expenses up to` &ndash; Bestellt jemand ordentlich viel in deinem Shop, kannst du vielleicht die Versandkosten auch _alleine_ übernehmen? Das könnte dir einen Vorteil gegenüber Mitbewerbern bringen. Lege hier fest, ab welchem bestellten Warenwert dem Kunden keine Versandkosten berechnet werden. Voreinstellung `50`. Der Wert bezieht sich auf die in deinem Shop eingestellte Währung. Eingabe mit Dezimalpunkt, falls nötig.
- `Forwarding expenses` &ndash; Die Versandkosten bzw. deren Staffelung werden hier festgelegt. Es wäre durchaus möglich, dass du hier eine Pauschale angibst. Also zum Beispiel: Egal, wie klein, wie groß, wie leicht oder schwer, egal wieviele Artikel &ndash; ich nehme für jeden Versand 4,50 Euro. Okay, dann trägst du hier `4.50` ein. Mit Dezimalpunkt. Das wäre die _simple_ Lösung.<br>
Leider (oder gottseidank), wird das schwerlich die optimale Lösung für alle sein. Schließlich verlangen die einschlägigen Paketdienste unterschiedliche Gebühren &ndash; mal nach Gewicht, mal nach Volumen und andere Kriterien sind auch möglich. Und wenn du ins Ausland liefern möchtest, dann wird die Sache noch komplexer. Keine Panik! Mit **XH-Shop** wird eine Beispiel-Versandkosten-Staffelung ausgeliefert, die dir das Verständnis für die Problematik erleichtern soll. Die sieht so aus:<br>
`DE: 1=4.50; 3= 6.25; 6= 9.75; 24.00`<br>
`AT: 1=9.00; 3=12.50; 6=19.50; 48.00`<br>
`CH: 1=9.00; 3=12.50; 6=19.50; 48.00`<br>
`FR: 1=9.00; 3=12.50; 6=19.50; 48.00`<br>
Wow! Was ist denn das für ein Zahlen-Chaos?<br>
Ist es nicht! Ist ganz simpel ;-)<br>
Gehen wir die Sache mal durch. Du erinnerst dich sicher, dass in der Sprachkonfiguration `kg` als Versandeinheit eingestellt sind. Das bedeutet, dass du die Versandkosten nach Gewicht berechnest.<br>
Zunächst fällt auf, dass es mehrere Zeilen gibt mit jeweils einem Länderkürzel davor. Die Kürzel wurden in der [Sprachkonfiguration](https://github.com/cmsimple-xh/xhshop/wiki/Sprache#abschnitt-config) unter `Shipping countries` festgelegt. Betrachten wir mal die erste Zeile genauer:<br>
`DE:` heißt natürlich: Diese Zeile gilt für Deutschland.<br>
Der erste Wert `1=4.50;` bedeutet: Von 0 bis 1kg betragen die Versandkosten 4,50 €.<br>
Der zweite Wert `3= 6.25;` bedeutet: Von 1 bis 3kg betragen die Versandkosten 6,25 €.<br>
Der dritte Wert `6= 9.75;` bedeutet: Von 3 bis 6kg betragen die Versandkosten 9,75 €.<br>
Der letzte Wert in einer Zeile bedeutet immer die höchsmöglichen Versandkosten, im Beispiel also: Alles, was mehr als 6kg wiegt, wird 24,00 € kosten.<br>
Hast du das Prinzip erkannt? Beginnend mit 0 (Null, die nicht explizit aufgeführt ist) gibt es also immer einen Wert `bis` und den entsprechenden Preis dazu. Du kannst die Staffelung auch erweitern, indem du vor dem letzen (Höchst)Preis weitere Stufen einfügst. Beachte, dass diese Reihe logisch und plausibel sein muss. Also: 0-1kg ⇒ 1-3kg ⇒ 3-6kg ⇒ 6kg-unendlich. Die Werte bauen aufeinander auf. Die Richtigkeit dieses Zusammenhangs wird übrigens auch in der System-Prüfung gecheckt.<br>
Für jedes Land gibt es eine solche Staffelung &ndash; klar, dass der Versand ins Ausland teurer wird.<br>
Noch ein Tipp: Auf diese Weise ist es auch möglich, ganze Länder zu einer Gruppe zusammenzufassen, falls die Lieferbedingungungen sehr ähnlich sind. Zum Beispiel `EU` für die Länder der Europäischen Union oder `RDW` für Rest der Welt.

[top](#)

### Bezahl-Arten
Zu den möglichen Bezahl-Arten zählen:
* `Cash-in-advance` &ndash; Vorauszahlung
* `Cash-on-delivery` &ndash; Zahlung per Nachnahme
* `On-account` &ndash; Zahlung per Rechnung
* `Paypal` &ndash; Zahlung per PayPal

Bei allen Bezahlarten gibt es folgende Optionen:
* `Is active` &ndash; Soll diese Bezahlart angeboten werden?
* `Fee` &ndash; Welche Gebühren werden fällig, wenn der Kunde diese Bezahlart wählt.

Die Gebühren gibst du bitte mit Dezimalpunkt ein. Es sind hier auch negative Werte möglich. Als Beispiel steht als Voreinstellung bei Vorauszahlung `-3.00`. Du gewährst also bei Vorauszahlung einen Nachlass von 3,00 € &ndash; Euro ist die voreingestellte Shop-Währung. Die Gebühren werden in Schritt 3 der Bestellung und in der Bestätigungsmail als `Gebühren:` bei positiven Werten, oder eben `Nachlass:` bei negativen ausgewiesen.

Bitte beachte auch, dass du _mindestens eine_ Bezahlart anbietest, die keine zusätzlichen Kosten verursacht (siehe auch [hier](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#online-shopping-ist-gef%C3%A4hrlich)).

Weitere Optionen bei PayPal-Zahlung:
* `Email` &ndash; Das ist die E-Mail-Adresse deines PayPal-Kontos. Dorthin wird überwiesen.
* `Sandbox` &ndash; Nur zu Testzwecken sinnvoll. Mehr Infos dazu [hier](https://www.paypal.com/de/webapps/mpp/communication/sandbox).

[top](#)

### Abschnitt: CATEGORIES
Hier werden nur einige grundlegende Kategorie-Einstellungen festgelegt. Ausführliche Informationen und Kategorie-Einstellmöglichkeiten werden [hier](https://github.com/cmsimple-xh/xhshop/wiki/Kategorien) beschrieben.
- `Use categories` &ndash; Entscheide, ob du in deinem Shop Kategorien verwenden willst. Voreinstellung ist `an`. Wenn du auf Kategorien verzichten möchtest, dann entferne hier den Haken. Es stehen daraufhin keine Kategorieoptionen mehr zur Verfügung &ndash; weder im Plugin-Menü noch bei der Artikel-Bearbeitung.
- `Allow show all` &ndash; Soll `Alle Artikel` in der Kategorieauswahl angezeigt werden?<br>Standard: `an`.

[top](#)

## System-Prüfung durchführen
Eigentlich solltest du die Plugin-eigene System-Prüfung nach jeder Änderung am Shop durchführen. Hier, nach der grundlegenden Shop-Konfiguration, ist das besonders wichtig.

`Adminmenü ⇒ Plugins ⇒ xhshop`<br>
oder<br>
`Adminmenü ⇒ Plugins ⇒ xhshop ⇒ About`

Diese Prüfung kann dich auf einige Probleme hinweisen, die im Zusammenhang mit der Shop-Konfiguration entstehen _könnten_. Umfangreiche Tests vor der Shop-Veröffentlichung durch dich selbst, kann sie aber nicht ersetzen. 

[top](#)
