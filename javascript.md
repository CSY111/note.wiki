# Learning javascript

---

## 第一部分 javascript 语言核心

---

#### 类型，值，变量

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

#### javascript 转义字符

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

#### **假值** 与 **真值**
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

#### + 操作符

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

#### ++ 操作符
++x 与 x = x + 1 并不总是相同。++ 运算符从不进行字符串连接操作。
例如，如果 x 是字符串 "1"， ++x 的结果是数字2，而 x + 1是字符串"11"

---

#### 比较运算符和 "+" 运算符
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

#### in 运算符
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

#### eval()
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

#### 左值(没理解)
- 左值指：“表达式只能出现在赋值运算符的左侧”
- javascript 中，变量、对象属性和数组元素均是左值
- ECMAScript 规范允许内置函数返回一个左值，但不允许自定义函数返回左值。

---

#### &&
- 当左操作数是真值时，&& 将计算右操作数的值并将其返回作为这个表达式的计算结果。

```javascript
var o = {x:1};
var p = null;
o && o.x 				// 1
p && p.x 				// null ，不会去计算 p.x 
```

---

#### delete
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

#### for/in
- javascript 的 for/in 与 java 不同(见示例1)

```java
// 示例1
	int[] arr = new int[]{1, 2, 3, 4};
	for (int i : arr) {
		System.out.println(i);		// 1	2	3	4 将值赋给临时变量i
	}
```

```javascript
// 示例1
var arr = [1, 2, 3, 4];
for (i in arr) {
	console.log(i);			// 0	1	2	3 将对象的属性赋给变量i
}
```

---

#### Object.create()
- 静态函数，创建一个新对象，第一个参数是这个对象的原型，第二个是可选参数，用以对对象的属性进一步描述
- 传入 null 可以创建一个没有原型的新对象，但该对象不会继承任何东西，甚至不包括基础方法，比如 toString() ，也就是说它将不能和 "+" 运算符一起工作。

```javascript
var o1 = Object.create({x:1, y:1});			// o1 继承了属性 x 和 y
var o2 = Object.create(null);				// o2 不继承任何属性和方法
var o3 = Object.create(Object.prototype);	// o3 和 {} 和  new Obejct() 一样
```

---

#### . 和 []
- 很多场景只能用 [] 写法来完成。假设正在写一个程序，这个程序利用网络资源计算当前用户股票市场投资的金额。程序要求用户输入每只股票的名称和购股份额。使用名为 portfolio 的对象来存储这些信息。例如用户持有 ibm 的股票 50 股，那么 portfolio.ibm 属性的值就为 50. 下面的函数给 portfolio 添加新的股票：

```javascript
function addstock(portfolio, stockname, shares) {
	portfolio[stockname] = shares;		// 这里无法通过 . 运算符来赋值！
}
```

---

#### 属性赋值 (权威指南6.2节)

---

#### 属性访问错误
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

#### 检测属性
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
#### 属性枚举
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

#### 属性 getter 和 setter
- 使用对象直接量定义存取器属性：

```javascript
var o = {
	data_prop: value,

	get accessor_prop() {},
	set accessor_prop(value) {}
};
```

---

#### 属性的特性

- 可以认为，一个属性包含一个名字和4个特性。数据属性的4个特性分别是 **value**, **writable**, **enumerable** 和 **configurable**; 存取器属性的4个特性分别是 **get**, **set**, **enumerable**, **configurable**.
