Rule ID:`src-not-empty`  
  
Description: The src attribute of an img(script,link) must have a value.
  
Level: error

Value: true/false
  
The correct sample:
```
<img src="path/to/img">
<script src="path/to/lib"></script>
<link href="style.css">
<embed src="source">
<bgsound src="test">
<iframe src="otherframe"></iframe>
<object data="video"></object>
```
  
The wrong sample:
```
<img src="" />
<img src />
<script src=""></script>
<script src></script>
<link href="" type="text/css" />
<link href type="text/css" />
<embed src="">
<embed src>
<bgsound src="" />
<bgsound src />
<iframe src=""></iframe>
<iframe src></iframe>
<object data=""></object>
<object data></object>
```