I messaggi da inviare per mezzo di una richiesta HTTP sono costituiti da:
* **testo**: un messaggio testuale
* **chat_id**: un codice numerico che identifica la chat o il bot in questo caso. Permette di inviare il messaggio nella chat corretta
* **parse_mode**: è il tipo di formattazione del testo
* **reply_markup**: contiene una stringa in formato json che in questa app rappresenta un menu (normale o inline)

In BeachU i messaggi vengono composti dalla funzione _creaMsg()_

<pre>
function creaMsg($chatid,$text,$markup) {
	if($markup != null)
		$data = array(
				'text' => $text,
				'chat_id' => $chatid,
				'parse_mode' => 'html',
				'reply_markup' => $markup);
	else
		$data = array(
				'text' => $text,
				'chat_id' => $chatid,
				'parse_mode' => 'html');
	
	return $data;
}
</pre>

e inviati dalla funzione _inviaMsg()_ 

<pre>
function inviaMsg($data,$url,$post) {	
	
	//  inizializza l'oggetto connessione
	$ch = curl_init();
	//  imposta l'url
	curl_setopt($ch, CURLOPT_URL, $url);
	if($post) // in caso di chiamata post
	{
		//  imposta il metodo come POST
		curl_setopt($ch, CURLOPT_POST, count($data));
		//  campi della richiesta POST
		curl_setopt($ch, CURLOPT_POSTFIELDS, $data);
	}
	//  accetta la risposta
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
	//  esegue la richiesta POST
	$result = curl_exec($ch);
	//  chiude la connessione
	curl_close($ch);
	
	return $result;
}
</pre>

La risposta alla richiesta viene memorizzata nella variabile $result. Quasi sempre la risposta è una richiesta HTTP che contiene un file json, il quale viene decodificato per mezzo della funzione json_decode(), che lo converte in un array associativo.