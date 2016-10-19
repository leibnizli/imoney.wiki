```html
<form id="login">
    <input type="text" value="123" name="name">
</form>
```

```js
//序列化表单数据
var data = $("#login").serialize();
console.log(data);
```