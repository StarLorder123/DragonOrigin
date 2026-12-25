# VSCode Build, Extension Development and Open VSX

## 1. VSCode 构建说明
### 1.1 Windows平台
#### 1.1.1 编译工具准备
- Nodejs：最新VsCode代码官方要求Node.JS版本 >=18.15.x and <19
- Yarn：官方要求Yarn版本号 >=1.10.1 and <2。需要全局安装
- Python：Python的版本需要安装>=3.6以上的版本，确保要完整的安装python。
- node-gyp：使用命令安装node-gyp：npm install node-gyp --global。
- ternary-stream：使用命令安装ternary-stream：npm install ternary-stream --global
- windows-build-tools：使用npm install --global windows-build-tools命令安装会失败；但在失败后C:\Users\xxx\.windows-build-tools下有安装文件vs_BuildTools，直接运行此文件，安装2017版本VS编译环境，选择如下两个安装项目：
  
  ![](../../assets/vscode-build-and-extension-dev/020_1702090398293-d1658fe6-79d7-4b90-9fbb-1102eeaba9d6.png)
	- 另外，如果在后面的过程中出现了Warning MSB8038和Fatal error LINK1181的问题，需要在这个阶段安装一下一个单个组件。
	  
	  ![](../../assets/vscode-build-and-extension-dev/021_1702090578353-1442c3d4-d9e7-4447-9127-1fac13e58ce4.png)
#### 1.1.2 编译过程
- 另外打开一个cmd窗口，进入vscode代码目录，执行yarn命令。第一次的话这个过程时间比较长，且需要翻墙。上述提到的问题也可能在这个阶段发生。这个阶段其实是在下载项目所需要的代码库。如果向加快速度，可以将yarn.lock中的国外地址改为国内的yarn源地址即可。
- 完成之后，执行命令 **yarn run watch **进行编译，过程可能会较久，也可以执行**yarn compile**。编译完成后显示如下：
  
  ![](../../assets/vscode-build-and-extension-dev/022_1702090722496-3ca01944-3d18-47b6-ad09-e6edda03c5f9.png)
- 不要关闭此窗口。
- 运行VSCode的代码。另外起cmd命令窗，在代码目录下执行 .\scripts\code.bat 命令，结果如下：
  
  ![](../../assets/vscode-build-and-extension-dev/023_1702090762965-2af1c7ea-145e-4c5f-949d-4c32d15145d1.png)
  
  ![](../../assets/vscode-build-and-extension-dev/024_1702090767731-e1825163-375e-4023-8b08-1cb8b807e03b.png)
#### 1.1.3 打包过程
- 1. 安装打包工具 gulp ：npm install gulp -g
- 2. 自研插件使用 yarn 命令下载依赖，不要使用 npm install，否则在编译绿色可执行文件时会出现依赖包异常；
- 3. 拷贝插件完成后，在VsCode源码目录中重新执行 yarn、yarn run watch及运行.\scripts\code.bat，看下插件是否编译进去了；
- 4. 在源码目录下，执行 yarn gulp vscode-win32-x64 命令，该命令会在与源码同目录下生成一个VSCode-win32-x64 文件夹，其中有个 Code - OSS.exe 绿色免安装文件，双击即可运行；该命令执行时间会比较长，耐心等待；
  
  ![](../../assets/vscode-build-and-extension-dev/025_1702090860935-22d20234-9394-4110-bcdb-293be5bd3590.png)
- 5. 完成步骤3后，在源码目录下执行命令yarn gulp vscode-win32-x64-inno-updater，该命令会在VSCode-win32-x64安装可安装文件所需要的工具，在tools目录下；
  
  ![](../../assets/vscode-build-and-extension-dev/026_1702090854457-84c4f12d-a13c-4315-b324-88b196789008.png)
- 6. 完成步骤4后，在源码目录下执行命令yarn gulp vscode-win32-x64-user-setup ，会在.build\win32-x64\user-setup目录下出现VSCodeSetup.exe安装文件，双击即可安装。
### 1.2 Linux平台-Debian/Ubuntu
#### 1.2.1 编译工具准备
- 首先基于 1.1.1 节的内容安装（windows-build-tools除外）。在linux的平台下，需要再安装一些C++的工具。
- 在linux的环境下，还需要安装一些编译所用的包或模块。
- 命令为：（这个命令是针对debian系列内核的）
	- sudo apt-get install build-essential g++ libx11-dev libxkbfile-dev libsecret-1-dev python-is-python3
- 如果出现定位不到python-is-python3包，那就不安装这个包。
- 如果在yarn的时候，出现以下的问题时，安装一下libkrb5-dev这个包
  
  ![](../../assets/vscode-build-and-extension-dev/027_1707272975054-b1560640-623b-4e3e-8530-3735e3e36004.png)
	- sudo apt-get install libkrb5-dev
- 在linux环境下安装python可以参考：
  
  [https://blog.csdn.net/wudi1107/article/details/123715139?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522170606330816800188551900%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=170606330816800188551900&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-4-123715139-null-null.142^v99^pc_search_result_base5&utm_term=debian%20%E5%AE%89%E8%A3%85python3&spm=1018.2226.3001.4187](https://blog.csdn.net/wudi1107/article/details/123715139?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522170606330816800188551900%2522%252C%2522scm%2522%253A%252220140713.130102334.pc%255Fall.%2522%257D&request_id=170606330816800188551900&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~first_rank_ecpm_v1~rank_v31_ecpm-4-123715139-null-null.142%5ev99%5epc_search_result_base5&utm_term=debian%20%E5%AE%89%E8%A3%85python3&spm=1018.2226.3001.4187)
#### 1.2.2 编译打包过程
- 和windows平台一样，需要首先执行yarn、yarn compile这两个命令。待顺利通过之后，再执行后续的一些命令。
- 不知道gulp有什么任务命令可以通过执行yarn run gulp --tasks来查看有什么样的命令
- 在编译之前，需要修改一下vscode/build/linux/dependencies-generator.ts文件内的第89行。直接将第89行注释掉。如果已经生成了js文件，那就在对应的dependencies-generator.js中将该行注释掉。这里注掉的原因就是，如果不注掉，那么会导致打包失败，因为没办法复现vscode官方的打包环境。
- 然后进入到项目的根目录下，顺序执行以下的命令：（下列命令中的yarn run gulp和gulp这两种可以相互代替，使用gulp的前提是已经全局安装了gulp这个工具）
	- yarn run gulp vscode-linux-x64
	- yarn run gulp vscode-linux-x64-prepare-deb
	- yarn run gulp vscode-linux-x64-build-deb
- 如果要编译的是linux的server版，直接执行一条就可以了：
	- yarn run gulp vscode-reh-web-linux-x64
- 在执行了prepare-deb之后，会在项目根目录下的.build/linux/deb/amd64下产生一个vscode-amd64的文件夹，这就是DEB包在打包压缩之前的形态。执行了build-deb命令之后，会在项目根目录下的.build/linux/deb/amd64/deb看到打完包的deb包。在gulp vscode-linux-x64执行完之后，会在项目代码的同级目录下生成一个linux的绿色版，直接进入到该目录下执行对应的脚本就可以启动了。
### 1.3 MacOS平台
#### 1.3.1 编译工具准备
- 在Macos下要准备的起始很简单，首先基于 1.1.1 节的内容安装（windows-build-tools除外），然后再Maxos的机子里再安装一个xcode就可以了。
#### 1.3.2 编译打包过程
- 和windows平台一样，需要首先执行yarn、yarn compile这两个命令。待顺利通过之后，再执行后续的一些命令。
- 然后进入到项目的根目录下，顺序执行以下的命令：（下列命令中的yarn run gulp和gulp这两种可以相互代替，使用gulp的前提是已经全局安装了gulp这个工具）
	- yarn run gulp vscode-darwin-x64
	- yarn run gulp vscode-darwin-arm64
- 只需要执行这两条命令就可以了。这里需要注意的是，如果要更换图标，需要将png的图标转化为icns图标。
### 1.4 注意点
- 在打包的过程中，曾经因为一些原因删除了yarn.lock这个文件，然后重新yarn。会出现在yarn compile的过程中，报错导致打包过程中断的情况发生。这里的绝大部分原因是引用了很多的包之后，导致的包的新版本之间的冲突。这时候，可以直接使用vscode源码中的yarn.lock就可以规避这个问题。
### 1.5 小结
- 从明白和理解VSCode的打包过程可以看出来，VSCODE的设计是相当紧凑和精巧的。通过不同的gulp打包任务的组合，可以打出vscode的web、windows、linux、macos版。从形式上来说，基本上兼顾了所有的编辑器的场景，并且结合SSH现成的技术，实现了远端操作项目的目的。
- 理解vscode也可以从打包开始，找到每种形式的开端，也是可以慢慢花时间去理解vscode的源码结构。

## 2. VSCode 插件开发实践
### 2.1 第一个插件
  
  在开始开发VSCode之前，需要安装Nodejs。Nodejs的安装在Windows上比较简单，只需要从官网上下载安装。
  
  Nodejs中文官网：[https://nodejs.org/zh-cn](https://nodejs.org/zh-cn)
- 在安装完nodejs之后，需要安装yeoman和vscode generator这两个模块
  
  ```
  npm install -g yo generator-code
  ```
- 然后新建一个文件夹，输入以下命令构建一个默认的项目
  
  ```
  yo code
  
  # ? What type of extension do you want to create? New Extension (TypeScript)
  # ? What's the name of your extension? HelloWorld
  ### Press <Enter> to choose default for all options below ###
  
  # ? What's the identifier of your extension? helloworld
  # ? What's the description of your extension? LEAVE BLANK
  # ? Initialize a git repository? Yes
  # ? Bundle the source code with webpack? No
  # ? Which package manager to use? npm
  
  # ? Do you want to open the new folder with Visual Studio Code? Open with `code`
  ```
- 然后用vscode打开这个项目，按**F5**进入调试。
- 使用 **Ctrl+Shift+P **命令打开命令行。输入 **Hello World **，点击就可以看到效果。
- 注意：如果在创建项目时，出现了以下问题。可以通过使用管理员权限在shell中输入  **set-ExecutionPolicy RemoteSigned **来解决问题。
  
  ![](../../assets/vscode-build-and-extension-dev/028_1695225724102-2942f4fc-dcb4-410e-a66f-6d94bf998bef.png)
### 2.2 使用React开发WebView
- React相关的框架说白了其实就是将虚拟DOM转化为真实DOM的一系列的js文件。因此，如果想要将react引入到vscode插件中去，需要做两步：第一步，开发一个React的前端项目，主要处理前端的节点和路由相关的内容。第二步，将入口文件作为一个地址传给前端的页面。
- 可以设置一个Provider，一个页面的tsx。
- ```
  let webviewPanel;
  
  export function initCommon(context: vscode.ExtensionContext) {
  
    if (webviewPanel) {
      webviewPanel.dispose();
    }
  
    webviewPanel = vscode.window.createWebviewPanel(
      'React',
      '团队协作',
      vscode.ViewColumn.One,
      {
        retainContextWhenHidden: true, // 保证 Webview 所在页面进入后台时不被释放
        enableScripts: true // 运行 JS 执行
      }
    );
  
    const filePath = vscode.Uri.file(
      path.join(context.extensionPath, 'out', 'common.js')
    );
    const srcUrl = webviewPanel.webview.asWebviewUri(filePath).toString();
    // webview->extension
    webviewPanel.webview.onDidReceiveMessage(
      // 监听从后端返回的信息
      ()=>{}, null
    )
    webviewPanel.webview.html = getWebviewContent(srcUrl);
    webviewPanel.onDidDispose(() => {
      // When the panel is closed, dispose of the currentPanel variable
      webviewPanel = undefined;
    });
  }
  
  // extension->webview
  export function postMessageToCommon(message: any) {
    webviewPanel.webview.postMessage(message);
  }
  
  function getWebviewContent(srcUri: string) {
    return `<!doctype html>
      <html lang="en">
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width,initial-scale=1">
        <title>webview-react</title>
        <script defer="defer" src="${srcUri}"></script>
      </head>
      <body>
      <script>    const vscode = acquireVsCodeApi();</script>
        <div id="root"></div>
      </body>
      </html>`;
  }
  ```
  
  ```
  import React from 'react'
  
  function Common() {
    return (
      <div>Common</div>
    )
  }
  
  export default Common
  ```
- 这里我还使用了webpack，将一系列的tsx转化为一个js。这里需要将extension和webview的代码分开，不能混淆在一起，因为两者的环境是不一样的。
## 9.3.  Hover使用方法
- 具体的参考可以查看vscode api中的registerHoverProvider方法。
- [https://code.visualstudio.com/api/references/vscode-api#languages](https://code.visualstudio.com/api/references/vscode-api#languages)
- 这里主要讲的就是关于如何在hover中向调用的command传递参数。
- 添加一个接口来定义args的形状
  
  ```
  interface ISayHelloArgs {
  msg: string;
  }
  ```
- 然后，注册命令使用这个接口(您得到一个对象'args')
  
  ```
  context.subscriptions.push(
    vscode.commands.registerCommand("say_hello", async (args: ISayHelloArgs) => {
      vscode.window.showInformationMessage(args.msg + ' greetz at ' + new Date());
    })
  );
  ```
- 注册的HoverProvider然后使用JSON字符串的encodeURI版本构建args。
  
  ```
  vscode.languages.registerHoverProvider(selector, {
    provideHover(
      doc: vscode.TextDocument,
      pos: vscode.Position,
      token: vscode.CancellationToken
    ): vscode.ProviderResult<vscode.Hover> {
      return new Promise<vscode.Hover>((resolve, reject) => {
        const args: ISayHelloArgs = { msg: 'hello' };
        const jsonArgs = JSON.stringify(args);
        const hoverMarkup = `[Greetings...](command:say_hello?${encodeURI(jsonArgs)})`;
        if (hoverMarkup) {
          const mdstring = new vscode.MarkdownString(hoverMarkup);
          mdstring.isTrusted = true; // NOTE: this is needed to execute commands!!
          resolve(new vscode.Hover(mdstring));
        } else {
          reject();
        }
      }
      );
    },
  });
  ```
- 其中provideHover方法中的几个函数，分别就是代表了document文档对象，position光标位置以及取消的Token。
## 9.4.  CodeLens的使用
- CodeLens就是在editor上会在正式的文本中间出现一些类似提示词一样的内容。
- CodeLens主要可以通过implements vscode的CodeLensProvider来实现。
  
  ```
  class TestLensProvider implements vscode.CodeLensProvider {
  
    private readonly RUN_TEST_LENS_TITLE = '$(run) Run Test With Coverage';
  
    private map: Map<string, vscode.CodeLens[]> = new Map<string, vscode.CodeLens[]>();
  
      private createCodeLens(lineNumber: number): vscode.CodeLens {
        const codeLens = new vscode.CodeLens(new vscode.Range(lineNumber, 0, lineNumber + 1, 0));
        codeLens.command = {
            title: this.RUN_TEST_LENS_TITLE,
            command: '',
            arguments: []
        };
        return codeLens;
    }
  
    // vscode.CodeLensProvider 接口必须要实现的方法
    provideCodeLenses(document: vscode.TextDocument, token: vscode.CancellationToken): vscode.CodeLens[] | Thenable<vscode.CodeLens[]> {
        return new Promise<vscode.CodeLens[]>((resolve) => {
            // document.fileName是绝对路径地址
            let filename = document.fileName;
            resolve(this.map.get(filename) ?? []);
        });
    }
  
  }
  ```
- 上述代码中的$(run)部分，在渲染的时候，就会被渲染成一个启动一样的小图标。如果注册的CodeLens中，command部分的命令没有被注册，那么这个就不会被启动命令执行。
## 9.5.  DecorationType的使用
- DecorationType的运用很简单，直接可以通过editor的setDecoration就可以使用。
- DecorationType可以被称为是editor上的样式渲染。可以对editor上的任何一个位置进行样式上的改变和装饰。
- 如果我想要为某个段落加个装饰，可以通过以下的代码来实现：
  
  ```
  currentFileEditor.setDecorations(this.stateDecorationTypes.passed, passedRanges);
  ```
	- 这个方法的第一个参数就是装饰样式的定义，是一个vscode.TextEditorDecorationType类，第二个参数是一个vscode.Range的数组。
- 如果我想让对应的样式消失，可以通过以下代码来实现：
  
  ```
  currentFileEditor.setDecorations(this.stateDecorationTypes.passed, []);
  ```

## 3. 其他设计实践
### 3.1 Web Shell/Remote Shell设计
- [Web Shell的设计与实现](../../02-application-development/software-engineering/web-shell.md)
### 3.2 Open VSX
- Open VSX是一个供应商中立的开源替代品,用于Visual Studio Marketplace。它提供了一个管理VS Code扩展的服务器应用程序、一个类似于VS Code Marketplace的Web应用程序,以及一个类似于vsce的用于发布扩展的命令行工具。官方链接：[https://open-vsx.org/](https://open-vsx.org/)
  
  ![](../../assets/vscode-build-and-extension-dev/029_1729221674600-6c9d95fb-176c-4947-80ae-974c7f21c774.png)
- 最大的作用就是用于代替微软的vscode插件市场。也可以做私有部署。
#### 3.2.1 部署
- 部署使用的docker部署的。直接使用docker-compose进行部署就可以了。
- docker-compose.yaml
  
  ```
  version: '3.8'
  
  services:
  
  postgres:
    image: postgres:latest
    environment:
      POSTGRES_USER: openvsx
      POSTGRES_PASSWORD: openvsx
    logging:
      options:
        max-size: 10m
        max-file: "3"
    ports:
      - '5432:5432'
  
  elasticsearch:
    image: elasticsearch:8.7.1
    environment:
      - xpack.security.enabled=false
      - xpack.ml.enabled=false
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - cluster.routing.allocation.disk.threshold_enabled=false
    ports:
      - 9200:9200
      - 9300:9300
    healthcheck:
      test: curl -s http://elasticsearch:9200 >/dev/null || exit 1
      interval: 10s
      timeout: 5s
      retries: 50
      start_period: 5s
  
  kibana:
    image: kibana:8.7.1
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_URL=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    profiles:
      - kibana
  
  server:
    image: openjdk:17
    working_dir: /app
    command: sh -c 'scripts/generate-properties.sh --docker && ./gradlew assemble && ./gradlew runServer'
    volumes:
      - ./server:/app
    ports:
      - 8080:8080
    depends_on:
      - postgres
      - elasticsearch
    healthcheck:
      test: "curl --fail --silent localhost:8081/actuator/health | grep UP || exit 1"
      interval: 10s
      timeout: 5s
      retries: 50
      start_period: 5s
    profiles:
      - openvsx
      - backend
  
  webui:
    image: node:18
    working_dir: /app
    command: sh -c 'yarn && yarn build && yarn build:default && yarn start:default'
    volumes:
      - ./webui:/app
    ports:
      - 3000:3000
    depends_on:
      - server
    profiles:
      - openvsx
      - frontend
  
  cli:
    image: node:18
    working_dir: /app
    command: sh -c 'yarn && yarn watch'
    volumes:
      - ./cli:/app
    depends_on:
      - server
    environment:
      - OVSX_REGISTRY_URL=http://server:8080
    profiles:
      - openvsx
      - commandline
  ```
- 然后使用某个命令启动Docker服务
  
  ```
  docker compose --profile openvsx --profile kibana up
  ```
- 因为openvsx需要用到https，所以会涉及到证书的问题。
- 如果是自己内部使用或者测试，可以生成一个自签名证书，然后在nginx中添加该证书。
  
  ```
  docker run --rm -it -e CERT_DNS="192.168.23.181" -v $(pwd)/certs:/ssl soulteary/certs-maker
  ```
- 将证书复制到nginx配置目录里：
  
  ```
  sudo mkdir -p /etc/nginx/ssl
  sudo cp $(pwd)/certs/192.168.23.181.crt /etc/nginx/ssl/
  sudo cp $(pwd)/certs/192.168.23.181.key /etc/nginx/ssl/
  ```
- 配置Nginx
	- 注：下面的192.168.23.181地址是示例地址，需要切换成真正部署的地址。
	- 创建和编辑站点配置
	  
	  ```
	  sudo nano /etc/nginx/sites-available/openvsx
	  ```
	- 配置文件
	  
	  ```
	  # 处理端口 80 上的 HTTP 请求
	  server {
	   listen 80;
	   server_name 192.168.23.181;
	  
	   # 将所有 HTTP 请求重定向到 HTTPS
	   location / {
	       return 301 https://$host$request_uri;
	   }
	  }
	  
	  # 处理端口 443 上的 HTTPS 请求
	  server {
	   listen 443 ssl;
	   server_name 192.168.23.181;
	  
	   ssl_certificate /etc/nginx/ssl/192.168.23.181.crt;
	   ssl_certificate_key /etc/nginx/ssl/192.168.23.181.key;
	   ssl_protocols TLSv1.2 TLSv1.3;
	   ssl_prefer_server_ciphers on;
	  
	   location / {
	       proxy_pass http://192.168.23.181:8082;
	       proxy_set_header Host $host;
	       proxy_set_header X-Forwarded-Host $host;
	       proxy_set_header X-Real-IP $remote_addr;
	       proxy_set_header X-Forwarded-Proto $scheme;
	   }
	  }
	  ```
	- 创建符号链接并重新加载Nginx
	  
	  ```
	  sudo ln -s /etc/nginx/sites-available/openvsx /etc/nginx/sites-enabled/
	  sudo nginx -t
	  sudo systemctl reload nginx
	  ```
	- 检查和更新配置
	  
	  ```
	  sudo grep -r '192.168.23.181' /etc/nginx/
	  sudo mv /etc/nginx/sites-available/192.168.23.181.conf /etc/nginx/sites-available/192.168.23.181.conf.disabled
	  sudo rm /etc/nginx/sites-enabled/192.168.23.181.conf
	  sudo ln -s /etc/nginx/sites-available/openvsx /etc/nginx/sites-enabled/
	  sudo nginx -t
	  sudo systemctl reload nginx
	  ```
	- 测试上传插件
	  
	  ```
	  docker compose exec cli yarn load-extensions n
	  ```
#### 3.2.2 发布插件
- 检查ovsx版本
  
  ```
  ovsx --version
  ```
- 启动服务并发布插件
  
  ```
  docker ps
  export OVSX_REGISTRY_URL=http://localhost:8080
  export OVSX_PAT=super_token
  export PUBLISHERS="DotJoshJohnson eamodio felixfbecker formulahendry HookyQR ms-azuretools ms-mssql ms-python ms-vscode octref redhat ritwickdey sburg vscode vscodevim Wscats"
  
  for pub in $PUBLISHERS; do
    cli/lib/ovsx create-namespace $pub
  done
  
  export OVSX_REGISTRY_URL=http://localhost:8080
  export OVSX_PAT=super_token
  
  npx ovsx create-namespace redhat
  export OVSX_REGISTRY_URL=http://localhost:8082
  npx ovsx create-namespace red
  npx ovsx publish redhat.vscode-yaml-0.10.1.vsix
  ```
#### 3.2.3 配置vscode
- 直接修改vscode应用程序下的product.json的内容就可以连上。
  
  ```
  {
  "extensionsGallery": {
    "nlsBaseUrl": "https://www.vscode-unpkg.net/_lp/",
    "serviceUrl": "https://192.168.23.181:443/vscode/gallery",
    "itemUrl": "https://192.168.23.181:443/vscode/item",
    "publisherUrl": "https://marketplace.visualstudio.com/publishers",
    "resourceUrlTemplate": "https://{publisher}.vscode-unpkg.net/{publisher}/{name}/{version}/{path}",
    "controlUrl": "https://az764295.vo.msecnd.net/extensions/marketplace.json"
  },
  "linkProtectionTrustedDomains": [
    "https://*.visualstudio.com",
    "https://*.microsoft.com",
    "https://aka.ms",
    "https://*.gallerycdn.vsassets.io",
    "https://*.github.com",
    "https://login.microsoftonline.com",
    "https://*.vscode.dev",
    "https://*.github.dev",
    "https://gh.io",
    "https://portal.azure.com",
    "https://raw.githubusercontent.com",
    "https://private-user-images.githubusercontent.com",
    "https://avatars.githubusercontent.com",
    "https://192.168.23.181"
  ]
  }
  ```
#### 3.2.4 参考资料
  
  openvsx官方github地址：[https://github.com/eclipse/openvsx](https://github.com/eclipse/openvsx)

## 相关文档

- [VSCode 架构与启动](vscode-architecture.md) — 总体定位、产品形态、启动流程、进程架构、源码目录与共享/渲染进程解析
- [VSCode 前置知识](vscode-prerequisites.md) — HTTP 协议升级、SSH 端口转发、Socket，以及 Promise、IIFE、闭包与相关技术索引
- [VSCode 核心机制](vscode-core-mechanisms.md) — Disposable、Event/Emitter、同步屏障、IoC/DI 与 AMD 模块加载
- [VSCode 进程间通信与远程开发](vscode-ipc-and-remote.md) — IPC 通信抽象、MessagePortMain、ChannelClient/Server 源码与 Remote SSH 建链
- [VSCode 插件机制与 LSP/DAP](vscode-extensions-and-protocols.md) — 插件加载、Extension Host 启动、虚拟 vscode 模块与 LSP/DAP 协议解析
- [VSCode 调试配置](vscode-debugging-configuration.md) — launch.json 与多语言调试配置
