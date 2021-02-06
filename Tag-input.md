# <input>
Il tag è importante perché permette il binding html verso java e viceversa, i parametri sottoposti a submit sono sempre valutati sia che passati in get che in post. Se il nome è compatibile con la struttura di un oggetto iniettabile l'oggetto viene creato, se necessario, e valorizzato.

# Binding html -> java 

l'attributo `name` determina con chi effettuare il binding, ad esempio `<input name="oggettoForm.nome"/>` in request viene eseguito il binding tra il valore "acquisito" dal tag e la proprietà nome dell'istanza oggettoForm.

# Binding java -> html

Il binding avviene grazie all'attributo value ad esempiot `<input value="#{oggettoForm.nome}" />` il valore della proprietà nome dell'istanza dell'oggetto oggettoForm viene riportato come valore dell'attributo prima di restituire la pagina al client.