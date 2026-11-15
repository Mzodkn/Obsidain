XML External entitiy
What is XML ?


```xml
<?xml version="1.0"?>
<user> <!--Root Element -->
	<name>Mohamed</name><!-- Children -->
	<age>20</age>
</user>

-------------------------------
<?xml version="1.0"?>
<!DOCTYPE Info[
<!ENTITY name "ahmed">
]>
<user> <!--Root Element -->
	<name>&name;</name><!-- Entity -->
	<age>20</age>
</user>
```
not allowed 
1- tag name is case sensitive 
2- "'><" not allowed in the xml doc directly 

DTD Types 
general 
previous examples 
parameter 
entity inside entity
predefined 
can include not allowed symbols using syntax `&#x3C;` 