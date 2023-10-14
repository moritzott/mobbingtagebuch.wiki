# Eingesetzte Werkzeuge

- Angular 15 als Framework mit CSS
- [Google Material Icons](https://www.npmjs.com/package/material-icons) => [verfügbare Icons](https://marella.me/material-icons/demo/)
- Bulma CSS

# Angular-Module
- core: Global von allen Modulen genutzte Komponenten, Services etc.
- shared: alle geteilten Seiten, Komponenten, Services -> in nicht allen Modulen geteilt aber in ein paar.
- home: Startseite
- report: /new, /edit, /read, /delete
- reports: Übersicht über die verschiedenen Berichte
- transfer: Import/Export von Berichten, PDF
- settings: Einstellungen wie Sprache, Authentifizierung etc.
- info: about, contact, imprint, faq, 

# Interfaces

- project (reports, languageSettings, auth, pw)
- report
- person (erst in späterer Version!)
- authToken (hash: string, reset: string)



# Services
- Zentraler Singleton-Service mit Behaviour-Subject für die Berichte (report)
- Service für Authentifizierung und Setzen von Token -> Hash wird gespeichert, nicht PW!