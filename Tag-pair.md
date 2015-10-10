Rule ID:`tag-pair`  
  
Description:tag must be paired unless the tag is self-closed
  
Level:error  

Value: true/false
  
The correct sample:
```
<div></div><span></span>
```
  
The wrong sample:
```
<div><span></span></p>
```