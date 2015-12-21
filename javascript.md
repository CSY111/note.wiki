<!-- MarkdownTOC -->

- [Learning javascript](#learning-javascript)
	- [第一部分 javascript 语言核心](#第一部分-javascript-语言核心)
		- [类型，值，变量](#类型，值，变量)
		- [javascript 转义字符](#javascript-转义字符)
		- [**假值** 与 **真值**](#假值-与-真值)
		- [+ 操作符](#-操作符)
		- [++ 操作符](#-操作符-1)
		- [比较运算符和 "+" 运算符](#比较运算符和--运算符)
		- [in 运算符](#in-运算符)
		- [eval()](#eval)
		- [左值(没理解)](#左值没理解)
		- [&&](#)
		- [delete](#delete)
		- [for/in](#forin)
		- [Object.create()](#objectcreate)
		- [. 和 []](#-和-)
		- [属性赋值 (权威指南6.2节)](#属性赋值-权威指南62节)
		- [属性访问错误](#属性访问错误)
		- [检测属性](#检测属性)
		- [属性枚举](#属性枚举)
		- [属性 getter 和 setter](#属性-getter-和-setter)
		- [属性的特性](#属性的特性)
			- [复制属性的特性](#复制属性的特性)
		- [getter 和 setter 的老式 API](#getter-和-setter-的老式-api)
		- [对象的3个属性](#对象的3个属性)
			- [原型属性](#原型属性)
			- [类属性](#类属性)
			- [可扩展性](#可扩展性)
		- [序列化对象](#序列化对象)
		- [数组](#数组)
			- [数组长度](#数组长度)
			- [数组方法](#数组方法)
				- [数组元素的添加和删除](#数组元素的添加和删除)
				- [其他一些数组方法](#其他一些数组方法)
		- [ECMAScript5 中的数组方法](#ecmascript5-中的数组方法)
			- [forEach()](#foreach)
			- [map()](#map)
			- [filter()](#filter)
			- [every() 和 some()](#every-和-some)
			- [reduce() 和 reduceRight()](#reduce-和-reduceright)
			- [indexOf() 和 lastIndexOf()](#indexof-和-lastindexof)
			- [组数类型](#组数类型)
		- [类数组对象](#类数组对象)
		- [函数](#函数)
			- [函数调用](#函数调用)
			- [方法调用](#方法调用)
			- [构造函数调用](#构造函数调用)
			- [间接调用](#间接调用)
		- [函数的实参和形参](#函数的实参和形参)
			- [可变的实参列表：实参对象](#可变的实参列表：实参对象)
			- [callee 和 caller 属性](#callee-和-caller-属性)
		- [call() 方法和 apply() 方法](#call-方法和-apply-方法)
		- [bind() 以及 currying (科里化)](#bind-以及-currying-科里化)
		- [Function() 构造函数](#function-构造函数)
		- [函数式编程](#函数式编程)
		- [高阶函数](#高阶函数)
		- [不完全函数](#不完全函数)
		- [记忆](#记忆)
		- [类和模块](#类和模块)
			- [类和构造函数](#类和构造函数)
			- [类的扩充](#类的扩充)
			- [自定义识别类型的函数 type()](#自定义识别类型的函数-type)
			- [鸭式辨型](#鸭式辨型)
			- [javascript 中的面向对象技术](#javascript-中的面向对象技术)
				- [一个例子：集合类](#一个例子：集合类)
				- [一个例子：枚举类型](#一个例子：枚举类型)
			- [关于赋值的一些问题](#关于赋值的一些问题)
		- [子类](#子类)
			- [定义子类](#定义子类)

<!-- /MarkdownTOC -->

# Learning javascript

---

## 第一部分 javascript 语言核心

---

### 类型，值，变量

- 判断一个值 x **是否是 NaN** ，没办法用 `x == NaN` , 应该用 `x != x` 来判断，因为当且仅当 x 为 NaN 时表达式结构才为 true 。
也就是 Number.isNaN(x)

- 判断一个值 x **是否是数字**，用 **全局的** isNaN(x) .

- 负零值有些特殊，它和正零值相等，几乎一模一样，出了作为除数。

```
var zero = 0;
var negz = -0;
zero === negz;			// true
1/zero == 1/negz;		// false
```

- 几乎所有现代编程语言都采用 IEEE-754 浮点数表示法来表示小数，能精确表示诸如 1/2, 1/8, 1/1024, 但是不能精确表示十进制分数如 1/10, 1/100 。

```javascript
	var x = .3 - .2;
	var y = .2 - .1;
	console.log(x);			// => 0.09999999999999998
	console.log(y);			// => 0.1
```

---

### javascript 转义字符

转义字符 | 含义
:--- | :---
\o | nul字符(\u0000)
\b | 退格符(\u0008)
\t | 水平制表符(\u0009)
\n | 换行符(\u000A)
\v | 垂直制表符(\u000B)
\f | 换页符(\u000C)
\r | 回车符(u000D)
\" | 双引号(\u0022)
\' | 单引号(\u0027)
\\\ | 反斜线(\u005C)
\xXX | 由两位十六进制数 XX 指定的 Latin-1 字符
\uXXXX | 由 4 位十六进制数 XXXX 指定的 Unicode 字符

---

### **假值** 与 **真值**
  1. 任意 javascript 的值都可以转换为布尔值。
  2. 下面这些值会被转换为 false
  3. false 和这6个可以转换为 false 的值称为 “假值”，其他值称为“真值”。

```
undefined
null
0
-0
NaN
""
```

---

### + 操作符

```
1 + 2			// => 3
"1" + "2"		// => "12"
"1" + 2			// => "12"
1 + {}			// => "1[object object]":对象转换为字符串后进行字符串连接
true + true		// => 2
2 + null		// => 2
2 + undefined	// => NaN
```

---

### ++ 操作符
++x 与 x = x + 1 并不总是相同。++ 运算符从不进行字符串连接操作。
例如，如果 x 是字符串 "1"， ++x 的结果是数字2，而 x + 1是字符串"11"

---

### 比较运算符和 "+" 运算符
比较运算符更偏向于数字，"+"运算符更偏向于字符串 

```
1 + 2			// => 3
"1" + "2"		// => "12"	
"1" + 2			// => "12"
11 < 3			// => false
"11" < "3"		// => true
"11" < 3		// => false
"one" < 3		// => false
```

---

### in 运算符
in 运算符希望它的左操作数是一个字符串，希望它的右侧是一个对象。如果右侧的对象拥有一个名为左做操作数值的属性名，那么表达式返回 true, 例如：

```
var point = { x:1, y:1};
"x" in point				// true
"z" in point				// false
"toString" in point			// true:对象继承了 toString() 方法 

var data = [ 7, 8, 9];
"0" in data					// true
1 in data					// true:数字转换为字符串
3 in data					// false:没有索引为3的元素
7 in data					// false:没有索引为7的元素
```

---

### eval()
- eval() 只有一个参数。如果传入的参数不是字符串，它会直接返回这个参数。如果参数是字符串，它会把参数当作 javascript 代码进行编译。如果编译失败则抛出一个语法错误异常，如果编译成功，则执行这段代码，并返回字符串的最后一个表达式或语句的值。如果最后一个表达式或语句没有值，则返回 undefined 。

```javascript
function a() {
	var x = eval("console.log(1); 3; 4;");
	return x;
}
console.log(a());				// 1
								// 4
```

- 全局 eval()

```javascript
var geval = eval;
var x = "global", y = "global";
function f() {
	var x = "local";
	eval("x += ' changed';");
	return x;
}

function g() {
	var y = "local";
	geval("y += ' changed'");
	return y;
}

console.log(f(), x);			// local changed local
console.log(g(), y);			// local global changed 但我在测试时总是抛出异常

```

---

### 左值(没理解)
- 左值指：“表达式只能出现在赋值运算符的左侧”
- javascript 中，变量、对象属性和数组元素均是左值
- ECMAScript 规范允许内置函数返回一个左值，但不允许自定义函数返回左值。

---

### &&
- 当左操作数是真值时，&& 将计算右操作数的值并将其返回作为这个表达式的计算结果。

```javascript
var o = {x:1};
var p = null;
o && o.x 				// 1
p && p.x 				// null ，不会去计算 p.x 
```

---

### delete
- 删除一个属性
- 删除数组元素时，会留下一个"黑洞"，所以数组长度不变 (见示例1)
- var 声明的变量无法用 delete 删除

```javascript
// 示例1
var arr = [1, 2];
delete arr[0];
console.log(arr.length);		// 2

```

---

### for/in
- javascript 的 for/in 与 java 不同(见示例1)

```java
// 示例1: java
	int[] arr = new int[]{1, 2, 3, 4};
	for (int i : arr) {
		System.out.println(i);		// 1	2	3	4 将值赋给临时变量i
	}
```

```javascript
// 示例2: javascript
var arr = [1, 2, 3, 4];
for (i in arr) {
	console.log(i);			// 0	1	2	3 将对象的属性赋给变量i
}
```

---

### Object.create()
- 静态函数，创建一个新对象，第一个参数是这个对象的原型，第二个是可选参数，用以对对象的属性进一步描述
- 传入 null 可以创建一个没有原型的新对象，但该对象不会继承任何东西，甚至不包括基础方法，比如 toString() ，也就是说它将不能和 "+" 运算符一起工作。

```javascript
var o1 = Object.create({x:1, y:1});			// o1 继承了属性 x 和 y
var o2 = Object.create(null);				// o2 不继承任何属性和方法
var o3 = Object.create(Object.prototype);	// o3 和 {} 和  new Object() 一样
```

---

### . 和 []
- 很多场景只能用 [] 写法来完成。假设正在写一个程序，这个程序利用网络资源计算当前用户股票市场投资的金额。程序要求用户输入每只股票的名称和购股份额。使用名为 portfolio 的对象来存储这些信息。例如用户持有 ibm 的股票 50 股，那么 portfolio.ibm 属性的值就为 50. 下面的函数给 portfolio 添加新的股票：

```javascript
function addstock(portfolio, stockname, shares) {
	portfolio[stockname] = shares;		// 这里无法通过 . 运算符来赋值！
}
```

---

### 属性赋值 (权威指南6.2节)

---

### 属性访问错误
- 以获取书的子目录的 length 属性为例，下面两种方法避免出错

```javascript
// 一种冗余但易懂得方法
var len = undefined;
if (book) {
	if (book.subtile) {
		len = book.subtile.length;
	}
}
```

```javascript
// 一种更简练的常用方法
var len = book && book.subtile && book.subtile.length;
```

---

### 检测属性
1. in 运算符左侧是属性，右侧是对象。如果对象的**自有属性或继承属性**包含这个属性则返回 true

```javascript
var o = {x:1};
"x" in o;				// true
"y" in o;				// false
"toString" in o;		// true: o 继承 toString 属性
```

2. hasOwnProperty() 方法用来检测给定的名字是否是对象的**自有属性**。

```javascript
var o = { x : 1};
o.hasOwnProperty("x");			// true
o.hasOwnProperty("y");			// false
o.hasOwnProperty("toString");	// false: 继承属性返回false

```

3. propertyIsEnumerable() 是 hasOwnProperty 的增强版。只有检测到是自有属性且这个属性的可枚举性为 true 时才返回 true。某些内置属性是不可枚举的，通常由 javascript 代码创建的属性都是可枚举的，除非在 ECMAScript5 中使用一个特殊的方法来改变属性的可枚举性。

```javascript
var o = {};
o.x = 1;
o.propertyIsEnumerable("x");						// true
Object.prototype.propertyIsEnumerable("toString");	// false: toString 属性不可枚举
```

---
### 属性枚举
- for/in 循环可以遍历对象的所有可枚举属性(包括自有的和继承的)

- 许多实用工具库给 Object.prototype 添加了新的方法或属性，这些方法或属性可以被所有对象继承并使用。然而在 ECMAScript5 之前，这些新添加的方法是不能定义为不可枚举的，因此它们都在 for/in 循环中被枚举出来。为了避免这种情况，需要过滤 for/in 循环返回的属性。比如下面两种常见的方式：

```javascript
for (p in o) {
	// 跳过继承的属性
	if (!o.hasOwnProperty(p)) continue;
}

for (p in o) {
	// 跳过方法
	if (typeof o[p] === "function") continue;
}
```

- 一些操控对象属性的工具函数

```javascript
// 将 p 的可枚举属性复制到 o 中，并返回 o
// 如果 o 和 p 包含相同的属性，则覆盖 o 中的属性
function extend(o, p) {
	for (prop in p) {
		o[prop] = p[prop];
	}
	return o;
}

// 将 p 的可枚举属性复制到 o 中，并返回 o
// 如果 o 和 p 包含相同的属性，o 的属性不受影响
function merge(o, p) {
	for (prop in p) {
		if (o.hasOwnProperty[prop]) continue;
		o[prop] = p[prop];
	}
	return o;
}

// 如果 o 中的属性在 p 中没有同名属性，则从 o 中删除这个属性，返回 o
// 截取 o 中 o 有但 p 没有的部分
function restrict(o, p) {
	for (prop in o) {
		if (!(prop in p)) delete o[prop];
	}
	return o;
}

// 如果 o 中的属性在 p 中有同名属性，则从 o 中删除这个属性，返回 o
// 截取 o 中 o 和 p 共有的部分
function substract(o, p) {
	for (prop in p) {
		delete o[prop];		// 这里不必判断，删除一个不存在的属性不会报错！！
	}
	return o;
}

// 返回一个新对象，这个对象同时拥有 o 的属性和 p 的属性
// 并集，如果 o 和 p 中有重名的属性，使用 p 中的属性
function union(o, p) {
	return extend(extend({}, o), p);
}

// 返回一个新对象，这个对象拥有同时在 o 和 p 中出现的属性
// 交集，但 p 中的属性值被忽略
function intersection(o, p) {
	return restrict(extend({}, o), p);
}

// 返回一个数组，这个数组包含的是 o 中可枚举的自由属性的名字
function keys(o) {
	if (typeof o !=== "object") throw TypeError();			//参数必须是对象
	var result = [];
	for (var prop in o) {
		if (o.hasOwnProperty(prop)) 
		result.push(prop);
	}
	return result;
}
```

- ECMAScript5 中定义了两个用以枚举属性名称的函数
  1. Object.keys() 返回**可枚举的**自有属性组成的数组
  2. Object.getOwnPropertyNames() 返回**所有的**自有属性组成的数组

---

### 属性 getter 和 setter
- 使用对象直接量定义存取器属性：

```javascript
var o = {
	data_prop: value,

	get accessor_prop() {},
	set accessor_prop(value) {}
};
```

---

### 属性的特性

- 可以认为，一个属性包含一个名字和4个特性。
- 数据属性的4个特性分别是 **value**, **writable**, **enumerable**, **configurable**.
- 存取器属性的4个特性分别是 **get**, **set**, **enumerable**, **configurable**.
- ECMAScript5 定义了一个名为“属性描述符”(property descriptor)的对象，这个对象代表那4个特性。描述符对象的属性和他们所描述的属性特性是相同的。
- 通过调用 **Object.getOwnPropertyDescriptor()** 得到某个对象指定属性的属性描述符。
- 顾名思义，Object.getOwnPropertyDescriptor 只能得到自有属性的描述符。要想获得继承属性的特性，需要遍历原型链(Object.getPrototypeOf())

```javascript
// 1. 获取数值属性的属性描述符对象
var o = {
	x: 1
};
var p = Object.getOwnPropertyDescriptor(o, "x");
// 返回{ value: 1, writable: true, enumerable: true, configurable: true }

// 2. 获取存取器属性的属性描述符对象
var random = {
	get octet() {
		return Math.floor(Math.random() * 256);
	},
	get uint16() {
		return Math.floor(Math.random() * 65536);
	},
	get int16() {
		return Math.floor(Math.random() * 65536 - 32768);
	}
};

/*
返回
{ get: [Function: octet],
  set: undefined,
  enumerable: true,
  configurable: true }
*/

// 3. 对于**继承属性和不存在的属性**返回 undefined
Object.getOwnPropertyDescriptor({}, "x");			// undefined
Object.getOwnPropertyDescriptor({}, "toString");	// undefined
```

- 要想设置属性的特性，需要调用 Object.defineProperty() ， 传入要设置的对象，要设置的属性的名称，属性描述符对象

```javascript
var o = {};
Object.defineProperty(o, "x", {
	value: 1,
	writable: true,
	enumerable: false,
	configurable: true
});

// 属性是存在的，但不可枚举
o.x;					// 1
Object.keys(o);			// []

// 现在对属性 x 做修改，让它变为只读
Object.defineProperty(o, "x", {
	writable: false
});

// 试图更改这个属性的值
o.x = 2;				// 操作失败但不报错，但在严格模式下抛出类型错误异常
o.x;					// 1

// 属性依然是可配置的，所以可以这样来修改
Object.defineProperty(o, "x", {
	value: 2
})
o.x;					// 2

// 现在将 x 从数据属性修改为存取器属性
Object.defineProperty(o, "x", {
	get: function() {
		return 0;
	}
});
o.x;					// 0
```

- 如果要同时修改或创建多个属性，则使用 Object.defineProperties() 。第一个参数是要修改的对象，第二个参数是一个映射表，它包含要新建或修改的属性的名称，以及它们的属性描述符

```javascript
var p = Object.defineProperties({}, {
	x: {
		value: 1,
		writable: true,
		enumerable: true,
		configurable: true
	},
	y: {
		value: 1,
		writable: true,
		enumerable: true,
		configurable: true
	},
	r: {
		get: function () {
			return Math.sqrt(this.x * this.x + this.y * this.y);
		},
		enumerable: true,
		configurable: true
	}
});
```

- 如果属性是不可配置的，则不能修改它的可配置性和可枚举性

```javascript
var g = {};
Object.defineProperty(g, "x", {configurable:false});
Object.defineProperty(g, "x", {configurable:true});		// 报错
```

#### 复制属性的特性

```javascript
// 给 Object.prototype 添加一个不可枚举的 extend(o) 方法，该方法复制传入的对象的属性
Object.defineProperty(Object.prototype, "extend", {
	writable: true,
	enumerable: false,
	configurable: true,
	value: function(o) {
		var names = Object.getOwnPropertyNames(o);
		for (var i = 0; i < names.length; i++) {
			if (names[i] in this)
				continue;
			var desc = Object.getOwnPropertyDescriptor(o, names[i]);
			Object.defineProperty(this, names[i], desc);
		}
	}
});
```

---

### getter 和 setter 的老式 API
- 在 ECMAScript5 被采纳之前，所有对象都拥有这4个方法
  - __lookupGetter__()
  - __lookupSetter__()
  - __defineGetter__()
  - __defineSetter__()
- 这4个方法都以两条下划线做前缀，两条下划线做后缀以表明是非标准的方法

---

### 对象的3个属性
- 每一个对象都有与之相关的原型 (prototype) 、类 (class) 、可扩展性 (extensible attribute)

#### 原型属性
- 通过对象直接量创建的对象使用 Object.prototype 作为它们的原型
- 通过 new 创建的对象使用构造函数的 prototype 属性作为它们的原型
- 通过 Object.create() 创建的对象使用第一个参数(可以是 null)作为它们的原型
- 查询原型 Object.getPrototypeOf(o) , 在 ECMAScript3 中使用 o.constructor.prototype 检测
- 检测一个对象是否是另一个对象的原型 isPrototypeOf()

#### 类属性
- 对象的类属性是一个字符串。ECMAScript3 和 ECMAScript5 都没有提供设置这个属性的方法。
- 查询类属性只有一种间接的方法：默认的 toString() 方法返回 [object class]，提取此字符串第8个到倒数第二个位置之间的字符。
- 很多对象重写了 toString() 方法，于是需要间接的调用 Function.call() 方法。

```javascript
function classOf(o) {
	if (o === null) return "NULL";
	if (o === undefined) return "UNDEFINED";
	return Object.prototype.toString.call(o).slice(8, -1);
}

classOf(null);					// "NULL"
classOf(1);						// "Number"
classOf("");					// "String"
classOf(false);					// "Boolean"
classOf({});					// "Object"
classOf([]);					// "Array"
classOf(/./);					// "RegExp"
classOf(new Date());			// "Date"
classOf(window);				// "Window"
function f() {}
classOf(new f());				// "Object"
```

---

#### 可扩展性
- 对象的可扩展性用来表示是否可以给对象添加新属性。
- 所有内置对象和自定义对象默认都是可扩展的，宿主对象的可扩展性由 js 引擎定义。
- 判断对象是否是可扩展的 Object.isExtensible()
- 将对象转换为不可扩展的 Object.preventExtensions()
  1. 一旦转换为不可扩展的，就不能再转回可扩展的
  2. preventExtensions() 只影响对象本身的可扩展性：如果给一个不可扩展的对象的原型添加属性，这个不可扩展的对象同样会继承这些属性
- Object.seal() 除了将对象设置为不可扩展的，还将对象的所有自有属性设置为不可配置的，但可写属性依然可修改
- Object.isSealed() 用来检测对象是否封闭
- Object.freeze() 将对象更严格地“锁定”对象——“冻结” (frozen)，将对象设置为不可扩展，所有的自有属性不可配置，还将所有的自由数据属性设为只读(若存取器属性具有 setter 方法，存取器属性不受影响)
- Object.isFrozen() 用来检测对象是否冻结
- Object.preventExtensions(), Object.seal(), Object.freeze() 都返回传入的对象

```javascript
// 创建一个封闭的对象，包括一个冻结的原型和一个不可枚举的属性
var o = Object.seal(Object.create(Object.freeze({
	x: 1
}), {
	y: {
		value: 2,
		writable: true
	}
}));
```

---

### 序列化对象
- 对象序列化指将对象的状态转换为字符串，或将字符串还原为对象
- ECMAScript5 内置函数 JSON.stringify() 和 JSON.parse()
- 对于 ECMAScript3 ，可以通过引入 json2.js 模块来使用这些函数，http://json.org/
- JSON 语法是 javascript 语法的子集，不能表示所有的值
  - 支持序列化和反序列化的有：对象、数组、字符串、无穷大、true、false、null
  - 不支持序列化和还原的有：函数、RegExp、Error对象、undefined
  - NaN、Infinity、-Infinity 序列化的结果是 null
  - 日期对象序列化的结果是 ISO 格式的字符串，但 JSON.parse() 依然是字符串形态，而不是日期对象
- JSON.stringify() 只能序列化可枚举的自有属性。

---

### 数组

#### 数组长度
- 每个数组有一个 length 属性，就是这个属性使其却别于常规的 javascript 对象。
- length 维护的范围是 0 到 (2^32 - 2)

```javascript
var arr = [1, 2, 3, 4, 5, 6, 7, 8];
arr[-1] = -1;
console.log(typeof arr);		// object
console.log(classOf(arr));		// Array
console.log(arr);				// [1, 2, 3, 4, 5, 6, 7, 8, '-1': -1]
console.log(arr.length);		// 8
```

- 在数组中肯定找不到一个元素的索引值大于或等于它的长度。为了维持此规则，数组有两个特殊的行为：
  - 如果为一个数组元素赋值，它的索引 i 大于或等于现有数组的长度时，length 属性的值将设为 i+1
  - 设置 length 属性为一个小于当前长度的非负整数 n 时，当前数组中那些索引值大于或等于 n 的元素将被删除


- 如果一个数组元素不能配置，就不能删除它，那么它的 length 属性就不能小于或等于该元素的索引值 

```javascript
var arr = [1, 2, 3, 4, 5, 6, 7, 8];
Object.defineProperty(arr, 2, {
	configurable: false
});
arr.length = 1;

console.log(arr);				// [1, 2, 3]
console.log(arr.length);		// 3
```

#### 数组方法
##### 数组元素的添加和删除
- push() 尾部增加一个或多个元素，length 属性随之变化，返回数组的长度
- pop() 尾部删除一个元素，length 属性减少1，返回被删除的元素
- shift() 首部**删除一个**元素，length 属性减少1，返回被删除的元素
- unshift() 首部**增加一个或多个**元素，length 属性随之变化，并将其它元素依次移到更高索引处，返回数组的长度。且是**一次性插入**
- delete 运算符，删除指定元素，留下一个“空白”，length 属性不改变
- splice() 插入、删除、替换数组元素的通用方法

##### 其他一些数组方法
- join() 
  - 将数组中的元素转化为字符串并连接在一起，返回该字符串，**不改变原数组**。
  - 可以指定一个字符串来分隔各个元素，默认逗号。
  - String.split() 的逆向操作
- reverse() 将数组中的元素颠倒顺序，它**不创建新的数组**，而是将原来的数组逆序，返回逆序的数组。
- sort() 默认使用字母排序。为了按照其他方式给元素排序，可以传递一个比较函数。

```javascript
// 实现不需要区分大小写的字母排序
var arr = ['ant', 'Bug', 'cat', 'Dog'];
Array.sort(function(s, t) {
	var a = s.toLowerCase();
	var b = s.toLowerCase();
	if (a < b) return -1;
	if (a > b) return 1;
	return 0;
});
```

- concat() 
  - 创建并**返回新数组**，它的元素包括调用者数组的元素和每个参数。
  - 如果参数是数组，则连接的是**数组的元素**，而非数组本身。
  - 此方法不会递归扁平化组数的组数。
- slice() 返回指定数组的一个片段或子数组，不会修改原数组
- splice() 
  - 从数组中删除元素或插入元素到数组中或同时完成这两种操作
  - 第一个参数指定删除或插入的起始位置，第二个参数指定了应该从数组中删除的元素的个数，
  - **返回由删除的元素组成的数组**
  - 前两个参数指定了需要删除的数组元素，紧随其后任意个数的参数指定需要插入到数组中的元素，从**第一个**参数指定的位置开始插入
  - 区别于 concat() ，splice()会插入数组本身而非数组的元素

```javascript
var a = [1, 2, 3, 4, 5];
console.log(a.splice(2, 2, 0, 3));		// [3, 4]
console.log(a);							// [1, 2, 0, 3, 5]
```

---

### ECMAScript5 中的数组方法
- ECMAScript5 定义了9个新的数组方法来**遍历、映射、过滤、检测、简化、搜索**数组。
- 大多数方法的第一个参数接收一个函数，并且对数组的每个元素(或一些元素)调用一次该函数
- 调用提供的函数使用三个参数：数组元素、元素的索引、数组本身。通常只需要第一个参数
- 数组方法的第二个参数可选。如果有，则调用的函数被看做是第二个参数的方法

#### forEach()

```javascript
var arr = [1, 2, 3, 4, 5];
var sum = 0;
arr.forEach(function(value) {
	sum += value;
});
console.log(sum);				// 15

arr.forEach(function(value, idx, o) {
	o[idx] = value + 1;
});
console.log(arr);				// [ 2, 3, 4, 5, 6]
```

- forEach() 无法在所有元素都传递个调用函数之前终止遍历。
- 如要提前终止，必须把 forEach() 放在一个 try 语句中，并能抛出一个异常。

#### map()
- 返回一个新的数组，其元素为调用函数的返回值

```javascript
var arr = [1, 2, 3, 4, 5];
var result = arr.map(function(value) {
	return value + 1;
});
console.log(result);
```

#### filter()
- 返回一个新数组，该数组是调用的数组的一个子集
- 传递的函数是用来逻辑判断的，返回 true 或 false
- 如果返回 true 或能转化为 true ，则该元素就是子集的成员

```javascript
var arr = [1, 2, 3, 4, 5];
var result = arr.filter(function(value, idx) {
	return idx % 2 == 0;
});
console.log(result);			// [ 1, 3, 5]
```

- filter() 会跳过稀疏数组中缺失的元素，它的返回数组总是稠密的

```javascript
// 通过这种方法可以压缩稀疏数组的空缺
var dense = sparse.filter(function() {return true;});

// 甚至压缩空缺并删除 undefined 和 null 元素
a = a.filter(function() {
	return x !== undefined && x !== null;
});
```

#### every() 和 some()
- 他们对数组元素应用指定的函数进行判定，返回 true 或 false
- every() 当且仅当所有元素调用判定函数都返回 true ，它才返回 true
- some() 有一个为 true ，就返回true

```javascript
var arr = [1, 2, 3, 4, 5];
console.log(arr.every(function(value) {
	return value < 4;
}));								// false

console.log(arr.some(function(value) {
	return value < 4;
}));								// true
console.log(arr.some(isNaN));		// false
```

#### reduce() 和 reduceRight()
- 使用指定的函数将数组元素进行组合，生成单个值
- 第一次调用函数时，第一个参数是一个初始值，它就是传递给 reduce() 方法的第二个参数。在接下来的调用中，第一个参数就是上一次化简函数的返回值。
- 当 reduce() 没有第二个参数时，它将使用数组的第一个元素作为初始值
- 在空数组上，不带初始值参数调用 reduce() 将导致类型错误异常。也就是说，当没有实参传递给化简函数时会抛出异常。当**传递一个实参**时————数组只有一个元素且没有传递初始值，或者有一个空数组并且指定一个初始值————reduce() 只是简单的返回那个值，而**不会调用化简函数**。

```javascript
var a = [1, 2, 3, 4, 5];
var sum = a.reduce(function(x, y) {
	return x + y;
}, 0);
var product = a.reduce(function(x, y) {
	return x * y;
}, 1);
var max = a.reduce(function(x, y) {
	return x > y ? x : y;
});
``` 

- reduceRight() 按照数组索引从高到低处理数组

```javascript
// 计算 2^(3^4)
var arr = [2, 3, 4]
var result = arr.reduceRight(function(x, y) {
	return Math.pow(y, x);
});
```

#### indexOf() 和 lastIndexOf()

```javascript
// 在数组中查找所有出现的 x ，并返回一个包含匹配索引的数组
function findAll(a, x) {
	var result = [];
	var pos = 0;
	var len = a.length;
	while(pos < len) {
		pos = a.indexOf(x, pos);
		if(pos === -1) {
			break;
		}
		result.push(pos);
		pos++;
	}
	return result;
}
```

#### 组数类型
- 在 ECMAScript5 中使用 Array.isArray() 来判定
- 在 ECMAScript3 中需要这样来判定

```javascript
var isArray = Function.isArray || function(o) {
	return typeof o === "object" &&
	Object.prototype.toString.call(o) === "[object Array]";
};
```

---

### 类数组对象

```javascript
var m = {};					// 从一个常规空对象开始
// 添加一些属性，称为"类数组"
var i = 0;
while (i < 10) {
	m[i] = i * i;
	i++;
}
m.length = i;
```

```javascript
// 判定 o 是否是一个数组对象
// 在客户端 Javascript 中，DOM 文本节点也有 length 属性，需要用额外判断 o.nodeType != 3 将其排除
function isArrayLike(o) {
	if (o &&									// o 非 null，undefined 等
		typeof o === "object" &&				// o 是对象，排除字符串、函数
		isFinite(o.length) &&					// o.length 是有限数
		o.length >= 0 &&						// o.length 是非负数
		o.length === Math.floor(o.length) &&	// o.length 是整数
		o.length < 4294967296)					// o.length < 2^32
		return true;
	else
		return false;
}
```

---

### 函数
有4中方式来调用 javascript 函数：
- 作为函数
- 作为方法
- 作为构造函数
- 通过他们的 call() 或 apply() 方法间接调用

#### 函数调用
- 在 ECMAScript3 和非严格的 ECMAScript5 下，函数调用的上下文是全局对象；在严格模式下，调用上下文是 undefined
- 可以通过下面的函数来测试是否处于严格模式下

```javascript
var isStrict = (function() {
	return !this;
}());
```

#### 方法调用
- 方法调用与函数调用有一个重要区别：调用上下文。
- 如果嵌套函数作为方法调用，则 this 指向调用它的对象；如果嵌套函数作为函数调用，其 this 值是全局对象(非严格模式)或者 undefined
- 关键字 this 没有作用域的限制，嵌套的函数不会从调用它的函数中继承 this
- 若想在嵌套函数中访问外层函数的 this ,需要将 this 保存再一个变量里，这个变量和嵌套函数在同一个作用域里

```javascript
var o = {
	m: function() {
		var self = this;
		console.log(this === o);
		f();
		function f() {
			console.log(this);
			console.log(self === o);
		}
	}
};
```

#### 构造函数调用
- 构造函数调用和普通函数调用以及方法调用在**实参处理**、**调用上下文**、**返回值**方面都有不同
- 实参：如果构造函数没有形参，允许省略实参列表和圆括号
- 上下文：构造函数调用创建一个新的空对象，这个对象继承自构造函数的 prototype 属性。构造函数试图初始化这个新创建的对象，构造函数可以使用 this 来引用这个新创建的对象。也就是说，在表达式 `new o.m()` 中调用上下文并不是 o 。
- 返回值：如果构造函数显式地使用 return 语句返回一个对象，那么调用表达式的值就是这个对象。如果没有使用 return 或者使用了 return 语句但没有指定返回值或者返回一个原始类型，那么将使用初始化的新对象作为调用结果。

#### 间接调用
- call() 和 apply() 可以用来间接的调用函数。
- 两个方法都允许显式的指定 this 值。也就是说，任何函数可以作为任何对象的方法来调用，哪怕这个函数不是那个对象的方法

---

### 函数的实参和形参

#### 可变的实参列表：实参对象
- 在函数体内，标识符 arguments 是指向实参对象的引用
- 实参对象是一个类数组对象

```javascript
function max() {
	var max = Number.NEGATIVE_INFINITY;
	for (var i = 0; i < arguments.length; i++) {
		if (max < arguments[i]) {
			max = arguments[i];
		}
	}
	return max;
}
```

- 类似这种函数可以接收任意个数的实参，这种函数也称为“不定实参函数”
- 不定实参函数的实参个数不能为零，一般包含固定个数的命名和必须参数，以及随后个数不定的可选实参

#### callee 和 caller 属性
- 在 ECMAScript5 的严格模式中对这两个属性的读写都会产生一个错误类型
- 在非严格模式下，callee 指代当前正在执行的函数，caller 是非标准的，但大多数浏览器都实现了这个属性，它指代调用当前正在执行的函数的函数。

---

### call() 方法和 apply() 方法
- 在 ECMAScript5 严格模式中， call() 和 apply() 的第一个实参都会变为 this 的值，哪怕传入的实参是原始值甚至是 null 或者 undefined
- 在 ECMAScript3 或 非严格模式中，传入的 null 和 undefined 都会被全局对象替换，而其他原始值则会被相应的包装对象所替代
- 对于 call() 第一个实参之后的所有实参就是要传入待调用函数的值
- 对于 apply() 第一个实参之后的所有实参放入一个数组中

```javascript
// monkey-patching 运行时修改代码的方法
function trace(o, m) {
	var original = o[m];				// 在闭包中保存原始方法，使得能够在嵌套函数中访问到
	o[m] = function() {
		console.log("Entering: " + m);
		var result = original.apply(this, arguments);
		console.log("Exiting:" + m);
		return result;
	}
}
```

### bind() 以及 currying (科里化)
- bind() 将函数绑定到某个对象，并返回一个新的函数
- 调用新的函数会把原函数当做该对象的方法来调用
- 新的函数的 length 属性是绑定函数的形参减去绑定实参的个数

```javascript
function fff(m, n, p) {
	return this.x + m + n + p;
}

var g = fff.bind({ x : 1 }, 3);
g.length;			// 2
g(5, 7);			// 16
```

- 科里化：假如一个方法需要多个参数，但是参数不全，那就返回一个新的方法，在这个新的方法里再传递剩余的参数。如上面的例子 fff 需要三个参数，先在函数 g 中绑定一个，以后调用就只需要2个参数。

---

### Function() 构造函数
`var f = new Function("x", "y", "return x * y;");`  
等价于  
`var f = function(x, y) { return x * y; }`

- Function() 构造函数允许 javascript 在运行时动态的创建并编译函数
- 每次调用 Function() 构造函数都会解析函数体，并创建新的函数对象。因此在一个循环或者多次调用的函数中执行这个构造函数，执行效率低下
- **Function() 所创建的函数不是使用词法作用域，函数体代码的编译总是在顶层函数(全局作用域)执行**

---

### 函数式编程
问题：假设有一个数组，数组元素都是数字，计算这些元素的平均值和标准差。
下面给出3种不同情况下的解法:

```javascript
// 使用非函数式编程
var data = [1, 1, 3, 5, 5];

// 计算平均值
var total = 0;
for (var i = 0; i < data.length; i++) total += data[i];
var mean = total / data.length;		// 3

// 计算标准差
total = 0;
for (var i = 0; i < length; i++) {
	var deviation = data[i] - mean;
	total += deviation * deviation;
}
var stddev = Math.sqrt(total / data.length);	// 1.7888...
```

```javascript
// 函数式编程，使用内嵌函数 map() 和 reduce()
var data = [1, 1, 3, 5, 5];
// 自定义两个简单函数
var sum = function(x, y) { return x + y; }
var square = function(x) { return x * x; }

var mean = data.reduce(sum) / data.length;	// 3
var stddev = Math.sqrt(data.map(function(value) {
	var deviation = value - mean;
	return deviation * deviation;
}).reduce(sum) / data.length);
```

```javascript
// 在 ECMAScript3 下，通过自定义 map() 和 reduce() 来实现
// 自定义 map() 和 reduce() 函数
var map = Array.prototype.map ? function(a, f) {
	return a.map(f);
} : function(a, f) {
	var results = [];
	for (var i = 0, len = a.length; i < len; i++) {
		if (i in a) results[i] = f.call(null, a[i], i, a);
	}
	return results;
}

var reduce = Array.prototype.reduce ?
	function(a, f, initial) {
		if (arguments.length > 2) return a.reduce(f,initial);
		else return a.reduce(f);
	}
	: function(a, f, initial) {
	var i = 0,
		len = a.length,
		accumulator;
	if (arguments.length > 2) accumulator = initial;
	else {
		if (len == 0) throw TypeError("at least one element!");
		while (i < len) {
			if (i in a) {
				accumulator = a[i++];
				break;
			} else i++;
		}
		if (i == len) throw TypeError();
	}

	while (i < len) {
		if (i in a) {
			accumulator = f.call(undefined, accumulator, a[i], i, a);
			i++;
		}
	}
	return accumulator;
};

var data = [1, 1, 3, 5, 5];
var sum = function(x, y) { return x + y; }
var square = function(x) { return x * x; }
var mean = reduce(data, sum) / data.length;
var deviations = map(data, function(x) {
	return x - mean;
});
var stddev = Math.sqrt(reduce(map(deviations, square), sum) / data.length);
```

---

### 高阶函数
- 就是操作函数的函数，它接收一个或多个函数作为参数，并返回一个新函数

```javascript
function not(f) {
	return function() {
		return !f.apply(this, arguments);
	};
}

function even(x) {
	return x % 2 == 0;
}

var odd = not(even);
[1, 3, 5].every(odd);	// true
```

```javascript
// f(g())
function compose(f, g) {
	return function() {
		// 需要给 f() 传入一个参数，所以用 call()
		// 需要给 g() 传入多个参数，所以用 apply()
		return f.call(this, g.apply(this, arguments));
	}
}

var square = function(x) { return x * x; }
var sum = function(x, y) { return x + y; }
var fg = compose(square, sum);
fg(2, 3);		// 25
```

---

### 不完全函数

```javascript
// 此函数将对象转为数组
var array = function(a, n) {
	return Array.prototype.slice.call(a, n || 0);
}

// 这个函数的实参传递至左侧
var partialLeft = function(f) {
	var args = arguments;
	return function() {
		var a = array(args, 1);
		a = a.concat(array(arguments));
		return f.apply(this, a);
	}
}

// 这个函数的实参传递至右侧
var partialRight = function(f) {
	var args = arguments;
	return function() {
		var a = array(arguments);
		a = a.concat(array(args, 1));
		return f.apply(this, a);
	}
}

// 这个函数的实参被用作模板，实参中的 undefined 被填充
var partial = function(f /*, ... */) {
	var args = arguments;
	return function() {
		var a = array(args, 1);
		var i = 0, j = 0;
		for (; i < a.length; i++) {
			if (a[i] === undefined)
				a[i] = arguments[j++];
		}
		a = a.concat(array(arguments, j));
		return f.apply(this, a);
	}
}

// 测试上面三个不完全函数
var f = function(x, y, z) { return x * (y - z); };
partialLeft(f, 2)(3, 4);		// -2: 2 * (3 - 4)
partialRight(f, 2)(3, 4);		// 6: 3 * (4 - 2)
partial(f, undefined, 2)(3, 4);	// -6: 3 * (2 - 4)

// 使用不完全调用的组合来求平均值和标准差
var data = [1, 1, 3, 5, 5];			// 要处理的数据
var sum = function(x, y) { return x + y; }	// 两个初等函数
var product = function(x, y) { return x * y; }
var neg = partial(product, -1);		// 定义其他函数 
var square = partial(Math.pow, undefined, 2);
var sqrt = partial(Math.pow, undefined, 0.5);
var reciprocal = partial(Math.pow, undefined, -1);

// 所有的函数调用都不带运算符
var mean = product(reduce(data, sum), reciprocal(data.length));
var stddev = sqrt(product(reduce(map(data, compose(square, partial(sum, neg(mean)))), sum), reciprocal(data.length)));
```

---

### 记忆
- 下面的代码展示了一个高阶函数，memorize() 函数接收一个函数作为参数，并返回带有记忆能力的函数

```javascript
function memorize(f) {
	var cache = {};
	return function() {
		var key = arguments.length + Array.prototype.join.call(arguments, ",");
		if (key in cache) return cache[key];
		else return cache[key] = f.apply(this, arguments);
	}
}

// 求最大公约数
function gcd(a, b) {		// 这里省略对 a 和 b 的类型检查
	var t;					// 临时变量用来存储交换数值
	if (a < b) t = b, b = a, a = t;	// 确保 a >= b
	while (b != 0) t = b, b = a % b, a = t;
	return a;
}

var gcdmemo = memorize(gcd);
gcdmemo(85, 187);		// 17

// 当我们写一个递归函数时，往往需要实现记忆功能
// 我们更希望调用实现了记忆功能的函数，而不是原递归函数
var factorial = memorize(function(n) {
	return (n <= 1) ? 1 : n * factorial(n - 1);
});
factorial(5);			// 120 对于4~1也有缓存
```

- 记忆只是一种编程技巧，本质上是牺牲算法的空间复杂度以换取更优的时间复杂度。在客户端 js 中代码的时间复杂度往往成为瓶颈，因此大多数情况下这种牺牲空间换取时间以提升执行效率的做法是非常可取的

---

### 类和模块

#### 类和构造函数
需求：实现一个能表示值的范围的类

```javascript
// 工厂方法
function inherit(p) {
    if (p == null) throw TypeError(); // p must be a non-null object
    if (Object.create)                // If Object.create() is defined...
        return Object.create(p);      //    then just use it.
    var t = typeof p;                 // Otherwise do some more type checking
    if (t !== "object" && t !== "function") throw TypeError();
    function f() {};                  // Define a dummy constructor function.
    f.prototype = p;                  // Set its prototype property to p.
    return new f();                   // Use f() to create an "heir" of p.
}

function rang(from, to) {
	var r = inherit(rang.methods);
	r.from = from;
	r.to = to;
	return r;
}

rang.methods = {
	includes: function(x) {
		return this.from <= x && x <= this.to;
	},
	foreach: function(f) {
		for (var i = Math.ceil(this.from); i <= this.to; i++)
			f(i);
	},
	toString: function() {
		return "(" + this.from + "..." + this.to + ")";
	}
};

var r = rang(1, 4.1);
r.includes(3);
r.foreach(console.log);
console.log(r.toString());
```

```javascript
// 使用构造函数来定义类
function Range(from, to) {
	this.from = from;
	this.to = to;
}

Range.prototype = {
	includes: function(x) {
		return this.from <= x && x <= this.to;
	},
	foreach: function(f) {
		for (var i = Math.ceil(this.from); i <= this.to; i++) f(i);
	},
	toString: function() {
		return "(" + this.from + "..." + this.to + ")";
	}
};

var r = new Range(1, 5.1);
r.includes(7);
r.foreach(console.log);
console.log(r);
```

- 注意两种方式的几处区别：
  - 函数的命名：构造函数的首字母大写
  - 调用：调用构造函数时有 new 关键字
  - 在构造函数中不必调用 inherit() 或其他什么逻辑来创建对象。在调用构造函数之前就已经创建了新对象，通过 this 关键字可以获取这个新对象。Rang() 构造函数只不过是初始化 this (将构造函数作为新创建的对象的方法调用一次)，最后返回这个新对象。
  - 原型对象的命名：第一段示例代码中的原型是 rang.methods ，这种命名方式很方便具有很好的语义，但过于随意。第二段代码中的原型是 Range.prototype ，这是一个强制命名

  #### constructor 属性
  - 每个 js 函数(ECMAScript5 中的 bind() 方法返回的函数除外)都自动拥有一个 prototype 属性。这个属性的值是一个对象，这个对象包含唯一一个不可枚举属性 constructor ,constructor 属性的值是一个函数对象(默认情况下就是该构造函数)

```javascript
function F() {}
var c = F.prototype.constructor;
console.log(c === F);		// true
```

- 在上节的示例代码中定义的 Rang 类重写了 Range.prototype 对象。这个新定义的原型对象的 constructor 属性将会变为指向 Object 构造函数。可以显式添加来修正这个问题：

```javascript
Range.prototype = {
	constructor: Range,		// 显式设置构造函数反向引用
	includes: function(x) {
		return this.from <= x && x <= this.to;
	},
	foreach: function(f) {
		for (var i = Math.ceil(this.from); i <= this.to; i++) f(i);
	},
	toString: function() {
		return "(" + this.from + "..." + this.to + ")";
	}
};
```

- 另一种解决方法是扩展预定义的原型对象，给原型对象添加方法，而不重写之：

```javascript
Range.prototype.includes = function(x) {
	return this.from <= x && x <= this.to;
};
Range.prototype.foreach = function(f) {
	for (var i = Math.ceil(this.from); i < this.to; i++) f(i);
};
Range.prototype.toString = function() {
	return "(" + this.from + "..." + this.to + ")";
}
```

#### 类的扩充

```javascript
// 1. 给 Number 类添加 times 方法
Number.prototype.times = function(f, context) {
	var n = Number(this);
	for (var i = 0; i < n; i++) {
		f.call(context, i);
	}
};

var n = 3;
n.times(function(n) {
	console.log(n + "hello");
});

// 如果不存在 ES5 的 String.trim() 方法，就定义它
String.prototype.trim = String.prototype.trim || function() {
	if (!this) return;
	return this.replace(/^\s+|\s+$/g, "");
}
var str = "   I Love You   ";
str.trim();

// 返回函数的名字，如果它有 name 属性，则直接使用 name 属性
// 否则，将函数转换为字符串然后从中提取名字
// 如果是没有名字的函数，则返回一个空字符串
Function.prototype.getName = function() {
	return this.name || this.toString().match(/function\s*([^()*]\(/)[1];
}

function fff3() {}
fff3.getName();
```

#### 自定义识别类型的函数 type()

```javascript
function type(o) {
	var t, c, n;		// type, class, name

	// 处理 null 值的特殊情形
	if (o === null) return "null";

	// 处理 NaN 的特殊情形
	if (o !== o) return "nan";

	// 识别出原始类型和函数
	if ((t = typeof o) !== "object") return t;

	// 识别大多数内置函数
	if ((c = classOf(o)) !== "Object") return c;

	// 如果对象构造函数的名字存在的话，就返回它
	if (o.constructor && typeof o.constructor === "function" &&
		(n = o.constructor.getName())) return n;

	// 其他类型一律返回 "Object"
	return "Object";
}

function classOf(o) {
	return Object.prototype.toString().call(o).slice(8, -1);
}

Function.prototype.getName = function() {
	return this.name || this.toString().match(/function\s*([^(]*)\(/)[1];
}
```

---

#### 鸭式辨型
- 在 js 中很多函数都不做对象的类型检查，而只关心这些对象能做什么。例如，Array 和 String 的 prototype 上的方法就被特意设计成了鸭子类型。这些方法不对 this 的类型做任何校验。这也是为什么 arguments 能冒充数组调用 push 方法
- 下面提供3种方法，将**“方法”**变为**“函数”**

```javascript
// Function.prototype.unCurrying = function() {
// 	var self = this;
// 	return function() {
// 		return self.apply(arguments[0], Array.prototype.slice.call(arguments, 1));
// 	}
// }

// Function.prototype.unCurrying = function() {
//     var self = this;
//     return function() {
//        return Function.prototype.call.apply(self, arguments);
//     }
// }

Function.prototype.unCurrying = function() {
	return this.call.bind(this);
}

// 测试
var push = Array.prototype.push.unCurrying();
var o = {};
push(o, 1, 2, 3);

var map = Array.prototype.map.unCurrying();
map([1, 2, 3], function(n) {
	return n * n;
});
```

---

#### javascript 中的面向对象技术

##### 一个例子：集合类

```javascript
function Set() {
	this.values = {};
	this.n = 0;
	this.add.apply(this, arguments);
}

Set.prototype.add = function() {
	for (var i = 0; i < arguments.length; i++) {
		var val = arguments[i];
		var str = Set._v2s(val);
		if (!this.values.hasOwnProperty(str)) {
			this.values[str] = val;
			this.n++;
		}
	}
	return this;
}

Set.prototype.remove = function() {
	for (var i = 0; i < arguments.length; i++) {
		var val = arguments[i];
		var str = Set._v2s(val);
		if (this.value.hasOwnProperty(str)) {
			delete this.values[str];
			this.n--;
		}
	}
	return this;
}

Set.prototype.foreach = function(f, context) {
	for (var s in this.values) {
		if (this.values.hasOwnProperty(s))
			f.call(context, this.values[s]);
	}
}

Set.prototype.size = function() {
	return this.n;
}

Set.prototype.contains = function(value) {
	return  this.values.hasOwnProperty(Set._v2s(value));
}

// 这是一个内部函数
var Set._v2s = function(val) {
	switch(val) {
		case undefined: return 'u';
		case null: return 'n';
		case true: return 't';
		case false: return 'f';
		default: switch (typeof val) {
			case 'number': return '#' + val;
			case 'string': return '"' + val;
			default: return '@' + objectId(val);
		}
	}

	// 针对不同的对象，返回不同的字符串
	// 对于同一对象，总是返回相同的字符串
	// 为了达标目的，给 o  创建了一个属性，体会是如何实现的！！
	function objectId(o) {
	    var prop = '&*%**^*&&*';
	    if (!o.hasOwnProperty(prop))
	    	o[prop] = Set._v2s.next++;
	    return o[prop];
	}
}

Set._v2s.next = 100;	// 设置初始的 id 值
```

---

##### 一个例子：枚举类型

```javascript
// 自定义枚举类型
function enumeration(nameToValues) {
	var enumeration = function() { throw "Can't Instantiate Enumerations"; };

	var proto = enumeration.prototype = {
		constructor: enumeration,		// 标志类型
		toString: function() { return this.name; },
		valueOf: function() { return this.value; },
		toJSON: function() { return this.name; }
	};

	enumeration.values = [];

	// 依据传给的实参对象，来创建枚举类的实例
	for (name in nameToValues) {
		var e = inherit(proto);

		// 下面几行是用 ** . **还是** [] **很重要！！:
		// 用 []：数据在运行时传入，比如作为参数
		// 不用 []：事先没有定义的变量不能写入[]
		// 总结来说，** . **在编译时绑定，** [] **在运行时绑定，优先用 . ，传入而来的用 []
		e.name = name;
		e.value = nameToValues[name];
		enumeration[name] = e;
		enumeration.values.push(e);
	}

	enumeration.foreach = function(f, c) {
		for (var i = 0; i < this.values.length; i++)
			f.call(c, this.values[i]);
	}

	return enumeration;
}

// 测试
var Coin = enumeration({"Yijiao": 1, "Wujiao": 5, "Yiyuan": 10});
var c = Coin.Wujiao;
console.log(c);						// { [Number: 5] name: 'wujiao', value: 5 });
console.log(c == 5);				// true：自动转换，且比较的是对象的 valueOf() 的结果
console.log(c === 5);				// false
console.log(c instanceof Coin);			// true
console.log(c.constructor === Coin);		// true
console.log(c + Coin.Yiyuan * 2);		// 25
console.log(String(c) + ": " + c);		// 连接为字符串时默认使用对象的 valueOf()
```

```javascript
// 模拟牌
// 定义一个表示“一张牌”的类
function Card(suit, rank) {
	this.suit = suit;
	this.rank = rank;
}

// 使用枚举类型定义花色和点数
Card.Suit = enumeration({Clubs: 1, Diamonds: 2, Hearts: 3, Spade: 4});
Card.Rank = enumeration({Two: 2, Three: 3, Four: 4, Five: 5, Six: 6, Seven: 7, Eight: 8,
						Nine: 9, Ten: 10, Jack: 11, Queen: 12, King: 13, Ace: 14});

// 定义用以描述牌的文本
Card.prototype.toString = function() {
	return this.rank.toString() + " of " + this.suit.toString();
}

// 比较两张牌的大小
Card.prototype.compareTo = function(that) {
	if (this.rank < that.rank) return -1;
	if (this.rank > that.rank) return 1;
	return 0;
}

// 以扑克牌的规则排序的函数
Card.orderByRank = function(a, b) {
	return a.compareTo(b);
}

// 以桥牌的规则排序的函数
Card.orderBySuitAndRank = function(a, b) {
	if (a.suit < b.suit) return -1;
	if (a.suit > b.suit) return 1;
	if (a.rnak < b.rank) return -1;
	if (a.rank > b.rank) return 1;
	return 0;
}

// 定义一个表示“一副牌”的类
function Deck() {
	var cards = this.cards = [];	// 关于连续赋值见下面的讨论
	Card.Suit.foreach(function(s) {
		Card.Rank.foreach(function(r) {
			cards.push(new Card(s, r));
		});
	});
}

// 洗牌：遍历每张牌，用牌的总个数范围类的某张牌来替换当前遍历的牌
Deck.prototype.shuffle = function() {
	var cards = this.cards, len = cards.length;
	for (var i = 0; i < len; i++) {
		var r = Math.floor(Math.random() * len), temp;
		temp = cards[i], cards[i] = cards[r], cards[r] = temp;
	}
	return this;
}

// 发牌：splice (该函数会改变原来的数组)
Deck.prototype.deal = function(n) {
	var cards = this.cards;
	if (n > cards.length) throw "Out of cards";
	return cards.splice(cards.length - n, n);
}

// 测试
var deck = new Deck();
console.log(deck.cards);
deck.shuffle();
console.log(deck.cards);
console.log(deck.deal(13));
```

#### 关于赋值的一些问题
- 变量赋值的两种情况：基本数据类型(number, boolean, string)和引用数据类型 ({}, [], function)
- 下面的示例体现了将引用引用数据类型赋值给变量的情形

```javascript
function test1() {
	var a = {}, b = a;	// a 和 b 两个变量持有相同的引用，即{}
	a['com'] = {};		// 通过 a 变量向 {} 中添加一个属性，b 也可以访问到
	a = {};				// ！！ 此句改变了 a 所持有的引用，a 指向了另外一个对象
	a['momo'] = {};		// 于是这里的改变不会影响到 b
	a = {};
	console.log(a);		// {}
	console.log(b);		// { com: {} }
}

function test2() {
	var a = {}, b = a;
	a['com'] = {};
	a['momo'] = {};
	console.log(a);		// { com: {}, momo: {} }
	console.log(b);		// { com: {}, momo: {} }
}
```

- 首先关于赋值：以 “=” 连接起来形如 `a = b` 称为赋值表达式。其中，左操作数 a 是变量或者对象属性或数组元素，**整个赋值表达式的值是右操作数的值**。
- 连续赋值的问题：关键是弄清求值顺序(order of evaluation)和运算符结合性(associativity)
- js 的求值顺序都是从左到右，赋值运算符的结合性是从右到左，但**赋值运算符的结合性不会影响求值顺序**

```javascript
var a = { n: 1 };
var b = a;
a.x = a = { n: 2 };		// *
// 由赋值运算符的结合性知道 * 语句等价于 a.x = (a = { n: 2 });
// 再由求值顺序知道 * 语句的第一个 a 还没有被重写，仍然与 b 指向同一个引用

console.log(a);		// { n: 2 }
console.log(b);		// { n: 1, x: { n: 2 } }
console.log(a.x);	// undefined
```

---

### 子类

#### 定义子类
- 首先要确保子类的原型对象继承自父类的原型对象，通过 inherit() 函数可以这样实现

```javascript
B.prototype = inherit(A.prototype);
B.prototype.constructor = B;
```

```javascript
```