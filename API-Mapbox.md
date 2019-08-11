Nel caso l'utente scelga di inviare la posizione, il web service riceverà un messaggio in formato json uguale ai precedenti, ma con in più le coordinate.

Dopo aver effettuato la conversione con _json_decode()_, memorizza i valori di latitudine e longitudine

<pre>
$longitudine = isset($content["message"]["location"]["longitude"]) ? $content["message"]["location"]["longitude"] : '';
$latitudine = isset($content["message"]["location"]["latitude"]) ? $content["message"]["location"]["latitude"] : '';
</pre>

e li usa nella funzione _reverseMapbox()_

<pre>
function mapboxReverse($long, // input: longitudine
                       $lat){ // input: latitudine

    $url = MAPBOX_URL.$long.','.$lat.'.json?access_token='.MAPBOX_TOKEN.'&types=address';
   
    $inputhttp = inviaMsg(null,$url,false);
    
    $content = json_decode($inputhttp,true);

    $loc = $content['features'][0]['context'][1]['text'];
    
    return $loc; // loc: array con la località 
}
</pre>
La richiesta HTTP questa volta è stata effettuata ad un url sempre utilizzando il sistema di autenticazione con API key, ma con con metodo GET perchè il web service esterno non supporta POST (almeno nella sua versione gratuita).

Il risultato viene trasformato in array associativo ed estratta l'informazione che ci interessa.