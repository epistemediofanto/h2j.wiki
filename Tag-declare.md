Uso: **<j:delcare var=nomevar bean=nomebean/>**

Il tag declare permette di definire o dichiarare un oggetto, ad esempio:

	<j:declare var="o" bean="#{oggettoForm.dati.get(1)}" />

definisce il nome o come _alias_ della proprietà oggettoForm.dati.get(1), il suo uso semplifica essenzialmente il contesto, potremmo quindi scrivere o.nome al posto di oggettoForm.dati.get(1).nome.

Invece nell'esempio:

	<j:declare var="o" bean="org.zaleuco.example.Dato" />

viene dichiarato un nuovo oggetto "o", che non ha corrispondenza lato _server_ che possiamo utilizzare come un qualsiasi altro oggetto Dato e magari usarlo come argomento in una funzione.

Vedi [[Uso dei tag HTML]]

Vedi [[Valutazione dell'attributo]]

Vedi [[Esempio 1 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/declare1]]

Vedi [[Esempio 1 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/declare2]]

Vedi [[Esempio 1 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/declare3]]




