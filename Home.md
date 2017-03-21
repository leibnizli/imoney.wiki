`iMoney.js` is a minimalist JavaScript library for modern browsers with a largely jQuery-compatible API.

## 快速上手

```html
<div id="result"></div>
```

```js
var $ = require("imoney");
var $result = $("#result");
$result.attr({
    title:"This is a title"
});
$result.html("<p>Hello World</p>") ;
```