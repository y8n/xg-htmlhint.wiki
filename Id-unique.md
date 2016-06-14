Rule ID: `id-name-unique`  
  
Description: id must be different from each other
  
Level: error

Value: true/false
  
The correct sample:
```
<div id="container"></div> <input id="wapper" type="text" name="username" />
```
  
The wrong sample:
```
<div id="container"></div> <input type="text" id="container" />
```