`iMoney.js`是一个移动端基础脚本框架。

##快速上手

```html
<div id="result"></div>
```

```js
require("imoney");
//此处可以使用类似Zepto的相关api进行业务逻辑操作
var $result = $("#result");
$result.attr({
    title:"这里显示的是结果"
});
$result.html('<p>' + Hello.say + '</p><p>这里是' + Name.say + '</p>') ;
```
```