Si è scelto di utilizzare i metodi e gli oggetti forniti da Telegram per semplificare l'uso dell'app.
Ne vediamo di seguito 2 esempi.

**Menu Keyboard**

<pre>
// array contenente le voci di menu
$replyMarkup = array('keyboard' => array(array(array('text' => 'Preferiti'),
                                               array('text' => 'Invia posizione',
                                                     'request_location' => true))),
                     'resize_keyboard' => true,
		     'one_time_keyboard' => false
                );

// codifica l'array in formato json
$encodedMarkup = json_encode($replyMarkup);
</pre>

**Menu Inline** (cioè che appare sotto il messaggio)

A differenza del precedente, questo menu dà la possibilità di inviare messaggi silenti al web service

<pre>
// crea il bottone inline
        $inline_keyboard = array('inline_keyboard' => array(array(array('text' => 'Aggiungi ai preferiti',
                                                                                  'callback_data' => '/p'.$id_stabilimento))));		
        $encodedMarkup = json_encode($inline_keyboard);
</pre>

a cui il web service risponde con una HTTP Request, usando però il metodo Telegram _answerCallbackQuery_
<pre>
$url = API_URL . 'answerCallbackQuery';
</pre>