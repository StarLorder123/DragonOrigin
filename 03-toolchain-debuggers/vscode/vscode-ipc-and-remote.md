# VSCode IPC and Remote Architecture

## 1. 通信机制
- Electron框架是一个典型的多进程多线程的框架，免不了需要去设计进程间的通信。
- 接下来介绍一下VSCode中的一些关于通信方面的概念
- 通信机制会有如下内容需要设计：
	- 协议设计-Protocol
	- 通信频道-Channel
	- 连接-Connection
	- 服务端-IPCServer
	- 客户端-IPCClient
### 1.1 通信概念释义
  
| **概念名词** | **概念解释** | **作用** |
| --- | --- | --- |
| **Protocol** | 通信协议 | 通信的基础协议规范 |
| **Channel** | 客户端频道 | 端与端之间进行信息传输的通道，类似于电台频道 |
| **ServerChannel** | 服务端频道 | 端与端之间进行信息传输的通道，类似于电台频道 |
| **ChannelClient** | 频道的客户端 | 客户端频道的管理 |
| **ChannelServer** | 频道的服务端 | 服务端频道的管理 |
| **Connection** | 连接 | 端与端之间的连接对应关系 |
| **IPCClient** | IPC 客户端 | 负责连接的建立以及 Channel 的注册和获取 |
| **IPCServer** | IPC 服务端 | 负责连接的建立以及 Channel 的注册和获取 |

- 协议（Protocol）
	- 两个端之间进行消息通信的约定，比如我们是通过语言还是手语比划进行通信，需要通过协议进行约定。
	- 在 VS Code 中，约定了最基础的协议范围包括发送和接收消息两个方法：
		- 发送：send
		- 接收：onMessage
- 频道（Channel）
	- 狭义定义上，频道又叫信道，信道是信号在通信系统重传输的通道，是信号从发射端传输到接收端所经过的传输煤质。
	- 在 VS Code 中，频道是一组可供其他端进行调用的服务集合。一个标准的频道有两个功能：
		- 点播：call
		- 收听：listen
	- 在频道中，Server是专门处理消息的类，Client是专门发送消息的类。
- 客户端&服务端（Server&Client）
	- 客户端 & 服务端是频道的承载主体。一般客户端是指发起连接的一端，服务端是被连接的一端。
	- 在 VS Code 中，服务端提供一系列服务的频道；渲染进程是客户端，调用服务端频道中的服务或者收听服务端消息。不管是服务端还是客户端，都需要具备发送和接受消息的能力，才能实现正常的通信。
- 连接（Connection）
	- 客户端 & 服务端之间进行通信依赖的连接。
	- 在 VS Code 中一个连接其实是一对客户端与服务端的对应关系。
- 上述接口和类的定义对应文件为：src/vs/base/parts/ipc/common/ipc.ts
### 1.2 实现示例
  
  ![](../../assets/vscode-ipc-and-remote/008_1708998583271-d0834f61-54a8-43c4-9d1d-f72522c04aca.jpeg)
- 请求实现（基于 IMessagePassingProtocol 协议）
  
  ```
  class QueueProtocol implements IMessagePassingProtocol {
  private buffering = true;
  private buffers: VSBuffer[] = [];
  
  private readonly _onMessage = new Emitter<VSBuffer>({
    onDidAddFirstListener: () => {
      for (const buffer of this.buffers) {
        this._onMessage.fire(buffer);
      }
  
      this.buffers = [];
      this.buffering = false;
    },
    onDidRemoveLastListener: () => {
      this.buffering = true;
    }
  });
  
  readonly onMessage = this._onMessage.event;
  other!: QueueProtocol;
  
  send(buffer: VSBuffer): void {
    this.other.receive(buffer);
  }
  
  protected receive(buffer: VSBuffer): void {
    if (this.buffering) {
      this.buffers.push(buffer);
    } else {
      this._onMessage.fire(buffer);
    }
  }
  }
  ```
- 客户端（基于IPCClient）
  
  ```
  class TestIPCClient extends IPCClient<string> {
  private readonly _onDidDisconnect = new Emitter<void>();
  readonly onDidDisconnect = this._onDidDisconnect.event;
  
  constructor(protocol: IMessagePassingProtocol, id: string) {
  super(protocol, id);
  }
  
  override dispose(): void {
  this._onDidDisconnect.fire();
  super.dispose();
  }
  }
  ```
- 服务端（基于IPCServer）
  
  ```
  class TestIPCServer extends IPCServer<string> {
  private readonly onDidClientConnect: Emitter<ClientConnectionEvent>;
  
  constructor() {
  const onDidClientConnect = new Emitter<ClientConnectionEvent>();
  super(onDidClientConnect.event);
  this.onDidClientConnect = onDidClientConnect;
  }
  
  // 创建一个客户端 & 服务端的连接
  createConnection(id: string): IPCClient<string> {
  const [pc, ps] = createProtocolPair();
    const pc = new QueueProtocol();
    const ps = new QueueProtocol();
    pc.other = ps;
    ps.other = pc;
  const client = new TestIPCClient(pc, id);
  
  this.onDidClientConnect.fire({
  	protocol: ps,
  	onDidClientDisconnect: client.onDidDisconnect
  });
  
  return client;
  }
  }
  ```
- 服务端频道及其对应的服务
  
  ```
  // 服务接口
  interface ITestService {
  marco(): Promise<string>;
  onPong: Event<string>;
  }
  
  // 服务
  class TestService implements ITestService {
  private readonly _onPong = new Emitter<string>();
  readonly onPong = this._onPong.event;
  
  marco(): Promise<string> {
  return Promise.resolve('polo');
  }
  
  ping(msg: string): void {
  this._onPong.fire(msg);
  }
  }
  
  // 服务频道
  class TestChannel implements IServerChannel {
  constructor(private service: ITestService) { }
  
  call(_: unknown, command: string, arg: any, cancellationToken: CancellationToken): Promise<any> {
  switch (command) {
  	case 'marco': return this.service.marco();
  	default: return Promise.reject(new Error('not implemented'));
  }
  }
  
  listen(_: unknown, event: string, arg?: any): Event<any> {
  switch (event) {
  	case 'onPong': return this.service.onPong;
  	default: throw new Error('not implemented');
  }
  }
  }
  ```
- 客户端频道服务
  
  ```
  class TestChannelClient implements ITestService {
  get onPong(): Event<string> {
  return this.channel.listen('onPong');
  }
  
  constructor(private channel: IChannel) { }
  
  marco(): Promise<string> {
  return this.channel.call('marco');
  }
  }
  ```
- 实现一对多IPC通信
  
  ```
  // 创建服务
  const service = new TestService();
  // 创建服务端
  const server = new TestIPCServer();
  // 创建服务端频道
  const channel = new TestChannel(service);
  // 服务端注册服务
  server.registerChannel('channel', channel);
  
  // 创建客户端-1
  const client1 = server.createConnection('client1');
  // 创建客户端-1对应的频道服务
  const ipcService1 = new TestChannelClient(client1.getChannel('channel'));
  // 创建客户端-2
  const client2 = server.createConnection('client2');
  // 创建客户端-2对应的频道服务
  const ipcService2 = new TestChannelClient(client2.getChannel('channel'));
  ```
- 客户端监听服务端
  
  ```
  ipcService1.onPong(() => console.log('Receive ping message on service1'));
  ipcService2.onPong(() => console.log('Receive ping message on service2'));
  ```
- 服务端通知：
  
  ```
  service.ping('hello world');
  ```
### 1.3 资料总结
- [https://developer.aliyun.com/article/1191616](https://developer.aliyun.com/article/1191616)

## 2. VSCode进程间通信构建过程详解
### 2.1 基于MessagePortMain（通信桥）的通信实现
- 根据[Electron的文档](https://www.electronjs.org/zh/docs/latest/api/message-port-main)，我们可以知道，在Electron框架中实现进程间通信有两种方式，第一种是常见的IPCMain和IPCRender，这是主进程和渲染进程或者是工具进程（UtilityProcess）的通信通道，特点是通信所有权不可转让。第二种就是MessagePortMain，也就是通信桥。其最大的特点就是通信所有权可以转让，实现更加灵活。
- 看如下的源码：
  
  ```
  connect(payload?: unknown): Electron.MessagePortMain {
  const { port1: outPort, port2: utilityProcessPort } = new MessageChannelMain();
  this.postMessage(payload, [utilityProcessPort]);
  
  return outPort;
  }
  ```
	- 这段代码是在主进程中运行的。主要的功能就是创建一个和子进程联通的通信桥，然后将主进程端的通信所有权移交给其他进程。
- 第一种通信实现，是基于Electron IPC的，而第二种则是基于Node IPC了。这也是 [VSCode 架构与启动](vscode-architecture.md) 2.4 节中为什么渲染进程和共享进程以及渲染进程和Extension Host等之间的通信是Node IPC。这是因为主进程不仅创建了对应的子进程，而且通过这种通信桥的通信实现，将对应的沟通通道转接了其他的进程。
### 2.2 Caller-Service机制
  
  ![](../../assets/vscode-ipc-and-remote/014_1709349158444-2597db9a-32ce-4e0b-a3a6-eeaa5aee1061.png)
- VSCode的很多概念都被包装成了Service，因此这一小节讲一下Caller-Service机制，即服务调用的最基本的机制。
- 部分Service实际上是基于IServerChannel进行了包裹，本质上就是一个对Caller（请求方）的进行响应的Service。结合 1.1 节的描述，可以做出如下的结论：
	- Protocol是基于不同场景下实现的真实通信信道，比如：基于Electron的ipcMain和ipcRender构建的信道，或者基于Electron的MessagePortMain构建的信道，这些都是框架赋予的基本信道，是真实存在的，而其他的概念都是基于逻辑衍生出来的逻辑处理。
	- IChannel是一个请求发送的请求者，Client就是实际发送请求的人。Client除了替IChannel发送请求之外，在具体的是线上，Client还会保存一个接收到响应之后的handler，用于处理收到对应的响应消息。
	- IServerChannel是一个与IChannel相对应的请求处理者，IChannelServer是根据传过来的消息，将请求发送给对应ServerChannel处理的请求路由。
	- Service和Caller就是分别基于IServerChannel和IChannel构建出来的具体的服务逻辑。
	- Caller-Service机制就是一个请求-响应-处理响应的单向消息传递机制。
### 2.3 ChannelClient-ChannelServer源码解析
- 首先看ChannelClient的源码：
  
  ```
  export class ChannelClient implements IChannelClient, IDisposable {
  
  private isDisposed: boolean = false;
  private state: State = State.Uninitialized;
  private activeRequests = new Set<IDisposable>();
  private handlers = new Map<number, IHandler>();
  private lastRequestId: number = 0;
  private protocolListener: IDisposable | null;
  private logger: IIPCLogger | null;
  
  private readonly _onDidInitialize = new Emitter<void>();
  readonly onDidInitialize = this._onDidInitialize.event;
  
  constructor(private protocol: IMessagePassingProtocol, logger: IIPCLogger | null = null) {
  this.protocolListener = this.protocol.onMessage(msg => this.onBuffer(msg));
  this.logger = logger;
  }
  
  getChannel<T extends IChannel>(channelName: string): T {
  const that = this;
  
  return {
  	call(command: string, arg?: any, cancellationToken?: CancellationToken) {
  		if (that.isDisposed) {
  			return Promise.reject(new CancellationError());
  		}
  		return that.requestPromise(channelName, command, arg, cancellationToken);
  	},
  	listen(event: string, arg: any) {
  		if (that.isDisposed) {
  			return Event.None;
  		}
  		return that.requestEvent(channelName, event, arg);
  	}
  } as T;
  }
  
  private requestPromise(channelName: string, name: string, arg?: any, cancellationToken = CancellationToken.None): Promise<any> {
  const id = this.lastRequestId++;
  const type = RequestType.Promise;
  const request: IRawRequest = { id, type, channelName, name, arg };
  
  if (cancellationToken.isCancellationRequested) {
  	return Promise.reject(new CancellationError());
  }
  
  let disposable: IDisposable;
  
  const result = new Promise((c, e) => {
  	if (cancellationToken.isCancellationRequested) {
  		return e(new CancellationError());
  	}
  
  	const doRequest = () => {
  		const handler: IHandler = response => {
  			switch (response.type) {
  				case ResponseType.PromiseSuccess:
  					this.handlers.delete(id);
  					c(response.data);
  					break;
  
  				case ResponseType.PromiseError: {
  					this.handlers.delete(id);
  					const error = new Error(response.data.message);
  					(<any>error).stack = Array.isArray(response.data.stack) ? response.data.stack.join('\n') : response.data.stack;
  					error.name = response.data.name;
  					e(error);
  					break;
  				}
  				case ResponseType.PromiseErrorObj:
  					this.handlers.delete(id);
  					e(response.data);
  					break;
  			}
  		};
  
  		this.handlers.set(id, handler);
  		this.sendRequest(request);
  	};
  
  	let uninitializedPromise: CancelablePromise<void> | null = null;
  	if (this.state === State.Idle) {
  		doRequest();
  	} else {
  		uninitializedPromise = createCancelablePromise(_ => this.whenInitialized());
  		uninitializedPromise.then(() => {
  			uninitializedPromise = null;
  			doRequest();
  		});
  	}
  
  	const cancel = () => {
  		if (uninitializedPromise) {
  			uninitializedPromise.cancel();
  			uninitializedPromise = null;
  		} else {
  			this.sendRequest({ id, type: RequestType.PromiseCancel });
  		}
  
  		e(new CancellationError());
  	};
  
  	const cancellationTokenListener = cancellationToken.onCancellationRequested(cancel);
  	disposable = combinedDisposable(toDisposable(cancel), cancellationTokenListener);
  	this.activeRequests.add(disposable);
  });
  
  return result.finally(() => {
  	disposable.dispose();
  	this.activeRequests.delete(disposable);
  });
  }
  
  private requestEvent(channelName: string, name: string, arg?: any): Event<any> {
  const id = this.lastRequestId++;
  const type = RequestType.EventListen;
  const request: IRawRequest = { id, type, channelName, name, arg };
  
  let uninitializedPromise: CancelablePromise<void> | null = null;
  
  const emitter = new Emitter<any>({
  	onWillAddFirstListener: () => {
  		uninitializedPromise = createCancelablePromise(_ => this.whenInitialized());
  		uninitializedPromise.then(() => {
  			uninitializedPromise = null;
  			this.activeRequests.add(emitter);
  			this.sendRequest(request);
  		});
  	},
  	onDidRemoveLastListener: () => {
  		if (uninitializedPromise) {
  			uninitializedPromise.cancel();
  			uninitializedPromise = null;
  		} else {
  			this.activeRequests.delete(emitter);
  			this.sendRequest({ id, type: RequestType.EventDispose });
  		}
  	}
  });
  
  const handler: IHandler = (res: IRawResponse) => emitter.fire((res as IRawEventFireResponse).data);
  this.handlers.set(id, handler);
  
  return emitter.event;
  }
  
  private sendRequest(request: IRawRequest): void {
  switch (request.type) {
  	case RequestType.Promise:
  	case RequestType.EventListen: {
  		const msgLength = this.send([request.type, request.id, request.channelName, request.name], request.arg);
  		this.logger?.logOutgoing(msgLength, request.id, RequestInitiator.LocalSide, `${requestTypeToStr(request.type)}: ${request.channelName}.${request.name}`, request.arg);
  		return;
  	}
  
  	case RequestType.PromiseCancel:
  	case RequestType.EventDispose: {
  		const msgLength = this.send([request.type, request.id]);
  		this.logger?.logOutgoing(msgLength, request.id, RequestInitiator.LocalSide, requestTypeToStr(request.type));
  		return;
  	}
  }
  }
  
  private send(header: any, body: any = undefined): number {
  const writer = new BufferWriter();
  serialize(writer, header);
  serialize(writer, body);
  return this.sendBuffer(writer.buffer);
  }
  
  private sendBuffer(message: VSBuffer): number {
  try {
  	this.protocol.send(message);
  	return message.byteLength;
  } catch (err) {
  	// noop
  	return 0;
  }
  }
  
  private onBuffer(message: VSBuffer): void {
  const reader = new BufferReader(message);
  const header = deserialize(reader);
  const body = deserialize(reader);
  const type: ResponseType = header[0];
  
  switch (type) {
  	case ResponseType.Initialize:
  		this.logger?.logIncoming(message.byteLength, 0, RequestInitiator.LocalSide, responseTypeToStr(type));
  		return this.onResponse({ type: header[0] });
  
  	case ResponseType.PromiseSuccess:
  	case ResponseType.PromiseError:
  	case ResponseType.EventFire:
  	case ResponseType.PromiseErrorObj:
  		this.logger?.logIncoming(message.byteLength, header[1], RequestInitiator.LocalSide, responseTypeToStr(type), body);
  		return this.onResponse({ type: header[0], id: header[1], data: body });
  }
  }
  
  private onResponse(response: IRawResponse): void {
  if (response.type === ResponseType.Initialize) {
  	this.state = State.Idle;
  	this._onDidInitialize.fire();
  	return;
  }
  
  const handler = this.handlers.get(response.id);
  
  handler?.(response);
  }
  
  @memoize
  get onDidInitializePromise(): Promise<void> {
  return Event.toPromise(this.onDidInitialize);
  }
  
  private whenInitialized(): Promise<void> {
  if (this.state === State.Idle) {
  	return Promise.resolve();
  } else {
  	return this.onDidInitializePromise;
  }
  }
  
  dispose(): void {
  this.isDisposed = true;
  if (this.protocolListener) {
  	this.protocolListener.dispose();
  	this.protocolListener = null;
  }
  dispose(this.activeRequests.values());
  this.activeRequests.clear();
  }
  }
  ```
	- 上述是一个比较通用的ChannelClient的实现。可以看到ChannelClient实现了IChannelClient接口，也就是实现了getChannel这个方法。可以看出来，getChannel是一个闭包的方法，是将ChannelClient内的方法暴露给外界使用，并且内存中只有一个Client对象，并且ChannelClient可以根据传入的不同IChannel，调用不同的请求方式。
	- 在构造函数中，也可以看到，这个Client对信道进行了onMessage的监听。
	- 在这个实现中，有一个handlers的Map对象。这个对象用于在发送请求时，存储一个响应返回后的Handler，用于处理响应。
- 其次看ChannelServer的源码：
  
  ```
  export class ChannelServer<TContext = string> implements IChannelServer<TContext>, IDisposable {
  
  private channels = new Map<string, IServerChannel<TContext>>();
  private activeRequests = new Map<number, IDisposable>();
  private protocolListener: IDisposable | null;
  
  // Requests might come in for channels which are not yet registered.
  // They will timeout after `timeoutDelay`.
  private pendingRequests = new Map<string, PendingRequest[]>();
  
  constructor(private protocol: IMessagePassingProtocol, private ctx: TContext, private logger: IIPCLogger | null = null, private timeoutDelay: number = 1000) {
  this.protocolListener = this.protocol.onMessage(msg => this.onRawMessage(msg));
  this.sendResponse({ type: ResponseType.Initialize });
  }
  
  registerChannel(channelName: string, channel: IServerChannel<TContext>): void {
  this.channels.set(channelName, channel);
  
  // https://github.com/microsoft/vscode/issues/72531
  setTimeout(() => this.flushPendingRequests(channelName), 0);
  }
  
  private sendResponse(response: IRawResponse): void {
  switch (response.type) {
  	case ResponseType.Initialize: {
  		const msgLength = this.send([response.type]);
  		this.logger?.logOutgoing(msgLength, 0, RequestInitiator.OtherSide, responseTypeToStr(response.type));
  		return;
  	}
  
  	case ResponseType.PromiseSuccess:
  	case ResponseType.PromiseError:
  	case ResponseType.EventFire:
  	case ResponseType.PromiseErrorObj: {
  		const msgLength = this.send([response.type, response.id], response.data);
  		this.logger?.logOutgoing(msgLength, response.id, RequestInitiator.OtherSide, responseTypeToStr(response.type), response.data);
  		return;
  	}
  }
  }
  
  private send(header: any, body: any = undefined): number {
  const writer = new BufferWriter();
  serialize(writer, header);
  serialize(writer, body);
  return this.sendBuffer(writer.buffer);
  }
  
  private sendBuffer(message: VSBuffer): number {
  try {
  	this.protocol.send(message);
  	return message.byteLength;
  } catch (err) {
  	// noop
  	return 0;
  }
  }
  
  private onRawMessage(message: VSBuffer): void {
  const reader = new BufferReader(message);
  const header = deserialize(reader);
  const body = deserialize(reader);
  const type = header[0] as RequestType;
  
  switch (type) {
  	case RequestType.Promise:
  		this.logger?.logIncoming(message.byteLength, header[1], RequestInitiator.OtherSide, `${requestTypeToStr(type)}: ${header[2]}.${header[3]}`, body);
  		return this.onPromise({ type, id: header[1], channelName: header[2], name: header[3], arg: body });
  	case RequestType.EventListen:
  		this.logger?.logIncoming(message.byteLength, header[1], RequestInitiator.OtherSide, `${requestTypeToStr(type)}: ${header[2]}.${header[3]}`, body);
  		return this.onEventListen({ type, id: header[1], channelName: header[2], name: header[3], arg: body });
  	case RequestType.PromiseCancel:
  		this.logger?.logIncoming(message.byteLength, header[1], RequestInitiator.OtherSide, `${requestTypeToStr(type)}`);
  		return this.disposeActiveRequest({ type, id: header[1] });
  	case RequestType.EventDispose:
  		this.logger?.logIncoming(message.byteLength, header[1], RequestInitiator.OtherSide, `${requestTypeToStr(type)}`);
  		return this.disposeActiveRequest({ type, id: header[1] });
  }
  }
  
  private onPromise(request: IRawPromiseRequest): void {
  const channel = this.channels.get(request.channelName);
  
  if (!channel) {
  	this.collectPendingRequest(request);
  	return;
  }
  
  const cancellationTokenSource = new CancellationTokenSource();
  let promise: Promise<any>;
  
  try {
  	promise = channel.call(this.ctx, request.name, request.arg, cancellationTokenSource.token);
  } catch (err) {
  	promise = Promise.reject(err);
  }
  
  const id = request.id;
  
  promise.then(data => {
  	this.sendResponse(<IRawResponse>{ id, data, type: ResponseType.PromiseSuccess });
  }, err => {
  	if (err instanceof Error) {
  		this.sendResponse(<IRawResponse>{
  			id, data: {
  				message: err.message,
  				name: err.name,
  				stack: err.stack ? (err.stack.split ? err.stack.split('\n') : err.stack) : undefined
  			}, type: ResponseType.PromiseError
  		});
  	} else {
  		this.sendResponse(<IRawResponse>{ id, data: err, type: ResponseType.PromiseErrorObj });
  	}
  }).finally(() => {
  	disposable.dispose();
  	this.activeRequests.delete(request.id);
  });
  
  const disposable = toDisposable(() => cancellationTokenSource.cancel());
  this.activeRequests.set(request.id, disposable);
  }
  
  private onEventListen(request: IRawEventListenRequest): void {
  const channel = this.channels.get(request.channelName);
  
  if (!channel) {
  	this.collectPendingRequest(request);
  	return;
  }
  
  const id = request.id;
  const event = channel.listen(this.ctx, request.name, request.arg);
  const disposable = event(data => this.sendResponse(<IRawResponse>{ id, data, type: ResponseType.EventFire }));
  
  this.activeRequests.set(request.id, disposable);
  }
  
  private disposeActiveRequest(request: IRawRequest): void {
  const disposable = this.activeRequests.get(request.id);
  
  if (disposable) {
  	disposable.dispose();
  	this.activeRequests.delete(request.id);
  }
  }
  
  private collectPendingRequest(request: IRawPromiseRequest | IRawEventListenRequest): void {
  let pendingRequests = this.pendingRequests.get(request.channelName);
  
  if (!pendingRequests) {
  	pendingRequests = [];
  	this.pendingRequests.set(request.channelName, pendingRequests);
  }
  
  const timer = setTimeout(() => {
  	console.error(`Unknown channel: ${request.channelName}`);
  
  	if (request.type === RequestType.Promise) {
  		this.sendResponse(<IRawResponse>{
  			id: request.id,
  			data: { name: 'Unknown channel', message: `Channel name '${request.channelName}' timed out after ${this.timeoutDelay}ms`, stack: undefined },
  			type: ResponseType.PromiseError
  		});
  	}
  }, this.timeoutDelay);
  
  pendingRequests.push({ request, timeoutTimer: timer });
  }
  
  private flushPendingRequests(channelName: string): void {
  const requests = this.pendingRequests.get(channelName);
  
  if (requests) {
  	for (const request of requests) {
  		clearTimeout(request.timeoutTimer);
  
  		switch (request.request.type) {
  			case RequestType.Promise: this.onPromise(request.request); break;
  			case RequestType.EventListen: this.onEventListen(request.request); break;
  		}
  	}
  
  	this.pendingRequests.delete(channelName);
  }
  }
  
  public dispose(): void {
  if (this.protocolListener) {
  	this.protocolListener.dispose();
  	this.protocolListener = null;
  }
  dispose(this.activeRequests.values());
  this.activeRequests.clear();
  }
  }
  ```
	- 上述也是一个比较通用的ChannelServer的实现。可以看到了ChannelServer实现了IChannelServer接口，也就是实现了registerChannel这个方法。这个方法比较简单，也就是向ChannelServer内的channels Map注册对应的ServerChannel，也就是处理频道。对过来的消息，也会根据不同的标识进行处理。
	- 在构造函数中，也可以看到和Client一样的行为，那就是对信道进行onMessage的监听。
	- 除此之外，还需要向Client发送一个初始化信息。
### 2.4 一对一通信和一对多通信
- 在上述描述的基础上，我们可以看到了一个比较完整的单向通信方式，也就是Caller-Service机制。那么如何实现一对一的双向通信呢？
- 很简单，让一个对象同时具有ChannelServer和ChannelClient就可以了。
- 这时候就会有一个新的概念，那就是IPCClient（IPC Client）。这里和网上有一些资料描述的不一样，那就是一对IPC Client就可以具有一对一的通信，而不是非要一个Client对应一个Server。后者的说法很容易造成误解。
  
  ![](../../assets/vscode-ipc-and-remote/015_1709351503663-b4a1979e-7dd3-414c-b301-32b9c3924b07.png)
- IPC Client的源码也很简单，就是包裹了一个ChannelServer和一个ChannelClient。
  
  ```
  export class IPCClient<TContext = string> implements IChannelClient, IChannelServer<TContext>, IDisposable {
  
  private channelClient: ChannelClient;
  private channelServer: ChannelServer<TContext>;
  
  constructor(protocol: IMessagePassingProtocol, ctx: TContext, ipcLogger: IIPCLogger | null = null) {
  const writer = new BufferWriter();
  serialize(writer, ctx);
  protocol.send(writer.buffer);
  
  this.channelClient = new ChannelClient(protocol, ipcLogger);
  this.channelServer = new ChannelServer(protocol, ctx, ipcLogger);
  }
  
  getChannel<T extends IChannel>(channelName: string): T {
  return this.channelClient.getChannel(channelName) as T;
  }
  
  registerChannel(channelName: string, channel: IServerChannel<TContext>): void {
  this.channelServer.registerChannel(channelName, channel);
  }
  
  dispose(): void {
  this.channelClient.dispose();
  this.channelServer.dispose();
  }
  }
  ```
- 那么此时问题又来了，在Electron框架下，主进程只有一个，而且VSCode还构建了全局唯一的一个共享进程，这就需要一个一对多的通信。这里就需要引入两个概念，一个Connection，另外一个IPCServer（IPC Server）。主进程和共享进程可能会同时服务多个渲染进程，此时就需要一个对象在主进程端，对不同的渲染进程连接的IPC Client进行管理。
- Connection本质上就是一个IPCClient和一个唯一标识ctx组成的，可以看成是一个IPCClient。而IPCServer就是对多个Connection进行管理和通信的对象。
- 先看一下Connection的源码：
- ```
  export class IPCServer<TContext = string> implements IChannelServer<TContext>, IRoutingChannelClient<TContext>, IConnectionHub<TContext>, IDisposable {
  
  	private channels = new Map<string, IServerChannel<TContext>>();
  	private _connections = new Set<Connection<TContext>>();
  
  	private readonly _onDidAddConnection = new Emitter<Connection<TContext>>();
  	readonly onDidAddConnection: Event<Connection<TContext>> = this._onDidAddConnection.event;
  
  	private readonly _onDidRemoveConnection = new Emitter<Connection<TContext>>();
  	readonly onDidRemoveConnection: Event<Connection<TContext>> = this._onDidRemoveConnection.event;
  
  	private readonly disposables = new DisposableStore();
  
  	get connections(): Connection<TContext>[] {
  		const result: Connection<TContext>[] = [];
  		this._connections.forEach(ctx => result.push(ctx));
  		return result;
  	}
  
  	constructor(onDidClientConnect: Event<ClientConnectionEvent>) {
  		// 当客户端连接时触发。在连接发生时，会执行提供的回调函数。
  		this.disposables.add(onDidClientConnect(({ protocol, onDidClientDisconnect }) => {
  			const onFirstMessage = Event.once(protocol.onMessage);
  
  			this.disposables.add(onFirstMessage(msg => {
  				const reader = new BufferReader(msg);
  				const ctx = deserialize(reader) as TContext;
  
  				const channelServer = new ChannelServer(protocol, ctx);
  				const channelClient = new ChannelClient(protocol);
  
  				this.channels.forEach((channel, name) => channelServer.registerChannel(name, channel));
  
  				const connection: Connection<TContext> = { channelServer, channelClient, ctx };
  				this._connections.add(connection);
  				this._onDidAddConnection.fire(connection);
  
  				this.disposables.add(onDidClientDisconnect(() => {
  					channelServer.dispose();
  					channelClient.dispose();
  					this._connections.delete(connection);
  					this._onDidRemoveConnection.fire(connection);
  				}));
  			}));
  		}));
  	}
  
  	/**
  	 * Get a channel from a remote client. When passed a router,
  	 * one can specify which client it wants to call and listen to/from.
  	 * Otherwise, when calling without a router, a random client will
  	 * be selected and when listening without a router, every client
  	 * will be listened to.
  	 */
  	getChannel<T extends IChannel>(channelName: string, router: IClientRouter<TContext>): T;
  	getChannel<T extends IChannel>(channelName: string, clientFilter: (client: Client<TContext>) => boolean): T;
  	getChannel<T extends IChannel>(channelName: string, routerOrClientFilter: IClientRouter<TContext> | ((client: Client<TContext>) => boolean)): T {
  		const that = this;
  
  		return {
  			call(command: string, arg?: any, cancellationToken?: CancellationToken): Promise<T> {
  				let connectionPromise: Promise<Client<TContext>>;
  
  				if (isFunction(routerOrClientFilter)) {
  					// when no router is provided, we go random client picking
  					const connection = getRandomElement(that.connections.filter(routerOrClientFilter));
  
  					connectionPromise = connection
  						// if we found a client, let's call on it
  						? Promise.resolve(connection)
  						// else, let's wait for a client to come along
  						: Event.toPromise(Event.filter(that.onDidAddConnection, routerOrClientFilter));
  				} else {
  					connectionPromise = routerOrClientFilter.routeCall(that, command, arg);
  				}
  
  				const channelPromise = connectionPromise
  					.then(connection => (connection as Connection<TContext>).channelClient.getChannel(channelName));
  
  				return getDelayedChannel(channelPromise)
  					.call(command, arg, cancellationToken);
  			},
  			listen(event: string, arg: any): Event<T> {
  				if (isFunction(routerOrClientFilter)) {
  					return that.getMulticastEvent(channelName, routerOrClientFilter, event, arg);
  				}
  
  				const channelPromise = routerOrClientFilter.routeEvent(that, event, arg)
  					.then(connection => (connection as Connection<TContext>).channelClient.getChannel(channelName));
  
  				return getDelayedChannel(channelPromise)
  					.listen(event, arg);
  			}
  		} as T;
  	}
  
  	private getMulticastEvent<T extends IChannel>(channelName: string, clientFilter: (client: Client<TContext>) => boolean, eventName: string, arg: any): Event<T> {
  		const that = this;
  		let disposables: DisposableStore | undefined;
  
  		// Create an emitter which hooks up to all clients
  		// as soon as first listener is added. It also
  		// disconnects from all clients as soon as the last listener
  		// is removed.
  		const emitter = new Emitter<T>({
  			onWillAddFirstListener: () => {
  				disposables = new DisposableStore();
  
  				// The event multiplexer is useful since the active
  				// client list is dynamic. We need to hook up and disconnection
  				// to/from clients as they come and go.
  				const eventMultiplexer = new EventMultiplexer<T>();
  				const map = new Map<Connection<TContext>, IDisposable>();
  
  				const onDidAddConnection = (connection: Connection<TContext>) => {
  					const channel = connection.channelClient.getChannel(channelName);
  					const event = channel.listen<T>(eventName, arg);
  					const disposable = eventMultiplexer.add(event);
  
  					map.set(connection, disposable);
  				};
  
  				const onDidRemoveConnection = (connection: Connection<TContext>) => {
  					const disposable = map.get(connection);
  
  					if (!disposable) {
  						return;
  					}
  
  					disposable.dispose();
  					map.delete(connection);
  				};
  
  				that.connections.filter(clientFilter).forEach(onDidAddConnection);
  				Event.filter(that.onDidAddConnection, clientFilter)(onDidAddConnection, undefined, disposables);
  				that.onDidRemoveConnection(onDidRemoveConnection, undefined, disposables);
  				eventMultiplexer.event(emitter.fire, emitter, disposables);
  
  				disposables.add(eventMultiplexer);
  			},
  			onDidRemoveLastListener: () => {
  				disposables?.dispose();
  				disposables = undefined;
  			}
  		});
  
  		return emitter.event;
  	}
  
  	registerChannel(channelName: string, channel: IServerChannel<TContext>): void {
  		this.channels.set(channelName, channel);
  
  		for (const connection of this._connections) {
  			connection.channelServer.registerChannel(channelName, channel);
  		}
  	}
  
  	dispose(): void {
  		this.disposables.dispose();
  
  		for (const connection of this._connections) {
  			connection.channelClient.dispose();
  			connection.channelServer.dispose();
  		}
  
  		this._connections.clear();
  		this.channels.clear();
  		this._onDidAddConnection.dispose();
  		this._onDidRemoveConnection.dispose();
  	}
  }
  ```
	- 可以看到源码中IPCServer不仅对Connection进行了管理，还有单个IPC Client的功能，具体原因是因为主进程还需要跟共享进程进行通信，所以这里也有一部分点对点的通信，因此IPC Server不仅有管理IPCClient的功能，还有单个IPCClient的具体功能。
### 5.5.5.  VSCode进程通信构建流程
- 主进程启动，构建一个IPCServer，
- 主进程-共享进程
	- 主进程 fork 共享进程，两者构建基于Electron IPC的通信，主进程侧通过闭包的形式将连接共享进程的方式暴露。
	- 共享进程创建一个IPC Server，用于管理渲染进程Client
- 主进程 - 渲染进程
	- 主进程 fork 渲染进程，两者构建Electron IPC通信，同时构建渲染进程侧的IPCClient。主进程的IPCServer将其纳入管理。
	- 渲染进程生成RequestChannel和ResponseChannel，向主进程请求连接共享进程。
	- 主进程在收到请求之后，通过上述提及的通信桥通信机制，构建渲染进程和共享进程的通信。
	- 共享进程将上述构建的通信通道纳入到Client管理中。
	- 渲染进程生成ResponseChannel，向主进程请求创建不同的工具进程。
	- 主进程在收到请求之后，通过上述提及的通信桥通信机制，fork新的子进程，并将通信通道所有权移交给渲染进程。
- 综上所属：IPCServer只存在于主进程和共享进程中，渲染进程中没有IPCServer，其与不同工具进程间的通信都是一对一式的，并且包装成了不同的Service提供服务。
### 5.5.6.  资料总结
- [https://zhuanlan.zhihu.com/p/360106947](https://zhuanlan.zhihu.com/p/360106947)

## 3. Remote SSH解析
### 3.1 Remote SSH远程建链流程
- 1. 通过SSH远程到服务器上下载Code-Server
	- 根据host、port、username、password或者可信的public-key通过ssh远程到服务器下载code-server
	- 解压、启动
- ```
  # Server installation script
  
  TMP_DIR="\${XDG_RUNTIME_DIR:-"/tmp"}"
  
  DISTRO_VERSION="${version}"
  DISTRO_COMMIT="${commit}"
  DISTRO_QUALITY="${quality}"
  DISTRO_VSCODIUM_RELEASE="${release ?? ''}"
  
  SERVER_APP_NAME="${serverApplicationName}"
  SERVER_INITIAL_EXTENSIONS="${extensions}"
  SERVER_LISTEN_FLAG="${useSocketPath ? `--socket-path="$TMP_DIR/vscode-server-sock-${crypto.randomUUID()}"` : '--port=0'}"
  SERVER_DATA_DIR="$HOME/${serverDataFolderName}"
  SERVER_DIR="$SERVER_DATA_DIR/bin/$DISTRO_COMMIT"
  SERVER_SCRIPT="$SERVER_DIR/bin/$SERVER_APP_NAME"
  SERVER_LOGFILE="$SERVER_DATA_DIR/.$DISTRO_COMMIT.log"
  SERVER_PIDFILE="$SERVER_DATA_DIR/.$DISTRO_COMMIT.pid"
  SERVER_TOKENFILE="$SERVER_DATA_DIR/.$DISTRO_COMMIT.token"
  SERVER_ARCH=
  SERVER_CONNECTION_TOKEN=
  SERVER_DOWNLOAD_URL=
  
  LISTENING_ON=
  OS_RELEASE_ID=
  ARCH=
  PLATFORM=
  
  # Mimic output from logs of remote-ssh extension
  print_install_results_and_exit() {
      echo "${id}: start"
      echo "exitCode==$1=="
      echo "listeningOn==$LISTENING_ON=="
      echo "connectionToken==$SERVER_CONNECTION_TOKEN=="
      echo "logFile==$SERVER_LOGFILE=="
      echo "osReleaseId==$OS_RELEASE_ID=="
      echo "arch==$ARCH=="
      echo "platform==$PLATFORM=="
      echo "tmpDir==$TMP_DIR=="
      ${envVariables.map(envVar => `echo "${envVar}==$${envVar}=="`).join('\n')}
      echo "${id}: end"
      exit 0
  }
  
  # Check if platform is supported
  KERNEL="$(uname -s)"
  case $KERNEL in
      Darwin)
          PLATFORM="darwin"
          ;;
      Linux)
          PLATFORM="linux"
          ;;
      FreeBSD)
          PLATFORM="freebsd"
          ;;
      DragonFly)
          PLATFORM="dragonfly"
          ;;
      *)
          echo "Error platform not supported: $KERNEL"
          print_install_results_and_exit 1
          ;;
  esac
  
  # Check machine architecture
  ARCH="$(uname -m)"
  case $ARCH in
      x86_64 | amd64)
          SERVER_ARCH="x64"
          ;;
      armv7l | armv8l)
          SERVER_ARCH="armhf"
          ;;
      arm64 | aarch64)
          SERVER_ARCH="arm64"
          ;;
      ppc64le)
          SERVER_ARCH="ppc64le"
          ;;
      *)
          echo "Error architecture not supported: $ARCH"
          print_install_results_and_exit 1
          ;;
  esac
  
  # https://www.freedesktop.org/software/systemd/man/os-release.html
  OS_RELEASE_ID="$(grep -i '^ID=' /etc/os-release 2>/dev/null | sed 's/^ID=//gi' | sed 's/"//g')"
  if [[ -z $OS_RELEASE_ID ]]; then
      OS_RELEASE_ID="$(grep -i '^ID=' /usr/lib/os-release 2>/dev/null | sed 's/^ID=//gi' | sed 's/"//g')"
      if [[ -z $OS_RELEASE_ID ]]; then
          OS_RELEASE_ID="unknown"
      fi
  fi
  
  # Create installation folder
  if [[ ! -d $SERVER_DIR ]]; then
      mkdir -p $SERVER_DIR
      if (( $? > 0 )); then
          echo "Error creating server install directory"
          print_install_results_and_exit 1
      fi
  fi
  
  SERVER_DOWNLOAD_URL="$(echo "${serverDownloadUrlTemplate.replace(/\$\{/g, '\\${')}" | sed "s/\\\${quality}/$DISTRO_QUALITY/g" | sed "s/\\\${version}/$DISTRO_VERSION/g" | sed "s/\\\${commit}/$DISTRO_COMMIT/g" | sed "s/\\\${os}/$PLATFORM/g" | sed "s/\\\${arch}/$SERVER_ARCH/g" | sed "s/\\\${release}/$DISTRO_VSCODIUM_RELEASE/g")"
  
  # Check if server script is already installed
  if [[ ! -f $SERVER_SCRIPT ]]; then
      if [[ "$PLATFORM" != "darwin" ]] && [[ "$PLATFORM" != "linux" ]]; then
          echo "Error "$PLATFORM" needs manual installation of remote extension host"
          print_install_results_and_exit 1
      fi
  
      pushd $SERVER_DIR > /dev/null
  
      if [[ ! -z $(which wget) ]]; then
          wget --tries=3 --timeout=10 --continue --no-verbose -O vscode-server.tar.gz $SERVER_DOWNLOAD_URL
      elif [[ ! -z $(which curl) ]]; then
          curl --retry 3 --connect-timeout 10 --location --show-error --silent --output vscode-server.tar.gz $SERVER_DOWNLOAD_URL
      else
          echo "Error no tool to download server binary"
          print_install_results_and_exit 1
      fi
  
      if (( $? > 0 )); then
          echo "Error downloading server from $SERVER_DOWNLOAD_URL"
          print_install_results_and_exit 1
      fi
  
      tar -xf vscode-server.tar.gz --strip-components 1
      if (( $? > 0 )); then
          echo "Error while extracting server contents"
          print_install_results_and_exit 1
      fi
  
      if [[ ! -f $SERVER_SCRIPT ]]; then
          echo "Error server contents are corrupted"
          print_install_results_and_exit 1
      fi
  
      rm -f vscode-server.tar.gz
  
      popd > /dev/null
  else
      echo "Server script already installed in $SERVER_SCRIPT"
  fi
  
  # Try to find if server is already running
  if [[ -f $SERVER_PIDFILE ]]; then
      SERVER_PID="$(cat $SERVER_PIDFILE)"
      SERVER_RUNNING_PROCESS="$(ps -o pid,args -p $SERVER_PID | grep $SERVER_SCRIPT)"
  else
      SERVER_RUNNING_PROCESS="$(ps -o pid,args -A | grep $SERVER_SCRIPT | grep -v grep)"
  fi
  
  if [[ -z $SERVER_RUNNING_PROCESS ]]; then
      if [[ -f $SERVER_LOGFILE ]]; then
          rm $SERVER_LOGFILE
      fi
      if [[ -f $SERVER_TOKENFILE ]]; then
          rm $SERVER_TOKENFILE
      fi
  
      touch $SERVER_TOKENFILE
      chmod 600 $SERVER_TOKENFILE
      SERVER_CONNECTION_TOKEN="${crypto.randomUUID()}"
      echo $SERVER_CONNECTION_TOKEN > $SERVER_TOKENFILE
  
      $SERVER_SCRIPT --start-server --host=127.0.0.1 $SERVER_LISTEN_FLAG $SERVER_INITIAL_EXTENSIONS --connection-token-file $SERVER_TOKENFILE --telemetry-level off --enable-remote-auto-shutdown --accept-server-license-terms &> $SERVER_LOGFILE &
      echo $! > $SERVER_PIDFILE
  else
      echo "Server script is already running $SERVER_SCRIPT"
  fi
  
  if [[ -f $SERVER_TOKENFILE ]]; then
      SERVER_CONNECTION_TOKEN="$(cat $SERVER_TOKENFILE)"
  else
      echo "Error server token file not found $SERVER_TOKENFILE"
      print_install_results_and_exit 1
  fi
  
  if [[ -f $SERVER_LOGFILE ]]; then
      for i in {1..5}; do
          LISTENING_ON="$(cat $SERVER_LOGFILE | grep -E 'Extension host agent listening on .+' | sed 's/Extension host agent listening on //')"
          if [[ -n $LISTENING_ON ]]; then
              break
          fi
          sleep 0.5
      done
  
      if [[ -z $LISTENING_ON ]]; then
          echo "Error server did not start sucessfully"
          print_install_results_and_exit 1
      fi
  else
      echo "Error server log file not found $SERVER_LOGFILE"
      print_install_results_and_exit 1
  fi
  
  # Finish server setup
  print_install_results_and_exit 0
  ```
- 2. 根据上述启动的code-server解析出来在linux服务器上生成的socket设备文件，其实也可以通过端口的方式进行链接。
	- socket设备文件是通过ssh隧道执行命令之后，从返回中提取出来的。
	- 这个设备文件是后续用来链接到本地local的。
- 3. 在本地寻找一个合适的端口，或者也生成一个socket文件，用于本地与远程进行链接的。
- 4. 最后通过ssh技术，实现了local port->socket port->remote port的串联链接，至此为止，基本的链接已经建立完成。
### 5.6.2.  OpenSSH 插件源码
  
  [https://github.com/jeanp413/open-remote-ssh](https://github.com/jeanp413/open-remote-ssh)

## 相关文档

- [VSCode 架构与启动](vscode-architecture.md) — 总体定位、产品形态、启动流程、进程架构、源码目录与共享/渲染进程解析
- [VSCode 前置知识](vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode 核心机制](vscode-core-mechanisms.md) — Disposable、Event/Emitter、同步屏障、IoC/DI 与 AMD 模块加载
- [VSCode 插件机制与 LSP/DAP](vscode-extensions-and-protocols.md) — 插件加载、Extension Host 启动、虚拟 vscode 模块与 LSP/DAP 协议解析
- [VSCode 构建、插件开发与 Open VSX](vscode-build-and-extension-dev.md) — 三端源码编译打包、插件开发实践（WebView/Hover/CodeLens）与 Open VSX 部署
- [VSCode 调试配置](vscode-debugging-configuration.md) — launch.json 与多语言调试配置
