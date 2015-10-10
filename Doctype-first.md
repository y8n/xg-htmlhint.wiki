Rule ID:`doctype-first`  
  
Description:there must be a `doctype` and the tag must be first in document.Warning lowercase 'doctype'.
  
Level:error/warning  

Value: true/false
  
The correct sample:
```
<!DOCTYPE HTML><html>
<!-- htmlhint doctype-first:false --><div></div>  //cancel rule by comment if code is a html fragment
```
  
The wrong sample:
```
<!-- comment --><!DOCTYPE HTML><html>
```

The warning sample:
```
<!doctype HTML><html>
```