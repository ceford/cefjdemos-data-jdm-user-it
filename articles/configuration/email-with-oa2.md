<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Invio di email utilizzando OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

A partire dalla versione 6.2, Joomla supporta l'autenticazione OAuth 2.0 per le connessioni SMTP.

Invece di memorizzare la password dell'account SMTP, Joomla autorizza l'accesso tramite il provider di posta. Il provider restituisce un **token di aggiornamento** a lunga durata, che Joomla può utilizzare in seguito per richiedere **token di accesso** di breve durata per l'autenticazione SMTP.

Il flusso di base è:

    Joomla
      ↓
    Pagina di autorizzazione del provider OAuth
      ↓
    L'utente accede e concede l'accesso
      ↓
    Il provider reindirizza a Joomla
      ↓
    Joomla riceve un codice di autorizzazione
      ↓
    Joomla scambia il codice con i token
      ↓
    Il token di aggiornamento viene memorizzato
      ↓
    I token di accesso vengono creati quando è richiesta l'autenticazione SMTP

La password SMTP non viene quindi utilizzata per l'autenticazione OAuth 2.0.

## Prima di iniziare

La configurazione consiste in diversi passaggi.

1.  Crea o registra un'applicazione OAuth presso il provider di posta.
2.  Configura l'URI di reindirizzamento consentito dell'applicazione.
3.  Configura le autorizzazioni SMTP o gli ambiti OAuth richiesti.
4.  Crea un ID client e un segreto client.
5.  Se richiesto dal provider, pubblica, distribuisci o attiva l'applicazione OAuth.
6.  Attendi la propagazione delle modifiche lato provider. A seconda del provider e della configurazione del tenant, questa operazione può richiedere fino a circa un'ora.
7.  Inserisci le impostazioni OAuth in Joomla.
8.  Salva la configurazione di Joomla.
9.  Avvia l'autorizzazione OAuth da Joomla.
10.  Accedi all'account SMTP e concedi l'autorizzazione richiesta.
11.  Verifica che Joomla abbia ricevuto e memorizzato un token di aggiornamento.
12.  Invia un'email di prova.

Non dare per scontato che un'applicazione OAuth appena creata o modificata sia immediatamente utilizzabile. Le modifiche alla configurazione lato provider possono richiedere del tempo prima di diventare effettive.

## Impostazioni OAuth 2.0 di Joomla

Apri:

    Sistema
    → Configurazione globale
    → Server
    → Posta

Seleziona:

    Mailer: SMTP
    Autenticazione SMTP: OAuth 2.0

Joomla visualizza quindi i campi di configurazione OAuth 2.0.

### Indirizzo email del mittente

L'**Indirizzo email del mittente** configurato dovrebbe corrispondere alla casella di posta utilizzata come nome utente SMTP.

Esempio:

    Indirizzo email del mittente:
    user@example.com
    
    Nome utente SMTP:
    user@example.com

Per la configurazione SMTP OAuth 2.0 standard, entrambi i valori dovrebbero fare riferimento alla stessa casella di posta.

L'utilizzo di un indirizzo del mittente diverso può richiedere autorizzazioni aggiuntive lato provider, come **Invia come**, alias o autorizzazioni per caselle di posta delegate, e potrebbe altrimenti causare il rifiuto del messaggio da parte del provider.

### Nome utente SMTP

Il nome utente SMTP identifica la casella di posta che Joomla utilizza per l'autenticazione SMTP.

Di solito si tratta dell'indirizzo email completo:

    user@example.com

L'account autorizzato durante il flusso OAuth dovrebbe normalmente essere lo stesso account.

### ID client OAuth2

L'ID client identifica l'applicazione OAuth registrata presso il provider di posta.

Viene generato dal provider quando viene creata l'applicazione OAuth o il client OAuth.

Esempio:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

L'ID client non è un segreto.

### Segreto client OAuth2

Il segreto client autentica l'applicazione OAuth di Joomla presso il provider.

Viene creato dal provider insieme all'applicazione OAuth o dopo la sua creazione.

Esempio:

    Segreto client OAuth2:
    ••••••••••••••••

Il segreto client deve essere mantenuto privato.

Non deve essere:

*   pubblicato
*   inserito in un repository pubblico
*   incluso nella documentazione
*   condiviso tra installazioni Joomla non correlate, a meno che non si intenda utilizzare la stessa applicazione OAuth

### Ambito OAuth2

L'ambito indica al provider quali autorizzazioni richiede Joomla.

Gli ambiti sono specifici del provider.

Per l'autenticazione SMTP, l'ambito concede solitamente l'autorizzazione ad accedere alla casella di posta dell'utente o a inviare messaggi tramite essa.

È possibile richiedere uno o più ambiti.

Se sono richiesti più ambiti, normalmente vengono separati da spazi:

    scope1 scope2 scope3

Il valore esatto dell'ambito dipende dal provider di posta.

### URL di autorizzazione OAuth2

L'URL di autorizzazione è l'endpoint del provider presso il quale l'utente accede e concede a Joomla l'autorizzazione.

Joomla reindirizza l'amministratore a questo URL quando viene avviata l'autorizzazione OAuth.

Il provider quindi:

1.  autentica l'utente
2.  visualizza le autorizzazioni richieste
3.  richiede il consenso, se necessario
4.  reindirizza il browser a Joomla

L'URL esatto dipende dal provider.

### URL del token OAuth2

L'URL del token è l'endpoint del provider che Joomla utilizza per scambiare le credenziali OAuth.

Viene utilizzato per due operazioni importanti.

Innanzitutto, dopo l'autorizzazione:

    codice di autorizzazione
        ↓
    endpoint del token
        ↓
    token di accesso + token di aggiornamento

Successivamente:

    token di aggiornamento
        ↓
    endpoint del token
        ↓
    nuovo token di accesso

Normalmente l'amministratore non interagisce mai direttamente con questo endpoint.

## URI di reindirizzamento OAuth

I provider OAuth richiedono che l'URL di callback di Joomla sia registrato nell'applicazione OAuth.

Per Joomla, l'URL di callback è:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Sostituire:

    https://www.example.com

con l'URL effettivo del sito Joomla.

L'URI di reindirizzamento configurato presso il provider deve corrispondere all'URI inviato da Joomla durante l'autorizzazione.

In particolare, verificare:

*   protocollo
*   nome host
*   percorso
*   stringa di query
*   percorso dell'amministrazione Joomla

Ad esempio:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

e:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

sono URI di reindirizzamento diversi.

## Riepilogo di Microsoft 365

Per una tipica configurazione Microsoft 365 con un singolo tenant, usare:

    Host SMTP:
    smtp.office365.com
    
    Porta SMTP:
    587
    
    Sicurezza SMTP:
    STARTTLS
    
    Autenticazione SMTP:
    OAuth 2.0
    
    Indirizzo e-mail mittente:
    user@example.com
    
    Nome utente SMTP:
    user@example.com
    
    ID client OAuth2:
    <ID applicazione (client)>
    
    Segreto client OAuth2:
    <Valore del segreto client>
    
    Ambito OAuth2:
    https://outlook.office.com/SMTP.Send offline_access
    
    URL di autorizzazione OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    URL del token OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Registrare questo URI di reindirizzamento in Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Assicurarsi inoltre che **Authenticated SMTP** sia abilitato per la cassetta postale.

Dopo aver modificato l'applicazione, le autorizzazioni o le impostazioni di Exchange, attendere fino a circa un'ora affinché le modifiche vengano propagate.

### Panoramica di Microsoft 365

La configurazione Microsoft consiste in:

1.  Registrare un'applicazione in Microsoft Entra.
2.  Configurare l'URI di reindirizzamento di Joomla.
3.  Configurare le autorizzazioni SMTP delegate.
4.  Creare un segreto client.
5.  Assicurarsi che SMTP AUTH sia abilitato per la cassetta postale.
6.  Attendere la propagazione delle modifiche alla configurazione, se necessario.
7.  Inserire le impostazioni dell'applicazione in Joomla.
8.  Autorizzare la cassetta postale tramite Joomla.

Le modifiche alle registrazioni delle applicazioni, alle autorizzazioni, al consenso o alle impostazioni di Exchange potrebbero non diventare effettive immediatamente. In alcuni ambienti, la propagazione può richiedere fino a circa un'ora.

### 1. Registrare l'applicazione

Aprire il centro di amministrazione Microsoft Entra.

Passare a:

    Identità
    → Applicazioni
    → Registrazioni app
    → Nuova registrazione

Immettere un nome come:

    Joomla SMTP OAuth

Per un'installazione Joomla utilizzata con una singola organizzazione Microsoft 365, normalmente è appropriata una registrazione a tenant singolo:

    Solo account in questa directory organizzativa

Dopo la registrazione, prendere nota di:

    ID applicazione (client)
    ID directory (tenant)

Entrambi i valori sono disponibili nella pagina Panoramica dell'applicazione.

### 2. Configurare l'URI di reindirizzamento

Aprire:

    Registrazioni app
    → Joomla SMTP OAuth
    → Autenticazione

Aggiungere una piattaforma:

    Web

Registrare l'URL di callback di Joomla:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Utilizzare l'URL reale del sito Joomla.

### 3. Configurare le autorizzazioni SMTP

Joomla richiede l'accesso SMTP delegato.

L'autorizzazione SMTP è:

    https://outlook.office.com/SMTP.Send

Joomla richiede inoltre un token di aggiornamento affinché l'autenticazione SMTP continui a funzionare senza che l'amministratore debba effettuare nuovamente l'accesso.

Pertanto, l'ambito di Joomla deve includere:

    offline_access

L'ambito finale è:

    https://outlook.office.com/SMTP.Send offline_access

A seconda dei criteri dell'organizzazione Microsoft Entra, potrebbe essere richiesto il consenso dell'amministratore.

### 4. Creare il segreto client

Passare a:

    Registrazioni app
    → Joomla SMTP OAuth
    → Certificati e segreti
    → Segreti client
    → Nuovo segreto client

Creare un segreto.

Microsoft visualizza valori come:

    ID segreto
    Valore

Joomla richiede il valore effettivo:

    Valore

Non immettere l'ID segreto.

Archiviare immediatamente il segreto, perché Microsoft potrebbe visualizzare il valore una sola volta.

### 5. Abilitare SMTP AUTH

La sola autorizzazione OAuth non è sufficiente se SMTP AUTH è disabilitato per la cassetta postale.

Nel centro di amministrazione Microsoft 365, controllare l'utente interessato.

Passare approssimativamente a:

    Utenti
    → Utenti attivi
    → Utente
    → Posta
    → Gestisci app di posta elettronica

Assicurarsi che:

    Authenticated SMTP

sia abilitato.

I criteri di Exchange Online a livello di organizzazione o le impostazioni di sicurezza Microsoft possono disabilitare SMTP AUTH.

Se il flusso OAuth ha esito positivo ma SMTP continua a non funzionare, questa impostazione dovrebbe essere una delle prime da verificare.

La propagazione delle modifiche alle impostazioni di Exchange o della cassetta postale può richiedere del tempo.

### 6. Configurare Joomla

Usare:

    SMTP Host:
    smtp.office365.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com

L'**indirizzo e-mail del mittente** e il **nome utente SMTP** dovrebbero normalmente essere identici.

L'utilizzo di un indirizzo mittente diverso può richiedere autorizzazioni aggiuntive di Microsoft 365, come **Send As**.

#### ID client OAuth2 di Microsoft 365

Usare l':

    Application (client) ID

dell'applicazione Entra.

#### Segreto client OAuth2 di Microsoft 365

Usare il **valore** del segreto client.

#### Ambito OAuth2 di Microsoft 365

https://outlook.office.com/SMTP.Send offline_access

#### URL di autorizzazione OAuth2 di Microsoft 365

Per un'applicazione a tenant singolo:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Sostituire `TENANT_ID` con l'ID directory (tenant).

#### URL del token OAuth2 di Microsoft 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Usare lo stesso ID tenant.

### 7. Autorizzare l'account

Salvare la configurazione di Joomla.

Avviare l'autorizzazione OAuth.

Joomla reindirizza il browser a Microsoft.

Accedere utilizzando l'account configurato come:

    SMTP Username

Approvare le autorizzazioni richieste.

Microsoft reindirizza il browser a Joomla.

Joomla scambia quindi il codice di autorizzazione con i token OAuth e memorizza il token di aggiornamento.

Successivamente Joomla può ottenere nuovi token di accesso senza richiedere un accesso interattivo.

## Riepilogo di Google Gmail e Google Workspace

Per Gmail o Google Workspace, usare:

    SMTP Host:
    smtp.gmail.com
    
    SMTP Port:
    587
    
    SMTP Security:
    STARTTLS
    
    SMTP Authentication:
    OAuth 2.0
    
    From Email Address:
    user@example.com
    
    SMTP Username:
    user@example.com
    
    OAuth2 Client ID:
    <Google OAuth Client ID>
    
    OAuth2 Client Secret:
    <Google OAuth Client Secret>
    
    OAuth2 Scope:
    https://mail.google.com/
    
    OAuth2 Authorize URL:
    https://accounts.google.com/o/oauth2/v2/auth
    
    OAuth2 Token URL:
    https://oauth2.googleapis.com/token

Registrare questo URI di reindirizzamento per il client OAuth di Google:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Il client OAuth deve utilizzare il tipo di applicazione:

    Web application

A seconda del pubblico, dello stato di pubblicazione, della configurazione degli utenti di test e degli ambiti richiesti, potrebbe essere necessario pubblicare l'applicazione OAuth o renderla altrimenti disponibile per l'utente SMTP.

Dopo aver modificato la configurazione dell'applicazione OAuth, attendere fino a circa un'ora affinché le modifiche si propaghino.

### Panoramica di Google

La configurazione di Google consiste in:

1.  Creare o selezionare un progetto Google Cloud.
2.  Configurare Google Auth Platform / il consenso OAuth.
3.  Configurare l'ambito Gmail richiesto.
4.  Creare un client OAuth Web.
5.  Configurare l'URI di reindirizzamento di Joomla.
6.  Pubblicare l'applicazione OAuth o renderla disponibile agli utenti previsti.
7.  Attendere, se necessario, la propagazione delle modifiche alla configurazione.
8.  Inserire in Joomla le informazioni sul client OAuth.
9.  Autorizzare l'account Gmail o Google Workspace.

Le modifiche alla configurazione OAuth di Google, alla configurazione del consenso, agli ambiti, alla configurazione degli utenti di test o alla pubblicazione dell'applicazione potrebbero non diventare effettive immediatamente. In alcuni casi, attendere fino a circa un'ora prima di considerare danneggiata una configurazione.

### 1. Creare o selezionare un progetto Google Cloud

Aprire Google Cloud Console.

Creare un nuovo progetto o selezionare un progetto esistente destinato all'installazione di Joomla.

La configurazione OAuth e le credenziali appartengono a questo progetto.

### 2. Configurare Google Auth Platform

Aprire:

    Google Auth Platform

Configurare i seguenti elementi dell'applicazione:

    Branding
    Audience
    Data Access

Configurare almeno:

*   nome dell'applicazione
*   e-mail di assistenza
*   contatto dello sviluppatore
*   pubblico previsto

Per un'organizzazione Google Workspace, un'applicazione destinata esclusivamente agli utenti interni all'organizzazione può normalmente utilizzare un pubblico interno.

Per le applicazioni esterne, configurare lo stato di pubblicazione e gli utenti di test appropriati.

### 3. Configurare l'ambito Gmail

Per l'accesso OAuth SMTP a Gmail, usare:

    https://mail.google.com/

Questo concede l'accesso OAuth richiesto per l'autenticazione SMTP di Gmail.

Google considera l'ambito sensibile o soggetto a restrizioni, pertanto per le applicazioni pubbliche potrebbero essere applicabili ulteriori requisiti di verifica da parte di Google.

Per l'uso organizzativo privato, in particolare con Google Workspace, i requisiti possono essere diversi.

### 4. Creare il client OAuth

Aprire:

    Google Auth Platform
    → Clients

Creare un nuovo client OAuth.

Scegliere:

    Web application

Joomla è un'applicazione web lato server e richiede un client OAuth Web.

### 5. Configurare l'URI di reindirizzamento

Nel client OAuth, aggiungere l'URI di reindirizzamento autorizzato:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Utilizzare l'URL Joomla esatto.

È necessario registrare l'URL completo di callback.

La registrazione del solo:

    https://www.example.com

non è sufficiente.

### 6. Pubblicare o abilitare l'applicazione

A seconda del pubblico configurato e del tipo di account Google, potrebbe essere necessario pubblicare l'applicazione oppure aggiungere esplicitamente gli utenti come utenti di test.

Prima di eseguire la risoluzione dei problemi in Joomla, verificare che l'account utilizzato per SMTP sia effettivamente autorizzato ad autorizzare l'applicazione OAuth.

Dopo aver modificato:

*   il pubblico
*   gli utenti di test
*   gli ambiti richiesti
*   lo stato di pubblicazione
*   la configurazione del client OAuth

attendere un po' di tempo affinché le modifiche si propaghino.

In alcuni casi, l'operazione può richiedere fino a circa un'ora.

### 7. Copiare le credenziali OAuth

Google fornisce:

    ID client
    Segreto client

Un ID client Google ha normalmente un aspetto simile a:

    123456789012-example.apps.googleusercontent.com

Copiare entrambi i valori in Joomla.

Mantenere privato il segreto client.

### 8. Configurare Joomla

Utilizzare:

    Host SMTP:
    smtp.gmail.com
    
    Porta SMTP:
    587
    
    Sicurezza SMTP:
    STARTTLS
    
    Autenticazione SMTP:
    OAuth 2.0
    
    Indirizzo email mittente:
    user@example.com
    
    Nome utente SMTP:
    user@example.com

L'**Indirizzo email mittente** e il **Nome utente SMTP** dovrebbero normalmente essere identici.

L'utilizzo di un indirizzo mittente diverso può richiedere una configurazione aggiuntiva di alias o delega in Google Workspace o Gmail.

#### ID client OAuth2 Google

Utilizzare l'ID client OAuth creato in Google Cloud.

#### Segreto client OAuth2 Google

Utilizzare il segreto creato per il client OAuth Google.

#### Ambito OAuth2 Google

https://mail.google.com/

#### URL di autorizzazione OAuth2 Google

https://accounts.google.com/o/oauth2/v2/auth

#### URL del token OAuth2 Google

https://oauth2.googleapis.com/token

### 9. Autorizzare l'account

Salvare la configurazione di Joomla.

Avviare l'autorizzazione OAuth.

Joomla reindirizza l'amministratore a Google.

Accedere utilizzando l'account Gmail o Google Workspace configurato come:

    Nome utente SMTP

Approvare l'autorizzazione Gmail richiesta.

Google reindirizza a Joomla.

Joomla scambia il codice di autorizzazione con i token OAuth e memorizza il token di aggiornamento.

Il token di aggiornamento viene quindi utilizzato per richiedere nuovi token di accesso a breve durata ogni volta che è necessaria l'autenticazione SMTP.

## Verifica finale

Al termine della configurazione, verificare quanto segue:

*   L'autenticazione SMTP è impostata su `OAuth 2.0`.
*   L'indirizzo email mittente corrisponde al nome utente SMTP.
*   Il nome utente SMTP corrisponde alla casella di posta autorizzata.
*   L'ID client è corretto.
*   Il segreto client è corretto.
*   L'ambito corrisponde al provider.
*   L'URL di autorizzazione è corretto.
*   L'URL del token è corretto.
*   L'URL di callback Joomla è registrato esattamente presso il provider.
*   L'applicazione OAuth è abilitata o pubblicata per l'utente interessato.
*   Le modifiche lato provider hanno avuto tempo sufficiente per propagarsi.
*   Joomla ha completato correttamente l'autorizzazione OAuth.
*   Joomla ha ricevuto un token di aggiornamento.
*   È possibile inviare correttamente un'email di prova da Joomla.

*Tradotto da openai.com*