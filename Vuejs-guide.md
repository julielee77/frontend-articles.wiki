# Vue.js overview
The progressive javascript framework.

自底向上增量开发的设计


# Vue.js bug
1. data=> null/undefiend  view=>rendering error
2. v-model data init
3. <el-table :data="list.items">  这个list在componet的data()里初始化，当请求到数据改变list.items值是可以渲染的，而在computed则完全不会渲染 list=new List()
4. 数据更新了DOM未渲染
有时你想向已有对象上添加一些属性，例如使用 Object.assign() 或 _.extend() 方法来添加属性。但是，添加到对象上的新属性不会触发更新。在这种情况下可以创建一个新的对象，让它包含原对象的属性和新的属性：
```
// 代替 `Object.assign(this.someObject, { a: 1, b: 2 })`
this.someObject = Object.assign({}, this.someObject, { a: 1, b: 2 })
```


