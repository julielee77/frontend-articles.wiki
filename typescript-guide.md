# typescript
## overview
typescript是Javascript的超集，它可以编译成纯javscript（目前需编译成es5-注2017.01），类似有coffeescript等。

由微软开发，文件扩展名为.ts。

语法中用到了服务器语言，特别是C#的很多概念，如class/interface等。
## data type
弱类型变为强类型
```
function greeter(person: string) {
    return 'Hello, ' + person;
}

var user = 'Jane User';
document.body.innerHTML = greeter(user);
```
若赋值类型与声明的不同，编译shi时会报错。
## interface
```
interface Person {
    fistName: string;
    lastName: string;
}

function greeter(person:Person) {
    return 'Hello, ' + person.firstName + " " + person.lastName;
}

var user={ firstName: 'Jane', lastName: "User" };
document.body.innerHTML = greeter(user);
```
## class
class可与interface配合使用
```
class student {
    fullName: string,
    constructor(pulic firstName, public middleInitial, pulic lastName) {
        this.fullName = firstName + " " + middleInitial + " " + lastName;
    }
}

interface Person {
    firstName: string,
    lastName: string
}
```