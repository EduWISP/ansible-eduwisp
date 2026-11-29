# Changelog — ansible-eduwisp

## Non rilasciato / Unreleased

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
- Aggiornamento con un solo comando (`aggiorna.yml`): punto di ripristino, pagina di manutenzione, migrazioni, verifica e **ripristino automatico** in caso di errore, con avviso email (#9). / *One-command upgrade with restore point, maintenance page, verification and automatic rollback.*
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
