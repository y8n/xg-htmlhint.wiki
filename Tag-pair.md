Rule ID:`Tag-pair`  
  
Description:tag must be pair unless the tag is self-close
  
Level:error  
  
The correct sample:
```
<div></div><span></span>
```
  
The wrong sample:
```
<div><span></span></p>
```