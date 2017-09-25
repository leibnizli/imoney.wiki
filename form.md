```html
<form id="login">
    <input type="text" value="123" name="name">
</form>
```

```js
import $ from "imoney";
import 'imoney/src/form';
//serialize
var data = $("#login").serialize();
console.log(data);
```