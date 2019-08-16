# Prima registrazione

L'autenticazione di BeachU si basa su un meccanismo a sessioni, scaduta la quale il bot chiederà nuovamente il reinserimento della password.

Appena l'utente interagisce con i preferiti (cliccanto su <code>/preferiti</code> oppure su <code>Aggiungi ai preferiti</code>):
1. L'API invoca la funzione _aggiornaSessione()_ che verifica se la sessione di un utente è scaduta.
<pre>
function aggiornaSessione($db,       // input: oggetto per comunicare col database
                          $user){    // input: id della chat
    $user = $db->real_escape_string($user); // elimina caratteri extra dal parametro
    $db->query("UPDATE utenti
                SET sessione = 0
                WHERE TIMEDIFF(NOW(),sessione) > '24:00:00' AND
                      username = '$user'");
}
</pre>

2. Quindi invoca la funzione _gestioneLogin()_. Poichè l'utente non esiste ancora, la variabile vale NULL.
<pre>
function gestioneLogin($db,            // input: oggetto database
                       $username,      // input: username telegram
                       $dati_utente,   // input: dati dell'utente
                       $msg) {         // input: messaggio ricevuto

    $output = array('loggato' => false, // output: flag loggato e testo del messaggio da inviare
                    'testo' => '');

    if ($dati_utente == NULL) // l'utente non è registrato
        { 
        inserisceUtente($db,$username);  // inserisce l'utente nel db     
        $output['testo'] = 'Crea una password';
        }
[...]
</pre>
3. invoca la funzione _inserisceUtente()_ che crea un nuovo record
<pre>
function inserisceUtente($db,       // input: oggetto per comunicare col database
                         $user) {   // input: username telegram 
    $user = $db->real_escape_string($user);
    $db->query("INSERT INTO utenti SET username = '$user'");
}
</pre>
La situazione nel database sarà simile a questa:

| id | username | password | attesa_psw | sessione |
| -- | :------: | :------: | :--------: | -------- |
| 1 | elpanas | NULL | 1 | 0000-00-00 00:00:00 |

E' importante notare i valori di password e attesa_psw. Il sistema si prepara a ricevere una password con il prossimo messaggio.

Il bot invia quindi un messaggio testuale nella chat "Crea una password".

4. L'utente invia la password e sul web service viene invocata la funzione _gestioneLogin()_. Questa volta però, considererà la seconda opzione dell'if, cioè quando la password è NULL. In questo caso il messaggio appena ricevuto è la nuova password:
<pre>
elseif ($dati_utente['password'] == NULL) // l'utente c'è ma non la password
        {
        if (strpos($msg,'/') !== false) // l'utente ha inserito una password inaccettabile "/"
            $output['testo'] = 'Non sei ancora registrato/a
                     Inserisci una password priva dello slash iniziale "/"';
        else
            {
            inseriscePassword($db,$dati_utente['idu'],$messaggio); // inserisce la psw nel db            
            $output['testo'] = 'Registrazione completata!';
            $output['loggato'] = true;
            }
        }
</pre>

Il sistema svolge le verifiche del caso e la memorizza con la funzione _inseriscePassword()_.
Nota importante il cambio del flag da 1 a 0 e la data del campo sessione sulla data attuale.
<pre>
function inseriscePassword($db,         // input: oggetto per comunicare col database 
                           $idu,        // input: id utente
                           $password) { // input: password dell'utente
    $psw = hash('sha1',$password);  
    $db->query("UPDATE utenti 
                SET password = '$psw', 
                    attesa_psw = 0,
                    sessione = NOW()
                    WHERE id = $idu") or die($db->error);
}
</pre>