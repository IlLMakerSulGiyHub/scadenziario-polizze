# Scadenziario polizze

Scadenziario assicurativo con ricerca per nome o targa, cartella cliente, documenti, promemoria ed export/import Excel.

- **App online:** pubblicata con GitHub Pages da `index.html`.
- **Dati:** database Supabase (regione UE, Francoforte), con accesso tramite login.
- **Chi può entrare:** solo le email nella tabella `utenti_autorizzati` di Supabase.
- **Versione offline:** aprendo la pagina con `?offline` in fondo all'indirizzo, i dati restano nel browser.

Il codice non contiene dati dei clienti. La chiave Supabase nella pagina è quella *pubblicabile*, fatta apposta per stare nel browser: i dati sono protetti dalle regole di accesso del database.
