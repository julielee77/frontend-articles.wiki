### 定时器介绍
javascript提供了两种定时器（标准js并未提供，但各浏览器环境和node.js提供了），即全局函数`setTimeout`和`setInterval`，并有对应的`cancel`函数。
`setTimout`和`setInterval`是异步代码，js是单线程，只有但没有任何同步代码执行时才执行异步代码。
## setTimeout 延时定时器
定时器只调用一次处理函数，故`cancel`不是很亟需。
```
var timer=setTimeout(handle,1000);
```
## interval 间隔定时器
定时器会按间隔调用，直到`cancel`定时器
```
var count=0;
var timer=setInterVal(function(){
  console.log(count):
  if(count>=10){
    cancelInterval(timer);
  }
  count+++;
},1000);
```
## 定时器妙用
### setTimeout实现setInterval功能
```
var count=0;
function multilate(){
  if(count<=10){
   setTimeout(multilate,1000);
  }
  console.log(count);
  count++;
}
multilate();
```
>思路解析：setTimeout调用的定时器里再调用函数本身，由于是条件式调用，故达到了`cancel`的作用。
### 函数时间间隔定时器
由于间隔时间是一个函数，即可变值，故只能用setTimeout实现
```
var count=0;
function multilate(){
  if(count<=10){
   setTimeout(multilate,100*count);
  }
  console.log(count);
  count++;
}
multilate();
```
