#javascript Date对象
## function
### `Date.now()`
```
var time1 = Date.now();
// 兼容实现
var time2 = +new Date();
```
### `toLocaleString()` `toString()`
这两个函数在不同浏览器中返回的值大相径庭，因此一般使用自定义拼接字符串。
### `valueOf()`
返回日期的毫秒显示，因此可以很方便地比较日期。
