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

## Invoke submit method

if you need to execute an objecr method, you can use a action of one form, for example

<j:form name="form" id="form" action="#{myobject.methodname('Maria', 'Anna')}" method="post">

In this example after filter step 1, is invoked the method "methodname" of the object "myobject" and send two parameters "Maria" and "Anna".




