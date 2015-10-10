Rule ID:`id-class-ad-disabled`  
  
Description: id and class should not contain ad-*/ad_*/*-ad.
  
Level: warning

Value: true/false
  
The sample is recommend:
```
<div id="test"></div>
```
  
The sample is not recommend:
```
<div id="ad-test"></div>
<div id="ad_test"></div>
<div id="test-ad"></div>
<div id="test-ad"></div>
```