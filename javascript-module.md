ES6已支持class和module，但各设备平台全面还需要一些时间。

以下为当前Javascript模块化编程的最佳实践。

## 模块实现

1. 函数写法
    ```
    function m1(){
        //...
    }
    function m2(){
        //...
    }
    ```
    上述函数m1、m2组成一个模块，使用时直接调用即可。
    
    但这种写法污染了全局变量，无法保证不与其它模块发生变量名冲突，而且成员间看不出直接关系。
2. 对象写法

    为解决上述缺点，可以将模块写成一个对象，所有成员都放在这个对象里面。
    
    ```
    var module=new Object({
        _count:0,
        m1:function(){
            //...
        },
        m2:funcction(){
            //...
        }
    });
    ```
    但这种写法会暴露所有模块成员，内部状态可以被外部改写。
3.  匿名函数写法
    ```
    var module=(function(){
        var _count=0;
        var m1=function(){
            //...
        }
        var m2=function(){
            //...
        }
        return {
            m1:m1,
            m2:m2
        }
    })();
    ```
4. 放大模式

    对匿名函数写法进行加工。如果一个模块很大，必须分成几个部分，或者一个模块需要继承另一个模块，则有必要采用“放大模式”。
    
    ```
    var module=(function(mod){
        mod.m3=function(){
            
        }
        return mod;
    })(module);
    ```
5. 宽放大模式
    在浏览器环境中，模块各部分通常都是从网上获取的，有时无法知道哪个部分会先加载。因此，需要采用“宽放大模式”允许参数可以是控对象。

    ```
    var module=(function(mod){
        //...
        return mod;
    })(window.module||{});
    ```
6. 输入全局变量
    ```
    var module=(function($,YAHOO)){
        //...
    })(jQuery,YAHOO);
    ```
## 模块规范
目前，常用的Javascript模块规范有两种：CommonJS和AMD。
### CommonJS
commonJS规范采用同步方式加载模块，它有一个全局的require()函数。

```
var math=require('math');
math.add(2,3);
```
从上述示例可以看出，CommonJS等加载完成才执行，浏览器处于“假死”状态。

CMD规范的实现如sea.js。
### AMD
采用异步方式加载模块，所有依赖这个模块的语句，都定义在一个回调函数，等到加载完成之后，这个回调函数才会执行。

```
require(['math'],function(math){
    math.add(2,3);
})
```
AMD的实现如require.js、nodejs等。

## require.js
作用：

1. 实现js文件的异步加载，避免网页失去响应；
2. 管理模块之间的依赖性，便于代码的编写和维护。


- html
    ```
    <script src="lib/require.js" defer async="true" data-main="js/main"></script>
    ```
- main.js
    ```
    require.config({
      paths: {
        // baseUrl:'../lib',
        'jquery': 'http://cdn.bootcss.com/jquery/1.12.4/jquery.min'
      }
    })
    require(['jquery', 'math'], function($, math) {
      //
      console.log(math.add(2, 3));
      console.log($.each([1, 2, 3], function(i, v) {
        return v + 1;
      }));
    });
    ```
- 模块定义(math.js)
    ```
    define( /*['myLib'],*/ function( /*myLib*/ ) {
      var add = function(x, y) {
        return x + y;
      }
      return {
        add: add
      }
    });
    ```
- 加载非规范库

    如underscore和backbone未采用AMD编写，加载它们则需要先定义它们的属性
    
    ```
    require.config({
    shim: {
    'underscore': {
      exports: '_'
    },
    'backbone': {
      deps: ['underscore', 'jquery'],
      exports: 'Backbone'
    }
    }
    })
    ```
- requirejs插件
    
    domready/text/image/json/mdown等

cmd和amd兼容写法：
`!(function(global) {
    // ...
    var thunder = {};
    if (typeof module !== 'undefined' && module.exports) {
        module.exports = thunder;
    } else if (typeof define === 'function' && define.amd) {
        define(function() {
            return thunder;
        });
    } else {
        global.thunder = thunder;
    }
})(window);`

// TODO:
CMD
AMD
UMD

es6
node
