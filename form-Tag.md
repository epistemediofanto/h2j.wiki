# <j:form>

Il tag permette di valorizzare di effettuare il binding html->java e java->h degli oggetti.

Il binding html verso java avviene in fase di request, vengono esaminati tutti i parametri inviati e se viene trovato un oggetto che corrisponde alle medesime caratteristiche questo viene valorizzato.
E' importante capire come dare il nome al capo di input, in questa release il fameword prevede che il nome dell'oggetto sia indicato nel nome del tag, ad esempio il valore del campo `<input name="oggettoForm.nome" >`, dopo la submit, andrà a valorizzare la probrietà nome dell'istanza di nome 'oggettoForm', affinché questo posso avvenire deve essere possibile iniettare l'oggetto.
La validità  di scope dell'oggetto ovviamente sarà data dallo scope specificato in quest.

Un esempio di form è la seguente:

	<j:form action="#{oggettoForm.submit('esform.xhtml', 'out.xhtml')}"
		name="form" method="post" id="my_form">

		<label for="oggettoForm.nome">Nome</label>
		<input type="text" placeholder="testo" id="oggettoForm.nome"
			name="oggettoForm.nome" value="#{oggettoForm.nome}" />
		<input type="submit" value="submit" />
	</j:form>

