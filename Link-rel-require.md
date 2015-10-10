Rule ID:`link-rel-require`  
  
Description: link tag must have a rel attribute.
  
Level: warning 

Value: true/false
  
The correct sample:
```
<link rel="stylesheet" href="main.css">
```
  
The wrong sample:
```
<link type="text/css" href="main.css">
```