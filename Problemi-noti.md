# Entity non trovata

In html alcuni caratteri sono definiti o possono essere definiti/ridefiniti mediante la definizione di "entity". Ad esempio &amb; definisce il carattere &.
Può capitare che alcune entity già definite e utilizzate in bootstrap non vengano riconosciute, in tal caso vanno ridefinite. Ad esempio se volessimo ridefinire il carattere &, dovremmo anteporre la seguente definizione al documento html.

	<!DOCTYPE div [     
		<!ENTITY times "&#215;"> 
	]> 
	<html ...`
