# VSCode Extensions, LSP and DAP

## 1. Extension机制（扩展插件机制）
### 1.1 插件的加载
- **插件宿主进程的加载**
- 在src\vs\workbench\services\extensions\electron-sandbox\nativeExtensionService.ts文件中fork渲染进程，实例化ExtensionHostManager
  
  ```
  class NativeExtensionService extends AbstractExtensionService implements IExtensionService {
  constructor() {
    ...
  lifecycleService.when(LifecyclePhase.Ready).then(() => {
  	// reschedule to ensure this runs after restoring viewlets, panels, and editors
  	runWhenIdle(() => {
  		this._initialize();
  	}, 50 /*max delay*/);
  });
  }
  ...
  }
  // src\vs\workbench\services\extensions\common\abstractExtensionService.ts
  ......
  protected async _initialize(): Promise<void> {
  perf.mark('code/willLoadExtensions');
  this._startExtensionHostsIfNecessary(true, []);
  
  const lock = await this._registry.acquireLock('_initialize');
  try {
  	const resolvedExtensions = await this._resolveExtensions();
  
  	this._processExtensions(lock, resolvedExtensions);
  
  	// Start extension hosts which are not automatically started
  	const snapshot = this._registry.getSnapshot();
  	for (const extHostManager of this._extensionHostManagers) {
  		if (extHostManager.startup !== ExtensionHostStartup.EagerAutoStart) {
  			const extensions = this._runningLocations.filterByExtensionHostManager(snapshot.extensions, extHostManager);
  			extHostManager.start(snapshot.versionId, snapshot.extensions, extensions.map(extension => extension.identifier));
  		}
  	}
  } finally {
  	lock.dispose();
  }
  
  this._releaseBarrier();
  perf.mark('code/didLoadExtensions');
  await this._handleExtensionTests();
  }
  ......
  private _startExtensionHostsIfNecessary(isInitialStart: boolean, initialActivationEvents: string[]): void {
  const locations: ExtensionRunningLocation[] = [];
  for (let affinity = 0; affinity <= this._runningLocations.maxLocalProcessAffinity; affinity++) {
  	locations.push(new LocalProcessRunningLocation(affinity));
  }
  for (let affinity = 0; affinity <= this._runningLocations.maxLocalWebWorkerAffinity; affinity++) {
  	locations.push(new LocalWebWorkerRunningLocation(affinity));
  }
  locations.push(new RemoteRunningLocation());
  for (const location of locations) {
  	if (this._getExtensionHostManagerByRunningLocation(location)) {
  		// already running
  		continue;
  	}
  	const extHostManager = this._createExtensionHostManager(location, isInitialStart, initialActivationEvents);
  	if (extHostManager) {
  		this._extensionHostManagers.push(extHostManager);
  	}
  }
  }
  ......
  ```
- 在src/vs/workbench/services/extensions/common/extensionHostManager.ts文件中开始加载ExtensionHostProcess
- 在src/vs/workbench/services/extensions/electron-browser/localProcessExtensionHost.ts中开始加载插件。
- **创建插件进程**
- src\vs\platform\extensions\common\extensionHostStarter.ts插件进程的接口定义
- src\vs\platform\extensions\electron-main\extensionHostStarter.ts插件进程的接口实现
- src\vs\platform\utilityProcess\electron-main\utilityProcess.ts插件进程流程的具体实现（在override start(configuration: IWindowUtilityProcessConfiguration): boolean函数方法里）
- **激活插件**
- src\vs\platform\extensionManagement\node\extensionsScannerService.ts  插件扫描入口
- src\vs\platform\extensionManagement\common\extensionsScannerService.ts插件扫描逻辑的实现文件
	- AbstractExtensionsScannerService类下定义了一系列关于扫描插件的类，主要包含了vscode自带在源码里的插件、product.json文件中builtInExtensions字段里的插件和系统用户.vscode里的插件。
	- 激活插件的入口在src\vs\workbench\services\extensions\electron-sandbox\nativeExtensionService.ts文件下的745行
- src\vs\workbench\api\common\extHostExtensionService.ts拿到插件数据之后，加载触发active接口
	- private async _activateExtension是触发的入口函数
	- _doActivateExtension是真正操作激活插件的函数方法
	- _getEntryPoint读取插件中的package.json中main字段的入口函数
	- AbstractExtHostExtensionService._callActivate插件入口加载完毕之后，触发active函数
### 1.2 插件宿主进程启动
- 所谓插件主进程其实都是运行在插件宿主进程内的一个函数方法而已。因此可以说插件主进程都是运行在同一个进程中的。插件宿主进程又是一个工具进程，也可以认为是一个运行在nodejs中的进程。
	- 众所周知，Electron框架中分为三种进程，一种是主进程，可以使用Electron中的api；一种是render进程，也就是渲染进程，可以使用一部分Electron中的api，加载了页面内容之后，就转为了v8引擎的环境；最后一种也就是跟render进程同一个级别的进程，也就是工具进程，是一种可以近似于视为运行在nodejs环境下的进程。
- 插件宿主进程在主进程的起始位置在src\vs\workbench\workbench.desktop.main.ts位置中的 第88行位置。这是一个import文件的命令，因此进入到这个文件 src\vs\workbench\services\extensions\electron-sandbox\nativeExtensionService.ts之后，看到最后一行：
  
  ```
  registerSingleton(IExtensionService, NativeExtensionService, InstantiationType.Eager);
  ```
- 这也就表示了，全局会注册并初始化唯一的一个NativeExtensionService。并且会在需要引用到这个类的时候会去初始化这个类。
- 而真正在主进程中启动宿主插件进程的位置，在 **src\vs\platform\extensions\electron-main\extensionHostStarter.ts **位置中的100-117行内容中：
  
  ```
  async start(id: string, opts: IExtensionHostProcessOptions): Promise<{ pid: number | undefined }> {
  if (this._shutdown) {
  	throw canceled();
  }
  const extHost = this._getExtHost(id);
  extHost.start({
  	...opts,
  	type: 'extensionHost',
  	entryPoint: 'vs/workbench/api/node/extensionHostProcess',
  	args: ['--skipWorkspaceStorageLock'],
  	execArgv: opts.execArgv,
  	allowLoadingUnsignedLibraries: true,
  	forceAllocationsToV8Sandbox: true,
  	correlationId: id
  });
  const pid = await Event.toPromise(extHost.onSpawn);
  return { pid };
  }
  ```
- 这里面就确定了启动宿主插件进程的时候，需要传入的参数等等一系列的内容。也看到了启动插件宿主进程的起始位置：vs/workbench/api/node/extensionHostProcess
- 来到这个文件中，我们可以看到这个文件真正运行的、最关键的一个方法和内容：
  
  ```
  async function startExtensionHostProcess(): Promise<void> {
  
  // Print a console message when rejection isn't handled within N seconds. For details:
  // see https://nodejs.org/api/process.html#process_event_unhandledrejection
  // and https://nodejs.org/api/process.html#process_event_rejectionhandled
  const unhandledPromises: Promise<any>[] = [];
  process.on('unhandledRejection', (reason: any, promise: Promise<any>) => {
  unhandledPromises.push(promise);
  setTimeout(() => {
  	const idx = unhandledPromises.indexOf(promise);
  	if (idx >= 0) {
  		promise.catch(e => {
  			unhandledPromises.splice(idx, 1);
  			if (!isCancellationError(e)) {
  				console.warn(`rejected promise not handled within 1 second: ${e}`);
  				if (e && e.stack) {
  					console.warn(`stack trace: ${e.stack}`);
  				}
  				if (reason) {
  					onUnexpectedError(reason);
  				}
  			}
  		});
  	}
  }, 1000);
  });
  
  process.on('rejectionHandled', (promise: Promise<any>) => {
  const idx = unhandledPromises.indexOf(promise);
  if (idx >= 0) {
  	unhandledPromises.splice(idx, 1);
  }
  });
  
  // Print a console message when an exception isn't handled.
  process.on('uncaughtException', function (err: Error) {
  if (!isSigPipeError(err)) {
  	onUnexpectedError(err);
  }
  });
  
  performance.mark(`code/extHost/willConnectToRenderer`);
  const protocol = await createExtHostProtocol();
  performance.mark(`code/extHost/didConnectToRenderer`);
  const renderer = await connectToRenderer(protocol);
  performance.mark(`code/extHost/didWaitForInitData`);
  const { initData } = renderer;
  // setup things
  patchProcess(!!initData.environment.extensionTestsLocationURI); // to support other test frameworks like Jasmin that use process.exit (https://github.com/microsoft/vscode/issues/37708)
  initData.environment.useHostProxy = args.useHostProxy !== undefined ? args.useHostProxy !== 'false' : undefined;
  initData.environment.skipWorkspaceStorageLock = boolean(args.skipWorkspaceStorageLock, false);
  
  // host abstraction
  const hostUtils = new class NodeHost implements IHostUtils {
  declare readonly _serviceBrand: undefined;
  public readonly pid = process.pid;
  exit(code: number) { nativeExit(code); }
  fsExists(path: string) { return Promises.exists(path); }
  fsRealpath(path: string) { return realpath(path); }
  };
  
  // Attempt to load uri transformer
  let uriTransformer: IURITransformer | null = null;
  if (initData.remote.authority && args.transformURIs) {
  uriTransformer = createURITransformer(initData.remote.authority);
  }
  
  const extensionHostMain = new ExtensionHostMain(
  renderer.protocol,
  initData,
  hostUtils,
  uriTransformer
  );
  
  // rewrite onTerminate-function to be a proper shutdown
  onTerminate = (reason: string) => extensionHostMain.terminate(reason);
  }
  
  startExtensionHostProcess().catch((err) => console.log(err));
  ```
- 其实启动宿主进程的核心，在文件的395-400行（上述代码的68-72）。之前的代码都是在做准备工作，比如监听本进程的一些事件，构建通信等等。
- 然后我们关注一下这个 **ExtensionHostMain** 类的构造函数：
  
  ```
  constructor(
  protocol: IMessagePassingProtocol,
  initData: IExtensionHostInitData,
  hostUtils: IHostUtils,
  uriTransformer: IURITransformer | null,
  messagePorts?: ReadonlyMap<string, MessagePort>
  ) {
  this._hostUtils = hostUtils;
  this._rpcProtocol = new RPCProtocol(protocol, null, uriTransformer);
  
  // ensure URIs are transformed and revived
  initData = ExtensionHostMain._transform(initData, this._rpcProtocol);
  
  // bootstrap services
  const services = new ServiceCollection(...getSingletonServiceDescriptors());
  services.set(IExtHostInitDataService, { _serviceBrand: undefined, ...initData, messagePorts });
  services.set(IExtHostRpcService, new ExtHostRpcService(this._rpcProtocol));
  services.set(IURITransformerService, new URITransformerService(uriTransformer));
  services.set(IHostUtils, hostUtils);
  
  const instaService: IInstantiationService = new InstantiationService(services, true);
  
  instaService.invokeFunction(ErrorHandler.installEarlyHandler);
  
  // ugly self - inject
  this._logService = instaService.invokeFunction(accessor => accessor.get(ILogService));
  
  performance.mark(`code/extHost/didCreateServices`);
  if (this._hostUtils.pid) {
  	this._logService.info(`Extension host with pid ${this._hostUtils.pid} started`);
  } else {
  	this._logService.info(`Extension host started`);
  }
  this._logService.trace('initData', initData);
  
  // ugly self - inject
  // must call initialize *after* creating the extension service
  // because `initialize` itself creates instances that depend on it
  this._extensionService = instaService.invokeFunction(accessor => accessor.get(IExtHostExtensionService));
  this._extensionService.initialize();
  
  // install error handler that is extension-aware
  instaService.invokeFunction(ErrorHandler.installFullHandler);
  }
  ```
- 最关键的初始化，就在 this._extensionService.initialize() 这一句中。看一下这个方法的具体实现：
  
  ```
  public async initialize(): Promise<void> {
  try {
  
  	await this._beforeAlmostReadyToRunExtensions();
  	this._almostReadyToRunExtensions.open();
  
  	await this._extHostWorkspace.waitForInitializeCall();
  	performance.mark('code/extHost/ready');
  	this._readyToStartExtensionHost.open();
  
  	if (this._initData.autoStart) {
  		this._startExtensionHost();
  	}
  } catch (err) {
  	errors.onUnexpectedError(err);
  }
  }
  ```
	- 这个实现还不好找。跳转之后，首先是一个接口实现。再次跳转就失效了。但是具体的实现就在那个文件内，可以使用文件内搜索。
- 根据这段代码的命名方式，我们可以看出来，宿主进程的启动在 this._startExtensionHost() 中。
  
  ```
  private _startExtensionHost(): Promise<void> {
  if (this._started) {
  	throw new Error(`Extension host is already started!`);
  }
  this._started = true;
  
  return this._readyToStartExtensionHost.wait()
  	.then(() => this._readyToRunExtensions.open())
  	.then(() => {
  		// wait for all activation events that came in during workbench startup, but at maximum 1s
  		return Promise.race([this._activator.waitForActivatingExtensions(), timeout(1000)]);
  	})
  	.then(() => this._handleEagerExtensions())
  	.then(() => {
  		this._eagerExtensionsActivated.open();
  		this._logService.info(`Eager extensions activated`);
  	});
  }
  ```
- 插件宿主进程其实到这个阶段已经初始化的差不多了，也就是准备的差不多了。那么插件宿主进程最最重要的任务是什么？那就是**加载插件**！在这个阶段，其实就是需要加载各种各样需要加载的插件。
- 这里面比较重要的一个方法就是：this._handleEagerExtensions()。这是最早一批插件加载的入口。
  
  ```
  private _handleEagerExtensions(): Promise<void> {
  const starActivation = this._activateByEvent('*', true).then(undefined, (err) => {
  	this._logService.error(err);
  });
  
  this._register(this._extHostWorkspace.onDidChangeWorkspace((e) => this._handleWorkspaceContainsEagerExtensions(e.added)));
  const folders = this._extHostWorkspace.workspace ? this._extHostWorkspace.workspace.folders : [];
  const workspaceContainsActivation = this._handleWorkspaceContainsEagerExtensions(folders);
  const remoteResolverActivation = this._handleRemoteResolverEagerExtensions();
  const eagerExtensionsActivation = Promise.all([remoteResolverActivation, starActivation, workspaceContainsActivation]).then(() => { });
  
  Promise.race([eagerExtensionsActivation, timeout(10000)]).then(() => {
  	this._activateAllStartupFinished();
  });
  
  return eagerExtensionsActivation;
  }
  ```
- 这里面我们可以关注到 this._activateByEvent('*', true) 这样一句。这句话就预示着，这里面就是加载各种各样event为*的插件。而_activateByEvent就是加载各种各样插件的具体操作方法！
- 我们顺藤摸瓜，一路找到位于src\vs\workbench\api\common\extHostExtensionActivator.ts文件中的activateByEvent方法：
  
  ```
  public async activateByEvent(activationEvent: string, startup: boolean): Promise<void> {
  if (this._alreadyActivatedEvents[activationEvent]) {
  	return;
  }
  
  const activateExtensions = this._registry.getExtensionDescriptionsForActivationEvent(activationEvent);
  await this._activateExtensions(activateExtensions.map(e => ({
  	id: e.identifier,
  	reason: { startup, extensionId: e.identifier, activationEvent }
  })));
  
  this._alreadyActivatedEvents[activationEvent] = true;
  }
  ```
- 那么我们也可以看到具体的插件激活的方法 this._activateExtensions 。再次继续下去。
  
  ```
  private async _activateExtensions(extensions: ActivationIdAndReason[]): Promise<void> {
  const operations = extensions
  	.filter((p) => !this.isActivated(p.id))
  	.map(ext => this._handleActivationRequest(ext));
  await Promise.all(operations.map(op => op.wait()));
  }
  ```
- 我们需要继续追踪_handleActivationRequest。找到这个方法之后，可以看到里面就比较长了。
  
  ```
  private _handleActivationRequest(currentActivation: ActivationIdAndReason): ActivationOperation {
  if (this._operations.has(currentActivation.id)) {
  	return this._operations.get(currentActivation.id)!;
  }
  
  if (this._isHostExtension(currentActivation.id)) {
  	return this._createAndSaveOperation(currentActivation, null, [], null);
  }
  
  const currentExtension = this._registry.getExtensionDescription(currentActivation.id);
  if (!currentExtension) {
  	// Error condition 0: unknown extension
  	const error = new Error(`Cannot activate unknown extension '${currentActivation.id.value}'`);
  	const result = this._createAndSaveOperation(currentActivation, null, [], new FailedExtension(error));
  	this._host.onExtensionActivationError(
  		currentActivation.id,
  		error,
  		new MissingExtensionDependency(currentActivation.id.value)
  	);
  	return result;
  }
  
  const deps: ActivationOperation[] = [];
  const depIds = (typeof currentExtension.extensionDependencies === 'undefined' ? [] : currentExtension.extensionDependencies);
  for (const depId of depIds) {
  
  	if (this._isResolvedExtension(depId)) {
  		// This dependency is already resolved
  		continue;
  	}
  
  	const dep = this._operations.get(depId);
  	if (dep) {
  		deps.push(dep);
  		continue;
  	}
  
  	if (this._isHostExtension(depId)) {
  		// must first wait for the dependency to activate
  		deps.push(this._handleActivationRequest({
  			id: this._globalRegistry.getExtensionDescription(depId)!.identifier,
  			reason: currentActivation.reason
  		}));
  		continue;
  	}
  
  	const depDesc = this._registry.getExtensionDescription(depId);
  	if (depDesc) {
  		if (!depDesc.main && !depDesc.browser) {
  			// this dependency does not need to activate because it is descriptive only
  			continue;
  		}
  
  		// must first wait for the dependency to activate
  		deps.push(this._handleActivationRequest({
  			id: depDesc.identifier,
  			reason: currentActivation.reason
  		}));
  		continue;
  	}
  
  	// Error condition 1: unknown dependency
  	const currentExtensionFriendlyName = currentExtension.displayName || currentExtension.identifier.value;
  	const error = new Error(`Cannot activate the '${currentExtensionFriendlyName}' extension because it depends on unknown extension '${depId}'`);
  	const result = this._createAndSaveOperation(currentActivation, currentExtension.displayName, [], new FailedExtension(error));
  	this._host.onExtensionActivationError(
  		currentExtension.identifier,
  		error,
  		new MissingExtensionDependency(depId)
  	);
  	return result;
  }
  
  return this._createAndSaveOperation(currentActivation, currentExtension.displayName, deps, null);
  }
  ```
- 其实这么长的代码中，我们不能一下就看到真正启动插件的下一个入口在哪里。但是我们可以从返回上来看，那就是基本锁定，_createAndSaveOperation方法。但是这个方法中其实就干了一个事，那就是等待初始化 ActivationOperation 这样一个对象。一开始，我觉得不可思议，怎么可能呢？但是排查到最后，真就是这里。
- 这个对象的构造函数中有一个_initialize方法。方法中只有一个值得细看，那就是_waitForDepsThenActivate方法。
  
  ```
  private async _waitForDepsThenActivate(): Promise<void> {
  if (this._value) {
  	// this operation is already finished
  	return;
  }
  
  while (this._deps.length > 0) {
  	// remove completed deps
  	for (let i = 0; i < this._deps.length; i++) {
  		const dep = this._deps[i];
  
  		if (dep.value && !dep.value.activationFailed) {
  			// the dependency is already activated OK
  			this._deps.splice(i, 1);
  			i--;
  			continue;
  		}
  
  		if (dep.value && dep.value.activationFailed) {
  			// Error condition 2: a dependency has already failed activation
  			const error = new Error(`Cannot activate the '${this.friendlyName}' extension because its dependency '${dep.friendlyName}' failed to activate`);
  			(<any>error).detail = dep.value.activationFailedError;
  			this._value = new FailedExtension(error);
  			this._host.onExtensionActivationError(this._id, error, null);
  			return;
  		}
  	}
  
  	if (this._deps.length > 0) {
  		// wait for one dependency
  		await Promise.race(this._deps.map(dep => dep.wait()));
  	}
  }
  
  await this._activate();
  }
  
  private async _activate(): Promise<void> {
  try {
  	this._value = await this._host.actualActivateExtension(this._id, this._reason);
  } catch (err) {
  
  	const error = new Error();
  	if (err && err.name) {
  		error.name = err.name;
  	}
  	if (err && err.message) {
  		error.message = `Activating extension '${this._id.value}' failed: ${err.message}.`;
  	} else {
  		error.message = `Activating extension '${this._id.value}' failed: ${err}.`;
  	}
  	if (err && err.stack) {
  		error.stack = err.stack;
  	}
  
  	// Treat the extension as being empty
  	this._value = new FailedExtension(error);
  
  	if (this._isDisposed && errors.isCancellationError(err)) {
  		// It is expected for ongoing activations to fail if the extension host is going down
  		// So simply ignore and don't log canceled errors in this case
  		return;
  	}
  
  	this._host.onExtensionActivationError(this._id, error, null);
  	this._logService.error(`Activating extension ${this._id.value} failed due to an error:`);
  	this._logService.error(err);
  }
  }
  ```
- 上述代码中有两个方法，这两个方法就是具体激活的地方。这里就离真正启动插件主进程的地方很近很近了！也就是actualActivateExtension。这个方法定义的地方也很鸡贼，不是特别的寻常。
  
  ```
  this._activator = this._register(new ExtensionsActivator(
  	this._myRegistry,
  	this._globalRegistry,
  	{
  		onExtensionActivationError: (extensionId: ExtensionIdentifier, error: Error, missingExtensionDependency: MissingExtensionDependency | null): void => {
  			this._mainThreadExtensionsProxy.$onExtensionActivationError(extensionId, errors.transformErrorForSerialization(error), missingExtensionDependency);
  		},
  
  		actualActivateExtension: async (extensionId: ExtensionIdentifier, reason: ExtensionActivationReason): Promise<ActivatedExtension> => {
  			if (ExtensionDescriptionRegistry.isHostExtension(extensionId, this._myRegistry, this._globalRegistry)) {
  				await this._mainThreadExtensionsProxy.$activateExtension(extensionId, reason);
  				return new HostExtension();
  			}
  			const extensionDescription = this._myRegistry.getExtensionDescription(extensionId)!;
  			return this._activateExtension(extensionDescription, reason);
  		}
  	},
  	this._logService
  ));
  ```
- 也就是说实在extHostExtensionActivator创建的时候，作为初始化参数传进去的。
- 我们随着this._activateExtension这个线继续。后续我们会找到_doActivateExtension这个方法
  
  ```
  private _doActivateExtension(extensionDescription: IExtensionDescription, reason: ExtensionActivationReason): Promise<ActivatedExtension> {
  const event = getTelemetryActivationEvent(extensionDescription, reason);
  type ActivatePluginClassification = {
  	owner: 'jrieken';
  	comment: 'Data about how/why an extension was activated';
  } & TelemetryActivationEventFragment;
  this._mainThreadTelemetryProxy.$publicLog2<TelemetryActivationEvent, ActivatePluginClassification>('activatePlugin', event);
  const entryPoint = this._getEntryPoint(extensionDescription);
  if (!entryPoint) {
  	// Treat the extension as being empty => NOT AN ERROR CASE
  	return Promise.resolve(new EmptyExtension(ExtensionActivationTimes.NONE));
  }
  
  this._logService.info(`ExtensionService#_doActivateExtension ${extensionDescription.identifier.value}, startup: ${reason.startup}, activationEvent: '${reason.activationEvent}'${extensionDescription.identifier.value !== reason.extensionId.value ? `, root cause: ${reason.extensionId.value}` : ``}`);
  this._logService.flush();
  
  const activationTimesBuilder = new ExtensionActivationTimesBuilder(reason.startup);
  return Promise.all([
  	this._loadCommonJSModule<IExtensionModule>(extensionDescription, joinPath(extensionDescription.extensionLocation, entryPoint), activationTimesBuilder),
  	this._loadExtensionContext(extensionDescription)
  ]).then(values => {
  	performance.mark(`code/extHost/willActivateExtension/${extensionDescription.identifier.value}`);
  	return AbstractExtHostExtensionService._callActivate(this._logService, extensionDescription.identifier, values[0], values[1], activationTimesBuilder);
  }).then((activatedExtension) => {
  	performance.mark(`code/extHost/didActivateExtension/${extensionDescription.identifier.value}`);
  	return activatedExtension;
  });
  }
  ```
- 这里最重要的部分，莫过于最终的Promise.all中的一些内容了。这里面的大致流程就是：
	- 1. 加载JS模块和加载插件所需要的上下文。
	- 2. 激活插件
	- 3. 返回激活插件的信息
- 那么激活插件的具体步骤就在这第2步里面了：
  
  ```
  private static _callActivate(logService: ILogService, extensionId: ExtensionIdentifier, extensionModule: IExtensionModule, context: vscode.ExtensionContext, activationTimesBuilder: ExtensionActivationTimesBuilder): Promise<ActivatedExtension> {
  // Make sure the extension's surface is not undefined
  extensionModule = extensionModule || {
  	activate: undefined,
  	deactivate: undefined
  };
  
  return this._callActivateOptional(logService, extensionId, extensionModule, context, activationTimesBuilder).then((extensionExports) => {
  	return new ActivatedExtension(false, null, activationTimesBuilder.build(), extensionModule, extensionExports, context.subscriptions);
  });
  }
  
  private static _callActivateOptional(logService: ILogService, extensionId: ExtensionIdentifier, extensionModule: IExtensionModule, context: vscode.ExtensionContext, activationTimesBuilder: ExtensionActivationTimesBuilder): Promise<IExtensionAPI> {
  if (typeof extensionModule.activate === 'function') {
  	try {
  		activationTimesBuilder.activateCallStart();
  		logService.trace(`ExtensionService#_callActivateOptional ${extensionId.value}`);
  		const scope = typeof global === 'object' ? global : self; // `global` is nodejs while `self` is for workers
  		const activateResult: Promise<IExtensionAPI> = extensionModule.activate.apply(scope, [context]);
  		activationTimesBuilder.activateCallStop();
  
  		activationTimesBuilder.activateResolveStart();
  		return Promise.resolve(activateResult).then((value) => {
  			activationTimesBuilder.activateResolveStop();
  			return value;
  		});
  	} catch (err) {
  		return Promise.reject(err);
  	}
  } else {
  	// No activate found => the module is the extension's exports
  	return Promise.resolve<IExtensionAPI>(extensionModule);
  }
  }
  ```
- 在这里面就可以看到最最关键的一步了： extensionModule.activate.apply(scope, [context]);
- 这一步就是启动插件的步骤了。这也是为什么插件中，入口文件的起始函数名字必须要activate。这里也解释了为什么vscode模块可以被引入到插件中。因为本质上，插件主进程就是运行在一个由vscode构建上下文的方法。
- 到此为止，其实就可以基本确定和知道，所有插件的主进程都是在一个进程中的。因此，插件的主进程只不过是插件宿主进程中的一个线程罢了。如果线程过多，插件过多，势必会影响到应用的运行。
### 1.3 奇特的vscode模块
- 在编写插件的时候，会经常用到vscode这一个模块。实际上这是一个虚拟模块，是不存在的。
- 通过对require('vscode')的过程进行debug，可以发现问题。
  
  ```
  // ref: src/vs/workbench/api/node/extHost.api.impl.ts
  function defineAPI(factory: IExtensionApiFactory, extensionPaths: TernarySearchTree<IExtensionDescription>): void {
  
  // each extension is meant to get its own api implementation
  const extApiImpl = new Map<string, typeof vscode>();
  let defaultApiImpl: typeof vscode;
  
  const node_module = <any>require.__$__nodeRequire('module');
  const original = node_module._load;
  node_module._load = function load(request, parent, isMain) {
    if (request !== 'vscode') {
      return original.apply(this, arguments);
    }
  
    // get extension id from filename and api for extension
    const ext = extensionPaths.findSubstr(parent.filename);
    if (ext) {
      let apiImpl = extApiImpl.get(ext.id);
      if (!apiImpl) {
        apiImpl = factory(ext);
        extApiImpl.set(ext.id, apiImpl);
      }
      return apiImpl;
    }
  
    // fall back to a default implementation
    if (!defaultApiImpl) {
      defaultApiImpl = factory(nullExtensionDescription);
    }
    return defaultApiImpl;
  };
  }
  ```
- Module._load()方法被劫持了，遇到vscode返回一个apiImpl虚拟模块。注意，每个插件拿到的VSCODE  API都是单独的实例。
- 从上面插件宿主进程的启动流程中也可以一窥究竟。vscode模块实际上就是一个d.ts。就好比是C++中的头文件，只是声明了有哪些方法可以调用，以及这些方法中有什么样的参数。实际实现并不在其中。
### 1.4 有限扩展的插件
- VSCode 中对外的插件是 extension，使用的都是 VSCode 开放的 api 来交互，能使用的能力是被约束和规范化的。而内部内置的插件是 contrib，它通过调用一系列更加底层的 API 来扩展 VSCode 的能力，代码在相应层的 contrib下存放。
- 也就是说，在VSCode内部存在着两部分的扩展机制。这里就可以更加深入的去研究插件和框架的设计边界和协同。

## 2. LSP和DAP
### 2.1 LSP协议
- LSP语言服务协议（Language Server Protocol）定义了一套编辑器或IDE与语言服务器之间的通信协议，用于实现诸如自动补全、代码跳转、查找引用等功能。通过这样的标准化协议，一个语言服务可以服用在多种开发工具之中，同时开发工具也只需要付出较小的代价就能实现多语言支持。
- 为了解决这些问题，微软提供了语言服务器协议(Language Server Protocol)意图为语言插件和编辑器提供社区规范。这样一来，语言服务器就可以用任何一种语言来实现，用协议通讯也避免了插件在主进程中运行的高开销。而且任何LSP兼容的语言插件，都能和LSP兼容的代码编辑器整合起来，LSP是语言插件开发者和第三方编辑器的共赢方案。
- 在 VS Code 中，语言服务器有两部分：
	- 语言客户端：用 JavaScript / TypeScript 编写的普通 VS Code 扩展。此扩展可以访问所有VS Code 命名空间 API。
	- 语言服务器：在单独进程中运行的语言分析工具。
- LSP官网：[https://microsoft.github.io/language-server-protocol/](https://microsoft.github.io/language-server-protocol/)
### 2.2 实现LSP协议
- 官方给了一个LSP协议实现的Demo，[https://github.com/Microsoft/vscode-extension-samples/tree/main/lsp-sample](https://github.com/Microsoft/vscode-extension-samples/tree/main/lsp-sample)
- 可以看到整体文件结构如下：
  
  ```
  .
  ├── client // 语言客户端
  │   ├── src
  │   │   ├── test // 语言客户端到语言服务端的 end-to-end 测试
  │   │   └── extension.ts // 语言客户端入口
  ├── package.json // 扩展清单
  └── server // 语言服务端
    └── src
        └── server.ts // 语言服务端入口
  ```
- 解释语言客户端
- 让我们首先看一下根目录下的package.json，它描述了语言客户端的功能。其中有两个有趣的部分。
  
  ```
  "activationEvents": [
    "onLanguage:plaintext"
  ]
  ```
- 这个部分告诉VSCode 在打开纯文本文件(例如带有扩展名.txt的文件)时立即激活这个extension。
	- configuration：
	  
	  ```
	  "configuration": {
	   "type": "object",
	   "title": "Example configuration",
	   "properties": {
	       "languageServerExample.maxNumberOfProblems": {
	           "scope": "resource",
	           "type": "number",
	           "default": 100,
	           "description": "Controls the maximum number of problems produced by the server."
	       }
	   }
	  }
	  ```
- 这个部分为VSCode 提供配置设置。这些设置将会在语言服务器启动时和每次更改设置时发送到语言服务器。
- 现在来看/client文件夹中语言客户端实际的代码和相应的package.json。/client/package.json中有趣的部分是它在engines字段里添加了一个 vscode 扩展托管API， 以及在 dependencies 字段里引入了vscode-languageclient库：
  
  ```
  "engines": {
    "vscode": "^1.1.18"
  },
  "dependencies": {
    "vscode-languageclient": "^4.1.4"
  }
  ```
- 客户端被实现为普通的VS Code扩展，并且可以访问所有VS Code命名空间API。
- 以下是相应的extension.ts文件的内容，该文件是lsp-sample extension的入口：
  
  ```
  import * as path from 'path';
  import { workspace, ExtensionContext } from 'vscode';
  
  import {
  LanguageClient,
  LanguageClientOptions,
  ServerOptions,
  TransportKind
  } from 'vscode-languageclient';
  
  let client: LanguageClient;
  
  export function activate(context: ExtensionContext) {
  // server是Node.js实现的
  let serverModule = context.asAbsolutePath(
  path.join('server', 'out', 'server.js')
  );
  // server默认的debug选项
  // --inspect=6009: 在Node的Inspector模式下运行服务器，以便VS Code可以附加到服务器上进行调试
  let debugOptions = { execArgv: ['--nolazy', '--inspect=6009'] };
  
  // 如果扩展是在调试模式下启动的，则使用调试服务器选项
  // 否则，将使用运行选项
  let serverOptions: ServerOptions = {
  run: { module: serverModule, transport: TransportKind.ipc },
  debug: {
  	module: serverModule,
  	transport: TransportKind.ipc,
  	options: debugOptions
  }
  };
  
  // 控制语言客户端的选项
  let clientOptions: LanguageClientOptions = {
  // 在服务器上注册纯文本文档
  documentSelector: [{ scheme: 'file', language: 'plaintext' }],
  synchronize: {
      // 通知服务器有关工作区中包含的“ .clientrc”文件的文件更改
  	fileEvents: workspace.createFileSystemWatcher('**/.clientrc')
  }
  };
  
  // 创建语言客户端，然后启动客户端。
  client = new LanguageClient(
  'languageServerExample',
  'Language Server Example',
  serverOptions,
  clientOptions
  );
  
  // 启动客户端。 这也将启动服务器
  client.start();
  }
  
  export function deactivate(): Thenable<void> | undefined {
  if (!client) {
  return undefined;
  }
  return client.stop();
  }
  ```
- 解释语言服务器
- 在这个示例中，服务器用TypeScript实现，并使用Node.js执行。因为VSCode 已经附带了一个Node.js runtime，所以没有必要提供你自己的，除非你有非常具体的要求runtime。
- 语言服务器的源代码在/server。/server/package.json文件中有趣的部分是:
  
  ```
  "dependencies": {
    "vscode-languageserver": "^4.1.3"
  }
  ```
- 这将拉入vscode-languageserver库。
- 以下是使用提供的简单文本文档管理器的服务器实现，该管理器通过始终将文件的全部内容从VS Code发送到服务器来同步文本文档。
  
  ```
  import {
  createConnection,
  TextDocuments,
  Diagnostic,
  DiagnosticSeverity,
  ProposedFeatures,
  InitializeParams,
  DidChangeConfigurationNotification,
  CompletionItem,
  CompletionItemKind,
  TextDocumentPositionParams,
  TextDocumentSyncKind,
  InitializeResult
  } from 'vscode-languageserver';
  
  import {
  TextDocument
  } from 'vscode-languageserver-textdocument';
  
  // 为服务器创建连接。该连接使用Node的IPC作为传输。
  // 还包括所有预览/建议的LSP功能。
  let connection = createConnection(ProposedFeatures.all);
  
  // 创建一个简单的文本文档管理器。 文本文档管理器仅支持完整文档同步
  let documents: TextDocuments<TextDocument> = new TextDocuments(TextDocument);
  
  let hasConfigurationCapability: boolean = false;
  let hasWorkspaceFolderCapability: boolean = false;
  let hasDiagnosticRelatedInformationCapability: boolean = false;
  
  connection.onInitialize((params: InitializeParams) => {
  let capabilities = params.capabilities;
  
  // Does the client support the `workspace/configuration` request?
  // If not, we will fall back using global settings
  hasConfigurationCapability = !!(
    capabilities.workspace && !!capabilities.workspace.configuration
  );
  hasWorkspaceFolderCapability = !!(
    capabilities.workspace && !!capabilities.workspace.workspaceFolders
  );
  hasDiagnosticRelatedInformationCapability = !!(
    capabilities.textDocument &&
    capabilities.textDocument.publishDiagnostics &&
    capabilities.textDocument.publishDiagnostics.relatedInformation
  );
  
  const result: InitializeResult = {
    capabilities: {
      textDocumentSync: TextDocumentSyncKind.Incremental,
      // Tell the client that the server supports code completion
      completionProvider: {
        resolveProvider: true
      }
    }
  };
  if (hasWorkspaceFolderCapability) {
    result.capabilities.workspace = {
      workspaceFolders: {
        supported: true
      }
    };
  }
  return result;
  });
  
  connection.onInitialized(() => {
  if (hasConfigurationCapability) {
    // 注册所有配置更改。
    connection.client.register(DidChangeConfigurationNotification.type, undefined);
  }
  if (hasWorkspaceFolderCapability) {
    connection.workspace.onDidChangeWorkspaceFolders(_event => {
      connection.console.log('Workspace folder change event received.');
    });
  }
  });
  
  interface ExampleSettings {
  maxNumberOfProblems: number;
  }
  
  // 全局设置, 在客户端不支持`workspace/configuration`请求时使用
  const defaultSettings: ExampleSettings = { maxNumberOfProblems: 1000 };
  let globalSettings: ExampleSettings = defaultSettings;
  
  // 缓存所有打开的文档的设置
  let documentSettings: Map<string, Thenable<ExampleSettings>> = new Map();
  
  connection.onDidChangeConfiguration(change => {
  if (hasConfigurationCapability) {
    // Reset all cached document settings
    documentSettings.clear();
  } else {
    globalSettings = <ExampleSettings>(
      (change.settings.languageServerExample || defaultSettings)
    );
  }
  
  // 重新验证所有打开的文本文档
  documents.all().forEach(validateTextDocument);
  });
  
  function getDocumentSettings(resource: string): Thenable<ExampleSettings> {
  if (!hasConfigurationCapability) {
    return Promise.resolve(globalSettings);
  }
  let result = documentSettings.get(resource);
  if (!result) {
  result = connection.workspace.getConfiguration({
  	scopeUri: resource,
  	section: 'languageServerExample'
  });
  documentSettings.set(resource, result);
  }
  return result;
  }
  
  // 仅保留打开文档的设置
  documents.onDidClose(e => {
  documentSettings.delete(e.document.uri);
  });
  
  // 文本文档的内容已更改。 首次打开文本文档或更改其内容时，将发出此事件。
  documents.onDidChangeContent(change => {
  validateTextDocument(change.document);
  });
  
  async function validateTextDocument(textDocument: TextDocument): Promise<void> {
  // 在这个简单的示例中，我们获取每个验证运行的设置。
  let settings = await getDocumentSettings(textDocument.uri);
  
  // 验证器为所有长度大于等于2的大写单词创建诊断
  let text = textDocument.getText();
  let pattern = /\b[A-Z]{2,}\b/g;
  let m: RegExpExecArray | null;
  
  let problems = 0;
  let diagnostics: Diagnostic[] = [];
  while ((m = pattern.exec(text)) && problems < settings.maxNumberOfProblems) {
  problems++;
  let diagnostic: Diagnostic = {
  	severity: DiagnosticSeverity.Warning,
  	range: {
  		start: textDocument.positionAt(m.index),
  		end: textDocument.positionAt(m.index + m[0].length)
  	},
  	message: `${m[0]} is all uppercase.`,
  	source: 'ex'
  };
  if (hasDiagnosticRelatedInformationCapability) {
  	diagnostic.relatedInformation = [
  		{
  			location: {
  				uri: textDocument.uri,
  				range: Object.assign({}, diagnostic.range)
  			},
  			message: 'Spelling matters'
  		},
  		{
  			location: {
  				uri: textDocument.uri,
  				range: Object.assign({}, diagnostic.range)
  			},
  			message: 'Particularly for names'
  		}
  	];
  }
  diagnostics.push(diagnostic);
  }
  
  // 将计算出的诊断信息发送到VSCode。
  connection.sendDiagnostics({ uri: textDocument.uri, diagnostics });
  }
  
  connection.onDidChangeWatchedFiles(_change => {
  // 监视的文件在VSCode中有更改
  connection.console.log('We received an file change event');
  });
  
  // 该处理程序提供完成补全的初始列表。
  connection.onCompletion(
  (_textDocumentPosition: TextDocumentPositionParams): CompletionItem[] => {
  // 参数包含在其中请求代码完成的文本文档的位置。对于示例，我们忽略此信息，并始终提供相同的完成项目。
  return [
  	{
  		label: 'TypeScript',
  		kind: CompletionItemKind.Text,
  		data: 1
  	},
  	{
  		label: 'JavaScript',
  		kind: CompletionItemKind.Text,
  		data: 2
  	}
  ];
  }
  );
  
  // 该处理程序为完成列表中选定的项目解析其他信息。
  connection.onCompletionResolve(
  (item: CompletionItem): CompletionItem => {
  if (item.data === 1) {
  	item.detail = 'TypeScript details';
  	item.documentation = 'TypeScript documentation';
  } else if (item.data === 2) {
  	item.detail = 'JavaScript details';
  	item.documentation = 'JavaScript documentation';
  }
  return item;
  }
  );
  
  //使文本文档管理器在连接上侦听打开，更改和关闭文本文档事件
  documents.listen(connection);
  
  // 监听连接
  connection.listen();
  ```
### 2.3 DAP协议
- 调试适配器协议（DAP）背后的想法是抽象开发工具的调试支持与调试器或运行时通信协议的方式。对于现有的调试器想要去快速去实现这套协议是不现实的，故我们宁愿去实现一个调试的中间层，即一个调试适配器，去使现有的调试器去适应这套调试适配器协议。 调试适配器协议让开发工具实现通用调试器成为可能，同时对应的调试器也可以通过调试适配器与不同的调试器通信。调试适配器可以在多个开发工具中重复使用，这大大减少了在不同工具中支持新调试器的工作量。
  
  ![](../../assets/vscode-extensions-and-protocols/011_1695542520394-56a8510e-50e1-42ce-9d17-f7032b575c1a.png)
- 从图可以看出，从左侧调试UI消息到达对应调试器（Debugger）中间通过Adaptor层统一进行消息的转换，一旦调试相关的消息通讯协议达到一定完成度，工具侧便可无需进行任何修改支持多个调试器中的调试逻辑。
### 2.4 DAP实现解析
- 当我们在vscode中启动调试模式，实则执行了下面的command
  
  ```
  export const DEBUG_START_COMMAND_ID = 'workbench.action.debug.start';
  ```
- 在对应的handler中可以看到，启动调试前先判断当时是否是调试模式，如果否，则通过editorService保存修改过的代码，这里的launch就保存了vscode launch.json的地址。
  
  ```
  const { launch, name, getConfig } = debugService.getConfigurationManager().selectedConfiguration;
  ```
- 获取完debug配置信息后，传参并执行debugService的startDebugging
- Src/vs/workbench/contrib/debug/browser/debugservice.ts
  
  ```
  await this.extensionService.activateByEvent('onDebug');//激活插件
  ....//中间一大段都是解析launch.json的替代变量，以及判断debugger是否添加到this.adapterManager内的debugger数组中
  await this.createSession（...）//这里有两种情况，一种是launch.json中含有compound，一种是不含有compound标签
  //createSession作用解析launch.json,获取debug的类型，执行需要预处理的task
  ```
- 在createSession里我们需要注意的是这里
  
  ```
  const result = await this.doCreateSession(sessionId, launch?.workspace, { resolved: resolvedConfig, unresolved: unresolvedConfig }, options);
  //doCreateSession作用实例化新的session，并完成初始化，注册session的监听器
  ```
- 实例化session后便开始向DA发出初始化的请求了
  
  ```
  await this.launchOrAttachToSession(session);
  ......
  private async launchOrAttachToSession(session: IDebugSession, forceFocus = false): Promise<void> {
  const dbgr = this.adapterManager.getDebugger(session.configuration.type);
  try {
  await session.initialize(dbgr!);
  await session.launchOrAttach(session.configuration);
  const launchJsonExists = !!session.root && !!this.configurationService.getValue<IGlobalConfig>('launch', { resource: session.root.uri });
  await this.telemetry.logDebugSessionStart(dbgr!, launchJsonExists);
  ```
- Src/vs/workbench/contrib/debug/browser/rawDebugSession.ts
  
  ```
  DebugProtocol.InitializeRequestArguments): Promise<DebugProtocol.InitializeResponse | undefined> {
  const response = await this.send('initialize', args, undefined, undefined, false);
                //这里的send就是通过DAP发送请求给DA
  if (response) {
  	this.mergeCapabilities(response.body);
  }
  
  return response;
  }
  ```
- 这里千万要注意Debugsession中的initialize执行完后不是直接执行launch（这里留个小坑后面补），而是先去执行初始化结束后的回调函数
  
  ```
  this.rawListeners.push(this.raw.onDidInitialize(async () => {
  aria.status(localize('debuggingStarted', "Debugging started."));
  const sendConfigurationDone = async () => {
  	if (this.raw && this.raw.capabilities.supportsConfigurationDoneRequest) {
  		try {
  			await this.raw.configurationDone();
  		} catch (e) {
  			// Disconnect the debug session on configuration done error #10596
  			this.notificationService.error(e);
  			if (this.raw) {
  				this.raw.disconnect({});
  			}
  		}
  	}
  
  	return undefined;
  };
  
  // Send all breakpoints
  try {
  	await this.debugService.sendAllBreakpoints(this);
  } finally {
  	await sendConfigurationDone();
  	await this.fetchThreads();
  }
  }));
  ```
- DAP流程（[https://link.zhihu.com/?target=https%3A//microsoft.github.io/debug-adapter-protocol/overview](https://link.zhihu.com/?target=https%3A//microsoft.github.io/debug-adapter-protocol/overview)）
- ![](../../assets/vscode-extensions-and-protocols/012_1709987768337-f1eeae50-e8fd-465d-b59e-18b644587a3e.png)
### 2.5 DAP和DA
- DAP (Debug Adapter Protocol)具体的数据格式参考[这里](https://link.zhihu.com/?target=https%3A//microsoft.github.io/debug-adapter-protocol/specification)
- DA（Debug Adapter）DA需要做些什么来通过DAP与vscode通信呢？
- 首先我们先来看看DA的目录结构
  
  ![](../../assets/vscode-extensions-and-protocols/013_1709989783310-1a2fd24a-1f19-4b7b-a7f8-9863c6a42648.png)
- 这里只说明几个文件的作用
	- debugSession.ts 分发请求、DA支持的功能等，自己可以通过继承该类实现自己的DA
	- message.ts DA 响应数据的数据结构
	- protocol.ts 处理接受的数据，响应请求、event的数据，通过DAP把数据发回给Vscode,
	- runDebugAdapter.ts DA运行的方式
- DA运行方式有两种
	- 一种是通过node.js的.net模块来创建服务器，通过soket来传输参数
	- 另一种进程，通过标准输入输出来传输参数
	  
	  ```
	  if (port > 0) {
	  // start as a server
	  console.error(`waiting for debug protocol on port ${port}`);
	  Net.createServer((socket) => {
	  console.error('>> accepted connection from client');
	  socket.on('end', () => {
	  	console.error('>> client connection closed\n');
	  });
	  const session = new debugSession(false, true);
	  session.setRunAsServer(true);
	  session.start(socket, socket);
	  }).listen(port);
	  } else {
	  
	  // start a session
	  //console.error('waiting for debug protocol on stdin/stdout');
	  const session = new debugSession(false);
	  process.on('SIGTERM', () => {
	  session.shutdown();
	  });
	  session.start(process.stdin, process.stdout);
	  }
	  ```
- 再来看看protocol.ts。start启动DA的session，监听输入输入流
  
  ```
  public start(inStream: NodeJS.ReadableStream, outStream: NodeJS.WritableStream): void {
  this._sequence = 1;
  this._writableStream = outStream;
  this._rawData = Buffer.alloc(0);
  
  inStream.on('data', (data: Buffer) => this._handleData(data));
  
  inStream.on('close', () => {
  this._emitEvent(new Event('close'));
  });
  inStream.on('error', (error) => {
  this._emitEvent(new Event('error', 'inStream error: ' + (error && error.message)));
  });
  
  outStream.on('error', (error) => {
  this._emitEvent(new Event('error', 'outStream error: ' + (error && error.message)));
  });
  
  inStream.resume();
  }
  ```
- 然后就是sendEvent、sendResponse、sendRequest了。它们都是通过
  
  ```
  public onDidSendMessage: Event0<DebugProtocolMessage> = this._sendMessage.event;
  ```
- 来把数据传输给vscode。而在vscode端则是在创建DA的时候，注册ProtocolServer中的onDidSendMessage的事件。
- Src/vs/workbench/api/common/extHostDebugService.ts
  
  ```
  class DirectDebugAdapter extends AbstractDebugAdapter {
  
  constructor(private implementation: vscode.DebugAdapter) {
  super();
  
  implementation.onDidSendMessage((message: vscode.DebugProtocolMessage) => {
  	this.acceptMessage(message as DebugProtocol.ProtocolMessage);//这里接受DA的数据
  });
  }
  .....
  ```

## 相关文档

- [VSCode 架构与启动](vscode-architecture.md) — 总体定位、产品形态、启动流程、进程架构、源码目录与共享/渲染进程解析
- [VSCode 前置知识](vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode 核心机制](vscode-core-mechanisms.md) — Disposable、Event/Emitter、同步屏障、IoC/DI 与 AMD 模块加载
- [VSCode 进程间通信与远程开发](vscode-ipc-and-remote.md) — IPC 通信抽象、MessagePortMain、ChannelClient/Server 源码与 Remote SSH 建链
- [VSCode 构建、插件开发与 Open VSX](vscode-build-and-extension-dev.md) — 三端源码编译打包、插件开发实践（WebView/Hover/CodeLens）与 Open VSX 部署
- [VSCode 调试配置](vscode-debugging-configuration.md) — launch.json 与多语言调试配置
