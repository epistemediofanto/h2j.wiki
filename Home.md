# What is h2j?

H2J is a Java-based web application framework intended to simplify development integration of web-based user interfaces.
For use h2j you should have a basic understanding of Java programming language and web technologies HTML, CSS, AJAX, etc.
H2J is a MVC web framework that simplifies the construction of User Interfaces (UI) for classic applications using reusable UI components in a page.

# Benefits

H2J reduces the effort in creating and maintaining applications, which will run on a Java application server and combine the power of CDI and HTML. 
H2J facilitates Web application development by
* Providing reusable UI components
* Making easy data transfer between UI components
* Use CDI to managing UI state across multiple server requests
* Enabling implementation of custom components
* Simplifies the construction of pages in html and css

# How work?

H2J is a simple web-filter which pre/post elaborate your html page.

# Restriction
 
Pages html cannot contain javascript, the code must be included. 
Use 

`<script src="../myscript.js"></script>`