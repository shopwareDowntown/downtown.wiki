# Käuferportal

## Zusammenfassung
Das Frontend des Shops. Alle Händler einer Organisation (bspw. "Händler im Kreis Steinfurt") können hier gefunden werden werden.
Kunden können den Shop durchstöbern, nach Branchen filtern oder gezielt Händler suchen. 

Es sind unterschiedliche Iterationen vorgesehen - einerseits um ein "MLP" zu definieren, andererseits auch, um unterschiedliche Händler-Zielgruppen anzusprechen. Nicht jeder Händler möchte / kann direkt voll in den E-Commerce einsteigen.

## Anforderungen

### Branchenkatalog (Iteration I)	
In Iteration 1 werden können alle registrierten Händler durchstöbert werden. Diese hinterlegen Kontaktdaten, über die die Händler erreicht werden können. Insofern Produkte hinterlegt sind, können diese betrachtet aber nicht gekauft werden ("Schaufenster").

#### Lifestyle vs Tagesbedarf werden auf oberster Kategorie-Ebene unterschieden
Ich als Kunde kann den Shop durchstöbern und dabei auf Dinge des täglichen Lebens (Essen, Trinken etc) oder Lifestyle-Artikel (Fernseher, Wifi Repeater etc) filtern / einschränken. 

#### Branchen	
Ich als Kunde kann über eine Kategorisierung gezielt alle Einzelhändler in einem bestimmten Branchenbereich anzeigen, bspw. "Gartenbedarf"

#### Händler-Ansicht	
Ich als Kunde über die Kategorisierung zu einer Ansicht eines Händlers in einer bestimmten Branche gelangen, bspw. "Garten & Holz Winkelmöller". Dort finde ich relevante Informationen zu Öffnungszeiten, Adresse, Versand- und Lieferbedingungen etc. Ich erfahre, ob ich via Mail, Telefon oder Formular Kontakt aufnehmen kann / muss.	

#### Produkte in der Händler-Ansicht	
Ich als Kunde kann in der Händleransicht einzelne Produkte des Händlers sehen. Zu den Produkten werden mir relevante Infos wie Preis, Beschreibung, Bild angezeigt (wenn verfügbar)

### Shopping List (Iteration II)	

#### Produkte sammeln	
ich als Kunde kann verschiedene Produkte markieren oder in den Warenkorb legen

### Produkte offline bestellen	
ich als Kunde kann die Liste mit meinen Wunsch-Produkten an den Händler übertragen. Dies geschieht bspw. via E-Mail.

Die Bezahlung findet ausschließlich im Nachgang statt. Die Gestaltung und das Wording im "Checkout" gehen eher in die Richtung "diese Produkte beim Händler anfragen" und nicht Richtung "Zahlungspflichtig bestellen"

### Checkout (Iteration III)	

#### Checkout	
Ich als Kunde kann direkt im Shop Produkte kaufen. Bezahlung und Versand werden (wie gewohnt) direkt im Shop abgewickelt.

### Organisation 

#### SC je Orga
Alle Organisationen bekommen einen eigenen SalesChannel, bspw. mit eigener Unter-URL oder sogar Domain	

#### Individuelle Orga Domains
Ich als Organisation kann mein Portal über eine eigene Domain bewerben / verlinken	

#### Deeplink	
Ich als Organisation kann von meiner eigenen Seite auf meinen SalesChannel verlinken	

#### Custom Look	
Ich als Organisation kann meinen Auftritt individuell gestalten, bspw. durch Theme, Farben, Logo