# Prerequisiti

L'attivazione del framework necessita della definizione del namespace "http://java.h2j.org", va quindi aggiunto alla pagina html, come per esempio:

`<html lang="en" xmlns:j="http://java.h2j.org">`

inoltre affinché le pagine vengano processate è necessario che l'estensione sia ".h2j", creata la pagina ".html" andremo pertanto a rinominarla in ".h2j".

# Uso generico

Il nuovo namespace può essere utilizzato sul qualsiasi tag html, la funzionalità del tag rimmarrà immutata, eccetto per alcuni tag riportati a seguire, ciò che varierà sarà la valutazione degli attributi del tag, ovvero il filtro andreà ad interpretare il valore dell'attributo e se presente una espressione riconosciuta verrà interpretata.

# Attivazione della valutazione

Se il valore del tag viene incapsulato in "#{...}" ne verrà valutato in contenuto, attualmente esistono delle limitazione sull'espressione utilizzabile limitata all'invocazione di un metodo o proprietà di un oggetto java. Sono ammesse espressioni del tipo:"

`#{obj.prop}`

oppure

`#{obj.method()}`

oppure 

`#{obj.method.prop}`

ecc...

# Custom tag

I tag per i quali vengono eseguite delle azioni particolari sono:

[[<j:a> | https://github.com/epistemediofanto/h2j/wiki/a-Tag]]

<j:button>

<j:form>

<j:include>

<j:includeif>

<j:repeat>

<j:select>