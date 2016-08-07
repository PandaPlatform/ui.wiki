# Extending DOM functionality by php

Two are the base classes of the entire component, which extend php objects:

DOMItem:
```
class DOMItem extends DOMElement
{
}
```
DOMPrototype:
```
class DOMPrototype extends DOMDocument
{
}
```

Both of the objects are using two basic interfaces for handling the entire functionality and are standing there like observers for the building. Those are the DOMHandler and DOMFactory interfaces. Let's read about them on the next document.