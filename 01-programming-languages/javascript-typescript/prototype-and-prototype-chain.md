- ![](../../assets/prototype-and-prototype-chain/001_1713063369909-3f6fa465-b322-4b72-9766-63d98cf6c169.webp)
- 原型和原型链比较重要的属性：__proto__、prototype、 constructor
- 在JavaScript中，函数其实就是对象的一种。
- 任何函数都可以作为构造函数，但是并不能将任意函数叫做构造函数，只有当一个函数通过new关键字调用的时候才可以成为构造函数。如：
  
  ```
  var Parent = function(){
  
  }
  //定义一个函数，那它只是一个普通的函数，下面我们让这个函数变得不普通
  var p1 = new Parent();
  //这时这个Parent就不是普通的函数了，它现在是一个构造函数。因为通过new关键字调用了它
  //创建了一个Parent构造函数的实例 p1
  ```
- 需要记住几个要点：
- __proto__、 constructor属性是对象所独有的；
- prototype属性是函数独有的；
- 上面说过js中函数也是对象的一种，那么函数同样也有属性__proto__、 constructor；
# Prototype and Prototype Chain
  
  ![](../../assets/prototype-and-prototype-chain/002_1713062818552-76500fc8-400a-498f-aa08-bc42fc69bfe1.webp)
- 它是函数独有的属性，从图中可以看到它从一个函数指向另一个对象，代表这个对象是这个函数的原型对象，这个对象也是当前函数所创建的实例的原型对象。
- prototype设计之初就是为了实现继承，让由特定函数创建的所有实例共享属性和方法，也可以说是让某一个构造函数实例化的所有对象可以找到公共的方法和属性。有了prototype我们不需要为每一个实例创建重复的属性方法，而是将属性方法创建在构造函数的原型对象上（prototype）。那些不需要共享的才创建在构造函数中。
- 继续引用上面的代码，当我们想为通过Parent实例化的所有实例添加一个共享的属性时
  
  ```
  Parent.prototype.name = "我是原型属性，所有实例都可以读取到我";
  ```
# __proto__属性
  
  ![](../../assets/prototype-and-prototype-chain/003_1713062914984-cacc30ce-b4f0-496d-85a9-de09081ae15a.webp)
- __proto__属性是对象（包括函数）独有的。从图中可以看到__proto__属性是从一个对象指向另一个对象，即从一个对象指向该对象的原型对象（也可以理解为父对象）。显然它的含义就是告诉我们一个对象的原型对象是谁。
- prototype篇章我们说到，Parent.prototype上添加的属性和方法叫做原型属性和原型方法，该构造函数的实例都可以访问调用。那这个构造函数的原型对象上的属性和方法，怎么能和构造函数的实例联系在一起呢，就是通过__proto__属性。每个对象都有__proto__属性，该属性指向的就是该对象的原型对象。
  
  ```
  p1.__proto__ === Parent.prototype; // true
  ```
- __proto__通常称为隐式原型，prototype通常称为显式原型，那我们可以说一个对象的隐式原型指向了该对象的构造函数的显式原型。那么我们在显式原型上定义的属性方法，通过隐式原型传递给了构造函数的实例。这样一来实例就能很容易的访问到构造函数原型上的方法和属性了。
- 我们之前也说过__proto__属性是对象（包括函数）独有的，那么Parent.prototype也是对象，那它有隐式原型么？又指向谁？
  
  ```
  Parent.prototype.__proto__ === Object.prototype; //true
  ```
- 可以看到，构造函数的原型对象上的隐式原型对象指向了Object的原型对象。那么Parent的原型对象就继承了Object的原型对象。由此我们可以验证一个结论，万物继承自Object.prototype。这也就是为什么我们可以实例化一个对象，并且可以调用该对象上没有的属性和方法了。如：
  
  ```
  //我们并没有在Parent中定义任何方法属性，但是我们可以调用
  p1.toString();//hasOwnProperty 等等的一些方法
  ```
- 我们可以调用很多我们没有定义的方法，这些方法是哪来的呢？现在引出原型链的概念，当我们调用p1.toString()的时候，先在p1对象本身寻找，没有找到则通过p1.__proto__找到了原型对象Parent.prototype，也没有找到，又通过Parent.prototype.__proto__找到了上一层原型对象Object.prototype。在这一层找到了toString方法。返回该方法供p1使用。
- 当然如果找到Object.prototype上也没找到，就在Object.prototype.__proto__中寻找，但是Object.prototype.__proto__ === null所以就返回undefined。这就是为什么当访问对象中一个不存在的属性时，返回undefined了。
# constructor属性
  
  ![](../../assets/prototype-and-prototype-chain/004_1713063211448-8ec158e4-d715-4560-9763-09e2c5cdc328.webp)
- constructor是对象才有的属性，从图中看到它是从一个对象指向一个函数的。指向的函数就是该对象的构造函数。每个对象都有构造函数，好比我们上面的代码p1就是一个对象，那p1的构造函数是谁呢？我们打印一下。
  
  ```
  console.log(p1.constructor); // ƒ Parent(){}
  ```
- 通过输出结果看到，很显然是Parent函数。我们有说过函数也是对象，那Parent函数是不是也有构造函数呢？显然是有的。再次打印下。
  
  ```
  console.log(Parent.constructor); // ƒ Function() { [native code] }
  ```
- 通过输出看到Parent函数的构造函数是Function()，这点也不奇怪，因为我们每次定义函数其实都是调用了new Function()，下面两种效果是一样的。
  
  ```
  var fn1 = new Function('msg','alert(msg)');
  function fn1(msg){
    alert(msg);
  }
  ```
- 那么我们再回来看下，再次打印Function.constructor
  
  ```
  console.log(Function.constructor); // ƒ Function() { [native code] }
  ```
- 可以看到Function函数的构造函数就是本身了，那我们也就可以说Function是所有函数的根构造函数。
- 到这里我们已经对constructor属性有了一个初步的认识，它的作用是从一个对象指向一个函数，这个函数就是该对象的构造函数。通过栗子我们可以看到，p1的constructor属性指向了Parent，那么Parent就是p1的构造函数。同样Parent的constructor属性指向了Function，那么Function就是Parent的构造函数，然后又验证了Function就是根构造函数。
# 参考网站
  
  [https://segmentfault.com/a/1190000021232132](https://segmentfault.com/a/1190000021232132)
