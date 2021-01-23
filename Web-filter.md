# H2J

H2J is a web filter, it work in four step

1. process request
2. [optional] invoke submit method
3. load html page
4. process the html page

## Process request

All submitted parameters are binding with the objects is context (CDI)

For example:

<j:input name="anagrafica.nome"/>

the value of the tag input is bound to the "nome" property of the object anagrafica.

## Invoke submit merhod




