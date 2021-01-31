# Espressioni

Attualmente è possibile indicare come espressione l'invocazione di un metodo o la proprietà di un oggetto a patto di aver creato i getter e setter.
Le espressioni devono essere racchiuse tra #{ e }, una espressione valida è ad esempio #{obj.method()}.

Le espressioni vengono valutate solo nei tag html con namespace: .... ed in questi solo gli attributi.

Esistono due diverse modalità di valutazione: valutazione post-request e valutazione pre-response esse vengono applicate a seconda dei tag.

# post-request

La valutazione permette di invocare un metodo/proprietà di un oggetto alla ricezione della richiesta sul server.

# pre-response

La valutazione permetti di invocare un metodo/proprietà prima che il server esegua la response.

