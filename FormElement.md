# Platform Generic Form Item
Form builder/factory allows the creation of items with all the appropriate attributes in single-line calls. formItem is an internal object that is being used by the form builder in order to have less, more flexible and smarter code.

### PHP Examples
```
// Single-line creator of a form item
	
// Use class
use \UI\Forms\formControls\formItem;

// Create a form item
$fi = new formItem();

// This is a UIObject, so we build
// We use the chain pattern to get the DOMElement immediately
$item = $fi->build($tag = "select", $name = "gender", $id = "", $value = "", $class = "", $context = "")->get();

// Append item to anything
DOM::append($anything, $item);
```