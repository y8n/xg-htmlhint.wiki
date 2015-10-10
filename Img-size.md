Rule ID:`img-size`  
  
Description: Suggest have height and width attributes on img tags.
  
Level: info 

Value: true/false
  
The sample is recommend:
```
<img height="200" width="222" src="back.png">
```
  
The sample is not recommend:
```
<img height="" width="" src="back.png">
<img width="222" src="back.png">
<img height="" width="222" src="back.png">
<img height="200" width="" src="back.png">
<img height="200" src="back.png">
```