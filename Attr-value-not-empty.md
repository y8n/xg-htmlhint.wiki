Rule ID:`attr-value-not-empty`  
  
Description:tag's attribute must have a value unless it is a special attr,such as `disabled`,`required`
  
Level:warning

Value: true/false 
  
The correct sample:
```
<div class="container" disabled></div>
```
  
The wrong sample:
```
<div class=""></div>
```