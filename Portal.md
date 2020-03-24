# Portal

## Zweck
Mit dem Portal möchten wir Komunen/Gemeinden/Städte (folglich Organisationen) und Händler unterstützen. Wir möchten Ihnen eine Möglichkeit bieten ihre Sichtbareit auch bei geschlossenen Läden zu erhalten und sie mit Käufern zusammen bringen.

### Eckpfeiler des Projekts
- Organisationen können sich im Portal über ein Portal anmelden und werden kann von dem Betreiber des Portals (Shopware) angelegt. 
- Händler können sich selbstständig registrieren und in einer Organisation anmelden
- Händler können sich einloggen und Produkte/Dienstleistungen wie auch sich selbst beschreiben
- Kunden können Händler der relevanten Organisation (zB der eigenen Stadt oder Komune) finden und kontaktieren
- Das Projekt basiert zum Teil auf Shopware und ist als Shopware6-Plugin realisiert (Fokus: Darstellung für Kunden)
- Zusätzlich existiert eine leichtgewichtigen Lösung "Mini-Admin" (Fokus: Administration durch Händler)

## Struktur des Projekts

### Portal Core

Der Portal Core stellt das Portal selbst dar und ist in ein Shopware-Plugin und eine leichtgewichtige Lösung zur Konfiguration des Content durch die Händler organisiert

#### "Mini-Admin"
- Landing Page, auf der sich Organisationen für die Platform bewerben können (ggf. Umsetzbar in Hubspot)
  - Ziel: eMail an Betreiber mit den Daten, sodass dieser die Organisation im Admin des Shops anlegen kann
  - Eine Organisation wird jeweils mit einem SalesChannel in Shopware abgebildet
- Registrierung eines Händlers an einer Organisation
  - Auswahl der Organisation bereits bei Registrierung (tbd)
  - Ziel: Login-Möglichkeit
- Login in den Mini-Admin als Händler
  - Definition des eigenen Profils inkl. Kontaktmöglichkeiten
  - Definition von Produkten und Dienstleistungen
- [Details zum Sub-Projekt Mini-Admin](subProjects/miniAdmin/miniAdmin.md)

#### Portal-Plugin
- Ausspielung der Organisationen (Sales-Channels)
- APIs zur Kommunikation durch den Mini-Admin
- [Details zum Sub-Projekt Portal-Plugin](subProjects/portalPlugin/portalPlugin.md)

### Sub-Projekte

### Lokaler Lieferdienst / Zustellung per Schüler & Freiwillige / Lokale Lieferung für Ältere

### Smartphone App oder PWA zum schnellen Artikel einstellen

- [Details zur App-Idee](/subProjects/app.md)

### Wer liefert Was LP für Gemeinden mit Händlerprofilen

### Ein Kunden Account über mehrere Shops

### Dienstleistungen & Virtuelle Produkte / Buchungssystem für Kostenfreie und Kostenpflichtige Beratungstermine durch lokale Einzelhändler
