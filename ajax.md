##get请求
```js
$.require(["1.1.0/ajax"], function() {
    $.ajax({
        url: "jsonp.php",
        type: "get",
        data: {
            name: "iMoney"
        },
        success: function(data) {
            console.log(data)
        }
    })
});
```
##post请求
```js
$.require(["1.1.0/ajax"], function() {
    $.ajax({
        url: "jsonp.php",
        type: "post",
        data: {
            name: "iMoney"
        },
        success: function(data) {
            console.log(data)
        }
    })
});
```
##jsonp请求

```js
$.require(["1.1.0/ajax"], function() {
    $.ajax({
        dataType: "jsonp",
        url: "jsonp.php",
        type: "get",
        data: {
            name: "iMoney"
        },
        success: function(data) {
            console.log(data)
        }
    })
});
```