## Comunicazioni Client-Server

Vediamone alcuni esempi presi direttamente dal codice

**HTTP Request**

Il protocollo è https

<pre>
define('API_URL', 'https://api.telegram.org/bot'.getenv("BOT_TOKEN").'/');
define('MAPBOX_URL', 'https://api.mapbox.com/geocoding/v5/mapbox.places/');
</pre>

**Connessione al database MySQL su Heroku**

In questo caso la connessione è codificata con SSL utilizzando dei certificati ad hoc
<pre>
$db = mysqli_init();
if (!$db)
    die('Errore di inizializzazione');

$db->ssl_set(PATH_TO_SSL_CLIENT_KEY_FILE, 
             PATH_TO_SSL_CLIENT_CERT_FILE,
             PATH_TO_CA_CERT_FILE, null, null);
             
if(!$db->real_connect(HOSTNAME,USERNAME,PASSWORD,DATABASE_NAME,3306,null,MYSQLI_CLIENT_SSL_DONT_VERIFY_SERVER_CERT))
        die('Errore di connessione ('.$db->connect_errno.') '.$db->connect_error);
</pre>

---

## Protezione dati sensibili
**Variabili d'ambiente**

Le API Key sono state inserite in variabili ambientali e richiamate al bisogno dalla funzione getenv(), fornita dal framework PHP.

<pre>
define('API_URL', 'https://api.telegram.org/bot'.getenv("BOT_TOKEN").'/');
</pre>

**Codifica delle password**

Le password vengono codificate con codifica hash e algoritmo sha1:

<pre>
$psw = hash('sha1',str_replace('/','',$password)); // codifica la password in sha1
$query = "SELECT * FROM utenti WHERE id = $idu AND password = '$psw'";
</pre>

## Altri sistemi di sicurezza

**Prevenzione da SQL Injections**

Utilizzando la funzione PHP _real_escape_string()_, si evita che venga eseguito del codice malevolo

<pre>
function controllaPreferito($db,$ids,$user) {

    $esito = false;
    $user = $db->real_escape_string($user);
    $query = "SELECT id
              FROM preferiti
              WHERE idstab = $ids AND
                    idutente = (SELECT id FROM utenti WHERE username = '$user')";
   
    if($result = $db->query($query))
        if ($result->num_rows > 0)
            $esito = true;
 
    $result->free();
	
    return $esito;
}
</pre>
**Restrizione degli URLs per l'API Mapbox**

Al servizio mapbox potrebbero accedere altri siti non autorizzati, ammesso che abbiano il token. Per evitare questa eventualità, l'url del sito dove risiede BeachU (heroku) è stato inserito in una white list degli url autorizzati direttamente sul sito dell'api. Significa che l'API esterna NON accetterà richieste HTTP proventienti da altri siti, pur possedendo il token.