<j:out value="espressione" format="formato" shape="rappresentazione" />

Il tag valuta l'espressione in `value` e ne restituisce il valore, se presenti gli attributi, opzionali `format` o `shape`, ne formatta l'output.

Gli attributi `format` e `shape` si sovrappongono nella funzione, `format` non fa altro che invocare il metodo di String.format con pattern il formato ricevuto prima di restituire l'output. In tutti quei casi non coperti dal pattern è possibile customizzare l'output mediante il valore dell'attributo `shape` che permette di associare una classe di formattazione customizzata.

In generale non si ha la necessità di specificare l'attributo `shape` ma esso diviene fondamentale in caso di acquisizione del dato vedi [[Tag input]]

Esempi:

	<j:out value="#{oggettoForm.cognome}" />

Stampa il valore della proprietà cognome

	<j:out value="#{oggettoForm.reale}" format="%3.3f" />

Stampa il valore della proprietà reale formattata su tre cifre intere e tre cifre decimali.

	<j:out value="#{oggettoForm.oggi}" format="%1$td/%1$tm/%1$ty" />

Stampa la proprietà oggi, formattata come data gg/mm/aaaa

	<j:out value="#{oggettoForm.oggi}" shape="mdyDate" />

Stampa la proprietà oggi, formattata come data gg/mm/aaaa attraverso il formattatore custom mdyDate incluso nella libreria.



Vedi [[Tag Input]]

Vedi [[Valutazione dell'attributo]]

Vedi [[Esempio 1 |https://github.com/epistemediofanto/h2j/tree/main/Web/src/main/webapp/examples/out]]
