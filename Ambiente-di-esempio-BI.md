Per l'esempio basato su [[bootstrap Italia|Bootstrap Italia]] utilizzaremo i seguenti strumenti:
* codice da cui trarre l'esempio tratto da: https://github.com/italia/bootstrap-italia-playground
* framawork di bootstrap Italia, scaricabile da https://italia.github.io/bootstrap-italia/docs/come-iniziare/introduzione/
* apache tomcat 9, come server su cui provare il nostro esempio
* eclipse come ambiente di sviluppo

## Preparazione

1. scaricare ed installare tomcat ed eventualmente eclipse
2. creare un progetto maven - web application
2. scaricare i sorgenti dell'esempio da https://github.com/italia/bootstrap-italia-playground
3. scompattare il contenuto della directory bootstrap-italia-playground-master presente nello zip sotto la webapp del progetto
4. scaricare il frameword i bootstrap Italia da https://italia.github.io/bootstrap-italia/docs/come-iniziare/introduzione/
5. creare la directory node_modules/bootstrap-italia/dist sotto la webapp
6. scompattare in questa directory in frameword
7. editare la pagina index.html ed eseguire le seguenti modifiche:

modificare il codice in fondo dalla pagina da:
````
<!-- window.__PUBLIC_PATH__ points to fonts folder location -->
<script>window.__PUBLIC_PATH__ = '/node_modules/bootstrap-italia/dist/fonts'</script>

<script src="/node_modules/jquery/dist/jquery.min.js"></script>
<script src="/node_modules/popper.js/dist/umd/popper.min.js"></script>``
<script src="/node_modules/bootstrap-italia/dist/js/bootstrap-italia.min.js"></script>

<!-- alternatively, just use the bundled version of the library -->``
<!-- <script src="/node_modules/bootstrap-italia/dist/js/bootstrap-italia.bundle.min.js"></script>-->
````
a:
````
<!-- window.__PUBLIC_PATH__ points to fonts folder location -->
<script>window.__PUBLIC_PATH__ = '/node_modules/bootstrap-italia/dist/fonts'</script>

<!-- 
<script src="/node_modules/jquery/dist/jquery.min.js"></script>
<script src="/node_modules/popper.js/dist/umd/popper.min.js"></script>
<script src="/node_modules/bootstrap-italia/dist/js/bootstrap-italia.min.js"></script>
 -->
<!-- alternatively, just use the bundled version of the library -->
<script src="/node_modules/bootstrap-italia/dist/js/bootstrap-italia.bundle.min.js"></script>

<!-- App scripts -->
<script src="/js/main.js"></script>
````
Sostituire tutte le occorrenze della stringa node_modules con ./node_modules
Sostituire tutte le occorrenze della stringa href="/ con href="./

Correggere il path da ``<script src="/js/main.js"></script>`` in ``<script src="./js/main.js"></script>`` 

Avviare tomcat e testare la pagina.

## da html ad XHTML

prima di procedere è necessario far si che la pagina sia compliant con l'xhtml, vanno corretti tutti i tag che normalmente non vengono chiusi come meta, link, input e br

bisogna correggere anche il riferimento all'interno del tag `svg` cambiando `xlink:href` semplicemente in `href`.


