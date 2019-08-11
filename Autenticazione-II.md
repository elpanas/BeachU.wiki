# Login di un utente già registrato
1. L'API verifica che l'utente non sia già loggato con la funzione controllaSessione()
2. Verifica che l'utente sia presente nel database e che la password sia corretta con la funzione controllaUtente()
<pre>
function controllaUtente($db,           // input: oggetto per comunicare col database
                         $idu,          // input: id utente
                         $password) {   // input: password dell'utente

    $esito = false;
    $psw = hash('sha1',str_replace('/','',$password)); // codifica la password in sha1
    $query = "SELECT * FROM utenti WHERE id = $idu AND password = '$psw'";
   
    if($result = $db->query($query))
        if ($result->num_rows > 0)
            $esito = true;
 
    $result->free(); // libera la memoria

    return $esito;  // output: indica se i parametri esistono e sono corretti
}
</pre>
3. crea un nuovo record nella tabella sessioni nel db