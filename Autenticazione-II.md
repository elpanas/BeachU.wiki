# Login di un utente già registrato
1. L'API verifica che l'utente non sia già loggato come abbiamo già visto nella [pagina precedente](https://github.com/elpanas/BeachU/wiki/Autenticazione-I)

Ora consideriamo la terza parte della funzione _gestioneLogin()_

Il record esiste ed anche la password. Il sistema si prepara a ricevere la password dell'utente cambiando il valore del flag di attesa a 1 con la funzione _cambiaFlagAttesa()_
<pre>
elseif (!$dati_utente['attesa_psw'])
            {
            cambiaFlagAttesa($db,$dati_utente['idu']); // imposta il flag a 1
            $output['testo'] = 'Inserire la password'; // l'utente è registrato ma non loggato
            }
</pre>
2. Il messaggio successivo verrà interpretato come password ed innescherà l'ultima parte della funzione _gestioneLogin()_.
<pre>
elseif ($dati_utente['password'] != hash('sha1',$messaggio)) // la psw c'è, è un login ma la psw è errata
            $output['testo'] = 'Password errata';
    else       
        { 
        inserisceSessione($db,$dati_utente['idu']);  // l'utente è registrato e la psw è corretta, quindi crea la sessione
        cambiaFlagAttesa($db,$dati_utente['idu']); // imposta il flag a 0
        $output['testo'] = 'Login effettuato!';
        $output['loggato'] = true;
        }
</pre>
Dopo aver svolto le verifiche del caso, crea una nuova sessione con la funzione _inserisceSessione()_
<pre>
function inserisceSessione($db,$idu) {
    $db->query("UPDATE utenti SET sessione = NOW() WHERE id = $idu");
}
</pre>
Aggiorna il flag di attesa password e invia all'utente un messaggio di conferma.

Per le successive 24h l'utente risulterà loggato e non gli verrà richiesta la password