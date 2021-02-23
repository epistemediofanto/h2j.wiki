# <j:form>

L'utilizzo della form abinata ad una sottomissione ad una pagina gestita dal filtro permette di trasferire proprietà direttamente dalla forma ad uno o più oggetti java.

## html to java

Il binding html verso java avviene in fase di request, vengono esaminati tutti i parametri inviati e se viene trovato un oggetto che corrisponde alle medesime caratteristiche questo viene valorizzato.

Il fase di response della pagina, nei campi di input va indicato il valore/propietà legato al campo stesso mediante l'attributo value, se consideriamo questo stralcio di codice:

	<j:form action="out.xhtml"
		name="form" method="post" id="my_form">

		<label for="nome">Nome</label>
		<input type="text" placeholder="testo" id="nome"  value="#{oggettoForm.nome}" />

		<input type="submit" value="submit" />
	</j:form>


il campo di input nome viene valorizzato con il valore della proprietà "oggettoForm.nome" in response, viceversa eseguita la submit, nella proprietà verrà memorizzato il valore del tag input.

Vedi [[Uso dei tag HTML]]

Vedi [[Valutazione dell'attributo]]

Vedi [[Esempio 1 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/form1]] sumbit di un valore

Vedi [[Esempio 2 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/form2]] submit ad una pagina dinamica

Vedi [[Esempio 3 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/form3]] submit di un oggetto dichiarato localmente nella pagina

Vedi [[Tag declare]]