# Portal

## Zweck
Mit dem Portal möchten wir Komunen/Gemeinden/Städte (nachfolgend "Organisationen") und Händler unterstützen. Wir möchten Ihnen eine Möglichkeit bieten, ihre Sichtbareit auch bei geschlossenen Läden zu erhalten und sie mit Käufern zusammen bringen.

### Eckpfeiler des Projekts
- Organisationen können sich im Portal über ein Portal anmelden und werden kann von dem Betreiber des Portals (Shopware) angelegt. 
- Händler können sich selbstständig registrieren und in einer Organisation anmelden
- Händler können sich einloggen und Produkte/Dienstleistungen wie auch sich selbst beschreiben
- Kunden können Händler der relevanten Organisation (zB der eigenen Stadt oder Komune) finden und kontaktieren
- Das Projekt basiert zum Teil auf Shopware und ist als Shopware6-Plugin realisiert (Fokus: Darstellung für Kunden)
- Zusätzlich existiert eine leichtgewichtigen Lösung "Mini-Admin" (Fokus: Administration durch Händler)

### Projekte

Der Portal Core stellt das Portal selbst dar und ist in ein Shopware-Plugin und eine leichtgewichtige Lösung zur Konfiguration des Content durch die Händler organisiert

#### Platform
- Ausspielung der Organisationen (Sales-Channels)
- APIs zur Kommunikation durch den Mini-Admin
- [Details im Wiki](platform)
- [Projekt in Github](https://github.com/shopware/portal/projects/1)

#### Administration
- Landing Page, auf der sich Organisationen für die Platform bewerben können (ggf. Umsetzbar in Hubspot)
  - Ziel: eMail an Betreiber mit den Daten, sodass dieser die Organisation im Admin des Shops anlegen kann
  - Eine Organisation wird jeweils mit einem SalesChannel in Shopware abgebildet
- Registrierung eines Händlers an einer Organisation
  - Auswahl der Organisation bereits bei Registrierung (tbd)
  - Ziel: Login-Möglichkeit
- Login in den Mini-Admin als Händler
  - Definition des eigenen Profils inkl. Kontaktmöglichkeiten
  - Definition von Produkten und Dienstleistungen
- [Details im Wiki](portalAdministration)
- [Projekt in Github](https://github.com/shopware/portal/projects/1)

#### Front
- Darstellung aller Organisationen, Händler und Produkte
- [Details im Wiki](portalFront)
- [Projekt in Github](https://github.com/shopware/portal/projects/5)

#### App
- Login als Händer
- Möglichkeit schnell und einfach Bilder hochzuladen
- [Details im Wiki](app)
- [Projekt in Github](https://github.com/shopware/portal/projects/7)

#### Delivery
- Lieferkette
- [Details im Wiki](localDelivery)
- [Projekt in Github](https://github.com/shopware/portal/projects/4)