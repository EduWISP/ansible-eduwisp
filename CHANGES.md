# Changelog — ansible-eduwisp

## 1.0.32

- Dashboard dei server: azione «Riavvia il server» e scheda «Registri» (ADR-0044, passo 3), agente `eduwisp-azione` versione 2 e chiavi `chiave-riavvia`, `chiave-registri`. L'elenco delle chiavi è in `eduwisp_dashboard_nomi_chiavi`. *Server dashboard: reboot and logs.*

## 1.0.31

- Amministrazione della scuola anche in inglese: istituti, classi, studenti, planimetrie e beacon (ADR-0049). *School administration in English.*

## 1.0.30

- Dashboard dei server anche in inglese; menu della lingua con il pulsante «Cambia» sempre visibile, perché la CSP blocca `onchange` (ADR-0049). *Dashboard in English; language menu works under the CSP.*

## 1.0.29

- Pagine del modulo utenti anche in inglese: accesso con il codice, sicurezza dell'account, nuova password, importazione dei comuni (ADR-0049). *Users module pages in English too.*

## 1.0.28

- Ogni server carica gli elenchi ufficiali dei comuni (ISTAT per gli attivi, ANPR per i soppressi) con `eduwisp_comuni --ufficiali` (`eduwisp_platform_comuni_ufficiali`). *Every server loads the official ISTAT and ANPR municipality lists.*

## Non rilasciato / Unreleased

- Rilascio 1.0.27: pacchetto `eduwisp-locales` con le traduzioni, `LocaleMiddleware`, lingue offerte e indirizzo `/i18n/` per il menu della lingua (ADR-0049), solo con `eduwisp_platform_lingue`; registrazione dei genitori con dati anagrafici e codice fiscale; elenco dei comuni (con `eduwisp_platform_comuni` la demo carica l'esempio). / *Release 1.0.27: translations, language menu, parent sign-up details, municipality list.*

- Collegare un server al backup dalla dashboard (ADR-0044): chiave `gestione-collega` sui server di scuola e famiglia, legata a `eduwisp-gestione collega`; la dashboard crea anche le chiavi `gestione-backup` e `gestione-collega`. / *Link servers to the backup from the dashboard.*

- Irrobustimento (Lynis): assemblatore solo per root (HRDN-7222). Il driver delle chiavette USB resta attivo, come richiesto. / *Hardening for Lynis; USB storage stays enabled.*

- Piattaforma 1.0.25. Dashboard, scheda «Gestione»: agente `eduwisp-gestione` e chiavi `gestione-proxy` (proxy) e `gestione-certificato` (scuola e famiglia), legate al solo comando della loro funzione. / *Dashboard “Management” tab: new agent and keys.*

- **La console diventa la «dashboard dei server»**, anche nei nomi tecnici: variabili `eduwisp_dashboard_*`, file `dashboard_agente.yml`, cartella degli agenti `/var/lib/eduwisp-dashboard`. / *The console becomes the server dashboard, technical names included.*

- Console: il servizio web parte anche prima che esista la cartella in memoria della chiave sbloccata, e riparte quando viene creata (prima installazione dalla ISO).

- Console: tolte dai server tutte le chiavi della console che non sono quelle attuali, anche dopo una reinstallazione allo stesso indirizzo.

- Console (ADR-0044): quando la console cambia indirizzo, le sue vecchie chiavi vengono tolte dai server.

- Istanza della console dei server (ADR-0044, `eduwisp_console_instance`): solo utenti, registro e console, solo dalle reti di amministrazione; chiavi della console (portate o generate, «reinstalla» cifrata), chiave dei rilasci, cartella delle ISO, elenco dei server da `eduwisp_console_server`, timer di lettura dello stato (5 minuti) e delle operazioni programmate (ogni minuto). Rilascio 1.0.23 con il modulo eduwisp-console, mai installato su scuola o famiglia.

- `eduwisp-backup elenco` e `eduwisp-backup ripristina [BACKUP]`: copia dello stato attuale, manutenzione, ripristino di database, chiavi dell'istanza (`cipher_key`, `secret_key`), `media` e `privato`, migrazioni, verifica, ritorno automatico allo stato di prima. Agente `eduwisp-ripristina` per la console (chiave `ripristina`) e agente di stato v3. / *Backup restore command and console agent.*

- Console, passo 3: agente `eduwisp-reinstalla`, chiave pubblica dei rilasci in `/usr/share/eduwisp/chiave-rilasci.gpg` e chiave «reinstalla». / *Console step 3: reinstall agent and release key.*
- Console dei server, passo 2 (ADR-0044): agente `eduwisp-azione`, unità `eduwisp-console-aggiorna.service` e chiavi delle azioni (`eduwisp_console_chiavi_azioni`), ognuna legata alla sua sola azione e installata solo se l'azione ha senso su questo server. / *Console step 2: per-action forced-command keys.*
- Rilascio 1.0.22: la scuola ad albero diventa l'interfaccia principale del portale, anche per le famiglie.

- Collezioni Ansible prese dai repository git ufficiali con la versione fissata, non più da Ansible Galaxy (che a volte non risponde). / *Collections from their git repositories, pinned.*

- Agente di stato per la console dei server (ADR-0044): `/usr/local/sbin/eduwisp-stato`, e, se impostate `eduwisp_console_chiave_stato` e `eduwisp_console_indirizzo`, la chiave della console in `authorized_keys` di root legata al solo comando di stato e al solo indirizzo della console. / *Console status agent with a forced-command key.*

- Piattaforma **1.0.13** con le notifiche immediate.
- Notifiche immediate (ADR-0046): ntfy dal pacchetto Debian, solo in locale, raggiungibile su `https://<sito>/push/`; scrive solo il server EduWISP, con una password generata per macchina. Servizio isolato con systemd. / *Immediate notifications with a local ntfy server.*

- Piattaforma **1.0.12**: eduwisp-family con le regole principali modificabili dal pannello web del genitore. / *Platform 1.0.12: main rules editable from the parent web panel.*

- Rilascio 1.0.11 della piattaforma: pannello web del genitore ad albero (`/genitore/`, ADR-0044) e correzione CSRF delle pagine di accesso.

- nginx: pochi tentativi anche per l'accesso al pannello web del genitore (`/genitore/accedi/`) e per il codice di verifica (`/accesso/codice/`).

- L'aggiornamento ora ricopia anche gli APK delle app (studente, figlio, DPC): prima andavano copiati a mano.

- Rilascio 1.0.10 della piattaforma: SOS a scuola con la zona sulla pianta (ADR-0045).
- Rilascio 1.0.9 della piattaforma: segnalazioni dei genitori dal portale e docenti con incarico sulla sezione (ADR-0043).

- Rilascio 1.0.8 della piattaforma: eduwisp-family con la richiesta di aiuto del figlio (ADR-0043).

- Rilascio 1.0.7: modulo eduwisp-wellbeing (segnalazioni, ADR-0043) nelle istanze della scuola, con la cancellazione giornaliera delle segnalazioni scadute.

- Rilascio 1.0.6 della piattaforma: planimetrie e beacon nel modulo scuola (ADR-0043). / *Platform release 1.0.6: floor plans and beacons in the school module.*

- Dati di esempio con la planimetria del piano terra, zone poco sorvegliate e 11 beacon (ADR-0043), se `eduwisp-school` la supporta; `poppler-utils` per importare le planimetrie in PDF. / *Demo floor plan with zones and beacons.*

- Rafforzamento oltre Lynis 80 (85 su demo e family): password robuste (passwdqc), rkhunter, debsums settimanale, AIDE con SHA-512, permessi più stretti su cron, SSH e PostgreSQL, round SHA in login.defs, `dev.tty.ldisc_autoload=0`, SSH `MaxSessions 2` e `TCPKeepAlive no`, cifrari TLS di nginx «intermediate» di Mozilla, `jail.local` di fail2ban. Nuova `eduwisp_remote_log_host`: copia dei log di sicurezza su un altro server, con TLS. / Hardening beyond Lynis 80 (85 on demo and family), plus optional remote copy of security logs over TLS.

- Piattaforma **1.0.5**: verifica in due passaggi dal browser, con la pagina «Sicurezza» e il codice chiesto anche dalle amministrazioni senza portale (ADR-0025). Con `eduwisp_platform_web_2fa` il progetto include le pagine del modulo base e, senza portale, `LOGIN_URL` porta all'accesso dell'amministrazione. / *Platform 1.0.5: two-step verification from the browser.*
- Rafforzamento suggerito da Lynis (da 75–76 a 80/100): moduli del kernel non usati spenti (dccp, rds, sctp, tipc, firewire), debsums, apt-show-versions, libpam-tmpdir, acct e sysstat, costo di yescrypt 8, avviso legale in `/etc/issue` e `/etc/issue.net`, SSH senza inoltro di porte e con log dettagliato, pulizia dei pacchetti rimossi. La memoria USB resta permessa (chiavetta delle risposte). / *Lynis-suggested hardening (75–76 → 80/100).*

- Filtro web: le liste si rigenerano anche dopo un aggiornamento del database, così le categorie nuove arrivano subito e non al giro settimanale. / *Web filter lists are rebuilt after a database upgrade too.*

- Piattaforma **1.0.4**: eduwisp-family con la categoria silenziosa «pubblicità e tracciamento» del filtro web (ADR-0042, lista HaGeZi Multi LIGHT, GPL-3.0) e le funzioni dichiarate dai dispositivi. / *Platform 1.0.4: silent «ads and tracking» web filter category and device-declared features.*

- Backup: nuova variabile `eduwisp_backup_passphrase`. Se impostata dal vault, il ruolo scrive quella passphrase invece di generarne una nuova: dopo una reinstallazione l'archivio remoto resta leggibile senza passi a mano. / *New `eduwisp_backup_passphrase`: after a reinstall the existing remote archive stays readable.*

- Piattaforma **1.0.3**: eduwisp-family con i dati per il QR della prima accensione (ADR-0039) e i siti di aiuto mai bloccati dal filtro web. / *Platform 1.0.3: first-boot QR data and help sites never blocked.*

- **Monit per istanza:** la parte comune (posta, sistema, servizi di sistema) va in `/etc/monit/conf.d/eduwisp-sistema`, servizi e sito di ogni istanza in `/etc/monit/conf.d/<istanza>`. Prima i nomi `eduwisp`, `eduwisp-worker` ed `eduwisp-beat` erano fissi: sui server della ISO (`school`, `family`) Monit li dava sempre guasti, e la seconda istanza della demo non era sorvegliata. Applicato a demo e family. / *Per-instance Monit configuration.*

- `eduwisp_android_family_app_signature_checksum`: con l'APK dell'app del figlio pubblicato, abilita il QR della prima accensione nell'app Genitore (ADR-0039, `EDUWISP_FAMILY_CHILD_APP`). / *Enables the device-owner provisioning QR.*

- Piattaforma **1.0.2**: eduwisp-family con i filtri web per età (ADR-0042). / *Platform 1.0.2: age-based web filters.*

- **Filtri web per età** (ADR-0042): sulle istanze con il controllo familiare il server scarica le liste UT1 alla prima installazione e poi una volta alla settimana (celery), in `filtro-web/liste`. Senza internet il ruolo non si ferma. Si spegne con `eduwisp_family_web_filter: false`; la fonte si cambia con `eduwisp_family_web_lists_url`. / *Age-based web filters: weekly UT1 list download on family instances.*

- Certificati (ADR-0030): la chiave di deposito del primario finiva in `authorized_keys` con `from=\"…\"` (barre comprese) e SSH scartava la riga, quindi il certificato non arrivava. / *ACME deploy key options were written with literal backslashes and ignored by SSH.*

- L'amministratore EduWISP si può creare anche dall'**impronta Django** della password (`pbkdf2_sha256$…`) invece che dalla password in chiaro: serve all'installazione automatica della ISO (ADR-0041), le cui risposte non contengono password. / *The EduWISP admin can be created from a Django password hash, for the ISO's unattended install (ADR-0041).*

- Rilascio `1.0.1` della piattaforma: **blocco dell'account dopo troppe password sbagliate** (ADR-0040, `eduwisp-users`). Con `eduwisp_login_lock_attempts` (5 dove c'è il controllo familiare e l'SMTP, altrimenti 0) l'account si blocca finché il titolare non sceglie una nuova password dal link per email; `settings.py` usa il backend `eduwisp_users.blocco.Backend` e `urls.py` monta `password/nuova/` solo con un rilascio che lo prevede (`eduwisp_platform_login_lock`). nginx limita le richieste su `/password/nuova/` e non le registra. Default `eduwisp_platform_release` portato a `1.0.1`. / *Platform release 1.0.1: account lock after too many wrong passwords (ADR-0040), unlocked from an emailed link; default release set to 1.0.1.*
- **Aggiornamento con più istanze** (ADR-0036): la procedura `upgrade.yml` fermava, riavviava e verificava servizi dai nomi fissi (`eduwisp`, `eduwisp-worker`, `eduwisp-beat`), che sui server installati dalla ISO (istanze `school` e `family`) non esistono: nessuno di quei server si poteva aggiornare. Ora usa i nomi dell'istanza; i punti di ripristino stanno in `/var/backups/<istanza>/aggiornamenti` (nella parte cifrata, sui server della ISO). La password SMTP si scrive anche durante l'aggiornamento (`tasks/smtp_password.yml`): il nuovo `settings.py` la legge all'avvio. / *Upgrade now works with named instances (school/family); restore points per instance; SMTP password written before the new settings.py.*
- **Backup con più istanze**: percorsi predefiniti dell'istanza (`eduwisp_etc`, `eduwisp_home/media`, `eduwisp_var/privato`) invece di `/etc/eduwisp` e `/opt/eduwisp/media`, che sui server della ISO mancavano: il backup finiva con errore ogni notte. I dump del database passano da `eduwisp_backup_work_dir` (`/var/backups/<istanza>/dump`, nella parte cifrata) invece che dal disco di sistema non cifrato; la prova di ripristino estrae lì e controlla tutti i database dell'archivio. Con l'istanza `eduwisp` i percorsi restano quelli di prima. Nome degli archivi con i secondi: due backup nello stesso minuto (per esempio quello manuale e quello dell'aggiornamento) fallivano con «already exists». / *Backup paths follow the instance; database dumps no longer touch the unencrypted system disk; restore test checks every database.*
- Rilascio `1.0.0` della piattaforma (ancora in prova, solo dati di esempio): rispetto a `1.0.0-beta.1` aggiunge la **registrazione dei genitori** (ADR-0038, `eduwisp-family`, spenta di default) e il test che la scuola non vede il controllo familiare (ADR-0024); `eduwisp-users` accetta Django fino a 6.1, la piattaforma resta su 5.2. Default `eduwisp_platform_release` portato a `1.0.0`. Numerazione SemVer normale: lo stato di prova si dice a parole, non nel numero. / *Platform release 1.0.0 (still a trial, sample data only): adds parent self-registration (ADR-0038, off by default); default release set to 1.0.0.*
- **Registrazione dei genitori** (ADR-0038, `eduwisp-family`): `eduwisp_family_signup` (spenta di default) e, solo negli ambienti di prova, `eduwisp_family_signup_show_link`. nginx limita le richieste su `/registrati/` e non le registra (il link contiene un token monouso). Email dell'applicazione via SMTP quando `eduwisp_smtp_host`/`_password` sono impostati: la password sta in `{{ eduwisp_etc }}/smtp_password` (0640), mai in `settings.py`; `ADMINS` dal destinatario degli avvisi. Un controllo impedisce la registrazione senza modo di spedire i link e il link a schermo fuori dagli ambienti di prova. / *Parent self-registration settings, SMTP for application email (password in a file), nginx rate limit on /registrati/.*
- CrowdSec: la modalità simulazione/applicazione si imposta solo se cambia; prima il task risultava sempre modificato e riavviava CrowdSec a ogni esecuzione. / *CrowdSec: simulation mode set only when it differs, no restart on every run.*
- CrowdSec (ADR-0037): con `eduwisp_crowdsec_lapi_edge` la LAPI locale si apre al bouncer di bordo del reverse proxy — ascolta sulla LAN, porta 8080 aperta nel firewall solo a `eduwisp_proxy_addresses`, chiave del bouncer registrata da `eduwisp_crowdsec_register_bouncers`. Il firewall non fa più `flush ruleset` e viene ricaricato invece che riavviato (lo stop del servizio svuota tutto): ricrea solo la propria tabella, così le tabelle di fail2ban e del bouncer locale sopravvivono alle ricariche. / *CrowdSec (ADR-0037): optional LAPI opening to the edge bouncer, port 8080 only from the proxy; firewall reload no longer wipes other tables.*
- Il playbook di esempio dell'aggiornamento si chiama ora `examples/upgrade.yml` (prima `aggiorna.yml`): i nomi tecnici restano in inglese, le descrizioni in italiano. / *The example upgrade playbook is now `examples/upgrade.yml` (was `aggiorna.yml`).*
- Verifica dopo l'aggiornamento coerente con i moduli installati: su un'istanza solo-famiglia non si controlla più `/api/protocol/v0/policy` (assente, dava 404 e falso rollback); `/api/app/v1/io` si verifica anche con la famiglia. / *Post-upgrade verification matches installed modules: family-only instances no longer check the device-protocol endpoint.*
- Rilascio `1.0.0-beta.1`: prima beta della piattaforma, con la separazione «progetti distinti» (ADR-0031). Con `eduwisp_family_instance_separate` si installano solo i moduli del controllo familiare (`eduwisp_family_moduli`: utils, users, family) e famiglia serve da sé l'accesso dell'app; `/amministrazione/` mostra solo la famiglia. Default `eduwisp_platform_release` portato a `1.0.0-beta.1`. / *Release 1.0.0-beta.1: first beta, with the family/school separation (ADR-0031); separate family instances install only the family modules and serve their own app login.*
- `eduwisp_family_indirizzi_file`: indice locale degli indirizzi (OpenStreetMap) copiato sul server famiglia, per mostrare via e numero civico della posizione senza mandare le coordinate fuori. / *Local OpenStreetMap address index for the family server.*
- Creazione del repository (fase di progettazione). / *Repository created (design phase).*
- Licenza AGPL-3.0-or-later con termini aggiuntivi (sezione 7), publiccode.yml e controllo DCO. / *AGPL-3.0-or-later licence with additional terms, publiccode.yml and DCO check.*
- Prototipo v0: ruolo per Debian 13 con applicazione, PostgreSQL, nginx/TLS, firewall nftables, fail2ban, Suricata, AIDE, auditd e hardening. / *v0 prototype: Debian 13 role with app, PostgreSQL, nginx/TLS, nftables, fail2ban, Suricata, AIDE, auditd and hardening.*
- Valkey e Celery (worker e beat) per le attività in background (ADR-0016, #5). / *Valkey and Celery worker/beat (ADR-0016).*
- Backup con BorgBackup e prova di ripristino mensile (ADR-0016, #6). / *BorgBackup backups with monthly restore test.*
- Monitoraggio con Monit, avvisi via email (msmtp), avviso sui fallimenti dei backup, riepilogo quotidiano di sicurezza (#7). / *Monit monitoring, email alerts, backup failure alerts, daily security summary.*
- Amministratore gestito da Ansible con password dal vault. / *Admin account managed from the vault.*
- Limiti di richieste su nginx e conservazione dei log a 90 giorni al massimo (#8). / *nginx rate limiting and 90-day log retention.*
- Rilascio della piattaforma 0.1.0 con le versioni dei moduli fissate per commit; il ruolo non aggiorna più i moduli da solo. / *Platform release 0.1.0 pinning module commits; the role no longer upgrades modules implicitly.*
- Backup remoto sul server di backup dedicato (ADR-0017, #6), documentato; Monit: socket di controllo limitato a root (`allow root` funzionava solo se il DNS risolveva il nome «root»). / *Remote backups to the dedicated backup server; Monit control socket fix.*
- Dati di esempio per la demo: liceo scientifico inventato con 6 sezioni e 5 anni (30 classi), studenti, docenti, incarichi e tablet; solo in ambienti di prova. / *Demo data: made-up scientific high school, test environments only.*
- Rilascio 0.2.0: aggiunge `eduwisp-utils` con l'endpoint `/health/`, usato da Monit e dalla verifica dell'aggiornamento (eduwisp-utils#3). / *Release 0.2.0 adds `/health/`, used by Monit and upgrade checks.*
- I servizi dell'applicazione non si fermano più quando PostgreSQL o Valkey si riavviano (`Wants=` al posto di `Requires=`): prima restavano spenti. / *App services no longer stop (and stay down) when PostgreSQL or Valkey restart.*
- Aggiornamento con un solo comando (`upgrade.yml`): punto di ripristino, pagina di manutenzione, migrazioni, verifica e **ripristino automatico** in caso di errore, con avviso email (#9). / *One-command upgrade with restore point, maintenance page, verification and automatic rollback.*
- Rilascio 0.3.0: famiglie, registro delle operazioni (eduwisp-audit) e interfaccia per ruoli con «vedi come» in sola lettura (eduwisp-portal), ADR-0018; limite di richieste su `/accedi/`; i dati della demo includono le famiglie. / *Release 0.3.0: families, audit log and role-based portal with read-only view-as (ADR-0018); demo data includes families.*
- Rilascio 0.4.0: studenti maggiorenni, accesso dei familiari solo con il loro consenso dal tablet (ADR-0018); dati della demo con date della maggiore età e scelte. / *Release 0.4.0: adult students' family-access consent; demo data updated.*
- Rilascio 0.5.0: app consentite e sblocchi temporanei dei docenti (eduwisp-apps, ADR-0019); catalogo di esempio nella demo con l'elenco attivo. / *Release 0.5.0: app allowlist; demo catalogue.*
- Rilascio 0.6.0: elenco unico con la spunta «obbligatoria», loghi e installazione silenziosa degli APK (ADR-0020); cartelle per loghi (serviti da nginx, solo immagini) e APK (privati, inclusi nei backup); caricamenti fino a 300 MB nel catalogo. / *Release 0.6.0: required flag, logos, silent APK install.*
- Rilascio 0.7.0: richieste di app dal tablet, parere della famiglia, decisione motivata del docente e app per il singolo studente (ADR-0021); esempi nella demo. / *Release 0.7.0: app requests and per-student apps.*
- Rilascio 0.7.1: pubblicazione dell'APK firmato del DPC in `/dpc/` per la registrazione con il QR code (controllo dell'impronta della firma); QR con app di sistema mantenute, lingua e fuso orario. / *Release 0.7.1: signed DPC APK published for QR enrollment.*
- Rilascio 0.8.0: API per le app mobili (eduwisp-api, ADR-0022); limite di tentativi su `/api/app/v1/accedi`; verifica dell'aggiornamento anche sull'API. / *Release 0.8.0: mobile app API.*
- Rilascio 0.9.0: data di nascita degli studenti al posto della data della maggiore età (soglie dei 14 e dei 18 anni, ADR-0018; la migrazione la ricava dai dati già salvati); API per l'app della famiglia (dettaglio del figlio, pareri da dare, maggiorenni senza consenso); demo con alcuni ripetenti. / *Release 0.9.0: student date of birth, family app API.*
- Rilascio 0.9.1: app consentite della classe senza doppioni (eduwisp-apps#7); parere già dato dal familiare nell'API (eduwisp-api#2); demo: i fratelli hanno nomi diversi. / *Release 0.9.1: no duplicate allowed apps, own opinion in the API, demo sibling names.*
- Rilascio 0.10.0: esito delle richieste di app nella policy del tablet per l'app dello studente, con la motivazione del docente e il parere della famiglia sì/no (ADR-0023); avviso al docente nel portale. / *Release 0.10.0: request outcome for the student app.*
- Rilascio 0.10.1: app EduWISP Studente installata dal DPC su ogni tablet Android; nuova variabile `eduwisp_android_student_app_apk` con l'APK firmato con la chiave del DPC, copiato in modo privato (non servito da nginx: lo scaricano solo i tablet registrati) (ADR-0023). / *Release 0.10.1: student app installed by the DPC.*
- Rilascio 0.10.2: il DPC pubblicato per il QR code (`eduwisp_android_dpc_apk`) aggiorna anche i tablet già registrati (`EDUWISP_DPC_APK`, eduwisp-apps#10). / *Release 0.10.2: the DPC updates itself.*
- Rilascio 0.11.0: controllo familiare completo (`eduwisp-family`, ADR-0024) con limite sui codici di collegamento, controlli periodici con Celery Beat, proxy con cache delle tessere della mappa su `/tiles/`, APK dell'app del figlio in `/app/`, dati fittizi per l'utente `demo`; tolto dal repository un file compilato di Python. / *Release 0.11.0: full family control with pairing rate limit, periodic checks, cached map-tile proxy, child app APK and demo data.*
- Rilascio 0.11.1: secondo genitore nel controllo familiare (codice di invito), con limite di tentativi su `/api/family/v1/inviti/accetta`; la scuola non vede mai i dati del controllo familiare: nessun registro di nginx per tessere della mappa e telefoni dei figli, installazione rifiutata sul server della scuola fuori dagli ambienti di prova (`eduwisp_family_instance_separate`). / *Release 0.11.1: second parent; the school never sees family control data (no access logs for map tiles and child phones, installation refused on the school server outside test environments).*
- Rilascio 0.12.0, sicurezza (ADR-0025): chiave di cifratura dei campi sensibili generata sul server (`/etc/eduwisp/cipher_key`, inclusa nel backup cifrato; tenerne una copia fuori dal server), verifica in due passaggi con limite di tentativi su `/api/app/v1/accedi/codice` e `/accedi/codice/`, amministrazione raggiungibile solo dall'accesso del portale; dati della demo con la posizione cifrata. / *Release 0.12.0: field-encryption key, rate-limited two-step sign-in, admin login only through the portal.*
- Rilascio 0.13.0: controllo familiare con app, luoghi e posizione in tempo reale (ADR-0026, ADR-0027), registrazione dal tablet, account bloccati, fotocamera e galleria in partenza (ADR-0028), vicepreside. Il blocco delle chiamate (ADR-0029) non è compreso. / *Release 0.13.0: family control with apps, places and live location, self-assignment, locked accounts, deputy head. Call blocking not included.*
- Reverse proxy con TLS passante (ADR-0030): `eduwisp_proxy_addresses`, `eduwisp_proxy_port` ed `eduwisp_proxy_only`; senza queste variabili non cambia nulla. / *Optional TLS passthrough reverse proxy support.*
- `eduwisp_ssh_admin_only`: SSH solo dalle reti di amministrazione (di base spenta). / *Optional: SSH only from the admin networks.*
