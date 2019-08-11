# Prima registrazione
Appena l'utente invia il comando /preferiti:
1. l'API verifica la presenza di un record nella tabella sessione con la funzione _controllaSessione()_
<pre>
function controllaSessione($db,         // input: oggetto per comunicare col database
                           $chatid){    // input: id della chat

    $loggato = 0;   

    $db->query("DELETE FROM sessioni WHERE TIMEDIFF(NOW(),scadenza) > '24:00:00'");
   
    $query = "SELECT loggato FROM sessioni WHERE chatid = $chatid";
   
    if($result = $db->query($query))
        if ($result->num_rows > 0)
            while($row = $result->fetch_assoc())
                $loggato = $row['loggato'];
 
    $result->free(); // libera la memoria

    return $loggato; // output: indica se l'utente è loggato
}
</pre>
2. Non trovando alcun record, viene invocata la funzione _inserisceUtente()_ che inserisce i dati dell'utente nel database, ad eccezione della password che imposta come NULL e il flag attesa_psw che viene impostato a 1 di default. Questo campo flag serve ad indicare all'API che il messaggio successivo sarà una password:
<pre>
function inserisceUtente($db,       // input: oggetto per comunicare col database
                         $user) {   // input: username telegram 
    $user = $db->real_escape_string($user);
    return $db->query("INSERT INTO utenti SET username = '$user'");
}
</pre>
3. Il messaggio successivo viene quindi considerato una password. l'API aggiorna il corrispondente valore nel database e inserisce un record nella tabella sessioni
<pre>
if ($dati_reg['psw']) // l'utente c'è ma non la password
    {
    inseriscePassword($db,$dati_reg['idu'],$messaggio); // inserisce la psw nel db
    inserisceSessione($db,$chatID);  // l'utente è registrato, quindi crea la sessione
    $text = 'Registrazione completata!';
    }
</pre>