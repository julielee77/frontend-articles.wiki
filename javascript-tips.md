# javascript小技巧
### for循环条件
当遍历数组时，为避免重复求数组长度（特别是当数组为DOM对象时），写作
```
var ary=[1,9,0,6];
for(var i=0,v;v=ary[i];i++){
    console.log(v);
}
//1
//9
```
但上例中`v`作为循环条件真值判断，可用于数据皆为真值的情况。

故若不能保证全部为真值，可写作
```
var ary = [1,9,0,6];
for(var i = 0, len = ary.length; i<len; i++){
    console.log(ary[i]);
}
```
### 转换为Boolean
```
!!val => Boolean(val)
```
### 赋值时的后备值
```
var event = event || window.event;
```
避免了为对象赋值`null`或 `undefined`等假值。
### label语句
```
var num = 0;
coutermost;
for(var i = 0; i < 10; i++){
    for(var j = 0; j < 10; j++){
        if(i == 5 && j == 5){
            break outermost;
        }
        num++;
    }
}
console.log(num);
```


**Q:**

promise.all() ???
保证请求顺序结束后调用？