Refactoring is the process of changing a software system in such a way that it does not alter the external behavior of the code yet improves its internal structure. 

* Build a solid set of tests for code 
* Before starting refactoring, check a solid suite of tests. These tests must be self-checking

### Extract Method
* It takes a code fragment that can be grouped together. 
* To extract method, you should figure out how to do it safely. _check local variables_

> Good code should communicate what it is doing clearly, and variable names are a key to clear code

### Move Method 
* If the method is on the wrong object, you should move the method to be on the object whose data it uses. 
* After moved the method, the next step is to find every reference to the old method and adjust the reference to use the new method. 
* Leaving the old method to delegate to the new method is sometimes useful if it is a public method and programmer doesn't want to change the interface of the other class. 

### Replace temp with query 
* Temps are often a problem in that they cause a lot of parameters to be passed around when they don't have to be. 
* They are particularly insidious in **long method**

### Replace the conditional logic with polymorphism 
* 'switch' statement is a bad idea to do the switch based on an attribute of another object. 
* Type information generally tends to be more volatile. 
