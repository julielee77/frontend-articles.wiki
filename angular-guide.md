# angular
## overview
```
// 定义angular应用
var app = angular.module('myApp', []);
app.controller('myAppCtrl',function($scope){
    $scope.message='Hello Angular!';
});
```
```
<div ng-app="myApp" ng-controller="myAppCtrl">
    <h2>{{message}}</h2>
</div>
```
angular应用程序分成三个组成部分，及对应MVC模型个部分。
### Templates  =>View

1. 表达式

    `{{}}`
    
    `<p ng-bind="msg"></p>` 
2. 指令`<grafana-app></grafana-app>`
    
    ```
    /* 自定义指令 */
    app.directive('grafanaApp', function() {
        return {
            //或 templateUrl
            template: '<div>grafana应用</div>',
            restrict: 'AEC',
            scope: '=',
            link: function(scope, element, attrs) {
                element.bind('click', function() {
                    scope.tabIndex = 2;
                    // 虽然=使scope双向绑定，但需要$apply调用一下
                    scope.$apply();
                });
            }
        }
    });
    ```

    >A:attribute, E:element, C:class

    >angular中的scope
    
    - 不指定，默认为false 单向绑定
    - scope:true 单向绑定，并创建新作用域
    - scope:{}  不绑定，创建新作用域
    - 指定绑定关系
        ```
        scope:{
            name:'=', // 通过属性双向绑定
            age:'@',  //单向绑定属性值
            say:'&'   //单向绑定方法
        }
        ```
### Logic & Behavior  =>controller
```
app.controller('myCtrl', funciton($scope) {
    $scope.firstName = 'John';
    $scope.lastName = 'Doe';
    $scope.fullName = function() {
        return $scope.firstName + $scope.lastName;
    }
});
```
### Data  =>Model

**service概念**

出于性能考虑，controller只在需要的时候才会初始化，一旦不需要就会被抛弃。而service可以用来永久保存应用的数据，并且可以在不同的controller之间使用，所有service都是单例模式

Angular提供了三种方法来创建并注册我们自己的service。
- factory
- service
- provider

此外，还有`contstant()` `value()`方法。

```
app.controller('customersCtrl',function($scope,$location){
    $scope.myUrl=$location.absUrl();
});
```
此处的`$location`是angular封装了js的location作为一个service，也可以自定义service。其它angular提供的服务还有`$http`,`$timeout`,`$interval`

**factory方式 **
```
app.controller('myFactoryCtrl', function($scope, myFactory) {
    $scope.artist = myFactory.getArtist();
});

app.factory('myFactory', function() {
    var _artist = '';
    var service = {};
    service.getArtist = function() {
        return _artist;
    }
    return service;
});
```
**service方式**

service使用new关键字实例化。
```
app.controller('myServiceCtrl', function($scope, myService) {
    $scope.artist = myService.getArtist();
});

app.service('myService', function() {
    var _artist = 'Nelly';
    this.getArtist = function() {
        return _artist;
    }
});
```
**provider方式**

provider是唯一可以传递进`.config()`函数的service。
```

```

## what it offer
### $anchorScroll
angular的route制定由anchor`#`实现，但可以用`HTML5spec`改为不带`#`。

但页面需滚动到制定anchor时
```
$anchorScroll([hash]);
```

**yOffset**
```
module.run('$anchorScroll',function($anchorScroll){
    $anchorScroll.yOffset=50;
);
```
### 处理请求
angular提供了处理请求的$http和$q，其中$q实现javascript的promise异步编程。

```
var deferred = $q.defer();
var promis = $http({
    method: 'GET',
    url: '...'
});
```
```
promise.then(function(res) {
    deferred.resolve(res.data);
}, function(res) {
    deferred.reject('There was an error');
});
```
或者
```
promise.success(function(data) {
    // ...
});
promise.error(function(err) {
    // ...
});
```
### transclude
说明是否需要将指令的元素嵌入到模版中。
```
// navbar template
```
<div>
    <div>...</div>
    <div ng-transclude></div>
</div>
```
<navbar>
    <div></div>
</navbar>
```
### ng-options
```
label for value in array
```

### $destory
angularjs中设置了定时任务之后，必须清除定时任务，不然angularjs会在离开这个controller后，仍然会执行这个定时任务。
```
$scope.$on('$destory',function()){
    $interval.cancel(timer);
}
```
## solutions to common problems
### 判断页面渲染完成
1. $viewContentLoaded
    ```
    // html
    <div>
    </div>
    ```
2. ng-init
    初始化作用域
3. 

## UI-- Angular Material
