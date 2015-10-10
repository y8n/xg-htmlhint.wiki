Rule ID: `spec-char-escape`  
  
Description: do not use special characters in file
  
Level: error

Value: true/false
  
The correct sample:
```
<div>3&gt;2</div>
```
  
The wrong sample:
```
<div>3>2</div>
```