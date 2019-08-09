## Comunicazioni Client-Server

Vediamone alcuni esempi presi direttamente dal codice

**HTTP Request**

Il protocollo è https (livello applicazione)

<pre>
define('API_URL', '**https**://api.telegram.org/bot'.BOT_TOKEN.'/');
define('MAPBOX_URL', '**https**://api.mapbox.com/geocoding/v5/mapbox.places/');
</pre>

**Connessione al database MySQL su Heroku**
In questo caso la connessione è codificata con SSL (livello di trasporto) utilizzando dei certificati ad hoc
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

## Restrizione degli URLs
Potrebbero accedere ai servizi altri siti non autorizzati, ammesso che abbiano il token. Per evitare questa eventualità, l'url del sito dove risiede BeachU (heroku) è stato inserito in una white list degli url autorizzati direttamente sul sito dell'api. Significa che l'API esterna NON accetterà richieste HTTP proventienti da altri siti, pur possedendo il token.

---

## Prevenzione da SQL Injections
Utilizzando la funzione PHP real_escape_string(), si evita che venga eseguito del codice malevolo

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
