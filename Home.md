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

### Projects

Das Projekt selbst besteht aus drei Hauptkomponenten, die mit Shopware geeignet verbunden werden:
- Im Händler-Portal können sich Händler registrieren und Content einpflegen
- Im Käufer-Portal wird der Content entsprechend für Käufer dargestellt
Zusätzlich muss natürlich sichergestellt werden, dass alle Komponenten gehosted werden

#### Portal für Händler (Input)
- Landing Page, auf der sich Organisationen für die Platform bewerben können (ggf. Umsetzbar in Hubspot)
  - Ziel: eMail an Betreiber mit den Daten, sodass dieser die Organisation im Admin des Shops anlegen kann
  - Eine Organisation wird jeweils mit einem SalesChannel in Shopware abgebildet
- Registrierung eines Händlers an einer Organisation
  - Auswahl der Organisation bereits bei Registrierung (tbd)
  - Ziel: Login-Möglichkeit
- Login in das Portal als Händler
  - Definition des eigenen Profils inkl. Kontaktmöglichkeiten
  - Definition von Produkten und Dienstleistungen
- [Details im Wiki](portalAdministration)
- [Projekt in Github](https://github.com/shopware/portal/projects/1)

#### Portal für Käufer (Output)
- Übergeordnete Seite mit allen Organisationen (ggf. mit PLZ-Suche)
- Darstellen einer Organisation als Sales-Channel
- Darstellung des Händlerprofils und der Produkte
- [Details im Wiki](portalFront)
- [Projekt in Github](https://github.com/shopware/portal/projects/5)

#### Betrieb
- Die Platform muss geeignet gehostet und betrieben werden
- [Details im Wiki](portalOperations)
- [Projekt in Github](https://github.com/shopware/portal/projects/8)

### Side-Projects

Neben den Hauptprojekten gibt es weitere Side-Projects, die die Lösung beispielsweise komfortabler machen.

#### App
- Eigenständige App für Händler zur schnellen Produkt-Einpflege
- Login als Händer
- Neue Produkte anlegen (ggf. inkl. Nutzung der Kamera)
- [Details im Wiki](app)
- [Projekt in Github](https://github.com/shopware/portal/projects/7)

#### Delivery
- Organisation der Lieferkette
- [Details im Wiki](localDelivery)
- [Projekt in Github](https://github.com/shopware/portal/projects/4)

#### Service Bookings
- Händler können Service (Beratungen/Webinare) online anbieten
- [Details im Wiki](serviceBookings)
- [Projekt in Github](https://github.com/shopware/portal/projects/9)

#### Voucher Funding
- Möglichkeit der Bestellung von Gutscheinen bei Händlern
- Ggf. Möglichkeit der Spende
- [Details im Wiki](voucherFunding)
- [Projekt in Github](https://github.com/shopware/portal/projects/2)