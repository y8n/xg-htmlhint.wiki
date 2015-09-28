Rule ID:`doctype-first`  
  
Description:there must be a `doctype` and the tag must be first in document
  
Level:error  
  
The correct sample:
```
<!DOCTYPE HTML><html>
<!-- htmlhint doctype-first:false --><div></div>  //cancel rule by comment if code is a html fragment
```
  
The wrong sample:
```
<!-- comment --><!DOCTYPE HTML><html>
```