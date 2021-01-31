# <j:a>

Il tag è del tutto equivalente al tag standard html, con la possibilità di specificare come valore dell'attributo href, una pagina dinamica determinata dalla valutazione dell'attributo. Ad esempio andando a specificare come valore:

`href="#{obj.fun(1)}"`

Il link verrà calcolato "lato server", invocando il metodo della funzione "fun" dopo aver sottomesso la chiamata.

La valutazione è ibrida, ovvero i parametri della funzione vengono valutati al momento della generazione della pagina mentre l'oggetto principale verrà valutato solo al momento della sottomissione della chiamata. Ad esempio:

`href="#{objA.fun(1, objB.valore)}"`

Al momento di generare la pagina ove è riportato il codice, viene valutato objB.valore, mentre objA.fun viene valutato alla attivazione del link.

Nella figura sottostante è illustrato uno schema di interazione client/server mediante l'utilizzo del tag a.

![](https://raw.githubusercontent.com/epistemediofanto/h2j/main/src/site/imgs/docs/schema%20tag%20a.png)
