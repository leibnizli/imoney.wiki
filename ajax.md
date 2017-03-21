## get
```js
$.ajax({
    url: "jsonp.php",
    type: "get",
    data: {
        name: "iMoney"
    },
    success: function(data) {
        console.log(data)
    }
});
```
## post
```js
$.ajax({
    url: "jsonp.php",
    type: "post",
    data: {
        name: "iMoney"
    },
    success: function(data) {
        console.log(data)
    }
});
```
## jsonp

```js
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
});
```