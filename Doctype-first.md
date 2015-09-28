Rule ID:`doctype-first`  
  
Description:文件必须包含`doctype`标签且必须在起始位置  
  
Level:error  
  
The correct sample:
```
<!DOCTYPE HTML><html>
<!-- htmlhint doctype-first:false --><div></div>  //通过注释取消规则
```
  
The wrong sample:
```
<!-- comment --><!DOCTYPE HTML><html>
```