#### Auf dieser Seite:
* [Die Shop-Übersicht](#die-shop-%C3%9Cbersicht)
* [Artikel bearbeiten](#artikel-bearbeiten)
* [Einen neuen Artikel anlegen](#einen-neuen-artikel-anlegen)

***

Im **XH-Shop** gibt es zwei Wege um Artikel zu bearbeiten.
1. Klick im Admin-Vorschaumodus auf `Shop` (deine Shop-Seite im Seitenmenü).<br>
oder
2. `Adminmenü ⇒ Plugins ⇒ xhshop ⇒ Shop-Übersicht`

Der Unterschied liegt darin, dass du bei **1.** permanent zwischen `Shop bearbeiten` und `Shop-Vorschau` umschalten kannst. Bei **2.** hast du die schnelle Shop-Vorschau nicht zur Verfügung, dafür aber sämtliche anderen Plugin-Optionen. In beiden Fällen landest du aber zunächst auf der Shop-Übersicht.

[top](#)

## Die Shop-Übersicht
Die Shop-Übersicht ist eine Liste aller im Shop vorhandenen Artikel. Die angezeigte Reihenfolge repräsentiert genau diejenige, die auch der Besucher deines Shops zu sehen bekommt. Falls du schon sehr viele Artikel im Shop hast, kannst du mit der Kategorieauswahl (oben) die Anzeige eingrenzen. 

Jeder Artikel befindet sich in einer Zeile. Die einzelnen Zeilen sind zur besseren optischen Unterscheidbarkeit abwechselnd unterschiedlich gefärbt. Eine Artikel-Zeile unterteilt sich in drei Bereiche:
1. Verschiebe-Pfeile, um die Position in der Liste zu verändern.
2. Artikelbezeichnung mit Einzelpreis und weiteren Informationen.
3. Bearbeitungsoptionen zum Artikel.

Im dritten Bereich findest du zwei Symbole (Icons): `Artikel bearbeiten` und `Artikel löschen`.

Mit `Artikel löschen` entfernst du einen Artikel &ndash;  mit Rückfrage &ndash; **vollständig und unwiederruflich** aus deinem Shop.

Mit `Artikel bearbeiten` gelangst du zu den Detail-Informationen und -Einstellungen des Artikels. Das besprechen wir jetzt.

[top](#)

## Artikel bearbeiten
* `Bezeichnung:` &ndash; Das ist der Name/ die Bezeichnung des Artikels.
* `verfügbare Varianten:` &ndash; **Der XH-Shop** bietet eine sehr eingeschränkte Möglichkeit Varianten eines Artikels anzubieten. Die Einschränkungen beziehen sich darauf, dass alle Varianten nur **zum gleichen Preis** und in **gleicher Versandeinheit** angeboten werden können. Willst du zum Beispiel ein T-Shirt in drei verschiedenen Farben (rot, grün und blau) anbieten, dann trägst du hier die Variantenbezeichnungen ein &ndash; durch Semikolon `;` getrennt.
Also: `rot;grün;blau`. Der erste Artikel in dieser Aufzählung wird auch der vor-ausgewählte in der Variantenauswahl sein.
* `Einzelpreis:` &ndash; Das ist der Einzelpreis des Artikels pro Versandeinheit. (Dezimaltrennzeichen entsprechend deiner Einstellung in der Sprachkonfiguration.)
> **Hinweis:** Es sollte zurzeit vermieden werden, kostenlose Artikel (Einzelpreis = 0,00) über den Shop abzugeben. Es könnte unter bestimmten Umständen zu Berechnungsfehlern bei der MwSt. für die Versandkosten und/oder für Gebühren kommen. Zumindest sollte aber ein Mindestbestellwert von wenigstens 0,01 € gesetzt werden, um negative Summen zu vermeiden. Siehe dazu auch [hier](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#nachl%C3%A4sse-rabatte--und-mindestbestellwert).
* `Steuersatz:` &ndash; Hier legst du fest, mit welchem Steuersatz der Artikel verkauft werden soll.
* `Versandeinheit xxx:` &ndash; Das `xxx` steht hier für die Versandeinheit, die du in der Sprachkonfiguration unter [`Shipping unit`](https://github.com/cmsimple-xh/xhshop/wiki/Sprache#abschnitt-config) eingestellt hast. (Dort werden die Zusammenhänge auch näher erklärt.) Der Eintrag hier hat also Auswirkungen auf die Versandkosten-Berechnung.
Beispiel: Hast du als Versandeinheit `kg` festgelegt und dein Artikel wiegt nur `250g`, dann trägst du hier also `0,25` ein. (Dezimaltrennzeichen entsprechend deiner Einstellung in der Sprachkonfiguration.)
* `Lieferbar:` &ndash; Solange der XH-Shop keine eigene Bestandsverwaltung hat, musst oder kannst du hier die Verfügbarkeit des Artikels steuern. Wählst du `nein`, wird der Artikel im Shop nicht gelistet &ndash; kann aber bei Nachschub einfach wieder aktiviert werden. (Siehe auch [hier](https://github.com/cmsimple-xh/xhshop/wiki/Bekannte-Probleme#keine-bestandsverwaltung).)
* `Vorschaubild:` und `Bild:` &ndash; Das Vorschaubild wird in der Shop-Übersicht und auf der Detailseite des Artikels angezeigt. Auf der Detailseite kann durch Klick auf das Vorschaubild eine größere Version (`Bild`) angezeigt werden. Siehe dazu auch [diesen Tipp](https://github.com/cmsimple-xh/xhshop/wiki/Tipps#hi_fancybox--gr%C3%B6%C3%9Fere-bilder-bei-klick). Die jeweilige Auswahlliste zu den Bildern enthält alle Bilder, die unter `Preview folder` und `Image folder` in der [Konfiguration](https://github.com/cmsimple-xh/xhshop/wiki/Konfiguration#abschnitt-shop) festgelegt wurden. Wird bei `Vorschaubild` `kein Bild` gewählt, wird zu diesem Artikel **kein** Bild angezeigt &ndash; egal ob ein `Bild` gewählt wurde oder nicht.
* `Bestell-Button anlegen auf:` &ndash; Hier findest du eine Auswahlliste aller CMS-Seiten. Du kannst eine oder auch mehrere Seiten auswählen. (Bei Desktop-Browsern geht das meistens mit `STRG + Click` &ndash; mit der gleichen Kombination kannst du auch bereits ausgewählte Seiten wieder deaktivieren.) Auf den so ausgewählten Seiten erscheint daraufhin unterhalb des eigentlichen Seiteninhalts ein Bereich mit Name des Artikels, Einzelpreis und Warenkorb-Button.
> **Hinweis:** Legst du zu diesem Artikel **keine** Beschreibung für die Detailseite an, dann führt ein Klick auf den Button `Artikel-Details` (ebenso Überschrift und Bild) auf die ausgewählte CMS-Seite. In diesem Fall solltest du nicht mehrere CMS-Seiten auswählen, da immer nur auf die erste (oberste) ausgewählte CMS-Seite verlinkt wird.<br>
Außerdem solltest du hier möglichst nicht die Startseite wählen. Siehe dazu: [Bekannte Probleme](https://github.com/cmsimple-xh/xhshop/wiki/Bekannte-Probleme#startseite-ohne-warenkorb-button).
* `Kategorien:` &ndash; Dieser Punkt ist nur vorhanden, wenn du in der [Konfiguration](https://github.com/cmsimple-xh/xhshop/wiki/Konfiguration#abschnitt-categories) die Verwendung von Kategorien eingeschaltet hast.
Du kannst hier den Artikel einer oder auch mehreren Kategorien zuordnen. (Bei Desktop-Browsern geht das meistens mit `STRG + Click` &ndash; mit der gleichen Kombination kannst du auch bereits ausgewählte Seiten wieder deaktivieren.) Die Kategorien müssen natürlich bereits vorhanden sein ([Kategorien bearbeiten](https://github.com/cmsimple-xh/xhshop/wiki/Kategorien#kategorien-bearbeiten)).
* `Teaser:` &ndash; Der Teaser ist eine Kurzbeschreibung/ ein „Anreißer-Text“ des Artikels. Fasse dich kurz! Der Teaser wird in der Shop-Übersicht zum Artikel angezeigt. Zusätzlich wird dieser Text als Vorspann, nach der Überschrift und vor der ausführlichen Beschreibung, auf der Artikel-Detailseite verwendet.
* `Beschreibung:` &ndash; Hier kannst du den Artikel ausführlich beschreiben. Du kannst auch weitere Bilder hinzufügen oder Links zu verwandten Artikeln. Mengenmäßig gibt es keine Begrenzungen.
> **Hinweis:**<br>
Wenn du **keine** ausführliche Beschreibung eingibst, wird es zu diesem Artikel auch **keine Detailseite** geben.<br>
> Wenn du **keine** ausführliche Beschreibung eingibst und zusätzlich unter `Button anlegen auf:` eine CMS-Seite auswählst (siehe oben), dann werden zu diesem Artikel wieder Detail-Links angezeigt (Button Artiklel-Details, Überschrift und Bild) die dann allerdings zur ausgewählten CMS-Seite führen.

[top](#)

## Einen neuen Artikel anlegen
`Adminmenü ⇒ Plugins ⇒ xhshop ⇒ Neuer Artikel`

Hier gehst du genau so vor, wie [oben](#artikel-bearbeiten) beschrieben.

[top](#)