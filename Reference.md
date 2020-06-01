# Jade.JS Method Reference
### DOM Methods:
`$(_elem_)` Query Selector\
`$d(_elem_)` ID Selector\
`$c(_elem_)` Class Selector\
`$t(_elem_)` Tag Name Selector\
`$renderHTML(_html_, _elem_)` Adds HTML to the selected element\
`$html(_elem_, _html_)` Replaces innerHTML to the html parameter.\
`$placeNode(_elem_, _newnode_, _oldnode_)` Works like insertBefore. Elem parameter indicates which is parent element of the two nodes\
`$appendNode(_node_)` Appends the `node` as a child to the body element.\
`$empty(_elem_)` Empties the element selected by the `elem` parameter.

### CSS:

`$style(_elem_, _propname_, _valofprop_)` Sets `style.propname` of `elem` to `valofprop`. \
`$addClass(_elem_, _optional amount of classnames_)` Adds classes of `elem` with the name of `optional amount of classnames`. \
`$removeClass(_elem_, _optional amount of classnames_)` Removes classes of `elem` with the name of `optional amount of classnames`. \
`$toggleClass(_elem_, _optional amount of classnames_)` Toggles classes of `elem` with the name of `optional amount of classnames`. 

### Classes (to use them, use the `new` keyword and assign them to a variable):

`$SelectAndExecute(_elem_, _event_, _function_)` Gives `elem` the event `event` and when the event happens, `function` gets executed. \
`$SelectAndExecute(_elem_, _event-functionobj_)` Same as above, but for `_event-functionobj_`, it has to be an object with the properties `events` and `functions`. \ 
They both have to be arrays.  
For the first event, the first function is executed, and for the second event the second function and so on. \ 
You use it to attach multiple events to the same element. \
`.finish()` It applies to the SelectAndExecute class and you use it like this: 
`var sel = new SelectAndExecute("#id", "load", function() { console.log(" Content Loaded!") });` 
`sel.finish();`

### AJAX:

`fetchFile(_url_, _options_)` Fetches `url` with `options`, which has to be an object. \ 
`options` possible properties: method, async, data, setCSP, setScriptNonce, JS. \
method is the XMLHttpRequest method, async is the XMLHttpRequest async parameter, data is the XMLHttpRequest data. setCSP sets CSP for the document, setScriptNonce sets the nonce of the script being used, JS is a boolean, which determines if the responseText is JS. `true` if it is JS, and `false` if not. The JS should be wrapped in a function. \
`$.ajax({})` Almost exactly the same as JQuery.ajax({}). It has the same properties as fetchFile.    

## Error Handling:

`$checkForErrors(_code_)` Checks for Errors in the `code` parameter.\

## Event Methods:

`$mouseX(_event_); $mouseY(_event_);` Gets clientX and clientY of `event`.

## Data types methods:

`$parseJSON(_json_, _keyvalfunc_, _whendonefunc_)` Parses `JSON`, evaluates the `keyval func` like JSON.parse(), and calls a callback when the parsing is done. Returns parsed `JSON`. \
`$stringifyJSON(_json_, _whendonefunc_)` Stringifies `JSON`, and calls a callback function when done. Returns stringified `JSON`.\
`$parseXML(_xml_, _whendonefunc_)` Parses `XML` and calls a callback function when done. Returns parsed `XML`\

## Misc:

`$slideshow(_cont_, _ms_, _cb_)` Runs image slideshow with `cont` class and transitions in `ms`. Also, there is a callback. \
If you assign $slideshow() to a variable, you can use the variablename.next() and variablename.previous() methods to transition between slides. \
`$typeEffect(_txt_, _ms_, _cont_)` Writes `txt` in `ms` inside of `cont`. \

  