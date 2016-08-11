# DOM/HTML Handlers and DOM/HTML Factories

We built Ui component with the ability to be extensible and configurable. For this reason we have inserted handlers and factories which can be replaced, just by using the interfaces provided.

## Handlers
In order to be able to manipulate DOM elements in any way, including elements that we create but also elements that we can retrieve from a Document (using xpath), we had to create an independent structure of handlers that can manipulate DOM without actually being part of it.

Building a DOM tree can be a painful process using only native functions, that's why we created DOMHandler and HTMLHandler, to replace multi-line functionalities with a single-line function call.

### DOMHandler
DOMHandler is responsible for applying simple DOM manipulations to xml documents, generic enough for all the document types. Let's see some examples here:

Adding an attribute:
```
// Normal DOMElement way
// The same way for get and remove
// Where $element is a DOMElement object
$element->setAttribute($name = 'id', $value = 'id_value');


// Using DOMHandler
$handler = new DOMHandler();

// Set an attribute
$handler->attr($element, $name = 'id', $value = 'id_value', $validate = false);

// Get an attribute
$handler->attr($element, $name = 'id');

// Remove an attribute
$handler->attr($element, $name = 'id', $value = null);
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

### HTMLHandler
HTMLHandler extends DOMHandler functionality with HTML specific functions. It provides easy-to-use one-line functions for handling HTML specific attributes so that we can make HTML rendering and manipulation easier. Examples:

```
$handler = new HTMLHandler();

// Using HTMLHandler, we can simply add a class to the element
// This function will not replicate the class if already exists
$handler->addClass($element, $class = 'new_class');

// Or add a style (append this to the style attribute)
$handler->style($element, 'color', 'blue');
$handler->style($element, 'font-size', '23px');
```

One of the most important functionalities (and useful) is select(). This function acts like a jQuery selector function, where we can provide a css selector and return the matched items. This function returns a DOMNodeList object and those objects can be manipulated using the handler itself:
```
$handler = new HTMLHandler();

// We want to find the document title and change the class and the value
$title = $handler->select($element->ownerDocument, $selector = '.web-document .title', $context = null)->item(0);

// Add a new class
$handler->addClass($title, $class = 'blue');

// Set the title
$handler->nodeValue($title, 'This is the document title');
```

HTMLHandler provides a list of HTML-specific functionalities:
* addClass(DOMElement &$element, $class)
* removeClass(DOMElement &$element, $class)
* hasClass(DOMElement $element, $class)
* style(DOMElement &$element, $name, $val = '')
* innerHTML(DOMElement &$element, $value = null, $faultTolerant = true, $convertEncoding = true)
* outerHTML(DOMElement $element)
* select(DOMDocument $document, $selector, $context = null)