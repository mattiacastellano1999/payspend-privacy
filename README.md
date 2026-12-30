# payspend-privacy
Norme sulla privacy ufficiali dell'applicazione Android PaySpend, pubblicate tramite GitHub Pages per la conformità con Google Play Store.


# Norme sulla Privacy di PaySpend

Ultimo aggiornamento: 30 dicembre 2026

Applicazione: PaySpend (com.aistudio.payspend.qvrkpm)

Titolare / Sviluppatore: Mattia Castellano

Contatto: [mattycast99@gmail.com]

Le presenti Norme sulla Privacy descrivono come l'applicazione Android PaySpend ("App") gestisce i dati e i permessi sul dispositivo dell'utente. PaySpend è progettata con approccio locale-first: la registrazione, l'analisi e l'archiviazione delle spese avvengono esclusivamente sul dispositivo dell'utente.

## 1. Dati raccolti e trattati
a) Accesso alle notifiche (NotificationListenerService)

Se l'utente abilita volontariamente l'Accesso alle Notifiche nelle impostazioni di Android, PaySpend legge in locale esclusivamente:

    Nome del pacchetto dell'app mittente (packageName)

    Titolo e testo della notifica (EXTRA_TITLE, EXTRA_TEXT, EXTRA_BIG_TEXT)

    Data e ora della notifica (postTime)

Finalità: individuare automaticamente le notifiche di pagamento (es. Google Pay, Apple Pay, app bancarie/wallet) per estrarre importo, valuta, esercente e metodo di pagamento, filtrare richieste OTP/pre-autorizzazioni e prevenire duplicati.

    Non vengono inviati a server esterni: il contenuto delle notifiche viene elaborato esclusivamente in locale sul dispositivo e non lascia mai il telefono.

    Blacklist: l'utente può escludere qualsiasi app dalla lettura tramite la funzione Blacklist integrata.

    Log locali: PaySpend mantiene un registro locale delle notifiche elaborate nella sezione Monitor (limitato agli ultimi 100 record visualizzati) per consentire il controllo e la gestione della blacklist.

b) Dati inseriti manualmente e preferenze

L'App salva localmente (tramite database Room/SQLite e SharedPreferences):

    Spese registrate (importo, valuta, esercente, categoria, data, note)

    Categorie personalizzate, budget mensili e parole chiave di auto-categorizzazione

    Valuta predefinita, lista delle app in blacklist e stato di completamento della guida iniziale (Onboarding)

c) Elenco app installate (<queries> Launcher)

PaySpend consulta localmente sul dispositivo l'elenco delle app con icona launcher al solo scopo di consentire all'utente di:

    selezionare facilmente le app da inserire nella Blacklist notifiche;

    mostrare nome e icona dell'app nei log della schermata Monitor o nelle categorie.

Tale elenco non viene trasmesso né condiviso con terze parti.

## 2. Permessi Android utilizzati
Permesso	Finalità	Obbligatorietà
Accesso alle Notifiche (BIND_NOTIFICATION_LISTENER_SERVICE)	Rilevare automaticamente le notifiche di pagamento per registrare le spese	Facoltativo (richiesto solo per il tracciamento automatico; l'app resta utilizzabile manualmente)
Notifiche (POST_NOTIFICATIONS, Android 13+)	Consentire all'app di mostrare eventuali avvisi di stato all'utente	Facoltativo
Internet (INTERNET)	Permesso di base dichiarato dal progetto Android; PaySpend non invia notifiche, spese né dati personali a server dello sviluppatore	Tecnico (di installazione)

## 3. Archiviazione, Backup e Sicurezza dei dati

    Archiviazione locale: tutti i dati finanziari, i log delle notifiche e le preferenze sono salvati esclusivamente nella memoria privata dell'app sul dispositivo dell'utente (payspend_database e payspend_preferences).

    Backup di Android: l'app ha il backup di sistema Android abilitato (allowBackup="true"). Qualora l'utente abbia attivo il backup sul proprio account Google o il trasferimento tra dispositivi, i dati dell'app potrebbero essere inclusi nel backup gestito direttamente dal sistema operativo Android e soggetto alle norme sulla privacy di Google.

    Nessun account richiesto: PaySpend non richiede registrazione, login o creazione di profili cloud.

## 4. Condivisione con terze parti e pubblicità

    PaySpend non vende, non affitta e non cede dati personali o finanziari a terze parti.

    PaySpend non mostra annunci pubblicitari e non integra reti di profilazione commerciale.

    Non vengono raccolti dati di posizione GPS, contatti, microfono, fotocamera o file multimediali.

## 5. Conservazione e cancellazione dei dati (Controllo utente)

L'utente mantiene in ogni momento il pieno controllo sui propri dati e può:

    Revocare l'Accesso alle Notifiche: da Impostazioni Android → App → Accesso speciale → Accesso alle notifiche → PaySpend.

    Cancellare i log notifiche: dalla sezione Monitor dell'app.

    Eliminare singole spese o categorie: direttamente dalle schermate Overview, Expenses e Categories.

    Eliminare tutti i dati: da Impostazioni Android → App → PaySpend → Spazio di archiviazione → Cancella dati oppure disinstallando l'app.

## 6. Privacy dei minori

PaySpend non è destinata a minori di 13 anni (o all'età minima prevista nel proprio Paese per il consenso digitale) e non raccoglie consapevolmente dati personali di minori.

## 7. Modifiche alle presenti Norme sulla Privacy

Le presenti Norme possono essere aggiornate in caso di introduzione di nuove funzionalità (ad esempio servizi cloud opzionali o sincronizzazione). Ogni modifica verrà pubblicata su questa pagina con la nuova data di "Ultimo aggiornamento".

## 8. Contatti

Per qualsiasi domanda, richiesta di chiarimento o segnalazione relativa alla privacy, è possibile contattare lo sviluppatore all'indirizzo:
Email: [mattycast99@gmail.com]
