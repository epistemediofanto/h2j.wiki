# getter/setter

Attualmente per il getter di una proprietà booleana non è supportato in nome isNomeProprieta, ma il sistema si aspetta il metodo getNomeProprieta.

# Javascript

In linea generale non è consigliato inserire del codice javascript direttamente nella pagina in quanto questa DEVE rispettare il formato xhtml e quindi essere un xml valido, in javascript potrebbero essere presenti caratteri che violano questo principio.

Per evitare problemi si consiglia sempre in includere in codice.

# Entity non trovata

In html alcuni caratteri sono definiti o possono essere definiti/ridefiniti mediante la definizione di "entity". Ad esempio &amb; definisce il carattere &.
Può capitare che alcune entity già definite e utilizzate in bootstrap non vengano riconosciute, in tal caso vanno ridefinite. Ad esempio se volessimo ridefinire il carattere &, dovremmo anteporre la seguente definizione al documento html.

	<!DOCTYPE div [     
		<!ENTITY times "&#215;"> 
	]> 
	<html ...`
