> [!WARNING]
> ### Questo è un fork dell'app [originale](https://github.com/Divested-Mobile/Hypatia) (abbandonata) di DivestOS.
> ### Questo repository ([Jdont9/Asclepios](https://github.com/Jdont9/Asclepios)) è **Asclépios AV**, il mio fork personale di [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), vedi [Modifiche in questo fork](#modifiche-in-questo-fork-490).

![Banner](./fastlane/metadata/android/en-US/images/featureGraphic.png)

Asclépios AV
============
_Un fork di [Hypatia](https://github.com/MaintainTeam/Hypatia), creato originariamente da Divested Computing Group._

Panoramica
----------
Asclépios AV è un fork di Hypatia, il primo scanner di malware FOSS al mondo per Android. Funziona con database di firme in stile ClamAV.

<!-- [<img src="https://fdroid.gitlab.io/artwork/badge/get-it-on.png"
     alt="Get it on F-Droid"
     height="80">](https://f-droid.org/packages/us.spotco.malwarescanner/) -->
[<img src="./graphics/translation-status.png"
     alt="Stato delle traduzioni: 323 stringhe, 28 lingue, 100% tradotto"
     height="66">](./app/src/main/res)

Altre lingue: [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Polski](README.pl.md) · [Türkçe](README.tr.md)

Assistenza dell'IA
------------------

Uso [Claude](https://claude.ai) (l'assistente IA di Anthropic) per scrivere e aggiornare il codice di questo fork e per tradurne le stringhe e i file README. Le traduzioni fatte così potrebbero non essere state riviste da madrelingua: le correzioni sono benvenute.

<a id="changes"></a>
Modifiche in questo fork (4.9.1)
--------------------------------
Asclépios AV (id applicazione `fr.jd.asclepios`) è [il mio fork personale](https://github.com/Jdont9/Asclepios) di [MaintainTeam/Hypatia](https://github.com/MaintainTeam/Hypatia), a sua volta un fork dell'app abbandonata [Divested-Mobile/Hypatia](https://github.com/Divested-Mobile/Hypatia). Gli APK firmati sono nella [pagina delle release](https://github.com/Jdont9/Asclepios/releases). Rispetto allo `stable` originale (3.18):

- **Controllo dei link e aggiornamento manuale (4.9.1):** condividi un link con Asclépios, oppure scegli *Analizza un link* nel menu della schermata principale, per controllarne il dominio nel database locale (senza autorizzazione di accessibilità, non viene inviato nulla). Dal risultato puoi aprire nel browser la pagina VirusTotal del dominio. Viene controllato solo il dominio; link abbreviati e reindirizzamenti non vengono seguiti. Nella schermata principale, toccando l’icona del riquadro dell’ultimo aggiornamento si aggiornano i database, sulle reti consentite nelle impostazioni di aggiornamento.
- **Indizi di codice nascosto (4.9.1):** nei file APK e nelle app installate che non provengono da uno store noto si cercano codice camuffato da immagine o file di dati e componenti dichiarati ma assenti dal codice DEX (possibile packer). Aumentano solo il punteggio di rischio, perché anche app legittime usano packer.
- **Traduzioni (tutte le lingue complete):** tutte le stringhe dell'app sono ora tradotte in tutte le 27 lingue (afrikaans, arabo, bulgaro, cinese semplificato e tradizionale, croato, ceco, estone, finlandese, francese, galiziano, tedesco, greco, ebraico, indonesiano, italiano, giapponese, polacco, portoghese e portoghese del Brasile, rumeno, russo, slovacco, spagnolo, tamil, turco, ucraino), invece di 80-95 stringhe su 323 per la maggior parte. Il badge delle traduzioni è ora generato da questo repository (`graphics/translation-status.png`) invece che dal progetto Weblate dell'Hypatia originale, e il badge IzzyOnDroid (Hypatia originale) è stato rimosso. Il README è disponibile in francese, tedesco, spagnolo, italiano, polacco e turco ed è mantenuto sincronizzato con questo.
- **Ricerca NSRL online (4.9.0, facoltativa, disattivata di default, nessun consumo extra di batteria):** Impostazioni → Avanzate → *Ricerca NSRL online* chiede all'API di [HashScanner](https://www.hashscanner.com/api) se un file appena rilevato è catalogato nell'NSRL del NIST (oltre 1,5 miliardi di hash di file noti), senza nulla da importare. Serve la tua chiave API di HashScanner (basta un account gratuito), salvata cifrata con il Keystore di Android; un pulsante *Prova* la verifica. Solo lo SHA-256 di un file che i database di firme hanno appena segnalato viene inviato via https (mai il file, e niente del tutto finché non viene rilevato nulla). Le risposte vengono memorizzate sul dispositivo per le scansioni successive, un 429 (limite di richieste o quota mensile) mette in pausa le ricerche per un po', e l'impostazione Tor/Orbot viene rispettata. Una corrispondenza **non** mette il file nella whitelist, perché l'NSRL dice solo «catalogato», non «sicuro»: il rilevamento resta nell'elenco e nella notifica, con una riga «Noto all'NSRL del NIST: …» per aiutarti a decidere. Corretto anche il link al tutorial NSRL nell'app, che non apriva il tutorial.
- **Download temporanei (4.8.2):** il monitoraggio degli APK ignora i file Android che iniziano con `.pending-` durante il download, evitando notifiche premature di controllo APK. Il file finale resta idoneo al controllo quando viene ricevuto un evento del file; la scansione antivirus in tempo reale resta invariata. Anche i file che terminano con `.part` o `.crdownload` non sono considerati APK installabili.
- **Correzione del numero di firme (4.8.1):** il numero di firme nella schermata iniziale veniva tagliato a destra (mancava l'ultima cifra). Il testo ora si riduce automaticamente per stare nel suo riquadro. Dipendenze aggiornate (Android Gradle Plugin 9.5.3, Kotlin coroutines 1.11.0, Guava 33.8.0, BouncyCastle 1.87, commons-io 2.22.0).
- **Verifica del dispositivo e rafforzamento (4.8.0, nessun consumo di batteria aggiuntivo):**
  - *Controllo della configurazione del dispositivo* (Impostazioni → Protezione, attivo per impostazione predefinita, disattivabile): al termine di una scansione completa, segnala l'assenza di blocco schermo, il debug USB o wireless, le opzioni sviluppatore, l'archiviazione non cifrata, una patch di sicurezza più vecchia di 6 mesi e il DNS privato disattivato, ciascuno con un pulsante verso l'impostazione di sistema corrispondente. Ciò che è stato ignorato resta ignorato.
  - *Servizi sensibili attivi* (Impostazioni → Protezione): elenca le app di terze parti che hanno davvero attivo un servizio di accessibilità, l'accesso alle notifiche, un amministratore del dispositivo, una tastiera abilitata, il permesso di sovrapposizione o quello di «Installa app sconosciute». L'analisi del rischio delle app li tiene ora in considerazione (dichiarato **e** attivato), il che individua i veri trojan bancari senza segnalare ogni app che si limita a dichiarare il permesso.
  - *Sorveglianza degli aggiornamenti* (parte dell'analisi del rischio delle app): conserva una piccola istantanea locale di ciò che ogni app installata dichiara e avvisa quando un aggiornamento dà a un'app un servizio di accessibilità, un amministratore del dispositivo, l'accesso alle notifiche o poteri di SMS, sovrapposizione o installazione che prima non aveva. La prima volta crea solo la base di riferimento.
  - *Nuovi criteri di rischio*: build debuggabile, creata per Android precedente alla 8.0, traffico di rete non cifrato consentito esplicitamente.
  - *App rafforzata*: nessun backup né trasferimento dei suoi dati tra dispositivi (`allowBackup` disattivato, regole di estrazione dei dati), solo https (http:// è accettato soltanto per i server di database `.onion`), screenshot e anteprima nelle app recenti bloccati (disattivabile in Avanzate), e i tocchi vengono scartati mentre un'altra app disegna sopra l'elenco delle minacce o i suoi dialoghi (anti-tapjacking).
  - *Anti-rollback dei database*: il server pubblica ora un manifesto firmato (`hypatia-manifest.txt`, più `hypatia-extended-manifest.txt` per il database esteso) con un numero di sequenza e lo SHA-256 di ogni file. L'app rifiuta un manifesto più vecchio e qualsiasi file di database non corrispondente, così un vecchio insieme con firma valida non può essere reintrodotto. Una volta che un server ha pubblicato un manifesto, uno mancante o non valido non viene più accettato; i server che non ne hanno mai avuto uno (server personalizzati) continuano a funzionare.
- **Domini di phishing (4.7.1):** il database dei domini dannosi include ora anche i domini di phishing attivi di [Phishing.Database](https://github.com/Phishing-Database/Phishing.Database), con lo stesso filtraggio tramite allowlist delle altre fonti aggiuntive. Non c'è nulla da configurare: lo scanner dei link e la scansione degli URL nei file li usano non appena i database vengono aggiornati. L'app in sé non cambia in questa versione; passa a 4.7.1 solo per allinearsi ai database.
- **Rilevamento stalkerware (4.7.0, attivo per impostazione predefinita):** confronta il nome del pacchetto e il certificato di firma delle app installate (e dei file APK) con un elenco firmato con GPG, `hypatia-stalkerware-bloom.bin`, creato da [HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) a partire dagli [Stalkerware Indicators](https://github.com/AssoEchap/stalkerware-indicators) dell'associazione Echap. Il certificato è decisivo; un nome di pacchetto da solo viene ignorato per le app di sistema. Aggiorna i database una volta per scaricare l'elenco. Prima di disinstallare, l'app avverte che chi ha installato lo stalkerware potrebbe accorgersi della sua scomparsa e rimanda a stopstalkerware.org.
- **Analisi del rischio delle app (4.7.0, attiva per impostazione predefinita, euristica):** un punteggio calcolato da ciò che il manifesto dichiara (servizio di accessibilità, amministratore del dispositivo, accesso alle notifiche, SMS, sovrapposizione, installazione di app, microfono, registro chiamate, contatti, posizione in background, accesso a tutti i file), dall'assenza di icona nel launcher, da un'origine di installazione sconosciuta e da un firmatario diverso da quello dell'app installata con lo stesso nome. Solo le combinazioni generano un allarme (profili di trojan bancario, spyware e controllo remoto), e ogni motivo è dettagliato nella minaccia. I dati provengono dal PackageManager, il parser usato da Android stesso, quindi un manifesto offuscato non può nascondere nulla. Viene eseguita all'installazione e all'aggiornamento, e sull'elenco delle app durante una scansione completa manuale.
- **Sorveglianza degli APK scaricati (4.7.0, attiva per impostazione predefinita):** un `.apk` che arriva nella memoria (fuori dalle cartelle private `Android/`), tipicamente un download del browser, viene analizzato prima dell'installazione. Una notifica indica se è pericoloso o semplicemente un'app installabile. I bundle `.apks`, `.xapk` e `.apkm` vengono segnalati ma non analizzati. Richiede lo scanner in tempo reale.
- **Link (4.7.0):** lo scanner dei link (accessibilità) e la scansione degli URL nei file usano ora le stesse regole: vengono controllati il dominio e i suoi domini padre (`a.b.evil.co.uk` corrisponde a `evil.co.uk`), e vengono cercate sia le grafie Unicode sia quelle punycode (`xn--`). Un dominio che mescola lettere simili di più alfabeti (per esempio una «а» cirillica dentro un nome latino) viene segnalato come ingannevole anche se nessun elenco lo conosce. Il testo dello schermo viene ora convertito in minuscolo con una impostazione locale fissa: in una locale turca «I» diventava «ı» e i domini ASCII venivano persi.
- **Scansiona una cartella o un file (4.6.1):** il menu della schermata iniziale ha due nuove voci, «Scansiona una cartella…» e «Scansiona un file…». Aprono il selettore di sistema e scansionano solo ciò che è stato scelto, senza le opzioni di scansione delle impostazioni. Le cartelle devono trovarsi nella memoria interna o sulla SD; un file senza percorso reale (provider cloud) viene scansionato da una copia temporanea che poi viene eliminata.
- **Orario dell'aggiornamento automatico (4.6.1):** in Impostazioni → Aggiornamenti → Opzioni di aggiornamento automatico, la nuova impostazione «Orario di aggiornamento» fissa l'ora del giorno del controllo (per aggiornamenti giornalieri, ogni 2 giorni e settimanali; «In qualsiasi momento» mantiene il comportamento gestito dal sistema). L'attività attende una rete consentita e viene riprogrammata dopo ogni esecuzione; Android può avviarla un po' più tardi (batteria, Doze). L'attività ricontrolla inoltre all'avvio il criterio di rete scelto, quindi un'attività avviata dalla sua scadenza non scarica più tramite dati mobili o roaming con «Solo Wi-Fi». Come promemoria, per scaricare in roaming scegli «Qualsiasi rete, roaming incluso» e, se il Risparmio dati è attivo, consenti l'app in «Dati senza restrizioni».
- **Correzione della condivisione e più file (4.6.1):** condividere un file apriva solo l'app senza scansionare. La scansione ora parte dalla schermata principale (avanzamento e risultato lì) e attende il database delle firme se è ancora in caricamento dopo un avvio a freddo. La condivisione accetta anche più file alla volta (prima solo uno): Condividi → Asclépios AV. I file condivisi vengono scansionati da copie temporanee, che vengono tutte eliminate al termine (prima solo la prima).
- **Caricamento del database (4.5.3):** lo stato «Caricamento» viene sempre rilasciato quando un caricamento viene annullato o fallisce, e un database caricato solo in parte non conta più come caricato (viene ricaricato).
- **Notifica (4.5.2):** la notifica permanente apre l'app al tocco e mostra di nuovo il numero di firme (e di file scansionati), sia che sia in esecuzione lo scanner dei link sia quello in tempo reale.
- **Scorrimento del registro (4.5.1):** il registro può di nuovo scorrere verso l'alto nella schermata iniziale.
- **Scansione di URL dannosi nei file (4.5.0, facoltativa):** cerca indirizzi web negli APK (codice DEX e risorse di testo) e nei file di tipo testo, e ne controlla l'host con il database dei domini dannosi. Una corrispondenza compare tra le minacce attive. Richiede lo scanner dei link (scarica il database dei domini). Il manifesto binario e le risorse di un APK non vengono letti.
- **Elenco dei file attendibili (4.5.0):** «Ignora sempre» su una minaccia aggiunge lo SHA-256 del file a una whitelist i cui file non vengono più segnalati. L'elenco può essere importato da un file di testo con un SHA-256 per riga, consultato e svuotato in Impostazioni → Avanzate. Una whitelist online di file noti e sicuri (`hypatia-whitelist-sha256-bloom.bin`, lo stesso formato Bloom firmato degli altri database) viene scaricata e caricata insieme ai database di firme; può essere disattivata in Impostazioni → Aggiornamenti.
- **Importazione NSRL (4.5.0, facoltativa, manuale):** Impostazioni → Avanzate → Elenco NSRL importa gli SHA-256 di APK Android noti, preparati dalla NSRL del NIST, così non vengono mai segnalati. Vedi [il tutorial](#nsrl).
- **Minacce attive (4.5.0):** una nuova riga «Minacce attive» nella schermata iniziale apre l'elenco delle minacce ancora attive. Ogni minaccia mostra perché è stata segnalata (corrispondenza nel database delle firme e tipo di hash, file, SHA-256, data), con una ricerca su VirusTotal e le azioni Elimina / Disinstalla e Ignora. Le minacce restano elencate finché il file non viene eliminato, l'app disinstallata o la minaccia ignorata.
- **File esca anti-ransomware (4.5.0, facoltativi):** file esca in Download, Documents, Pictures e DCIM. Se un'app ne modifica, rinomina o elimina uno, ricevi un allarme e l'esca viene ripristinata. Funziona solo mentre lo scanner in tempo reale è in esecuzione; un ransomware che attacca solo certe estensioni può ignorare un'esca `.txt`.
- **Rilevamento di rinomina di massa (4.5.0, facoltativo):** avvisa quando viene aggiunto un suffisso al nome di almeno 15 file in 10 secondi, tratto tipico dei ransomware che cifrano i file sul posto. Richiede lo scanner in tempo reale.
- **Ridisegno (4.4.0):** tema rosso (chiaro e scuro), una scheda di stato con riquadri per firme e ultimo aggiornamento, un grande pulsante Avvia / Ferma scansione e un badge che indica se la protezione in tempo reale è attiva. Il registro resta nascosto finché non tocchi «Mostra registro».
- **Pagina delle impostazioni (4.4.0):** una schermata di impostazioni organizzata per categorie (Rete, Aggiornamenti, Protezione, Scansioni, Avanzate), aperta dall'icona a ingranaggio, sostituisce il menu a comparsa. Le opzioni di scansione (app, memoria esterna, memoria rimovibile, scansione approfondita, /system) vengono ora conservate tra un avvio e l'altro.
- **Ultima scansione (4.4.0):** una nuova scheda nella schermata principale mostra la data dell'ultima scansione completata, il suo risultato (minacce rilevate o nessuna) e il numero di file controllati.
- **Opzioni di aggiornamento automatico (4.4.0):** scegli la frequenza (ogni 6 h, 12 h, una volta al giorno, ogni 2 giorni, una volta a settimana) e la rete consentita (solo Wi-Fi, Wi-Fi + dati mobili senza roaming, o qualsiasi rete compreso il roaming). Il valore predefinito resta una volta al giorno su Wi-Fi. Attivare gli aggiornamenti automatici pianifica ora subito un primo controllo.
- **Animazione della scansione (4.4.1):** lo scudo di Asclépios ruota mentre una scansione è in corso (una leggera animazione a fotogrammi di circa 90 KB).
- **Schermata iniziale (4.4.1):** la versione dell'app compare sotto il nome, il riquadro dell'ultimo aggiornamento mostra anche l'ora, la scheda principale sfrutta più altezza dello schermo e il registro usa lo stesso carattere del resto dell'app.
- **Data del database (4.3.1):** la schermata principale mostra data e ora dell'ultimo aggiornamento dei database sotto il numero di firme.
- **Controllo manuale dell'aggiornamento (4.3.1):** una nuova voce «Controlla aggiornamenti dell'app» (Impostazioni → Avanzate) interroga, solo al tocco (mai automaticamente), l'ultima release di questo repository su GitHub e propone di aprire la pagina della release.
- **Server dei database (4.3.1):** il server predefinito è ora [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) (chiave di firma `B93D98077D1C`), i server di Maintain Team (Codeberg e mirror GitHub) restano disponibili, e il README elenca ogni server con la sua chiave di firma.
- **Ridenominazione e identità:** l'app si chiama ora **Asclépios AV**, con l'id applicazione `fr.jd.asclepios`, così può essere installata accanto all'Hypatia originale senza condividerne le impostazioni. Ha una nuova icona, ogni «Hypatia» visibile nell'app è stato rinominato, la licenza mostrata nell'app è stata corretta in AGPL-3.0 (come in `LICENSE`) ed è stata aggiunta una riga di copyleft per questo fork. Le attribuzioni e i ringraziamenti originali sono conservati.

- **Modernizzazione:** rimosso il deprecato `AsyncTask` (le scansioni e i download dei database girano ora in un pool di thread dedicato, e registri e notifiche vengono sempre emessi dal thread principale); un'eccezione durante una scansione viene ora registrata invece di mandare in crash l'app.
- **Target Android 16:** `targetSdk` portato da 34 a 36, con gestione dei margini della finestra edge-to-edge, rimozione dell'override di `onBackPressed()` (Predictive Back) e dichiarazione di `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` sui due servizi in primo piano.
- **Rotazione / schermi grandi:** rimosso il blocco in verticale, e i cambi di configurazione (rotazione, ridimensionamento, piegatura) non ricreano più l'attività principale, così il registro viene conservato.
- **Traduzioni:** traduzione francese completa (mancavano l'avviso, i nomi dei server dei database, lo scanner dei link e i testi delle notifiche), testi delle notifiche (`Domain:` / `File:`) e nomi dei servizi spostati in risorse traducibili, e integrati gli aggiornamenti Weblate della PR #98 originale (bg, de, et, fi, pl, ro, ru).
- **Scanner dei link:** il database dei domini viene ora caricato automaticamente (dopo la verifica della firma GPG) quando lo scanner dei link ne ha bisogno, invece di dipendere dallo scanner in tempo reale o da una scansione manuale (basato sulla PR #94 originale).
- **Disponibilità dei database dopo un avvio a freddo:** l'app ripristina ora il suo elenco di database all'avvio, così le scansioni manuali e lo scanner dei link non segnalano più «nessun database» quando i file sono già sul dispositivo (basato su una correzione della PR #101 originale).
- **Scansione root:** una nuova opzione «Scansione approfondita (root)» (Impostazioni → Scansioni) calcola gli hash di /system, /vendor, /product, /data (compresi i dati privati delle altre app) e delle altre partizioni di sistema tramite una shell root (`su`), con i propri `md5sum`, `sha1sum` e `sha256sum` del dispositivo. Poiché da Android 11 le app vedono in `/data/data` solo i propri dati, la shell viene avviata con `su --mount-master` (namespace di mount globale, come SD Maid), con ripiego su `su` semplice e un avviso. Non viene installato nulla né aggiunta alcuna dipendenza. Le opzioni Sistema / App / memoria interna continuano a funzionare da sole (senza root, o se negato); quando la scansione root riesce, vengono saltate perché già coperte. Le corrispondenze vengono notificate con le consuete notifiche, ma eliminare dalla notifica un file in una posizione protetta non è possibile senza root.
- **App nuove e aggiornate:** mentre lo scanner in tempo reale è in esecuzione, gli APK delle app che vengono installate o aggiornate vengono scansionati automaticamente.
- **Controlli di coerenza dei database:** i download vuoti o troncati vengono rifiutati (viene conservato l'ultimo file funzionante), i database vuoti vengono rifiutati al caricamento e compare un avviso se mancano le firme di test integrate.
- **Flusso di rilascio:** il push di un tag `v*` (per esempio `v4.5.1`) compila, firma e pubblica ora automaticamente una release GitHub da questo repository invece di quello di MaintainTeam.
- **Documentazione:** il README francese è stato riscritto per corrispondere a quello inglese.

Non incluso dall'originale: il ridisegno dell'interfaccia della PR #101 (scheda di avanzamento della scansione ed elenco delle minacce), che i maintainer hanno chiesto di inviare separatamente.

<a id="nsrl"></a>
Importare la whitelist NSRL (facoltativo)
-----------------------------------------

La [NSRL](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl) (National Software Reference Library del NIST) elenca gli hash di un enorme numero di file software noti, comprese le app Android. Importare gli hash dei **file APK** noti fa sì che non vengano mai segnalati. È del tutto facoltativo e manuale, perché il dataset è troppo grande per essere incluso o letto su un telefono: prepari un piccolo file di testo su un computer e poi lo importi.

«Noto» nella NSRL significa catalogato, non sicuro garantito, e un file attendibile prevale su una corrispondenza di firma. Importala solo se lo accetti.

1. **Scarica** il set *android* (o *android minimal*, più piccolo) dalla pagina [Current RDS Hash Sets](https://www.nist.gov/itl/ssd/software-quality-group/national-software-reference-library-nsrl/nsrl-download/current-rds) e decomprimilo su un computer. È un database SQLite che può raggiungere **decine di gigabyte** una volta decompresso. Leggi il `README` del set e la [documentazione RDSv3](https://s3.amazonaws.com/rds.nsrl.nist.gov/RDS/RDSv3_Docs/RDSv3.pdf).
2. **Installa** lo strumento a riga di comando [`sqlite3`](https://www.sqlite.org/download.html) e controlla la tabella: `sqlite3 -readonly RDS_android.db ".schema FILE"` dovrebbe mostrare le colonne `sha256` e `file_name`.
3. **Esporta** gli SHA-256 dei soli file APK (l'app calcola l'hash di file interi, quindi servono solo le voci che sono APK). Su un database grande può richiedere un po' di tempo:

   ```
   sqlite3 -readonly RDS_android.db "SELECT DISTINCT lower(sha256) FROM FILE WHERE lower(file_name) LIKE '%.apk';" > nsrl-apk.sha256
   ```

4. **Controlla** il risultato: un hash di 64 caratteri per riga. L'app conserva al massimo **3.000.000** di impronte (8 byte di memoria ciascuna).
5. **Copia** `nsrl-apk.sha256` sul telefono. Nell'app apri **Impostazioni → Avanzate → Elenco NSRL (importazione manuale) → Importa…** e scegli il file. Una nuova importazione sostituisce la precedente, e **Rimuovi** la elimina.

Va bene qualsiasi file di testo con hash esadecimali di 64 caratteri (elenchi semplici, CSV, esportazioni tra virgolette). Per un elenco tutto tuo, usa invece **Impostazioni → Avanzate → File attendibili → Importa…**.

**Ricerca online invece dell'importazione (4.9.0).** Se preferisci non preparare un file, usa invece **Impostazioni → Avanzate → Ricerca NSRL online**: inserisci una chiave API di [HashScanner](https://www.hashscanner.com/register) (account gratuito), tocca **Prova**, leggi l'avviso sulla privacy e attiva l'opzione. Quando viene rilevato un file, il suo SHA-256 (mai il file) viene inviato via https a `api.hashscanner.com`, che vede il tuo indirizzo IP e la tua chiave; altrimenti non viene inviato nulla. Ogni piano ha i propri limiti (vedi [i loro prezzi](https://www.hashscanner.com/pricing)); poiché si interrogano solo i rilevamenti e le risposte sono memorizzate, il numero di richieste resta basso. A differenza dell'importazione manuale, una corrispondenza non nasconde il rilevamento: vi aggiunge solo una nota.

Caratteristiche
---------------
- Impatto quasi nullo sulla batteria: non noterai alcun impatto sulla batteria
- Estremamente veloce: scansiona file piccoli (1 MB) in <20 ms e persino file grandi (40 MB) in 1000 ms.
- Efficiente in memoria: con i database predefiniti attivi usa meno di 120 MB.
- Scansione normale: consente di scegliere /system, memoria interna, memoria esterna e app installate
- Scanner in tempo reale: rileva il malware in tempo reale alla scrittura/rinomina nella memoria interna e scansiona le app quando vengono installate o aggiornate
- Completamente offline di default: Internet serve solo per scaricare i database di firme, i file non lasciano mai il tuo dispositivo (la ricerca NSRL online, facoltativa e disattivata di default, invia solo lo SHA-256 di un file appena rilevato, mai il file)
- Aggiornamenti automatici dei database facoltativi: frequenza configurabile (da 6 h a una volta a settimana) e rete (solo Wi-Fi per impostazione predefinita, dati mobili facoltativi), scarica solo se il server ha un file più recente (HTTP 304)
- Persistenza: si riavvia automaticamente all'avvio/aggiornamento
- Dipendenze minime: l'app usa librerie solo quando necessario
- I database di firme possono essere attivati/disattivati su richiesta dell'utente


Server dei database e chiavi di firma
-------------------------------------
Per impostazione predefinita, Asclépios AV scarica i suoi database da [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases). Per passare a un altro server, apri Impostazioni (icona a ingranaggio in alto a destra nella schermata principale) e poi `Rete` → `Sostituisci server dei database`. La chiave di firma corrispondente viene applicata automaticamente; un server personalizzato richiede l'inserimento manuale della chiave in `Avanzate` → `Chiave di firma del database`.

| Server (nome nell'app) | URL | Chiave di firma |
|---|---|---|
| **Server principale** (predefinito, Jdont9) | https://jdont9.github.io/HypatiaDatabases/ | `B93D98077D1C` |
| Server di Maintain Team (Codeberg) | https://maintainteam.codeberg.page/HypatiaDatabases/ | `5298C0C0C3E73288` |
| Mirror del server di Maintain Team (GitHub) | https://maintainteam.github.io/HypatiaDatabases/ | `5298C0C0C3E73288` |
| AXP.OS | https://lav.axpos.org/db/ | `14C17E7F99EABF3F` |

Fonti: [Jdont9/HypatiaDatabases](https://github.com/Jdont9/HypatiaDatabases) · [MaintainTeam/HypatiaDatabases](https://github.com/MaintainTeam/HypatiaDatabases) · [Mirror Codeberg](https://codeberg.org/MaintainTeam/HypatiaDatabases)

Risoluzione dei problemi
------------------------
- **L'app va in crash ed è molto instabile:**
La prima cosa da controllare è se hai attivato i database estesi. I database estesi richiedono più RAM (8 GB) e occasionalmente possono rendere l'app molto instabile.
- **Impossibile scaricare i database:**
In questo caso prova ad aprire Impostazioni (icona a ingranaggio in alto a destra nella schermata principale) e tocca `Sostituisci server dei database` in `Rete`. Usa un database mirror nel caso in cui quello principale non sia raggiungibile.
- **Ci sono falsi positivi:**
Succede occasionalmente per la natura dei filtri di Bloom. Se pensi che sia un falso positivo, prima di tutto ripeti la scansione. A volte lo risolve. Se compare ancora un falso positivo, carica il file su [VirusTotal](https://www.virustotal.com/gui/home/upload), che ti dirà se è davvero un falso positivo o piuttosto un malware.
- **I database si ricaricano di tanto in tanto («Caricamento dei database» ricompare):**
I database sono tenuti in memoria e sono grandi. Quando Android ha poca memoria o limita l'app in background, può terminare il processo dell'app, e i database devono essere ricaricati al successivo avvio dello scanner in tempo reale, dello scanner dei link, di un aggiornamento automatico o dell'app stessa. È normale e non si può evitare del tutto. Per ridurlo, disattiva l'ottimizzazione della batteria per l'app (Impostazioni di Android → App → Asclépios AV → Batteria → Senza restrizioni / Non ottimizzare), lascia attivo lo scanner in tempo reale ed evita i database estesi sui dispositivi con poca RAM. Un ricaricamento avviene anche dopo un vero aggiornamento dei database. Dalla 4.5.3 l'app non resta più bloccata in «Caricamento» dopo un caricamento annullato o fallito.

Informazioni sull'APK e sicurezza
---------------------------------

Le versioni debug, release e nightly sono compilate da GitHub Actions. Puoi controllare l'avviso di checksum nelle Release Actions o il file checksum.txt nelle release per confrontarlo con quello dell'applicazione.

Le release di questo fork (Asclépios AV) sono firmate con una chiave la cui impronta del certificato SHA-256 è:
```
6D:D9:76:DD:3E:77:AF:FE:AB:CF:03:3B:B6:AC:3E:07:B8:53:31:D1:EC:60:1F:F0:27:78:CA:EF:73:EE:C1:B6
```
Controlla un APK con `apksigner verify --print-certs`. Queste release non aggiornano l'Hypatia originale (id applicazione e chiave di firma diversi).

Come riferimento, questa è l'impronta SHA della chiave di firma dell'Hypatia originale, usata dalle release ufficiali di MaintainTeam:
```
1B:00:8D:64:BB:95:AB:47:74:D6:8B:87:F2:2B:8B:E9:A2:72:F4:92:4D:F5:20:29:D7:E6:18:38:35:D9:18:CC
```

Dettagli tecnici
----------------
- I database di firme sono nel formato oggetto BloomFilter serializzato di Guava
- I database di firme non vengono riscaricati se il file non è cambiato sul server (304 not modified)
- Un'attività JobScheduler facoltativa (da ogni 6 h a una volta a settimana, una volta al giorno per impostazione predefinita; solo Wi-Fi per impostazione predefinita, dati mobili facoltativi) cerca database più recenti e li scarica quando presenti
- Le firme sono memorizzate con BloomFilter per ricerche in O(k)
- Per i file gli hash MD5/SHA-1/SHA-256 vengono calcolati in un solo passaggio
- Lo scanner in tempo reale è multithread e usa metà dei core del dispositivo per scansionare più file in modo asincrono
- La scansione in tempo reale si basa su un FileObserver ricorsivo
- Le scansioni e i download girano in un pool di thread dedicato (senza il deprecato `AsyncTask`); registri e notifiche vengono sempre emessi dal thread principale

Permessi
--------
- `ACCESS_NETWORK_STATE`: controlla se una rete è disponibile prima di aggiornare i database.
- `FOREGROUND_SERVICE` e `FOREGROUND_SERVICE_SPECIAL_USE`: usati per la scansione in tempo reale.
- `INTERNET`: scaricare e aggiornare i database, e la ricerca NSRL online facoltativa.
- `MANAGE_EXTERNAL_STORAGE`: usato per leggere i file dannosi durante la scansione e per eliminare i file infetti.
- `WRITE_EXTERNAL_STORAGE` e `READ_EXTERNAL_STORAGE`: usati per scansionare e rimuovere i file infetti sulle versioni di Android meno recenti.
- `QUERY_ALL_PACKAGES`: usato per scansionare le app dannose.
- `RECEIVE_BOOT_COMPLETED`: riavvia l'app al riavvio del dispositivo.
- `REQUEST_DELETE_PACKAGES`: usato per rimuovere le app infette.
- `POST_NOTIFICATIONS`: notifiche.
- `WAKE_LOCK`: mantiene il telefono attivo durante la scansione per evitare che il processo venga terminato.
- `ACCESIBILITY_SERVICE`: usato per consentire allo scanner dei link di leggere lo schermo e cercare domini dannosi.
- `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`: richiesto per le dichiarazioni dei receiver in Android.

Compilazione
------------
Compilare l'app è simile a quasi tutte le app Android, ma se vuoi sincronizzare l'app in Android Studio, potresti dover aggiungere quanto segue a [metadata-verification.xml](https://github.com/MaintainTeam/Hypatia/blob/stable/gradle/verification-metadata.xml):
```xml
      <trusted-artifacts>
         <trust file=".*-javadoc[.]jar" regex="true"/>
         <trust file=".*-sources[.]jar" regex="true"/>
      </trusted-artifacts>
```

Obiettivi
---------
- Essere veloce
- Non divorare la batteria
- Usare permessi minimi
- Usare librerie solo quando necessario

Crediti
-------
- ClamAV per i database (GPLv2)
- ESET per database aggiuntivi (BSD 2-Clause)
- Nex (@botherder) per database aggiuntivi (CC BY-SA 4.0)
- Amnesty International per database aggiuntivi (CC BY 2.0)
- Echap per database aggiuntivi (CC BY 4.0)
- MalwareBazaar per database aggiuntivi (CC0)
- HashScanner per l'API della ricerca NSRL online facoltativa
- RecursiveFileObserver.java (GPL-3.0-or-later): Daniel Gultsch, ownCloud Inc., Bartek Przybylski
- GPGDetachedSignatureVerifier.java (GPL-2.0-or-later): Federico Fissore, Arduino LLC
- Petra Mirelli per il banner dell'app/immagine di presentazione e vari ritocchi.
- @eloitor: lavoro sulle traduzioni
- Icone: Google/Android/AOSP, licenza: Apache 2.0, https://google.github.io/material-design-icons/

Traduzioni
----------
- Afrikaans: Oswald van Ginkel
- Arabo: abdelbasset jabrane, ABDO GM
- Cinese (semplificato): Sdarfeesh, Crit, 大王叫我来巡山
- Cinese (scrittura han tradizionale): 張可揚
- Croato: lukapiplica
- Ceco: Fjuro
- Estone: Priit Jõerüüt
- Finlandese: huuhaa, Ricky Tigg
- Francese: cardpuncher, Jean-Luc Tibaux, Petra Mirelli, thraex
- Ebraico: elid34
- Galiziano: ghose, josé m
- Tedesco: thereisnoanderson, Balthazar1234, Petra Mirelli, Ettore Atalan
- Greco: Dimitris Vagiakakos
- Indonesiano: Adrien N
- Italiano: Tommaso Fonda, srccrow, Petra Mirelli, Dark Space
- Giapponese: honyaku
- Polacco: Marcin Mikołajczak
- Portoghese (Brasile): lucasmz
- Portoghese: jontaix, inkhorn, ssantos
- Rumeno: Renko
- Russo: yurtpage, q1011, Andrey
- Slovacco: Pa Di
- Spagnolo: gallegonovato, Manuel-Senpai, Petra Mirelli
- Turco: cardpuncher
- Ucraino: Fqwe1

La traduzione completa delle stringhe aggiunte in questo fork (e delle lingue bulgaro e tamil) è stata fatta con Claude e può contenere errori: le correzioni sono benvenute.

Avvisi
------
- Divested Computing Group non è affiliato a Cisco o ESET
- MaintainTeam non è affiliato a Cisco o ESET
- Hypatia non è sponsorizzato né approvato da Cisco o ESET

Sostieni il progetto
--------------------

L'app è gratuita e resterà gratuita. Se ti piace e vuoi ringraziare il suo autore, puoi donare tramite [PayPal](https://www.paypal.me/jd02310). È del tutto facoltativo: una donazione non dà diritto ad alcun supporto particolare.
