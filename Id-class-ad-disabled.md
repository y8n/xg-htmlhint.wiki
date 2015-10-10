Rule ID:`id-class-ad-disabled`  
  
Description: id and class should not contain ad-*/ad_*/*-ad.
  
Level: warning

Value: true/false
  
The sample:
```
<div id="test"></div>
```
  
The wrong sample:
```
<div id="ad-test"></div>
```