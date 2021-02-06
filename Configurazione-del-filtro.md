# Tipo di file

La configurazione del filtro è preimpostata per intercettare le pagine con estensione h2j, ma è possibile variarla andando a specificare il valore del parametro `h2j.fileTypes` nel file descrittore di deployment `web.xml`, ad esempio:


	<context-param>
		<param-name>h2j.fileTypes</param-name>
		<param-value>xhtml</param-value>
	</context-param>


imposta come estensione i file *.xhtml, ATTENZIONE è possibile specificare una sola estensione e questa è case sensitive.

# Cache dei file
Per default la cache dei file è abilitata e così deve essere in ambiente di produzione. In sviluppo può far comodo disabilitare la cache per permettere le modifiche a caldo senza ri-deployare l'applicazione. Il parametro che controlla l'abilitazione della cache è `h2j.fileCache` a seguire l'esempio per disabilitare la cache:

	<context-param>
		<param-name>h2j.fileCache</param-name>
		<param-value>false</param-value>
	</context-param>


