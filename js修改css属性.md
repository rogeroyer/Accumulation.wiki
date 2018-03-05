 ### **使用obj.style.cssTest来修改嵌入式的css**
```javascript
function changeStyle2() {
   var obj = document.getElementById("btnB");
   obj.style.cssText = "background-color:black; display:block;color:White;

}
```
***
### **使用更改外联的css文件，从而改变元素的css**
```javascript
<link href="css1.css" rel="stylesheet" type="text/css" id="css"/>

function changeStyle4() {
   var obj = document.getElementById("css");
   obj.setAttribute("href","css2.css");
 }

```