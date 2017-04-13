

#How the Composite Pattern is used by jQuery
you can see a javascript file called compositevalue.js that explain in javascript how jquery perform.
The Composite Pattern is an integral part of jQuery's architecture and is applied from the very core $() function itself. Each call to the $() function creates and returns an element collection object, which is often simply referred as a jQuery object. This is exactly where we see the first principle of the Composite Patterns; in fact, instead
of returning a single element, the $() function returns a collection of elements.
The jQuery object returned is an Array-like object that acts as a wrapper object and carries the collection of the retrieved elements. It also exposes a number of extra properties as follows:

The length of the retrieved element collection

The context that the object was constructed

The CSS selector that was used on the $() function call

A prevObject property in case we need to access the previous element collection after chaining a method call