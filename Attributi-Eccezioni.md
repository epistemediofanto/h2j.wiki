Il namespace java.h2j.org attribuito ad un tag attiva la valutazione dei suoi attributi nel caso in cui questi racchiudano come valore una stringa prefissata da #{ e seguita da }.

Gli attributi: `autofocus, checked, disabled, display, hidden, readonly, required` sono sottoposti ad una valutazione particolare. Sappiamo che essi non sono riconoscibili come attributi di un tag xml, ma sono validi in html, ovvero è lecito il codice 

	<input type="text" id="iname" name="iname" value="Sany" required>

h2j aspettandosi un codice in xhtml non ammette tale scrittura, innanzi tutto il tag input non è chiuso e bisogna ricordarsi di chiuderlo, inoltre required non è un attributo valido, è anche vero che scrivere:

	<input type="text" id="iname" name="iname" value="Sany" required="true"/>

è accettato come html, ma è anche vero che il valore di 'required' non ha alcun significato semantico.

Nel caso in cui sia applicato il namespace java.h2j.org e nel caso sia presente una espressione come valore, allora se la valutazione di questa espressione restituisce `false` l'attributo per intero verrà rimosso in fase di generazione della pagina.

In altre parole se la valutazione dell'attributo required del tag:

	<input type="text" id="iname" name="iname" value="Sany" required="#{oggetto.proprieta}"/>

restituisce `false` l'attributo sarà rimosso e verrà renderizzato:

	<input type="text" id="iname" name="iname" value="Sany"/>

se restituisce `true` verrà renderizzato:

	<input type="text" id="iname" name="iname" value="Sany" required="true"/>

Ovvero l'attributo sarà applicato se e solo se il suo valore è diverso da `false`.

**IMPORTANTE**: i tag e gli attributi e i valori devono essere sempre scritti in minuscolo!.




