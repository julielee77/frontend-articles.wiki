# Vue.js overview
The progressive javascript framework.

自底向上增量开发的设计


# Vue.js bug
1. data=> null/undefiend  view=>rendering error
2. v-model data init
3. <el-table :data="list.items">  这个list在componet的data()里初始化，当请求到数据改变list.items值是可以渲染的，而在computed则完全不会渲染 list=new List()