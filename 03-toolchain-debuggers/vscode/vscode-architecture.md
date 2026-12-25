# VSCode Architecture and Startup

## 1. 概述
### 1.1 简要介绍
  
  ![](../../assets/vscode-architecture/001_1695532980574-1471cc1e-b413-47a7-9487-163d6e481070.png)
- Visual Studio Code(简称VSCode) 是开源免费的IDE编辑器，原本是微软内部使用的云编辑器(Monaco)。
- VSCode项目的负责人是Erich Gamma，也是曾经Eclipse的架构师，《设计模式》经典书籍的作者。他于2011年加入微软，在瑞士苏黎世组建团队开发基于Web技术的编辑器，也就是后来的Monaco-editor。从定位上来看，VSCode是一个大型的客户端APP项目。涉及的技术包含**Electron、TypeScript、Monaco、XTerm、LSP（Language Server Protocol）、DAP（Debug Adapter Protocol）。**
- VSCode的时间线：
	- 2015.04.29 第一个预览版本
	- 2015.11      开源
	- 2016.4.14   正式发布1.0版本
	- 2018           成为最受欢迎的开发工具
	- 2019.05.02  发布VSCode Remote Development
### 1.2 小结
- 从定位上来看，VSCode是通过代码编辑器+一系列对应的插件组成最终的开发IDE，因此具有一定的门槛。和IDEA系列相比，IDEA更加具有集成性，只需要安装一个软件就可以进行编码，无需关心插件问题。

## 2. VSCode 架构分析
- VSCode源码地址：[https://github.com/microsoft/vscode](https://github.com/microsoft/vscode)
- VSCode文档地址：[https://code.visualstudio.com/docs](https://code.visualstudio.com/docs)
### 2.1 VSCode界面设计
- ![](../../assets/vscode-architecture/016_1695539033527-fb1e9e29-faec-4b7f-8751-cd13a90c2f2f.png)
### 2.2 VSCode软件产品形态
- VSCode一共有三种形态：
	- 客户端形态：windows、linux、macos三种主流操作系统的客户端
	- server形态：用于构建vscode的网页版，另外ssh版本也需要在远端建立起一个server版的vscode
	- cli形态：命令行形态
- 下图就是官方提供了一个关于SSH如何链接到远端进行远程开发的示意图。
- 这也就是实现了渲染和工作空间分离的好处。也可以看出来VSCode这个产品设计的精巧之处。
  
  ![](../../assets/vscode-architecture/017_1719071869495-d0ec4a87-d3ff-4455-8045-1b8072c8a074.png)
### 2.3 启动流程（TLDR）
#### 2.3.1 客户端形态
- VSCode是基于typescript语言开发的。因此，在桌面的状态下，启动会通过node out/main.js来启动整个VSCode的应用程序。而通过对源码中的tsconfig.json来看，out/main.js这个文件是由src/main.js而来的。因此可以去看这个文件。
- 在这个文件中，可以看到这样一段代码
- ```
  // Load our code once ready
  app.once('ready', function () {
    if (args['trace']) {
      const contentTracing = require('electron').contentTracing;
  
      const traceOptions = {
        categoryFilter: args['trace-category-filter'] || '*',
        traceOptions: args['trace-options'] || 'record-until-full,enable-sampling'
      };
  
      contentTracing.startRecording(traceOptions).finally(() => onReady());
    } else {
      onReady();
    }
  });
  
  /**
   * Main startup routine
   *
   * @param {string | undefined} codeCachePath
   * @param {NLSConfiguration} nlsConfig
   */
  function startup(codeCachePath, nlsConfig) {
    nlsConfig._languagePackSupport = true;
  
    process.env['VSCODE_NLS_CONFIG'] = JSON.stringify(nlsConfig);
    process.env['VSCODE_CODE_CACHE_PATH'] = codeCachePath || '';
  
    // Load main in AMD
    perf.mark('code/willLoadMainBundle');
    // 真正的启动就是在这里，可以看到是通过require的方式引入了amd机制加载依赖，然后启动vs/code/electron-main/main，也就是说vs/code/electron-main/main文件是整个vscode启动时的第一个源代码入口
    require('./bootstrap-amd').load('vs/code/electron-main/main', () => {
      perf.mark('code/didLoadMainBundle');
    });
  }
  
  async function onReady() {
    perf.mark('code/mainAppReady');
  
    try {
      const [, nlsConfig] = await Promise.all([mkdirpIgnoreError(codeCachePath), resolveNlsConfiguration()]);
  
      startup(codeCachePath, nlsConfig);
    } catch (error) {
      console.error(error);
    }
  }
  ```
	- app是electron的api。app.once('ready',...)是指的，在应用程序ready时，就执行以下的方法函数。
	- 而这个方法就是整个vscode应用程序的入口。可以看到，入口是通过amd引入bootstrap-amd这个模块去加载vs/code/electron-main/main文件来启动的。
- 接下来解析vs/code/electron-main/main文件
	- 整个文件只会执行最后两行，因为根据ts的语法，前面大部分都是在描述CodeMain这个类。
	  
	  ```
	  // Main Startup
	  const code = new CodeMain();
	  code.main();
	  ```
	- 可以看到这个文件就执行了一个main函数。接下来看一下main函数里面。
	  
	  ```
	  main(): void {
	  try {
	  this.startup();
	  } catch (error) {
	  console.error(error.message);
	  app.exit(1);
	  }
	  }
	  ```
	- main函数也很简单，就是执行了一个startup方法，以及如果出错处理的方法。接下来看一下startup方法。
	  
	  ```
	  private async startup(): Promise<void> {
	  
	  // Set the error handler early enough so that we are not getting the
	  // default electron error dialog popping up
	  setUnexpectedErrorHandler(err => console.error(err));
	  
	  // Create services
	  const [instantiationService, instanceEnvironment, environmentMainService, configurationService, stateMainService, bufferLogService, productService, userDataProfilesMainService] = this.createServices();
	  
	  try {
	  
	  // Init services
	  try {
	  	await this.initServices(environmentMainService, userDataProfilesMainService, configurationService, stateMainService, productService);
	  } catch (error) {
	  
	  	// Show a dialog for errors that can be resolved by the user
	  	this.handleStartupDataDirError(environmentMainService, productService, error);
	  
	  	throw error;
	  }
	  
	  // Startup
	  await instantiationService.invokeFunction(async accessor => {
	  	const logService = accessor.get(ILogService);
	  	const lifecycleMainService = accessor.get(ILifecycleMainService);
	  	const fileService = accessor.get(IFileService);
	  	const loggerService = accessor.get(ILoggerService);
	  
	  	// Create the main IPC server by trying to be the server
	  	// If this throws an error it means we are not the first
	  	// instance of VS Code running and so we would quit.
	  	const mainProcessNodeIpcServer = await this.claimInstance(logService, environmentMainService, lifecycleMainService, instantiationService, productService, true);
	  
	  	// Write a lockfile to indicate an instance is running
	  	// (https://github.com/microsoft/vscode/issues/127861#issuecomment-877417451)
	  	FSPromises.writeFile(environmentMainService.mainLockfile, String(process.pid)).catch(err => {
	  		logService.warn(`app#startup(): Error writing main lockfile: ${err.stack}`);
	  	});
	  
	  	// Delay creation of spdlog for perf reasons (https://github.com/microsoft/vscode/issues/72906)
	  	bufferLogService.logger = loggerService.createLogger('main', { name: localize('mainLog', "Main") });
	  
	  	// Lifecycle
	  	Event.once(lifecycleMainService.onWillShutdown)(evt => {
	  		fileService.dispose();
	  		configurationService.dispose();
	  		evt.join('instanceLockfile', FSPromises.unlink(environmentMainService.mainLockfile).catch(() => { /* ignored */ }));
	  	});
	       // 启动vscode应用程序
	  	return instantiationService.createInstance(CodeApplication, mainProcessNodeIpcServer, instanceEnvironment).startup();
	  });
	  } catch (error) {
	  instantiationService.invokeFunction(this.quit, error);
	  }
	  }
	  ```
	- 可以看到startup方法就复杂了起来，里面大概可以分为这么几步：
		- 1.  设置未处理错误的处理器
		- 2.  初始化基本的Service，包含了之前提及的IoC服务、环境服务、配置服务等等
		- 3.  初始化各类基本的Service
		- 4. 在最后，启动CodeApplication这个类，并执行CodeApplication.startup这个方法。这里是vscode应用程序正式启动的起点。
- 接下来，就看vs/code/electron-main/app这个文件，上面提及的CodeApplication.startup方法就在这里面
  
  ```
  async startup(): Promise<void> {
  this.logService.debug('Starting VS Code');
  this.logService.debug(`from: ${this.environmentMainService.appRoot}`);
  this.logService.debug('args:', this.environmentMainService.args);
  
  // Make sure we associate the program with the app user model id
  // This will help Windows to associate the running program with
  // any shortcut that is pinned to the taskbar and prevent showing
  // two icons in the taskbar for the same app.
  const win32AppUserModelId = this.productService.win32AppUserModelId;
  if (isWindows && win32AppUserModelId) {
  	app.setAppUserModelId(win32AppUserModelId);
  }
  
  // Fix native tabs on macOS 10.13
  // macOS enables a compatibility patch for any bundle ID beginning with
  // "com.microsoft.", which breaks native tabs for VS Code when using this
  // identifier (from the official build).
  // Explicitly opt out of the patch here before creating any windows.
  // See: https://github.com/microsoft/vscode/issues/35361#issuecomment-399794085
  try {
  	if (isMacintosh && this.configurationService.getValue('window.nativeTabs') === true && !systemPreferences.getUserDefault('NSUseImprovedLayoutPass', 'boolean')) {
  		systemPreferences.setUserDefault('NSUseImprovedLayoutPass', 'boolean', true as any);
  	}
  } catch (error) {
  	this.logService.error(error);
  }
  
  // Main process server (electron IPC based)
  const mainProcessElectronServer = new ElectronIPCServer();
  this.lifecycleMainService.onWillShutdown(e => {
  	if (e.reason === ShutdownReason.KILL) {
  		// When we go down abnormally, make sure to free up
  		// any IPC we accept from other windows to reduce
  		// the chance of doing work after we go down. Kill
  		// is special in that it does not orderly shutdown
  		// windows.
  		mainProcessElectronServer.dispose();
  	}
  });
  
  // Resolve unique machine ID
  this.logService.trace('Resolving machine identifier...');
  const [machineId, sqmId] = await Promise.all([
  	resolveMachineId(this.stateService, this.logService),
  	resolveSqmId(this.stateService, this.logService)
  ]);
  this.logService.trace(`Resolved machine identifier: ${machineId}`);
  
  // Shared process
    // 共享进程启动
  const { sharedProcessReady, sharedProcessClient } = this.setupSharedProcess(machineId, sqmId);
  
  // Services
  const appInstantiationService = await this.initServices(machineId, sqmId, sharedProcessReady);
  
  // Auth Handler
  this._register(appInstantiationService.createInstance(ProxyAuthHandler));
  
  // Transient profiles handler
  this._register(appInstantiationService.createInstance(UserDataProfilesHandler));
  
  // Init Channels
  appInstantiationService.invokeFunction(accessor => this.initChannels(accessor, mainProcessElectronServer, sharedProcessClient));
  
  // Setup Protocol URL Handlers
  const initialProtocolUrls = await appInstantiationService.invokeFunction(accessor => this.setupProtocolUrlHandlers(accessor, mainProcessElectronServer));
  
  // Setup vscode-remote-resource protocol handler.
  this.setupManagedRemoteResourceUrlHandler(mainProcessElectronServer);
  
  // Signal phase: ready - before opening first window
  this.lifecycleMainService.phase = LifecycleMainPhase.Ready;
  
  // Open Windows
    // 启动窗口
  await appInstantiationService.invokeFunction(accessor => this.openFirstWindow(accessor, initialProtocolUrls));
  
  // Signal phase: after window open
  this.lifecycleMainService.phase = LifecycleMainPhase.AfterWindowOpen;
  
  // Post Open Windows Tasks
  this.afterWindowOpen();
  
  // Set lifecycle phase to `Eventually` after a short delay and when idle (min 2.5sec, max 5sec)
  const eventuallyPhaseScheduler = this._register(new RunOnceScheduler(() => {
  	this._register(runWhenGlobalIdle(() => this.lifecycleMainService.phase = LifecycleMainPhase.Eventually, 2500));
  }, 2500));
  eventuallyPhaseScheduler.schedule();
  }
  ```
	- 这个函数里面就包含了启动vscode应用程序的主干流程。
	- 其中，可以看到，vscode启动了一个shared process。后面就称之为共享进程。这个共享进程是全局唯一的，是作为主进程的辅助，为渲染进程提供一些共享的空间和服务。
	- 在启动了共享进程之后，vscode后面又开始初始化渲染进程。这个渲染进程就是vscode的窗口。
- 进入到openFirstWindow方法可以看到频繁使用了windowsMainService.open这个方法，这个方法就是打开窗口的方法。这个open方法是在src\vs\platform\windows\electron-main\windowsMainService.ts这个文件中实现的。在这个方法中翻找，可以找到这样的一行。
  
  ```
  // Open based on config
  const { windows: usedWindows, filesOpenedInWindow } = await this.doOpen(openConfig, workspacesToOpen, foldersToOpen, emptyWindowsWithBackupsToRestore, emptyToOpen, filesToOpen, foldersToAdd);
  ```
- 这句话的意思就是根据config来打开窗口。然后我们进入到doOpen这个方法中进行翻找。这方法里面就是打开窗口的实际操作方法。通过查看这个方法，我们可以找到一个方法openInBrowserWindow，这个方法是打开窗口基础的方法，我们可以进入到这个方法中看vscode窗口是怎么打开的。这个方法的结束又有一个doOpenInBrowserWindow方法，看来只有这个方法才是真正打开窗口的地方，之前都是在做准备工作。进入到doOpenInBrowserWindow这个方法中，看到最后。看到了以下的代码
  
  ```
  // Load it
  window.load(configuration);
  ```
- 上面这段代码就是打开窗口的最核心的方法。
- 其实通过仔细阅读openInBrowserWindow这个方法，我们可以看到vscode窗口的创建分为两步。首先是在src\vs\platform\windows\electron-main\windowsMainService.ts中的第1473行上下，首先执行了一个创建空窗口的代码。在创建CodeWindow这个对象的过程中，会调用electron的创建窗口的函数。
  
  ```
  // Create the window
  	mark('code/willCreateCodeWindow');
  	// 创建一个空的窗口
  	const createdWindow = window = this.instantiationService.createInstance(CodeWindow, {
  		state,
  		extensionDevelopmentPath: configuration.extensionDevelopmentPath,
  		isExtensionTestHost: !!configuration.extensionTestsPath
  	});
  	mark('code/didCreateCodeWindow');
  ```
- 然后再上述的load方法中对创建的新窗口内进行具体的元素填充。
  
  ```
  load(configuration: INativeWindowConfiguration, options: ILoadOptions = Object.create(null)): void {
  this.logService.trace(`window#load: attempt to load window (id: ${this._id})`);
  
  // Clear Document Edited if needed
  if (this.isDocumentEdited()) {
  	if (!options.isReload || !this.backupMainService.isHotExitEnabled()) {
  		this.setDocumentEdited(false);
  	}
  }
  
  // Clear Title and Filename if needed
  if (!options.isReload) {
  	if (this.getRepresentedFilename()) {
  		this.setRepresentedFilename('');
  	}
  
  	this._win.setTitle(this.productService.nameLong);
  }
  
  // Update configuration values based on our window context
  // and set it into the config object URL for usage.
  this.updateConfiguration(configuration, options);
  
  // If this is the first time the window is loaded, we associate the paths
  // directly with the window because we assume the loading will just work
  if (this.readyState === ReadyState.NONE) {
  	this._config = configuration;
  }
  
  // Otherwise, the window is currently showing a folder and if there is an
  // unload handler preventing the load, we cannot just associate the paths
  // because the loading might be vetoed. Instead we associate it later when
  // the window load event has fired.
  else {
  	this.pendingLoadConfig = configuration;
  }
  
  // Indicate we are navigting now
  this.readyState = ReadyState.NAVIGATING;
  
  // Load URL
  // 加载空窗口内的具体元素，即渲染
  this._win.loadURL(FileAccess.asBrowserUri(`vs/code/electron-sandbox/workbench/workbench${this.environmentMainService.isBuilt ? '' : '-dev'}.html`).toString(true));
  
  // Remember that we did load
  const wasLoaded = this.wasLoaded;
  this.wasLoaded = true;
  
  // Make window visible if it did not open in N seconds because this indicates an error
  // Only do this when running out of sources and not when running tests
  if (!this.environmentMainService.isBuilt && !this.environmentMainService.extensionTestsLocationURI) {
  	this._register(new RunOnceScheduler(() => {
  		if (this._win && !this._win.isVisible() && !this._win.isMinimized()) {
  			this._win.show();
  			this.focus({ force: true });
  			this._win.webContents.openDevTools();
  		}
  	}, 10000)).schedule();
  }
  
  // Event
  this._onWillLoad.fire({ workspace: configuration.workspace, reason: options.isReload ? LoadReason.RELOAD : wasLoaded ? LoadReason.LOAD : LoadReason.INITIAL });
  }
  ```
- 在上述的load这个方法内，可以看到有一行，就是使用文件的服务，进行加载一个html。这个html就在vs/code/electron-sandbox/workbench文件夹下。看到这个html中，有一行：
  
  ```
  <script src="workbench.js"></script>
  ```
- 看到这一行就意味这，在这个空窗口渲染的过程中，会去加载workbench.js文件。而这个文件就是渲染进程内主要执行的代码文件了。
- 在workbench.js这个文件中，最最最重要的，就是提示我们，vscode的渲染进程使用bootstrap-window.js这个模块，加载了'vs/workbench/workbench.desktop.main','vs/nls!vs/workbench/workbench.desktop.main','vs/css!vs/workbench/workbench.desktop.main'这三个文件，其中workbench.desktop.main就是定义了这个窗口内各类元素行为的代码文件，其余两个是国际化和渲染相关的css文件。至此为止，vscode比较重要的加载顺序和大致框架就结束了，接下来就是各个进程加载的细节了。
### 6.3.2.  Server和CLI形态
- Server版、Server-CLI版以及CLI版都是没有界面的VSCode的形态。
- 可以说，这几个形态都是为了VSCode实现多种情况下的开发而存在的。比如：Server版是为了SSH远程链接而诞生的。
- 以Server版的启动流程为例：
	- 可以看到Server版启动的第一个文件就是src\server-main.js文件。这个文件里面就执行一个函数，那就是main函数。
	- 在这个函数当中可以看到一个和其他客户端不一样的地方：
	  
	  ```
	  const server = http.createServer(async (req, res) => {
	  if (firstRequest) {
	  firstRequest = false;
	  perf.mark('code/server/firstRequest');
	  }
	  const remoteExtensionHostAgentServer = await getRemoteExtensionHostAgentServer();
	  return remoteExtensionHostAgentServer.handleRequest(req, res);
	  });
	  ```
	- 那就是启动了一个Server。这个Server启动了之后，还定义了一个该Server如何处置request和response的方法函数。而getRemoteExtensionHostAgentServer方法就是具体启动的入口。
	- 此外，这个Server还监听了其他的很多一些事件用于其他的用途。
	- 其他的入口流程跟上面的客户端形态差不多。
	- 特别提一下关于SSH如何使用的。我想应该是通过SSH链接到目标服务器了之后，下载Server，启动Server，然后使用Render Process去远程链接这个Server接口。可以说下图的进程架构图里面，Extension Host Process和File Watcher Process变成了远程的一个Server管理的进程了。
## 6.4.  VSCode的进程架构
### 6.4.1.  桌面版VSCode进程架构
  
  ![](../../assets/vscode-architecture/018_1708783486463-ae551d0b-cc99-46f7-b21a-d5147c5ce1f0.png)
- Main Process（主进程）：是VSCode的入口进程，负责窗口管理、进程间通信、自动更新等全局任务。是一个唯一的进程，即即使开启多个窗口都是只有一个VSCode主进程。
- Shared Process（共享进程）：全局只有一个共享进程。为多个渲染进行提供一些共享的服务和数据。
- Render Process（渲染进程）：负责一个窗口的渲染。一个窗口对应一个Render Process。一个Main Process与多个Render Process构成一个Electron应用程序的基本框架。
- Extension Host Process（插件宿主进程/插件主机进程）：本质上是一个由主进程启动、渲染进程管理的插件管理器。该进程可以运行满足触发条件的插件进程。插件在启动过程中，插件被禁止直接访问UI。
- Debugger Process（调试进程）：这是一个特殊化的插件
- Search Process：搜索是一类计算密集型的任务，单开进程保证软件整体的体验和性能。
### 6.4.2.  SSH Remote进程架构
  
  ![](../../assets/vscode-architecture/019_1727941354106-fdded3ac-abd1-462e-904a-28c44bdac6aa.png)
- SSH Remote是使用SSH协议构建的通信通道对远程服务器代码进行处理的一种形态，与之类似的还有Tunnel、Web形态，他们使用的通信协议不太一样而已。
	- 这个形态下，需要区分Client端和Server端来进行解析。
	- Client端，也就是Local端。在Local端，主要的进程就是主进程、Shared Process和Render Process，这几个进程都是上面描述的几个进程。
	- 在Server端，也就是远程服务端，主要的进程架构就是VSCode Server版或者说Web版的主要进程架构模型。
- Server端的进程主要分为Code-Server主进程、Extension Host进程、FileWatcher进程和Pty进程。
- Server端的进程架构和桌面端的进程架构不太一样，只有一个Code-Server的进程。
	- 在Code-Server进程里面，会有一个数据结构对来自Client端的网络Connection和Extension Host进程等进行一一对应的链接和管理。
	- Extension Host进程这些都是由Code-Server进程创建出来的，也就是说Extension中的上下文是由Server端的Code-Server进程创建的，而不是Client端的主进程创建的。
	- VSCode中的资源管理，包括文档读写、文件树的读写等功能都是在主进程和Render Process中实现的，是和Code-Server进行通信获取的，Extension Host则是和Render Process一一对应的。插件、终端等功能都是通过Extension Host进程来实现的。
	- 多次使用同一个账户登录同一个服务器，只会创建同一个Code-Server进程，其他的Server端进程，会一一和Client的Render Process创建。
- Server端也可以直接切换成Web版，也就是在Client端只保留一个Render Process，也就是浏览器的一个tab页面。
## 6.5.  VSCode源代码结构
### 6.5.1.  一级目录结构
- build            编译构建脚本
- extensions  VSCode内置插件
- resources    平台相关静态资源，图标等
- scripts         工具脚本，开发/测试
- out              编译输出目录
- src               源码目录
- test             测试套件
- gulpfile.js    gulp task
- product.json  App meta 信息
### 6.5.2.  源代码下主要的目录
- src/vs：分层和模块化的 core
	- base: 通用的公共方法
	- code: VSCode应用主入口
	- platform：可被依赖注入的各种基础服务
	- editor: Monaco文本编辑器
	- workbench：整体视图框架以及各种组件
		- services：布局中所涉及的各种组件的实现
		- contrib：是向外拓展功能性API的文件夹
	- ~~languages: 历史版本中的语言插件目录，现在都迁移至/extentions~~
- src/typings: 公共基础类型
### 6.5.3.  Editor文件夹
- vs/editor文件夹不能有任何对node和electon-browser的依赖
- vs/editor/contrib编辑器内部的扩展文件夹，依赖browser，可打包进 VSCode或者独立编辑器
- vs/editor/standalone 独立编辑器代码，任何代码不得依赖该目录
- vs/workbench/contrib/codeEditor 打包进 VSCode的目录
### 6.5.4.  Workbench工作台
- VSCode工作台（vs/workbench）包含有很多特性以提供丰富的开发体验。比如全文搜索，git 和 debug。工作台核心不得直接依赖扩展包，VSCode使用一种内部机制将这些扩展注册到工作台。
- 所有的工作台扩展（Contrib）都必须包含在vs/workbench/contrib，该目录有以下约定：
	- vs/workbench/contrib目录下的代码不得依赖任何文件夹外部代码
	- 每一个 Contrib如果要对外暴露，将API 在一个出口文件里面导出 (e.g. vs/workbench/contrib/search/common/search.ts)
	- 一个 Contrib可以依赖其他 Contrib的API (e.g. the git contribution may depend on vs/workbench/contrib/search/common/search.ts)
	- 一个 Contrib不得依赖其他 Contrib的非API内部文件
	- 即使 Contrib可以调用另一个 Contrib的出口 API，也要审慎的考虑，应尽量避免两个 Contrib互相依赖
- vscode界面组件的的源码位置在workbench/browser/parts下。每一个文件夹对应不同的组件
### 6.5.5.  源代码文件夹规范
- 内核里面每一层代码都会遵守 electron 规范，按不同环境细分文件夹:
	- common: 公共的 js方法，在哪里都可以运行的
	- browser: 只使用浏览器 API 的代码，可以调用 common
	- node: 只使用 NodeJS API 的代码，可以调用 common
	- electron-browser: 使用 electron 渲染线程和浏览器 API 的代码，可以调用 common，browser，node
	- electron-main: 使用 electron 主线程和 NodeJS API 的代码，可以调用 common， node
	- test: 测试代码
	- electron-sandbox：是用于desktop的一些方法，这里面除了有渲染进程所依赖的内容方法之外，还有共享进程、工具进程所依赖的一些方法，需要进行甄别。

## 3. VSCode 关键代码解析
### 3.1 共享进程
- Shared Process的启动是通过闭包实现的。在入口的app.ts中有一段这样的代码
  
  ```
  // Shared process
  // 共享进程的启动准备和客户端相关的函数方法
  const { sharedProcessReady, sharedProcessClient } = this.setupSharedProcess(machineId, sqmId);
  ```
- 上述代码就是共享进程的启动准备和客户端相关的方法。
- 共享进程的具体创建方法如下：
  
  ```
  private setupSharedProcess(machineId: string, sqmId: string): { sharedProcessReady: Promise<MessagePortClient>; sharedProcessClient: Promise<MessagePortClient> } {
  // 构建一个共享进程，并且在共享进程中构建一个IPCServer
  const sharedProcess = this._register(this.mainInstantiationService.createInstance(SharedProcess, machineId, sqmId));
  
  const sharedProcessClient = (async () => {
  	this.logService.trace('Main->SharedProcess#connect');
  
  	// 链接共享进程
  	// 返回的是一个electron的原生对象MessagePortMain
  	const port = await sharedProcess.connect();
  
  	this.logService.trace('Main->SharedProcess#connect: connection established');
  
  	return new MessagePortClient(port, 'main');
  })();
  
  const sharedProcessReady = (async () => {
  	await sharedProcess.whenReady();
  
  	return sharedProcessClient;
  })();
  
  return { sharedProcessReady, sharedProcessClient };
  }
  ```
	- 上面的代码主要就是两个功能，一个就是返回一个共享进程的客户端，也就是可以和共享进程进行通信的通信桥对象；另外一个就是等待共享进程准备好了之后，就返回上述客户端的功能。
	- 可以看到上述代码中，还有一个whenReady的方法，这个方法的具体内容为：
### 3.2 渲染进程加载页面
- 在 2.4 节中讲述了 VSCode 进程架构。这一小节主要讲述渲染进程是如何加载出对应页面的。
- 在源码中，一般会使用createBrowserWindow这个electron的api来创建渲染进程。也仅有electron-main进程可以创建渲染进程（render process）。
- 例如：issueExplore渲染进程的创建
  
  ```
  const issueReporterDisposables = new DisposableStore();
  
  		const issueReporterWindowConfigUrl = issueReporterDisposables.add(this.protocolMainService.createIPCObjectUrl<IssueReporterWindowConfiguration>());
  		const position = this.getWindowPosition(this.issueReporterParentWindow, 700, 800);
  
  		this.issueReporterWindow = this.createBrowserWindow(position, issueReporterWindowConfigUrl, {
  			backgroundColor: data.styles.backgroundColor,
  			title: localize('issueReporter', "Issue Reporter"),
  			zoomLevel: data.zoomLevel,
  			alwaysOnTop: false
  		}, 'issue-reporter');
  
  		// Store into config object URL
  		issueReporterWindowConfigUrl.update({
  			appRoot: this.environmentMainService.appRoot,
  			windowId: this.issueReporterWindow.id,
  			userEnv: this.userEnv,
  			data,
  			disableExtensions: !!this.environmentMainService.disableExtensions,
  			os: {
  				type: type(),
  				arch: arch(),
  				release: release(),
  			},
  			product
  		});
  		this.issueReporterWindow.webContents.session.webRequest.onHeadersReceived((details, callback) => {
  			callback({ responseHeaders: { ...details.responseHeaders, 'Access-Control-Allow-Headers': ['Cookie', 'Content-Type'], 'Access-Control-Allow-Credentials': 'true', 'Access-Control-Allow-Origin': ['vscode-file://vscode-app'] } })
  		});
  		this.issueReporterWindow.webContents.session.webRequest.onBeforeSendHeaders(
  			(details, callback) => {
  				callback({ requestHeaders: { Origin: '*', ...details.requestHeaders } });
  			},
  		);
  		//this.issueReporterWindow.webContents.session.webRequest
  		this.issueReporterWindow.loadURL(
  			FileAccess.asBrowserUri(`vs/code/electron-sandbox/issue/issueReporter${this.environmentMainService.isBuilt ? '' : '-dev'}.html`).toString(true)
  		);
  
  		this.issueReporterWindow.on('close', () => {
  			this.issueReporterWindow = null;
  
  			issueReporterDisposables.dispose();
  		});
  
  		this.issueReporterParentWindow.on('closed', () => {
  			if (this.issueReporterWindow) {
  				this.issueReporterWindow.close();
  				this.issueReporterWindow = null;
  
  				issueReporterDisposables.dispose();
  			}
  		});
  ```
- 其中，createBrowserWindow是创建渲染进程的具体操作方法。这里面确定了该进程的一些基本配置参数。
- issueReporterWindowConfigUrl参数存放了初始化的配置参数。
- 真正开始加载的方法是loadURL
- loadURL方法中填入的参数是将一个html文件作为浏览器文件放入到window中。
- 接下来看一下上述例子中导入的html
  
  ```
  <!-- Copyright (C) Microsoft Corporation. All rights reserved. -->
  <!DOCTYPE html>
  <html>
  <head>
  <meta charset="utf-8" />
  <!-- <meta
  	http-equiv="Content-Security-Policy"
  	content="
  		default-src
  			'none'
  		;
  		img-src
  			'self'
  			data:
  		;
  		script-src
  			'self'
  		;
  		style-src
  			'self'
  			'unsafe-inline'
  		;
  		connect-src
  			'self'
  			https:
  		;
  		font-src
  			'self'
  		;
  "> -->
  <style>
  	body {
  		display: none
  	}
  </style>
  </head>
  
  <body aria-label="">
  </body>
  
  <!-- Startup (do not modify order of script tags!) -->
  <script src="issueReporter.js"></script>
  </html>
  ```
- 这是一个正式环境（生产环境）下的html。还有一个是dev环境下（开发环境）下的html。两者之间差了以下的几行。
  
  ```
  <script src="../../../../bootstrap.js"></script>
  <script src="../../../../vs/loader.js"></script>
  <script src="../../../../bootstrap-window.js"></script>
  ```
- 这几个文件会在打包的时候，打包成一个文件。即生产环境中的那个js文件。但是在调试环境下，还是需要引入上面的几个文件，因为这是vscode的一种开发规范。
- 再看一下，对应的js文件中的内容
  
  ```
  /*---------------------------------------------------------------------------------------------
  *  Copyright (c) Microsoft Corporation. All rights reserved.
  *  Licensed under the MIT License. See License.txt in the project root for license information.
  *--------------------------------------------------------------------------------------------*/
  
  //@ts-check
  (function () {
  'use strict';
  
  const bootstrapWindow = bootstrapWindowLib();
  
  // Load issue reporter into window
  bootstrapWindow.load(['vs/code/electron-sandbox/issue/issueReporterMain'], function (issueReporter, configuration) {
  return issueReporter.startup(configuration);
  },
  {
  	configureDeveloperSettings: function () {
  		return {
  			forceEnableDeveloperKeybindings: true,
  			disallowReloadKeybinding: true
  		};
  	}
  }
  );
  
  /**
  * @typedef {import('../../../base/parts/sandbox/common/sandboxTypes').ISandboxConfiguration} ISandboxConfiguration
  *
  * @returns {{
  *   load: (
  *     modules: string[],
  *     resultCallback: (result, configuration: ISandboxConfiguration) => unknown,
  *     options?: {
  *       configureDeveloperSettings?: (config: ISandboxConfiguration) => {
  * 			forceEnableDeveloperKeybindings?: boolean,
  * 			disallowReloadKeybinding?: boolean,
  * 			removeDeveloperKeybindingsAfterLoad?: boolean
  * 		 }
  *     }
  *   ) => Promise<unknown>
  * }}
  */
  function bootstrapWindowLib() {
  // @ts-ignore (defined in bootstrap-window.js)
  return window.MonacoBootstrapWindow;
  }
  }());
  ```
- 主要的逻辑就在第13-15行。这里面就点明了这个渲染进程中会加载哪个文件。并且在加载之后，会执行该文件中的startup函数。因此，需要我们在定义这个文件的时候，在这个文件中一定需要定义一个startup函数，而且还要export出来。也就意味着startup函数就是这个渲染进程的主函数。configuration参数就是这个主函数的参数。需要与issueReporterWindowConfigUrl参数对应起来。
- 在对应的startup中就可以添加对应的事件添加，事件响应相关的函数。

## 相关文档

- [VSCode 前置知识](vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode 核心机制](vscode-core-mechanisms.md) — Disposable、Event/Emitter、同步屏障、IoC/DI 与 AMD 模块加载
- [VSCode 进程间通信与远程开发](vscode-ipc-and-remote.md) — IPC 通信抽象、MessagePortMain、ChannelClient/Server 源码与 Remote SSH 建链
- [VSCode 插件机制与 LSP/DAP](vscode-extensions-and-protocols.md) — 插件加载、Extension Host 启动、虚拟 vscode 模块与 LSP/DAP 协议解析
- [VSCode 构建、插件开发与 Open VSX](vscode-build-and-extension-dev.md) — 三端源码编译打包、插件开发实践（WebView/Hover/CodeLens）与 Open VSX 部署
- [VSCode 调试配置](vscode-debugging-configuration.md) — launch.json 与多语言调试配置
