# VSCode Core Mechanisms

## 1. Disposable
- Disposable 是一个非常重要和基础的概念的，它贯穿了整个 vscode 项目中，90% 的对象都是继承 Disposable，还有大量的实现 IDisposable 接口的对象。 Disposable 本身并没有做太多事情: 它是一个抽象类，提供了两个方法 _register （protected） 和 dispose (public)， 可以通过 dispose 方法把 _register 注册的 listener (IDispsable 对象) 给全部销毁。其核心的工作就是将继承Disposable的对象管理起来，再其销毁的时候销毁掉这个对象以及其依赖的对象，提高内存的利用率。
- 为了保证插件的高效运行，VS Code使用了Dispose模式，大部分插件API都实现了IDisposable接口，生成的对象则会拥有一个dispose函数属性。
  
  ```
  interface IDisposable {
  dispose(): void;
  }
  ```
- Dispose模式主要用来资源管理，资源比如内存被对象占用，则会通过调用方法来释放，这些方法通常被命名为‘close’，‘dispose’，‘free’，‘release’。一个著名的例子便是C#，C#通过Dipose Pattern来释放不受CLR(Common Language Runtime)管理的非托管资源。
- Javascript的内存分配是通过GC(garbage collector)进行管理，大部分情况下它都是自动执行且对用户不可见的。然而这种自动化的管理方式却存在一个潜在的问题，就是Javascript开发者会错误的认为他们不需要再关心内存管理了，从而再无意间书写一些不利于内存回收的代码。
- 所以，最清楚被分配的内存在未来是否需要使用的还是开发者，但是每次使用完一个对象后就手动的将其销毁，这样的做法即不高效，也不可靠。正因为此，VS Code使用了Dispose Pattern来管理对象销毁。当扩展功能执行时，Extension Host会在正确的时机调用dispose方法，销毁Code生成的对象，减少内存使用。比如说，方法‘setStatusBarMessage(value: string)’返回一个‘Disposable’对象，当调用dispose方法的时候会移除掉信息对象。
- ```
  // 第一个重载参数是单个disposable类型
  function dispose<T extends IDisposable>(disposable: T): T;
  // 第二个重载参数是多个disposable类型传参数，参数可能为undefined。
  function dispose<T extends IDisposable>(...disposables: Array<T | undefined>): T[];
  // 第三个重载参数是一个disposable类型的数组。
  function dispose<T extends IDisposable>(disposables: T[]): T[];
  // 第三个重载参数为两种，第一个是disposable类型或disposable数组类型，剩余的为disposable类型。
  function dispose<T extends IDisposable>(first: T | T[], ...rest: T[]): T | T[] | undefined {
  // 如果第一个参数是数组，则依次调用传参数的dispose方法
  if (Array.isArray(first)) {
    first.forEach(d => d && d.dispose());
    // 返回空的数组
    return [];
  } else if (rest.length === 0) {
    // 如果没有没有剩余参数
    if (first) {
      // 如果存在first
      // 调用第一个dispose
      first.dispose();
      // 返回first
      return first;
    }
  - return undefined;
  } else {
    // first不是数组，且rest长度不为0
    dispose(first);
    dispose(rest);
  - // 返回空数组
    return [];
  }
  }
  - // implement IDisposable 的Disposable 抽象类
  abstract class Disposable implements IDisposable {
  - // Disposable类的静态对象，用于返回一个包含空的dispose方法的IDisposable对象。dispose被执行了，则表示该对象不再需要了。
  // 部分基础API使用了该对象，用于标志资源释放。
  static None = Object.freeze<IDisposable>({ dispose() { } });
  - // protected属性toDispose返回protected对象_toDispose, 该对象初始值是一个空的数组。
  protected _toDispose: IDisposable[] = [];
  // 返回IDisposable数组。
  protected get toDispose(): IDisposable[] { return this._toDispose; }
  - // 设置状态标志，表示该对象是否有被销毁。
  private _lifecycle_disposable_isDisposed = false;
  - // 暴露公共方法dispose，执行完后将_lifecycle_disposable_isDisposed状态标志设为true，同时调用lifecycle内的dispose方法处理_toDispose数组，并重新赋值空数组。
  public dispose(): void {
    this._lifecycle_disposable_isDisposed = true;
    this._toDispose = dispose(this._toDispose);
  }
  - // 内部方法注册实例，若_lifecycle_disposable_isDisposed为true，则表明该方法已经被dispose过，则不能再使用，需dispose掉，否则，推入_toDispose数组。
  protected _register<T extends IDisposable>(t: T): T {
    // 判断这个对象有没有被dispose过
    if (this._lifecycle_disposable_isDisposed) {
      console.warn('Registering disposable on object that has already been disposed.');
      t.dispose();
    } else {
      this._toDispose.push(t);
    }
  - return t;
  }
  }
  ```

## 2. Event和Emitter
- 在vscode中事件模块是一个比较基础，而且比较核心的一块内容，可以说是vscode应用程序的一块基石。
### 2.1 Event事件
- Event 接口规定了一个函数，当调用了这个函数，就表示监听了这个函数所对应的事件流。
	- listener 参数是事件派发时将会被调用的回调函数，参数 e 为单个事件，换句话说， listener 就是事件的消费者
	- thisArgs 参数是回调函数中 this 所指向的对象
	- disposables
	  
	  ```
	  export interface Event<T> {
	  (listener: (e: T) => any, thisArgs?: any, disposables?: IDisposable[] | DisposableStore): IDisposable;
	  }
	  ```
- 返回的 IDisposable 对象用于解除这个监听的（通过调用它的 dispose 方法）。
- 另外一种解除监听的方式就是 disposable 了，Event 函数在执行的过程中会将 IDisposable 插入 disposables，方便调用方决定在什么时候解除监听。
- 在VSCode源码的实现中，实现了一个Event的库。里面包含了很多其他的有关Event事件的方法。
- ```
  // 主要定义了一些接口协议，以及相关方法
  // 使用 namespace 的方式将相关内容包裹起来
  export namespace Event {
  	// 来看看里面比较关键的一些方法
  
  	// 给定一个事件，返回另一个仅触发一次的事件
    export function once<T>(event: Event<T>): Event<T> {}
  
    // 给定一连串的事件处理功能（过滤器，映射等），每个事件和每个侦听器都将调用每个函数
    // 对事件链进行快照可以使每个事件每个事件仅被调用一次
    // 以此衍生了 map、forEach、filter、any 等方法此处省略
  	export function snapshot<T>(event: Event<T>): Event<T> {}
  
  	// 给事件增加防抖
  	export function debounce<T>(event: Event<T>, merge: (last: T | undefined, event: T) => T, delay?: number, leading?: boolean, leakWarningThreshold?: number): Event<T>;
  
  	// 触发一次的事件，同时包括触发时间
  	export function stopwatch<T>(event: Event<T>): Event<number> {}
  
  	// 仅在 event 元素更改时才触发的事件
  	export function latch<T>(event: Event<T>): Event<T> {}
  
  	// 缓冲提供的事件，直到出现第一个 listener，这时立即触发所有事件，然后从头开始传输事件
  	export function buffer<T>(event: Event<T>, nextTick = false, _buffer: T[] = []): Event<T> {}
  
    // 可链式处理的事件，支持以下方法
  	export interface IChainableEvent<T> {
  		event: Event<T>;
  		map<O>(fn: (i: T) => O): IChainableEvent<O>;
  		forEach(fn: (i: T) => void): IChainableEvent<T>;
  		filter(fn: (e: T) => boolean): IChainableEvent<T>;
  		filter<R>(fn: (e: T | R) => e is R): IChainableEvent<R>;
  		reduce<R>(merge: (last: R | undefined, event: T) => R, initial?: R): IChainableEvent<R>;
  		latch(): IChainableEvent<T>;
  		debounce(merge: (last: T | undefined, event: T) => T, delay?: number, leading?: boolean, leakWarningThreshold?: number): IChainableEvent<T>;
  		debounce<R>(merge: (last: R | undefined, event: T) => R, delay?: number, leading?: boolean, leakWarningThreshold?: number): IChainableEvent<R>;
  		on(listener: (e: T) => any, thisArgs?: any, disposables?: IDisposable[] | DisposableStore): IDisposable;
  		once(listener: (e: T) => any, thisArgs?: any, disposables?: IDisposable[]): IDisposable;
  	}
  	class ChainableEvent<T> implements IChainableEvent<T> {}
  
    // 将事件转为可链式处理的事件
  	export function chain<T>(event: Event<T>): IChainableEvent<T> {}
  
    // 来自 DOM 事件的事件
  	export function fromDOMEventEmitter<T>(emitter: DOMEventEmitter, eventName: string, map: (...args: any[]) => T = id => id): Event<T> {}
  
    // 来自 Promise 的事件
  	export function fromPromise<T = any>(promise: Promise<T>): Event<undefined> {}
  }
  ```
- Event中主要是一些对事件的处理和某种类型事件的生成。其中，除了常见的once和 DOM 事件等兼容，还提供了比较丰富的事件能力：
	- 防抖动
	- 可链式调用
	- 缓存
	- Promise 转事件等等
### 4.2.2.  Emitter事件发射器
- Emitter 类型暴露了两个重要方法：
	- fire，从这个方法的函数签名就能看出它就是用来派发一个事件的，该方法的主要逻辑就是将 this._listeners 当中的保存的 listener 全部调用一遍（省略了部分分支逻辑和性能监控相关代码）
	  
	  ```
	  fire(event: T): void {
	  if (this._listeners) {
	  for (let listener of this._listeners) {
	  	this._deliveryQueue.push([listener, event]);
	  }
	  
	  while (this._deliveryQueue.size > 0) {
	  	const [listener, event] = this._deliveryQueue.shift()!;
	  	try {
	  		if (typeof listener === 'function') {
	  			listener.call(undefined, event);
	  		} else {
	  			listener[0].call(listener[1], event);
	  		}
	  	} catch (e) {
	  		onUnexpectedError(e);
	  	}
	  }
	  }
	  }
	  ```
	- get event()，这个方法会在 Emitter 中创建一个 Event，其主要逻辑就是将 listener 添加到 this._listeners 当中
	  
	  ```
	  const remove = this._listeners.push(!thisArgs ? listener : [listener, thisArgs]);
	  ```
- Emitter 类型还提供了一些特殊的回调接口：
  
  ```
  export interface EmitterOptions {
  onFirstListenerAdd?: Function;
  onFirstListenerDidAdd?: Function;
  onListenerDidAdd?: Function;
  onLastListenerRemove?: Function;
  }
  ```
- 这使得 Emitter 在注册消费者的时候执行一些额外的逻辑。
- 事件的使用方式主要包括：
	- 注册事件发射器
	- 对外提供定义的事件
	- 在特定时机向订阅者触发事件
- 在Emitter的实现过程中，还实现了其他的一些场景，比如防抖、once等等。具体的解析可以参考：[https://github.com/wzhudev/blog/issues/40](https://github.com/wzhudev/blog/issues/40)
### 4.2.3.  简单的Event-Emitter使用
- 事件的定义:（生产一个事件）
  
  ```
  export class EditorService extends Disposable implements EditorServiceImpl {
  declare readonly _serviceBrand: undefined;
  //#region events
  private readonly _onDidActiveEditorChange = this._register(new Emitter<void>());
  readonly onDidActiveEditorChange = this._onDidActiveEditorChange.event;
  private readonly _onDidVisibleEditorsChange = this._register(new Emitter<void>());
  readonly onDidVisibleEditorsChange = this._onDidVisibleEditorsChange.event;
  private readonly _onDidEditorsChange = this._register(new Emitter<IEditorsChangeEvent>());
  readonly onDidEditorsChange = this._onDidEditorsChange.event;
  private readonly _onDidCloseEditor = this._register(new Emitter<IEditorCloseEvent>());
  readonly onDidCloseEditor = this._onDidCloseEditor.event;
  //#endregion
  }
  ```
- 事件的消费：（注册监听函数）
  
  ```
  import { Event } from 'vs/base/common/event';
  class MainThreadDocumentAndEditorStateComputer {
  constructor(
  @IEditorService private readonly _editorService: IEditorService,
  ) {
  
  this._editorService.onDidActiveEditorChange(_ => this._updateState(), this, this._toDispose);
  Event.filter(this._paneCompositeService.onDidPaneCompositeOpen, event => event.viewContainerLocation === ViewContainerLocation.Panel)(_ => this._activeEditorOrder = ActiveEditorOrder.Panel, undefined, this._toDispose);
  Event.filter(this._paneCompositeService.onDidPaneCompositeClose, event => event.viewContainerLocation === ViewContainerLocation.Panel)(_ => this._activeEditorOrder = ActiveEditorOrder.Editor, undefined, this._toDispose);
  this._editorService.onDidVisibleEditorsChange(_ => this._activeEditorOrder = ActiveEditorOrder.Editor, undefined, this._toDispose);
  }
  }
  ```
### 4.2.4.  观察者模式（订阅-发布）
	- Observer：抽象观察者，是观察者的抽象类，它定义了一个更新接口，使得在得到主题更改通知时更新自己。
	- ConcrereObserver：具体观察者，实现抽象观察者定义的更新接口，以便在得到主题更改通知时更新自身的状态。
- 【例】微信公众号
	- 在使用微信公众号时，大家都会有这样的体验，当你关注的公众号中有新内容更新的话，它就会推送给关注公众号的微信用户端。我们使用观察者模式来模拟这样的场景，微信用户就是观察者，微信公众号是被观察者，有多个的微信用户关注了程序猿这个公众号。
- ```
  public interface Observer {
      void update(String message);
  }
  
  public class WeixinUser implements Observer {
      // 微信用户名
      private String name;
  
      public WeixinUser(String name) {
          this.name = name;
      }
      @Override
      public void update(String message) {
          System.out.println(name + "-" + message);
      }
  }
  
  public interface Subject {
      //增加订阅者
      public void attach(Observer observer);
  
      //删除订阅者
      public void detach(Observer observer);
      
      //通知订阅者更新消息
      public void notify(String message);
  }
  
  public class SubscriptionSubject implements Subject {
      //储存订阅公众号的微信用户
      private List<Observer> weixinUserlist = new ArrayList<Observer>();
  
      @Override
      public void attach(Observer observer) {
          weixinUserlist.add(observer);
      }
  
      @Override
      public void detach(Observer observer) {
          weixinUserlist.remove(observer);
      }
  
      @Override
      public void notify(String message) {
          for (Observer observer : weixinUserlist) {
              observer.update(message);
          }
      }
  }
  
  public class Client {
      public static void main(String[] args) {
          SubscriptionSubject mSubscriptionSubject=new SubscriptionSubject();
          //创建微信用户
          WeixinUser user1=new WeixinUser("孙悟空");
          WeixinUser user2=new WeixinUser("猪悟能");
          WeixinUser user3=new WeixinUser("沙悟净");
          //订阅公众号
          mSubscriptionSubject.attach(user1);
          mSubscriptionSubject.attach(user2);
          mSubscriptionSubject.attach(user3);
          //公众号更新发出消息给订阅的微信用户
          mSubscriptionSubject.notify("传智黑马的专栏更新了");
      }
  }
  ```
- **优点：**
	- 降低了目标与观察者之间的耦合关系，两者之间是抽象耦合关系。
	- 被观察者发送通知，所有注册的观察者都会收到信息【可以实现广播机制】
- **缺点：**
	- 如果观察者非常多的话，那么所有的观察者收到被观察者发送的通知会耗时
	- 如果被观察者有循环依赖的话，那么被观察者发送通知会使观察者循环调用，会导致系统崩溃
- **使用场景**
	- 对象间存在一对多关系，一个对象的状态发生改变会影响其他对象。
	- 当一个抽象模型有两个方面，其中一个方面依赖于另一方面时。
### 2.5 小结
- 事件是什么，事件本身没有任何功能逻辑，事件的功能逻辑都在监听函数的处理中，事件提供的是一种**注册事件标识符、外界能注册某个事件发生时的回调（监听函数）、外界能够触发事件的能力、内部在事件发生时能执行监听函数、移出监听函数销毁事件等清理能力**，VSCode 将事件的清理做成了自动化的方式。
- 类的具名化调用
	- 通过new Emitter<IXXXEvent>()生产一个包含类型的事件，提供的get event()获得可以注册回调函数 listener 的事件接口，并且将这个 event 挂载在功能类XXXService的属性onXXXEvent上
	- 其它类通过依赖注入和上述功能类产生依赖关系，调用上述XXXService.onXXXEvent(() => //listener )注册回调函数
- 类的自动销毁：通过依赖的标准化注册流程，**一个类销毁时，自动分析依赖销毁依赖里相关的内容，做到了自动化的链式销毁。**
	- 事件定义方的类销毁时：this._register(new Emitter<IXXXEvent>())将生产的事件_register 到自己的类上，收集了一个依赖，在自己的类 dispose 时调用 _register 里注册的事件 Emitter 的 dispose 方法，做到了自己销毁时，自己生产的事件也被销毁
	- 事件监听方的类销毁时：监听方 xxxService 的类销毁 -> 调用 xxxService.dispose() -> 找到 xxxService 上 _register 的事件监听器的返回内容 -> 执行事件监听器返回内容 SafeDisposable.dispose -> 抹除了原始事件监听列表里对 xxxService 对该事件注册

## 3. 同步屏障
- barrier 类通常指的是 TypeScript 或 JavaScript 中的 Barrier 类型，它用于控制异步操作的执行顺序。Barrier 类型是 vscode 扩展 API 中的一部分，用于确保异步操作在特定的顺序下执行，或者在所有操作都完成之后才执行某些操作。
- Barrier 类型的主要作用包括：
	- 同步异步操作：Barrier 可以用来同步多个异步操作，确保它们按照特定的顺序执行。这在需要等待多个异步操作完成后才能继续执行下一步的场景中非常有用。
	- 等待所有操作完成：使用 Barrier，你可以等待一组异步操作全部完成后再执行某些代码。这可以通过 Barrier.wait() 方法实现，该方法会阻塞直到所有注册的异步操作都完成。
	- 避免竞态条件：在多线程或多任务环境中，Barrier 可以帮助避免竞态条件，确保资源在被访问之前已经准备好。
	- 简化异步代码：通过使用 Barrier，可以简化异步代码的复杂性，使得代码更加清晰和易于管理。
- 在 VSCode 扩展开发中，Barrier 类型通常用于以下场景：
	- 当扩展需要等待用户完成某些操作（如选择文件、输入文本等）后再继续执行。
	- 当扩展需要在多个异步操作完成后更新 UI 或执行其他逻辑。
	  
	  ```
	  export class Barrier {
	  private _isOpen: boolean;
	  private _promise: Promise<boolean>;
	  private _completePromise!: (v: boolean) => void;
	  
	  constructor() {
	  this._isOpen = false;
	  this._promise = new Promise<boolean>((c, e) => {
	  this._completePromise = c;
	  });
	  }
	  
	  isOpen(): boolean {
	  return this._isOpen;
	  }
	  
	  open(): void {
	  this._isOpen = true;
	  this._completePromise(true);
	  }
	  
	  wait(): Promise<boolean> {
	  return this._promise;
	  }
	  }
	  ```

## 4. IoC和DI
### 4.1 简要介绍
- **控制反转（Inversion of Control）**是一种是面向对象编程中的一种设计原则，用来减低计算机代码之间的耦合度。其基本思想是：借助于“第三方”实现具有依赖关系的对象之间的解耦。
  
  ![](../../assets/vscode-core-mechanisms/009_1695540765789-f62a4f13-ca6a-4c62-b1b7-2810c517cb84.webp)![](../../assets/vscode-core-mechanisms/010_1695540773800-54593eba-df0e-49aa-8fde-3b3ad9ca417b.webp)
- 由于引进了中间位置的“第三方”，也就是IOC容器，使得A、B、C、D这4个对象没有了耦合关系，齿轮之间的传动全部依靠“第三方”了，全部对象的控制权全部上缴给“第三方”IOC容器，所以，IOC容器成了整个系统的关键核心。
- **依赖注入（Dependency Injection）**就是将实例变量传入到一个对象中。**控制反转**是一种思想，**依赖注入**是一种设计模式。IoC框架使用依赖注入作为实现控制反转的方式，但是控制反转还有其他的实现方式。
### 4.2 VSCode依赖注入简要介绍
- VSCode 的代码是围绕着各式各样的 service 组织起来的，这些 service 基本都定义在 platform 那一层，通过构造函数注入器（constructor injection）注入到 client 中。
- 一个 service 需要两部分定义：1. service 接口定义 2. service 标志符。service 标志符是一个装饰器（Decorator是ES7的提案）并且必须和 service 接口同名。
- 在VSCode的编码实现中，我们会发现实现一个服务所需要的通用步骤：
	- 定义服务接口：首先需要定义服务接口，该接口定义了服务的 API，即服务能够提供哪些功能。接口通常放在 vs/platform 文件夹下的一个子文件夹中，比如 vs/platform/telemetry/common/telemetry。
	- 定义与服务器同名的Identifier，比如export const IProductService = createDecorator<IProductService>('productService');。
	- 注册服务：其次需要在应用程序的入口处，即 vs/code/electron-main/main.ts 中注册服务，并将其添加到容器中（以Identifier为key，实例或者SyncDescriptor实例作为value）。
- VS Code 中依赖注入的实现主要在 vs/platform/instantiation/common 文件夹下，如下：
	- descriptors.ts           服务实例包装类
	- extensions.ts            通用服务注册、获取服务
	- graph.ts                   基于有向图的依赖分析
	- instantiation.ts         服务实例(创建 Decorator、存储服务的依赖)
	- instantiationService.ts    容器
	- serviceCollection.ts         服务集合
- VSCode的依赖注入大致实现的原理就是：
	- 第一次会将需要注入的服务形成一个有向图
	- 第二次会遍历这个有向图然后生成对应的实例注入。使用图的数据结构可以清晰地看到依赖关系链路，并且能够快速识别出循环依赖问题。
### 4.3 基本用法
- 首先需要定义一个类并在其构造函数中声明依赖的服务
  
  ```
  class MyClass {
  constructor(
  @IAuthService private readonly authService: IAuthService,
  @IStorageService private readonly storageService: IStorageService,
  ) {
  }
  }
  ```
- 构造函数中的 @IAuthService 和 @IStorageService 是两个 Decorator（装饰器），装饰器在 JavaScript 中还属于一项提案，在 TypeScript 中是一项实验性特性。它可以被附加到类声明、方法、访问符以及参数上，在这段代码中他们被附加到了 MyClass 的构造函数参数 authService 和 storageService 上，也就是参数装饰器。参数装饰器会在运行时被函数调用，并传入三个参数：
- 对于静态成员来说是类的构造函数，对于实例成员是类的原型对象
- 成员的名字
- 参数在函数参数列表中的索引
- 服务的 Decorator 和接口定义一般如下
  
  ```
  // 创建装饰器
  export const IAuthService = createDecorator<IAuthService>('AuthService');
  // 接口
  export interface IAuthService {
  readonly id: string;
  readonly nickName: string;
  readonly firstName: string;
  readonly lastName: string;
  requestService: IRequestService;
  }
  ```
- 服务接口需要有具体实现，同时也允许依赖其他服务
- ```
  class AuthServiceImpl implements IAuthService {
    constructor(
  		@IRequestService public readonly requestService IRequestService,		
    ){
    }
  
    public async getUserInfo() {
  		const { id, nickName, firstName } = await getUserInfo();
  		this.id = id;
  		this.nickName = nickName;
  		this.firstName = firstName;
  		//...
  	} 
  }
  ```
- 还需要一个服务集，用于保存一组服务，并用其来创建一个容器
  
  ```
  // 服务集
  export class ServiceCollection {
  
  private _entries = new Map<ServiceIdentifier<any>, any>();
  
  constructor(...entries: [ServiceIdentifier<any>, any][]) {
  for (let [id, service] of entries) {
  	this.set(id, service);
  }
  }
  
  set<T>(id: ServiceIdentifier<T>, instanceOrDescriptor: T | SyncDescriptor<T>): T | SyncDescriptor<T> {
  const result = this._entries.get(id);
  this._entries.set(id, instanceOrDescriptor);
  return result;
  }
  
  forEach(callback: (id: ServiceIdentifier<any>, instanceOrDescriptor: any) => any): void {
  this._entries.forEach((value, key) => callback(key, value));
  }
  
  has(id: ServiceIdentifier<any>): boolean {
  return this._entries.has(id);
  }
  
  get<T>(id: ServiceIdentifier<T>): T | SyncDescriptor<T> {
  return this._entries.get(id);
  }
  }
  ```
- 前文说到对象由容器自动实例化，实际上在 VSCode 中一些服务没有其他依赖（例如日志服务），仅被其他服务所依赖，所以可以手动实例化并注册到容器中。而这个例子中 AuthServiceImpl 还依赖 IRequestService，需要用 SyncDescriptor 封装一下保存在服务集中
  
  ```
  const services = new ServiceCollection(); // 创建一个服务集
  const logService = new LogService(); // 直接实例化一个服务
  
  services.set(ILogService, logService);
  services.set(IAuthService, new SyncDescriptor(AuthServiceImpl)); // 第一个参数即服务的装饰器
  ```
- SyncDescriptor 是一个用于包装需要被容器实例化容器的描述符对象，它保存了对象的构造器和静态参数（需要被直接传递给构造函数）
  
  ```
  export class SyncDescriptor<T> {
  
  readonly ctor: any;
  readonly staticArguments: any[];
  readonly supportsDelayedInstantiation: boolean;
  
  constructor(ctor: new (...args: any[]) => T, staticArguments: any[] = [], supportsDelayedInstantiation: boolean = false) {
  this.ctor = ctor; // 服务的构造器
  this.staticArguments = staticArguments; // 静态参数
  this.supportsDelayedInstantiation = supportsDelayedInstantiation; // 是否支持延迟实例化
  }
  }
  ```
- 到这里我们可以创建容器并把服务注册到容器中了，VSCode 中容器是 InstantiationService
  
  ```
  const instantiationService = new InstantiationService(services, true);
  ```
- InstantiationService 是依赖注入的核心，当服务被注册到容器后，我们需要先手动实例化程序入口，在 VSCode 中即是 CodeApplication，容器（instantiationService）保存着这些对象的依赖关系，所以 CodeApplication 也需要借助容器来实例化。
  
  ```
  // 这里第二和第三个参数是 CodeApplication 构造器的静态参数，需要手动传递进去
  instantiationService.createInstance(CodeApplication, mainIpcServer, instanceEnvironment).startup();
  ```
- 同时也可以手动获取服务实例，需要调用 instantiationService.invokeFunction 方法，传入一个回调函数，其参数是一个访问器，当通过访问器获取指定服务时，容器会自动去分析它所依赖的服务并自动实例化后返回。
  
  ```
  instantiationService.invokeFunction(accessor => {
  const logService = accessor.get(ILogService);
  const authService = accessor.get(IAuthService);
  });
  ```
- instantiationService 包含一个成员方法 createChild ，可以创建一个子容器，为了更好地划分依赖关系，子容器可以访问父容器中的服务实例，反之父容器则无法访问子容器的实例，当子容器中不存在所需要的服务实例时会调用 instantiationService._parent 获取父容器的引用并逐层往上查找依赖。
- 以上是 VSCode 中实现依赖注入的基本用法，相比传统 Spring 等框架来说简单了不少，没有那么多种注入方式，不需要将依赖关系写到单独某个文件中，同时也提供了手动获取依赖及实例化的机制。
- **总体来说，VSCode除了可以运用这种方式来实现Service的自动注入以外，还可以通过这种方式来自由地、灵活地加载在不同环境下的Service服务。**
### 5.1.4.  实现原理
- 一开始调用 createDecorator 函数定义了一个服务的装饰器，用于在构造函数中声明依赖关系以方便注入依赖。createDecorator 的主要作用是返回一个装饰器
- ```
  export function createDecorator<T>(serviceId: string): { (...args: any[]): void; type: T; } {
  
    // 已经保存过的服务会直接返回其装饰器
  	if (_util.serviceIds.has(serviceId)) {
  		return _util.serviceIds.get(serviceId)!;
  	}
  
    // 声明装饰器
  	const id = <any>function (target: Function, key: string, index: number): any {
  		if (arguments.length !== 3) {
  			throw new Error('@IServiceName-decorator can only be used to decorate a parameter');
  		}
      // 将服务作为依赖保存在为目标类的属性中
  		storeServiceDependency(id, target, index, false);
  	};
  
  	id.toString = () => serviceId;
  
  	_util.serviceIds.set(serviceId, id);
  	return id;
  }
  ```
- 同时调用 storeServiceDependency 函数将传入的服务 ID (唯一的字符串)及索引保存在所装饰类的一个成员 **$di$dependencies** 数组中
  
  ```
  function storeServiceDependency(id: Function, target: Function, index: number, optional: boolean): void {
  if (target[_util.DI_TARGET] === target) {
  target[_util.DI_DEPENDENCIES].push({ id, index, optional });
  } else {
  target[_util.DI_DEPENDENCIES] = [{ id, index, optional }];
  target[_util.DI_TARGET] = target;
  }
  }
  ```
- 其中 _util.DI_DEPENDENCIES 和 _util.DI_TARGET 分别是两个 magic string
  
  ```
  export const DI_TARGET = '$di$target';
  export const DI_DEPENDENCIES = '$di$dependencies';
  ```
- 对于第一个例子中 MyClass，其构造函数中的两个装饰器在编译时会被自动执行，并将依赖的服务记录到 $di$dependencies
  
  ```
  MyClass['$di$dependencies'] = [
  { id: 'AuthService', index: 0, optional: false },
  { id: 'StorageService', index: 1, optional: false }
  ];
  
  MyClass['$di$target'] = MyClass;
  ```
- 对于被装饰器装饰过的入参，会直接通过IoC容器被注入到对应的类中去。
### 4.5 资料总结
- [https://zhuanlan.zhihu.com/p/60228431](https://zhuanlan.zhihu.com/p/60228431)

## 5. AMD机制
### 5.1 AMD和CMD的异同点
- AMD规范采用异步方式加载模块，模块的加载不影响它后面语句的运行。所有依赖这个模块的语句，都定义在一个回调函数中，等到加载完成之后，这个回调函数才会运行。这里介绍用require.js实现AMD规范的模块化：用require.config()指定引用路径等，用definde()定义模块，用require()加载模块。
- 首先我们需要引入require.js文件和一个入口文件main.js。main.js中配置require.config()并规定项目中用到的基础模块。
  
  ```
  /** 网页中引入require.js及main.js **/
  <script src="js/require.js" data-main="js/main"></script>
  
  /** main.js 入口文件/主模块 **/
  // 首先用config()指定各模块路径和引用名
  require.config({
  baseUrl: "js/lib",
  paths: {
    "jquery": "jquery.min",  //实际路径为js/lib/jquery.min.js
    "underscore": "underscore.min",
  }
  });
  // 执行基本操作
  require(["jquery","underscore"],function($,_){
  // some code here
  });
  ```
- 引用模块的时候，我们将模块名放在[]中作为reqiure()的第一参数；如果我们定义的模块本身也依赖其他模块,那就需要将它们放在[]中作为define()的第一参数。
- ```
  // 定义math.js模块
  define(function () {
      var basicNum = 0;
      var add = function (x, y) {
          return x + y;
      };
      return {
          add: add,
          basicNum :basicNum
      };
  });
  
  // 定义一个依赖underscore.js的模块
  define(['underscore'],function(_){
    var classify = function(list){
      _.countBy(list,function(num){
        return num > 30 ? 'old' : 'young';
      })
    };
    return {
      classify :classify
    };
  })
  
  // 引用模块，将模块放在[]内
  require(['jquery', 'math'],function($, math){
    var sum = math.add(10,20);
    $("#sum").html(sum);
  });
  ```
- CMD是另一种js模块化方案，它与AMD很类似，不同点在于：AMD推崇依赖前置、提前执行，CMD推崇依赖就近、延迟执行。此规范其实是在sea.js推广过程中产生的。
  
  ```
  /** AMD写法 **/
  define(["a", "b", "c", "d", "e", "f"], function(a, b, c, d, e, f) { 
     // 等于在最前面声明并初始化了要用到的所有模块
    a.doSomething();
    if (false) {
        // 即便没用到某个模块 b，但 b 还是提前执行了
        b.doSomething()
    } 
  });
  
  /** CMD写法 **/
  define(function(require, exports, module) {
    var a = require('./a'); //在需要时申明
    a.doSomething();
    if (false) {
        var b = require('./b');
        b.doSomething();
    }
  });
  
  /** sea.js **/
  // 定义模块 math.js
  define(function(require, exports, module) {
    var $ = require('jquery.js');
    var add = function(a,b){
        return a+b;
    }
    exports.add = add;
  });
  
  // 加载模块
  seajs.use(['math.js'], function(math){
    var sum = math.add(1+2);
  });
  ```
### 5.2.2.  vscode-loader
- 在 vscode 的加载过程中，有这样一行代码值得注意，它位于 main.js 文件中，而这是 Electron App 运行的入口文件：
  
  ```
  require('./bootstrap-amd').load('vs/code/electron-main/main', () => {
    // ...
  });
  ```
- vs/code/election-main/main 是 vscode 应用的主入口，这句代码的意思是加载主入口文件并执行。bootstrap-amd 文件暴露的 load 方法则又调用了 vs/loader 文件暴露的 loader 方法：
  
  ```
  const loader = require('./vs/loader')
  
  exports.load = function (entrypoint, onLoad, onError) {
    // ...
    loader([entrypoint], onLoad, onError);
  };
  ```
- loader.js中，被默认执行的是以下的代码：
  
  ```
  export function init(): void {
        if (typeof global.require !== 'undefined' || typeof require !== 'undefined') {
            // 将原本 node.js 的 require 函数保存在这个局部变量中
            const _nodeRequire = (global.require || require);
            if (typeof _nodeRequire === 'function' && typeof _nodeRequire.resolve === 'function') {
                // 然后在 RequireFunc 上挂在原来的 require 函数
                const nodeRequire = ensureRecordedNodeRequire(moduleManager.getRecorder(), _nodeRequire);
                global.nodeRequire = nodeRequire;
                (<any>RequireFunc).nodeRequire = nodeRequire;
                (<any>RequireFunc).__$__nodeRequire = nodeRequire;
            }
        }
  
        // 在 node.js 环境中（非 Electron 渲染进程环境）
        if (env.isNode && !env.isElectronRenderer) {
            module.exports = RequireFunc; // vscode-loader.js 文件导出 RequireFunc
            require = <any>RequireFunc; // patch 全局 require 函数
        } else {
            if (!env.isElectronRenderer) {
                global.define = DefineFunc; // patch 全局 define 函数
            }
            global.require = RequireFunc; // patch 全局 require 函数
        }
    }
  
    if (typeof global.define !== 'function' || !global.define.amd) {
        moduleManager = new ModuleManager(env, createScriptLoader(env), DefineFunc, RequireFunc, Utilities.getHighPerformanceTimestamp());
  
        // The global variable require can configure the loader
        if (typeof global.require !== 'undefined' && typeof global.require !== 'function') {
            RequireFunc.config(global.require);
        }
  
        // This define is for the local closure defined in node in the case that the loader is concatenated
        define = function () {
            return DefineFunc.apply(null, arguments);
        };
        define.amd = DefineFunc.amd;
  
        if (typeof doNotInitLoader === 'undefined') {
            init();
        }
    }
  ```
	- 创建了一个 ScriptLoader，即脚本加载器，脚本加载器因代码运行环境而异，有 NodeScriptLoaderWorkScriptLoader 和 BrowserScriptLoader 三种，负责加载 js 文件
	- 定义了 DefineFunc 和 RequireFunc，即模块化系统中的 define 函数和 require 函数，分别用于定义和加载一个模块
	- 创建了一个 ModuleManager，即模块管理器，它用于按照正确的顺序来解析 js 文件并执行
	- 覆盖了全局作用域中的 define 以及 require 变量（node 原生 require 变量的值被保存在 _nodeRequire 变量中）
- **总体来说，vscode-loader使用了IIFE，实现了对不同环境下的js代码的模块依赖加载。**
### 5.2.3.  资料总结
- [https://zhuanlan.zhihu.com/p/367639259](https://zhuanlan.zhihu.com/p/367639259) （vscode-loader）
- vscode-loader源代码仓库：[https://github.com/microsoft/vscode-loader](https://github.com/microsoft/vscode-loader)

## 相关文档

- [VSCode 架构与启动](vscode-architecture.md) — 总体定位、产品形态、启动流程、进程架构、源码目录与共享/渲染进程解析
- [VSCode 前置知识](vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode 进程间通信与远程开发](vscode-ipc-and-remote.md) — IPC 通信抽象、MessagePortMain、ChannelClient/Server 源码与 Remote SSH 建链
- [VSCode 插件机制与 LSP/DAP](vscode-extensions-and-protocols.md) — 插件加载、Extension Host 启动、虚拟 vscode 模块与 LSP/DAP 协议解析
- [VSCode 构建、插件开发与 Open VSX](vscode-build-and-extension-dev.md) — 三端源码编译打包、插件开发实践（WebView/Hover/CodeLens）与 Open VSX 部署
- [VSCode 调试配置](vscode-debugging-configuration.md) — launch.json 与多语言调试配置
