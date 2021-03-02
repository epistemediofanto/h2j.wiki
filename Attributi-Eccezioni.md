Il namespace java.h2j.org attribuito ad un tag attiva la valutazione dei suoi attributi se questi racchiudono al suo interno del valore una stringa prefissata da #{ e seguita da }.

Gli attributi: `autofocus, checked, disabled, display, hidden, readonly, required` sono sottoposti ad una valutazione particolare. Sappiamo che essi non sono riconoscibili come attributi di un tag xml, ma sono validi in html, ovvero è lecito il codice 

'<input type="text" id="iname" name="iname" value="Sany" required>'

h2j aspettandosi un codice in xhtml non ammette tale scrittura, quindi bisogna chiudere il tag input e trasformare required in attributo, ovvero dovremmo scrivere:

'<input type="text" id="iname" name="iname" value="Sany" required="true"/>'

ciò viene accettato anche come html, ma sappiamo che non è importate quanto riportato come valore di 'required', i valori true e false non sortiscono effetti.


