Il namespace java.h2j.org attribuito ad un tag attiva la valutazione dei suoi attributi nel caso in cui questi racchiudano come valore una stringa prefissata da #{ e seguita da }.

Gli attributi: `autofocus, checked, disabled, display, hidden, readonly, required` sono sottoposti ad una valutazione particolare. Sappiamo che essi non sono riconoscibili come attributi di un tag xml, ma sono validi in html, ovvero è lecito il codice 

	<input type="text" id="iname" name="iname" value="Sany" required>

h2j aspettandosi un codice in xhtml non ammette tale scrittura, innanzi tutto il tag input non è chiuso e bisogna ricordarsi di chiuderlo, inoltre required non è un attributo valido, ma è anche vero che scrivere:

	<input type="text" id="iname" name="iname" value="Sany" required="true"/>

è accettato come html e che il valore dell'attributo 'required' viene ignorata.

Nel caso in cui sia applicato il namespace java.h2j.org viene valutato il 'valore' dell'attributo e se `false` l'attributo per intero verrà rimosso.

In altre parole se la valutazione del valore dell'attributo required del tag:

	<input type="text" id="iname" name="iname" value="Sany" required="#{oggetto.proprieta}"/>

restituisce `false` l'attributo sarà rimosso ottenendo:

	<input type="text" id="iname" name="iname" value="Sany"/>

se, invece, restituisce `true` otterremo:

	<input type="text" id="iname" name="iname" value="Sany" required="true"/>

Precisamente l'attributo sarà presente o meno, se e solo se il suo valore è diverso da `false`.

**IMPORTANTE**: i tag e gli attributi e i valori devono essere sempre scritti in minuscolo!




