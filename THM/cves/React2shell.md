## Understanding RSC and fight protocol
React Server Components  .Introduced in React 19 allows the components to be rendered on the server,Providing significant performance then send the rendered to the browser , the communicate  of  client and teh server relies  on react flight protocol

when a client needs a server function R-F send specific formatted req containing  serialized data that server deserialized  and processes  For example :
- `$@` denotes a chunk reference
- `$B` denotes a Blob reference
- References can include property paths using colon separation (e.g., `$1:constructor:constructor`)
The server process these references without proper validating that the reqed properties are legitimate  
## The core Vulnerability Unsafe deserialized 
React2shell is fundamentally an unsafe deserilaized vulnerability in how RSC handle incoming R-F protocol 
The vulnerability exists in requireModule Function with the react-server-dom-webpack package

```javascript
function requireModule(metadata) {  
 var moduleExports = __webpack_require__(metadata[0]);  
 // ... additional logic ...  
 return moduleExports[metadata[2]];  // VULNERABLE LINE  
}  
```
on `moduleExports[metadata[2]];`
it dosen't check the objects own properties 
### Firest what is prototype chain
```code
// The Animal prototype object
const Animal = {
  eats: true,
  makeSound() {
    console.log("Generic animal noise");
  },
};

-----------teh instance child

// The Animal prototype object
const Animal = {
  eats: true,
  makeSound() {
    console.log("Generic animal noise");
  },
};

```
internal link 
1- the search starts with the object itself
2- move up if not found to the object's prototype
3- continue 
4- the end at the end of the chain object.prototype and equal null

|**Operation**|**Property Exists On...**|**Search Path**|**Result**|
|---|---|---|---|
|`Dog.barks`|**Dog itself** (own property)|`Dog`|`true`|
|`Dog.eats`|**Animal** (the prototype)|1. **Dog** (No) $\rightarrow$ 2. **Animal** (Yes!)|`true`|
|`Dog.makeSound()`|**Animal** (the prototype)|1. **Dog** (No) $\rightarrow$ 2. **Animal** (Yes!)|`"Generic animal noise"`|
|`Dog.toString()`|**Object.prototype**|1. **Dog** (No) $\rightarrow$ 2. **Animal** (No) $\rightarrow$ 3. **Object.prototype** (Yes!)|`"[object Object]"`|
|`Dog.runs`|**Nowhere**|1. **Dog** (No) $\rightarrow$ 2. **Animal** (No) $\rightarrow$ 3. **Object.prototype** (No) $\rightarrow$ **null**|`undefined`|
the idea is like ssti wiht python go higher to access object to execute commands
via reference like `$1:constructor:constructor`