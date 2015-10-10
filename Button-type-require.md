Rule ID:`button-type-require`  
  
Description: button tag must have a type attribute.
  
Level: warning 

Value: true/false
  
The correct sample:
```
<button type="button">OK</button>
<button type='submit'>Submit</button>
```
  
The wrong sample:
```
<button>Cancel</button>
<button type=""></button>
```