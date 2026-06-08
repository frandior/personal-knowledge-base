[TOC]
### 1.类型

> never：不能返回值，function默认返回undefined

```typescript
function handleError():never{
	throw new Error('运行错误')
}
```
> void：只能返回undefined

```typescript
function handleChange():void{
	console.log("只执行，不反悔")
	return undefined;
}
```

> Object:对象不确定，扩展写法

```typescript
let person:{
	name:string;
	age?:number;
	[key:string]:any  //可扩展参数，可多个
}

person = {name:'tom',gender:'男',city:'北京'}
```

> tuple:元组

```typescript
let arr1:[number,string] = [100,'a'] //限制数量和类型
let arr2:[number,...string[]] = [1000,'a','b','c']  //可扩展 string类型
```

> enum:数字枚举有反向映射，字符串枚举没有反向映射

```typescript
enum Direction1{
	Up,
	Down,
	Left,
	Right
}
console.log(Direction1)//{0:'Up',1:'Down',2:'left',3,'Right',Up:0,Down:1,Left:2,Right:3}

enum Direction2{
	Up = "up",
	Down = "down",
	Left = "left",
	Right = "right"
}
console.log(Direction2)//{Up:'up',Down:'down',Left:'left',Right:'right'}
```

> type:结合void特例,为实现箭头函数简写方法,返回值无法被进行操作。

```typescript
type Func = () => viod;
const loginFun : Func = ()=> 666;	//成立
let x = loginFun();
console.log(x);						//666
if(x)console.log(x);				//报错 无法测试"void"类型的表达式的真实性


let src = [1,2,3],res = [];
forEach(item=>res.push(item)); //forEach:void 成立


```
### 2.class

> &#x20;修饰符

| 修饰符       | 范围         | 功能     |
| :-------- | :--------- | :----- |
| override  | 子类         | 覆写父类方法 |
| private   | 类内部        | 访问     |
| protected | 类内部 子类     | 访问     |
| public    | 类内部 子类 类外部 | 访问     |

> 抽象类

```typescript
abstract class Package{
	constructor(public weight:number){},
	abstract calculate():number,
	printPackage(){
		console.log(`包裹重量为：${this.weight}kg,运费为：${this.calculate()}元}`)
	}
}

class StandardPackage extends Package{
		//private unitPrice:number //简写代替
	constructor(
		weight:number,
		private unitPrice:number  //简写代替 unitPrice:number
	){
		super(weight)
		// this.unitPrice = unitPrice //简写代替
	}
	calculate():number{
		return this.weight * this.unitPrice
	}
}

const s1 = new StandardPackage(10,5)
s1.printPackage() //包裹重量为：10kg,运费为：50元
```

### 2.引用声明

> HTMLElement:继承于Element

```typescript
const input = document.querySelector('input[type=text]') as HTMLElement;
//HTMLElement 是 HTML 文档中某个元素的具体类型，该类型包含了所有 HTML 元素的共有属性和方法，如 CSSStyleDeclaration 和 EventTarget。
//Element 是 HTMLElement 的基本类型，它表示文档中任何类型的标记元素（如 div、span、p 等），包括非 HTML 元素。 Element 类型只包含最基本的属性（如 tagName 和 attributes）和方法（如 getAttribute() 和 setAttribute()）。

```

> Event:事件的基本类型，所有不同类型的event事件都是继承于Event类型

```typescript
MouseEvent（鼠标事件）
PointerEvent（指针事件）
KeyboardEvent (键盘事件)
ProgressEvent (进度事件）
```
> Plugin:自带install方法，挂载在app上时使用

```typescript
import { Plugin } from "vue";
```
### 3.namespace
> 命名空间
```typescript
export namespace status {
  export enum enums { 
    '正常'='1',
    '停用'='2'
  }
};
```
### 4.interface
> readonly和ReadonlyArray只读，不能修改
```typescript
interface target{
  readonly event:string,
  points:ReadonlyArray<string>,
}
```
> 定义方法
```typescript
interface Fun{
  (name:string,age:number):string
}
const fun: Fun = (n, a) => {
  return n + ' is ' + a + ' years old';
};
```
> 类实现接口
```typescript
interface Alarm {
    getArea(): number;
}
interface Light {
    lightOn(): void;
    lightOff(): void;
}
class Car implements Alarm, Light {
    getArea() {
        return Math.random();
    }
    lightOn() {
        console.log('Car light on');
    }
    lightOff() {
        console.log('Car light off');
    }
}
```
> 接口继承类
```typescript
class Point {
    x: number;
    y: number;
    constructor(x: number, y: number) {
        this.x = x;
        this.y = y;
    }
}
interface Point3d extends Point {
    z: number;
}
let point3d: Point3d = {x: 1, y: 2, z: 3};
```
### 5.Generics
>泛型
```typescript
//T: 代表 "Type"，是最常见的泛型类型参数名。
class Stack<T> {
    private items:T[] = [];
    push(item:T) {
        this.items.push(item);
    }
    pop():T{
        return this.items.pop();
    }
}
let strStack = new Stack<string>();
//K, V: 用于表示键（Key）和值（Value）的泛型类型参数。
interface KeyValuePair<K, V> {
    key: K;
    value: V;
}
//E: 用于表示数组元素的泛型类型参数。
function printArray<E>(arr: E[]): void {
    arr.forEach(item => console.log(item));
}
//R: 用于表示函数返回值的泛型类型参数。
function getResult<R = number>(value: R): R {
    return value;
}
//U, V: 通常用于表示第二、第三个泛型类型参数。
const combine = <U, V>(first: U, second: V): string => {
    return `${first} ${second}`;
}
```
> 泛型约束
```typescript
//keyof 关键字可以用于获取一个类型 Type 的所有属性名，返回一个字符串字面量类型
//extends 关键字表示限制 key 的取值只能是 Type 类型中已有的属性名
interface ObjSetter {
  <O extends {} = { id: number; name: string }, K extends keyof O, V extends O[K]>(obj: O, key: K, value: V): V; 
}
const setValueOfObj: ObjSetter = (obj, key, value) => (obj[key] = value);
setValueOfObj({ id: 1, name: 'name' }, 'id', 2); // ok
setValueOfObj({ id: 1, name: 'name' }, 'name', 'new name'); // ok
setValueOfObj({ id: 1, name: 'name' }, 'age', 2); // ts(2345)
setValueOfObj({ id: 1, name: 'name' }, 'id', '2'); // ts(2345)
```
### 6.Utility Types
>实用类型

>Partial

```typescript
type State = {
  loading: boolean
  list: Array<any>
  page: number
}
type StateT = Partial<State>
//全部转为非必填
```
>Required

```typescript
type State = {
  loading?: boolean
  list?: Array<any>
  page?: number
}
type StateT = Required<State>
//全部转为必填
```

### 7.Parameters ConstructorParameters
> 提取函数/构造函数的参数类型返回一个元祖

```typescript
function example(a: string, b: number): boolean {
    return b > 0;
}
type ExampleParams = Parameters<typeof example>; // 返回 [string, number]

class Socket {
    constructor(wsUrl: string) {
        // ...
    }
}
type SocketParams = ConstructorParameters<typeof Socket>; // 返回 [string]
```

### 7.ReturnType
> 提取函数返回值类型

```typescript
function createAdder(n: number): (x: number) => number {
    return function(x: number) { return x + n; };
}
type AdderFunctionReturnType = ReturnType<typeof createAdder>; // AdderFunctionReturnType的类型为(x: number) => number
```

### 8.InstanceType
> 该函数返回（构造） 由某个构造函数构造出来的实例类型组成的类型

```typescript
import MyModal from './MyModal.vue'
const myModal = ref<InstanceType<typeof MyModal> | null>(null)
const openModal = () => {
 myModal.value?.open()
}
```

### 9.Record
> Record<K,T>构造具有给定类型T的一组属性K的类型，用于属性映射。

```typescript
interface EmployeeType {
    id: number
    fullname: string
    role: string
}
 
let employees: Record<number, EmployeeType> = {
    0: { id: 1, fullname: "John Doe", role: "Designer" },
    1: { id: 2, fullname: "Ibrahima Fall", role: "Developer" },
    2: { id: 3, fullname: "Sara Duckson", role: "Developer" },
}
```