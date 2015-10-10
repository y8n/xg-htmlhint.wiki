Rule ID:`attr-value-quotes`  
  
Description:tag's attribute must be wrapped by double or single quotes
  
Level:error  

Value: double/single
  
The correct sample:
```
<div class='container'></div>  // attr-value-quote:"single"
<div class="container"></div>  // attr-value-quote:"double"
```
  
The wrong sample:
```
<div class='container'></div>  // attr-value-quote:"double"
<div class="container"></div>  // attr-value-quote:"single"
```