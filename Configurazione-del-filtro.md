# Configurazione
Per configurare il filtro è necessario seguire i seguenti passi, di cui alcuni opzionali:
1. configurare la libreria 
2. (opzionale) specificare il tipo di file
3. indicare il namsepace nei nostri file di presentazione
4. (opzionale) configurare la cache
5. (opzionale) trace binding propietà

ATTENZIONE: Le pagine elaborate non sono pagine HTML ma XML per cui è importante che i tag siano correttamente aperti e chiusi.

# 1. Libreria

# 2. Tipo di file

La configurazione del filtro è preimpostata per intercettare le pagine con estensione xhtml, ma è possibile variarla andando a specificare il valore del parametro `h2j.fileTypes` nel file descrittore di deployment `web.xml`, ad esempio:


	<context-param>
		<param-name>h2j.fileTypes</param-name>
		<param-value>xhtml</param-value>
	</context-param>


imposta come estensione i file *.xhtml, ATTENZIONE è possibile specificare una sola estensione e questa è case sensitive.

# 3. Namespace
L'interpretazione dei tag all'interno della nostra pagina viene attivata se il tag appartiene al namespace "java.h2j.org", è quindi necessario specificare il namaspace, ad esempio:

	<html lang="it" xmlns:j="http://java.h2j.org">
	...

# 4. Cache dei file
Per default la cache dei file è abilitata e così deve essere in ambiente di produzione. In sviluppo può far comodo disabilitare la cache per permettere le modifiche a caldo senza ri-deployare l'applicazione. Il parametro che controlla l'abilitazione della cache è `h2j.fileCache` a seguire l'esempio per disabilitare la cache:

	<context-param>
		<param-name>h2j.fileCache</param-name>
		<param-value>false</param-value>
	</context-param>


# 5. trace binding proprietà

Per aiutare lo sviluppatore è possibile abilitare il tracciamento della valorizzazione delle proprietà in fase di submit, a seguire il parametro da configurare per abilitare il tracciamento.

	<context-param>
		<param-name>h2j.trace</param-name>
		<param-value>true</param-value>
	</context-param>
