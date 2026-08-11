Every object in JavaScript is linked to another object of some kind, known as its prototype
By default 
Example : 
`let username = JACPOT` is object of
`String.prototype` which has  a `toLowerCase()`
object , which replace all `JACPOT` capital words to  `jacpot` and so on with this vuln 


```javascript
let username = 'moaz';
username.__proto__ /* String.prototype  OR*/  username['__proto__'] 
username.__proto__.__proto__ // Object.prototype 
username.__proto__.__proto__.__proto__ // null

```
## How do prototype pollution vulnerabilities arise?
- prototype pollution source - This is any input that enables you to poison prototype objects
- A sink - In other words, a JavaScript function or DOM element `eval()`
- An exploitable gadget - This is any property that is passed into a sink without proper filtering or sanitization.

## Prototype pollution sources

A prototype pollution source is any user-controllable input that enables you to add arbitrary properties to prototype objects. The most common sources are as follows:

- The URL via either the query or fragment string (hash)
	    `https://vulnerable-site.com/?__proto__[isAdmin]=true`
- JSON-based input
    
- Web messages

## Finding client-side
Burp `DOM Invader `
``vulnerable-website.com/?__proto__[foo]=bar`` - In your browser console, inspect `Object.prototype` 
```javascript
object.prototype.foo // "bar" indicates that you have successfully polluted the prototype // undefined indicates that the attack was not successful`
```
If the property was not added to the prototype, try using different techniques
`vulnerable-website.com/?__proto__.foo=bar`
then


the next step is to find a suitable gadget that you can use to craft an

exploit. In practice, we recommend using DOM Invader to do this, but

it's useful to look at the manual process as it may help solidify your

understanding of the vulnerability.

  

  

Look through the source code and identify any

properties that are used by the application or any libraries that it

imports.



In Burp, enable response interception (Proxy > Options > Intercept server responses) and intercept the response containing the JavaScript that you want to test.

  

  

Add a debugger statement at the start of the script, then forward any remaining requests and responses.

  

  

In Burp's browser, go to the page on which the target script is loaded. The debugger statement pauses execution of the script.

  

  

While the script is still paused, switch to the console and enter the following command, replacing YOUR-PROPERTY with one of the properties that you think is a potential gadget:

  

Object.defineProperty(Object.prototype, 'YOUR-PROPERTY', {

get() {

console.trace();

return 'polluted';

}

})

  

The property is added to the global Object.prototype, and the browser will log a stack trace to the console whenever it is accessed.

  

  

Press the button to continue execution of the script

and monitor the console. If a stack trace appears, this confirms that

the property was accessed somewhere within the application.

  

  

Expand the stack trace and use the provided link to

jump to the line of code where the property is being read.

  

  

Using the browser's debugger controls, step through

each phase of execution to see if the property is passed to a sink, such

as innerHTML or eval().

  

  

Repeat this process for any properties that you think are potential gadgets.

`/?__proto__[transport_url]=data:,alert(1)`