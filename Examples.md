## Examples
* [Dynamically Add Content](#dynamically-add-content)

***

### Dynamically Add Content
It is possible to define or change the content of the document after the html-creator class has been created:

```Javascript
var htmlCreator = require('html-creator');
var html = new htmlCreator();

html.setContent([{ type: 'body' }]);
html.document.findElementByType('body').content = 'Added content!';

console.log(html.renderHTML());

// <!DOCTYPE html><body>Added content!</body></html>
```