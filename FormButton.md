# Platform Generic Form Button

Developers can create specific form buttons to match the platform or create their own buttons using FormElement (or FormInput). FormButton is an internal object that is being used by the form builder in order to have less, more flexible and smarter code.

The FormButton extends the FormInput which minimizes the code even more, allowing the platform to be faster and more efficient. Example:
```
// Single-line creator of a form button
	
// Create a form button
$fb = new FormButton();

// This is a UIObject (extends formItem), so we build
// We use the chain pattern to get the DOMElement immediately
// The type must be a valid button type, otherwise it will return NULL object
$button = $fi->build($title = "Submit", $type = "submit", $id = "", $name = "", $positive = FALSE)->get();

// Append input to form inner container
$container->append($button);


// We can also create buttons that look positive, like OK, Save, Execute
// While buttons like NO, Cancel, Reset look like simple buttons
$button = $fi->build($title = "Submit", $type = "submit", $id = "", $name = "", $positive = TRUE)->get();

// Append input to form inner container
$container->append($button);
```