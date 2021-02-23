La valutazione dell'attributo di un tag avviene secondo il contesto in cui ci troviamo, esso è influenzato da:
* essere in fase di request
* essere in fase di response
* tag analizzato

I tag con namespace java.h2j.org innescano la valutazione degli attributi se questi hanno il valore o parte di esso racchiuso in #{ e }.
Gli elementi racchiusi tra i tag vengono riconosciuti e valutati esattamente come se fosse del normale codice java, questa valutazione avviene nella fase di restituzione della pagina in response.
Ad esempio:

	<j:out value="#{object.value}" />

verrà sostituito dal valore della proprietà value dell'oggetto ojbect.

	<j:out value="#{ix}" />

verrà sostituito dal valore della proprietà ix

## a, input, form

### a

Il tag java.h2j.org:a in relazione all'attributo href, in fase di response, non esegue la valutazione completa dell'espressione se il valore del tag è strettamente racchiusa tra #{ e }, in tal caso l'espression non viene valutata eccetto per le proprietà "definite" lato html.
Ad esempio:

	<j:a href="#{oggettoForm.link}">Link</j:a>

la valutazione dell'oggetto oggettoForm.link non avviene in fase di response, avverrà in una eventuale fase successiva di request e determinerà, dinamicamente, il link da navigare.

Se il tag è racchiuso nel tag repeat che definisce un oggetto 'locale', ad esempio:

		<j:repeat var="v" values="#{oggettoForm.dati}" index="ix" size="n">
			<j:a href="#{oggettoForm.invia(ix, 'ciao', v.nome)}">Link <j:out value="#{ix}" />
			</j:a>
			<br />
		</j:repeat>

i valori ix e v.nome verranno valutati al momento della generazione della pagina in response mente, oggettoForm.invia verrà valutato, come prima, in una eventuale fase successiva di request.

### button

il tag input si comporta come il tag a in relazione all'attributo formaction

### form

il tag form, in relazione all'attributo, action si comporta come il tag a per href

## input

Il tag input innesca la valutazione dell'attributo value anche se il suo namespace non è java.h2j.org

