# DOM/HTML Handlers and DOM/HTML Factories

We built Ui component with the ability to be extensible and configurable. For this reason we have inserted handlers and factories which can be replaced, just by using the interfaces provided.

## Handlers

In order to be able to manipulate DOM elements in any way, including elements that we create but also elements that we can retrieve from a Document (using xpath), we had to create an independent structure of handlers that can manipulate DOM without actually being part of it.

Building a DOM tree can be a painful process using only native functions, that's why we created DOMHandler and HTMLHandler, to replace multi-line functionalities with a single-line function call.

DOMHandler is responsible for applying simple DOM manipulations to xml documents, generic enough for all the document types. Let's see some examples here:

Adding an attribute:
```
// Normal DOMElement way
// The same way for get and remove
$element->setAttribute($name = 'id', $value = 'id_value');


// Using DOMHandler

// Set an attribute
$handler->attr(&$element, $name = 'id', $value = 'id_value', $validate = false);

// Get an attribute
$handler->attr(&$element, $name = 'id');

// Remove an attribute
$handler->attr(&$element, $name = 'id', $value = null);
```

The previous example might not say much, but moving on to more functionality, we have the following functions available:
* attr(DOMElement &$element, $name, $value = '', $validate = false)
* attrs(DOMElement &$element, $value = [])
* appendAttr(DOMElement &$element, $name, $value)
* data(DOMElement &$element, $name, $value = [])
* nodeValue(DOMElement &$element, $value = null)
* append(DOMElement &$parent, &$child)
* prepend(DOMElement &$parent, &$child)
* remove(DOMElement &$element)
* replace(DOMElement &$old, &$new)
* evaluate(DOMDocument $document, $query, $context = null)

