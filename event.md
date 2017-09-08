```html
<div id="result" style="width:100px; height:100px;"></div>
```
```js
$result = $("#result");
var i = 0;
//绑定命名空间
$result.on("touchstart.name", function() {
    i++;
    if (i >= 2) {
        //基于命名空间移除事件
        $result.off("name");
    }
    console.log("iMoney.js");
});
//绑定事件
$result.on("touchend", function() {
    //移除事件
    $result.off("touchend");
    console.log("--touchend");
});
```

## delegate
```js
$(document.body).delegate('click', '.btn', function (e) {
    console.log(e.delegateTarget);
}, false);
```