Rule ID:`meta-charset`  
  
Description: There must have a meta tag in head tag and there must have a meta tag which can specify a charset.
  
Level: error 

Value: true/false
  
The correct sample:
```
<head><meta charset="utf-8"></head>
<head><meta http-equiv="charset" content="utf-8"></head>
<head><meta http-equiv="Content-Type" content="charset=utf-8"></head>
<head><meta http-equiv="Content-Type" content="text/html;charset=utf-8"></head>
```
  
The wrong sample:
```
<head><meta></head>
<head><meta http-equiv="charset" content=""></head>
<head><meta http-equiv="Content-Type" content="charset:utf-8"></head>
<head><meta http-equiv="Content-Type" content=""></head>
```