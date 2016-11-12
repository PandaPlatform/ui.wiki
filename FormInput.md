# Platform Generic Form Input
Form builder/factory allows the creation of inputs with all the appropriate attributes in single-line calls. FormInput is an internal object that is being used by the form builder in order to have less, more flexible and smarter code.

The FormInput extends the FormElement which minimizes the code even more, allowing the platform to be faster and more efficient. Example:
```
// Single-line creator of a form input
	
// Create a form input
$fi = new FormInput();

// This is a UIObject (extends FormElement), so we build
// We use the chain pattern to get the DOMElement immediately
// The type must be a valid input type, otherwise it will return NULL object
$input = $fi->build($type = "text", $name = "name", $id = "", $value = "", $required = FALSE)->get();

// Append input to form inner container
$container->append($input);
```

As seen above, we can create input items given the type and the name. Of course, in a form we can use more than inputs (select, textarea etc.) and this is why there is the FormElement object.