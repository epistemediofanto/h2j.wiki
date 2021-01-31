Attualmente è possibile indicare come espressione l'invocazione di un metodo o la proprietà di un oggetto a patto di aver creato i getter e setter.
Le espressioni devono essere racchiuse tra #{ e }, una espressione valida è ad esempio #{obj.method()}.

Le espressioni vengono valutate solo nei tag html con namespace: "http://java.h2j.org" ed in questi solo gli attributi.

Esistono due diverse modalità di valutazione: valutazione pre-response e valutazione post-request esse vengono applicate a seconda dei tag.

# pre-response

La valutazione permetti di invocare un metodo/proprietà prima che il server esegua la response.
La modalità è disponibile per qualsiasi tag html a patto di dichiarare il corretto namespace, esempi di chiamata sono:

`<j:div class="miaclase" hidden="#{obj.visualizza()}">`

`<option value="#{v.sigla}"><j:out value="#{v.descrizione}" /></option>`


# post-request

La valutazione permette di invocare un metodo/proprietà di un oggetto alla ricezione della richiesta sul server. Supponendo di aver dichiarato il namespace `xmlns:j=http://java.h2j.org"`

Solo i tag `<j:a>`, `<j:form>`, <j:button> ammettono questo tipo di valutazione.

`<j:button type="submit" class="miaclasse" formaction="#{objA.edit(objB.id)}">`

La valutazione di questa espressione è ibrida, in parte avviene in pre-response dove vengono valutati solo i parametri della chiamata, se presenti, ed in parte in post-request dove viene eseguita la chiamata al metodo dell'oggetto.


