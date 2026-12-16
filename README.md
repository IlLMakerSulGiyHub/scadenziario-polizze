# Scadenziario polizze

Scadenziario assicurativo con ricerca per nome o targa, cartella cliente, documenti, promemoria ed export/import Excel.

- **App online:** pubblicata con GitHub Pages da `index.html`.
- **Dati:** database Supabase (regione UE, Francoforte), con accesso tramite login.
- **Chi può entrare:** solo le email nella tabella `utenti_autorizzati` di Supabase.
- **Versione offline:** aprendo la pagina con `?offline` in fondo all'indirizzo, i dati restano nel browser.

Il codice non contiene dati dei clienti. La chiave Supabase nella pagina è quella *pubblicabile*, fatta apposta per stare nel browser: i dati sono protetti dalle regole di accesso del database.

## Backup

- Ogni venerdì alle 17:00 UTC un job `pg_cron` (`backup-settimanale`) salva una copia di `clienti` e `impostazioni` nella tabella `privato.backup` (si tengono 26 copie settimanali) e chiama la edge function `backup-telegram`, che manda nella chat del bot il file `.json` e uno ZIP con tutti i documenti del bucket.
- Nell'app, il pulsante **Backup** elenca le copie, permette di scaricarle e di ripristinarle (anche da un file `.json`). Prima di ogni ripristino viene salvata una copia dello stato attuale.
