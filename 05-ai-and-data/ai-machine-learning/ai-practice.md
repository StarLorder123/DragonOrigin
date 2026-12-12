# AI Practice and Applications
- OpenAI于2024年提出了AGI的五级标准：
  
  ![](../../assets/ai-practice/001_1731832296850-6640cd1c-4957-4407-87f3-278954ba8761.png)
- 目前来讲，chatGPT等一系列产品均处于第一级，chatGPT-4o据说进入了第二级的进度。
- 业内对于agent这个概念的滥用比较明显，没有严格意义上的agent应用产品诞生。
## 1.1.  AI Application/System
- 使用角度来考虑实现一个AI应用
	- 大模型
	- 应用对于大模型的使用库
	- 外部检索资源（RAG）
- 训练角度来考虑大模型的微调
	- 训练资料
	- 验证体系
	- 硬件算力
## 1.2.  应用角度
- 部署大模型的步骤：Ollama
	- 四片4070ti 12G的显卡，可以部署llama3.1 8b的模型，具体步骤：[https://blog.csdn.net/mustuo/article/details/138225738](https://blog.csdn.net/mustuo/article/details/138225738)
- 可以直接使用上述的ollama采用RESTful API的方式来调用AI模型，也可以使用LongChain的方式来接入不同语言的应用当中。
	- LangChain：[https://python.langchain.com.cn/docs/](https://python.langchain.com.cn/docs/)
	- LangChain入门：[https://aitutor.liduos.com/02-langchain/02-1.html](https://aitutor.liduos.com/02-langchain/02-1.html)
	- ollama Git：[https://github.com/ollama/ollama](https://github.com/ollama/ollama)
- RAG相关的内容单独开列一节
- 比较好的AI开源软件：
	- [https://github.com/lobehub/lobe-vidol](https://github.com/lobehub/lobe-vidol)
	- [https://vidol.lobehub.com/chat](https://vidol.lobehub.com/chat)
### 1.2.1.  RAG 检索增强生成
- RAG的核心是检索、增强、生成
	- 检索：检索是RAG流程的第一步，从预先建立的知识库中检索与问题相关的信息。这一步的目的是为后续的生成过程提供有用的上下文信息和知识支撑。
	- 增强：RAG中增强是将检索到的信息用作生成模型（即大语言模型）的上下文输入，以增强模型对特定问题的理解和回答能力。这一步的目的是将外部知识融入生成过程中，使生成的文本内容更加丰富、准确和符合用户需求。通过增强步骤，LLM模型能够充分利用外部知识库中的信息。
	- 生成：生成是RAG流程的最后一步。这一步的目的是结合LLM生成符合用户需求的回答。生成器会利用检索到的信息作为上下文输入，并结合大语言模型来生成文本内容。
	  
	  ![](../../assets/ai-practice/002_1731833870527-fd8bc274-8da2-45f9-800b-79a234015d92.png)
- 参考网站：
	- [https://www.elastic.co/cn/what-is/retrieval-augmented-generation#future-trends-of-retrieval-augmented-generation](https://www.elastic.co/cn/what-is/retrieval-augmented-generation#future-trends-of-retrieval-augmented-generation)
	- [https://www.53ai.com/news/RAG/2024090469028.html](https://www.53ai.com/news/RAG/2024090469028.html)
- 可以理解为：大模型是一个静态的资源，对于动态的某个领域，我们可以通过改变检索的内容，来增强某一个方向的精准度。
## 1.3.  训练角度
- 使用大模型称之为推理，微调或者制作大模型称之为训练。
- 以7B的模型为例，使用H100或A100的显卡进行全量参数调整，一个轮次需要6天左右，一般需要3个轮次，所以需要十几天。
- 在这个背景下，出现了部分参数微调技术：
	- 大模型微调的方法多样，随着技术的发展，涌现出越来越多的大语言模型，且模型参数越来越多，除了传统的SFT外，还有Adapter Tuning、PET、Prefix Tuning、P-Tuning、LoRA、QLoRA等。这些方法各有优缺点，适用于不同的场景和需求。例如，LoRA和QLoRA是目前主流的大模型微调方法之一，它们通过冻结预训练模型的大部分参数，只微调一小部分额外的参数，从而避免灾难性遗忘，并且快速迁移到新的任务上。此外，还有PEFT（参数高效调整）和FFT（全参数调整）两种微调方法，前者主要针对预训练模型中的某些部分参数进行调整，后者则是对所有层都参与微调。
		- 参考：[https://blog.csdn.net/acelit/article/details/137836915](https://blog.csdn.net/acelit/article/details/137836915)
		- [https://blog.csdn.net/weixin_43863869/article/details/134760405](https://blog.csdn.net/weixin_43863869/article/details/134760405)
		- [https://www.cnblogs.com/gogoSandy/p/17202169.html](https://www.cnblogs.com/gogoSandy/p/17202169.html)
	- LoRA技术
		- 参考：[https://github.com/datawhalechina/self-llm/blob/master/models/Llama3_1/04-Llama3_1-8B--Instruct%20Lora%20%E5%BE%AE%E8%B0%83.md](https://github.com/datawhalechina/self-llm/blob/master/models/Llama3_1/04-Llama3_1-8B--Instruct%20Lora%20%E5%BE%AE%E8%B0%83.md)
		- [https://blog.csdn.net/qq_28385535/article/details/132288860](https://blog.csdn.net/qq_28385535/article/details/132288860)
- 对于训练来说，针对特定目标，需要制作对应的训练资料，以及验证资料。需要将其结构化，然后实现对应的训练。训练的数据一般来说，需要数万条到数十万条不等。
- 验证体系，那就是针对对应的任务目标，对微调之后的模型进行验证是否有效。
- 硬件算力估算：
	- [https://www.53ai.com/news/finetuning/2024092513768.html](https://www.53ai.com/news/finetuning/2024092513768.html)
	- A100、H100等显卡适合用于训练模型和推理模型，这些硬件针对浮点数运算是强化过的。4070Ti 12G作为消费级的显卡，是可以用于推理模型，训练不是特别合适，而且只能训练小模型。
	- 显卡的使用效率大约在0.3-0.55左右。
# 2.  概念阐述
- AI：Artificial Intelligence 人工智能
- AGI：Artificial General Intelligence 通用人工智能
- AIGC：AI Generated Content 生成式AI
- RAG：Retrieval-Augmented Generation 检索增强生成
- LoRA：Low-Rank Adaptation 大型语言模型的低秩适应
- QLoRA：Quantized LLMs with Low-Rank Adaptation 高效微调大模型
- Fine-tuning：大模型微调
# 3.  AI Agent Core
## 3.1.  核心概念
### 3.1.1.  行动模块
- 在整个AI Agent比较核心的概念里，行动模块是Agent和世界交互的重要功能。
- 在开发的时候，会引用一些Function Calling能力的模型，这种模型就是可以实现使用computer use等功能的。在这个基础之上，可以实现模型输出对某些功能或者API的直接调用。提高了模型的应用能力。
## 3.2.  AI Agent实践
### 3.2.1.  Ollama
- Ollama：一款可以让你在本地快速搭建大模型的工具
	- 官网：[https://ollama.com/](https://ollama.com/)
	- github：[https://github.com/ollama/ollama](https://github.com/ollama/ollama)
- Llama3：谷歌开源的大模型
- open-webui：非常不错的大模型webui，也就是界面展示
	- github：[https://github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)
### 3.2.2.  langchain
- LangChain 是一个用于开发由语言模型驱动的应用程序的框架。它使得应用程序能够：
	- 具有上下文感知能力：将语言模型连接到上下文来源（提示指令，少量的示例，需要回应的内容等）
	- 具有推理能力：依赖语言模型进行推理（根据提供的上下文如何回答，采取什么行动等）
- 这个框架由几个部分组成。
	- LangChain 库：Python 和 JavaScript 库。包含了各种组件的接口和集成，一个基本的运行时，用于将这些组件组合成链和代理，以及现成的链和代理的实现。
	- LangChain 模板：一系列易于部署的参考架构，用于各种任务。
	- LangServe：一个用于将 LangChain 链部署为 REST API 的库。
	- LangSmith：一个开发者平台，让你可以调试、测试、评估和监控基于任何 LLM 框架构建的链，并且与 LangChain 无缝集成。
- [Langchain Doc](https://python.langchain.com.cn/docs/)
- langchain是使用Python或者JS相关的框架
## 3.3.  主要部分
### 3.3.1.  Model以及其Input部分
- 作为ChatModel的部分，主要功能就是选择Model，并且提供相关的一些pipe管道。
  
  ```
  export class chatModel {
  
  model: Ollama | ChatOllama;
  
  private controller = new AbortController();
  
  modelWithTools?: Runnable<BaseLanguageModelInput, AIMessageChunk, ChatOllamaCallOptions>;
  tools?: { [key: string]: any };
  toolCallHandler?: (message: any) => void;
  
  prompt?: any;
  chain?: LLMChain;
  
  constructor(model: Ollama | ChatOllama) {
    this.model = model;
  }
  
  /**
     * 只有当model的类型为ChatOllama的时候，才可以有对应的工具可以进行绑定
     * @param tools
     */
  bindTools(tools: BindToolsInput[]) {
    if (this.model instanceof ChatOllama) {
      this.modelWithTools = this.model.bindTools(tools);
      this.tools = {};
  
      for (const tool of tools) {
        addObject(this.tools, (tool as Tool).name, tool)
      }
    }
  }
  
  invoke(input: any) {
    if (this.modelWithTools) {
      return this.modelWithTools.invoke(input);
    }
    return undefined;
  }
  
  async toolCalls(calls: ToolCall[]) {
    if (this.tools) {
      for (const toolCall of calls) {
        const selectedTool = this.tools[toolCall.name];
        const toolMessage = await selectedTool.invoke(toolCall);
        if (this.toolCallHandler) {
          this.toolCallHandler(toolMessage);
        }
      }
    }
  }
  
  setPrompt(prompt: any) {
    this.prompt = prompt;
  }
  
  createPrompt(prompt: any) {
    this.prompt = prompt;
    this.pipe();
  }
  
  createChain(prompt: any) {
    this.createPrompt(prompt);
    this.chain = new LLMChain({
      llm: this.model,
      prompt: this.prompt
    })
  }
  
  private pipe() {
    if (this.prompt) {
      this.prompt.pipe(this.model);
    }
  }
  
  }
  ```
### 3.3.2.  定义工具
- 以计算工具为例，首先需要定义工具的入参，并且对入参进行定义类型、定义描述。
- 参数的描述是用来定义参数如何被触发的。
- 然后定义的是工具内的具体处理方法。
- 定义完成了之后，需要用上述的model中的bindtool实现对应的方法绑定。
  
  ```
  const calculatorSchema = z.object({
    operation: z
        .enum(["add", "subtract", "multiply", "divide"])
        .describe("The type of operation to execute."),
    number1: z.number().describe("The first number to operate on."),
    number2: z.number().describe("The second number to operate on."),
  });
  
  export const calculatorTool = tool(
    async ({ operation, number1, number2 }) => {
        console.log(`operation,number1,number2`)
        // Functions must return strings
        if (operation === "add") {
            console.log(`add`)
            return `${number1 + number2}`;
        } else if (operation === "subtract") {
            console.log(`subtract`)
            return `${number1 - number2}`;
        } else if (operation === "multiply") {
            console.log(`multiply`)
            return `${number1 * number2}`;
        } else if (operation === "divide") {
            console.log(`divide`)
            return `${number1 / number2}`;
        } else {
            throw new Error("Invalid operation.");
        }
    },
    {
        name: "calculator",
        description: "Can perform mathematical operations.",
        schema: calculatorSchema,
    }
  );
  ```
### 3.3.3.  服务端聊天记录管理
- 服务端也需要对聊天记录进行管理，主要是对人和AI之间的对话session和每一条聊天的内容进行管理。我这边是使用的sqlite3来实现管理。下面就是存放具体聊天记录的表。
  
  ```
  CREATE TABLE IF NOT EXISTS chat_records (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        projectid TEXT NOT NULL,
        sessionid TEXT NOT NULL,
        chat_object_type TEXT NOT NULL,
        message TEXT NOT NULL,
        timestamp INTEGER NOT NULL
      )
  ```
- 可以用一个统一的service来对这个进行管理
  
  ```
  import Database from 'better-sqlite3';
  import path from 'path';
  import fs from 'fs';
  import { AIMessage, BaseMessage, HumanMessage, SystemMessage } from '@langchain/core/messages';
  
  /**
  * 聊天数据库表：
  * id：聊天单条记录的唯一值
  * projectid：项目ID
  * sessionid：session ID，一轮对话的唯一ID
  * chat_object_type：聊天对象 ai system human
  * message：聊天具体内容
  * timestamp：生成时间
  */
  const DEFAULT_DB_DIR = "db";
  
  export class ChatDatabase {
    private db: Database.Database;
    private dbPath: string;
  
    constructor(userid: string) {
        // 根据 userid 构造数据库文件路径
        this.dbPath = path.join(DEFAULT_DB_DIR, `${userid}.db`);
  
        // 确保 resources 目录存在
        if (!fs.existsSync(DEFAULT_DB_DIR)) {
            fs.mkdirSync(DEFAULT_DB_DIR);
        }
  
        // 创建或打开数据库
        this.db = new Database(this.dbPath);
        this.initialize();
    }
  
    private initialize() {
        // 创建聊天记录表
        this.createChatTable();
    }
  
    // 创建聊天记录表
    private createChatTable() {
        const stmt = this.db.prepare(`
      CREATE TABLE IF NOT EXISTS chat_records (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        projectid TEXT NOT NULL,
        sessionid TEXT NOT NULL,
        chat_object_type TEXT NOT NULL,
        message TEXT NOT NULL,
        timestamp INTEGER NOT NULL
      )
    `);
        stmt.run();
    }
  
    // 插入一条聊天记录
    public insertChatRecord(projectid: string, sessionid: string, chatObjectType: string, message: string) {
        const stmt = this.db.prepare(`
      INSERT INTO chat_records (projectid, sessionid, chat_object_type, message, timestamp) 
      VALUES (?, ?, ?, ?, ?)
    `);
        stmt.run(projectid, sessionid, chatObjectType, message, Date.now());
    }
  
    // 根据 projectid 和 sessionid 查询聊天记录
    public getChatRecordsByProjectAndSession(projectid: string, sessionid: string) {
        const stmt = this.db.prepare(`
      SELECT * FROM chat_records WHERE projectid = ? AND sessionid = ?
    `);
        return stmt.all(projectid, sessionid);
    }
  
    // 查询根据 projectid 获取所有 sessionid 和每个 sessionid 的第一条消息
    public getSessionDetails(projectid: string) {
        const stmt = this.db.prepare(`
      SELECT sessionid, 
             (SELECT message FROM chat_records WHERE sessionid = s.sessionid ORDER BY timestamp LIMIT 1) AS first_message 
      FROM chat_records s 
      WHERE projectid = ? 
      GROUP BY sessionid
    `);
        return stmt.all(projectid);
    }
  
    // 关闭数据库连接
    public close() {
        this.db.close();
    }
  }
  
  /**
  * 从chat数据库中获取messages并返回
  * @param userid 
  * @param projectid 
  * @param sessionid 
  * @returns 
  */
  export function getSessionFromDB(userid: string, projectid: string, sessionid: string) {
    const chatdb = new ChatDatabase(userid);
    const arr = chatdb.getChatRecordsByProjectAndSession(projectid, sessionid);
    const messages: BaseMessage[] = []
    for (const i in arr) {
        switch ((arr[i] as any).chat_object_type) {
            case 'ai':
                messages.push(new AIMessage((arr[i] as any).message));
            case 'human':
                messages.push(new HumanMessage((arr[i] as any).message));
            case 'system':
                messages.push(new SystemMessage((arr[i] as any).message));
        }
    }
    return messages;
  }
  ```
### 3.3.4.  Ant Design X
- Antd X是针对目前对话式大模型做的前端组件的抽象。
- 一般来说，chat式的模型对话主要分为两部分，一部分是chat list，另外一部分就是聊天的主要对话框。
- 这一部分作为左侧的chat list，其实很简单，就是对一个场景的列表的管理。
  
  ```
  <div className={styles.menu}>
        {/* 🌟 Logo */}
        {logoNode}
        {/* 🌟 添加会话 */}
        <Button
          onClick={onAddConversation}
          type="link"
          className={styles.addBtn}
          icon={<PlusOutlined />}
        >
          New Conversation
        </Button>
        {/* 🌟 会话管理 */}
        <Conversations
          items={conversationsItems}
          className={styles.conversations}
          activeKey={activeKey}
          onActiveChange={onConversationClick}
        />
      </div>
  ```
- 第二个部分就是主要的聊天框。聊天框可以分为两个部分，一个是消息的显示区，还有一个就是对话区。这里Antd X就封装了一个对象用于管理这个里面的逻辑，那就是agent。这里面可以去管理不同的多角色，也可以实现对多聊天session的管理
  
  ```
  const [agent] = useXAgent({
    request: async ({ message }, { onSuccess, onUpdate }) => {
      var textString = ''
      await caseApi.streamMemory(
        {
          userInput: message,
          memoryID,
          isNewMemory,
          caseID,
          userID: "test"
        },
        (text) => {
          const json = JSON.parse(text)
          console.log(json.memoryID)
  
          textString += json.content;
          if (json.status === 'INPROCESS') {
            onUpdate();
          } else {
  
            onSuccess(textString)
          }
        })
      setIsNewMemory(!isNewMemory)
    },
  });
  ```
- 上面定义了聊天记录怎么请求，怎么更新，消息怎么管理。那么下面就将对应的方法暴露出来。
  
  ```
  const { onRequest, messages, setMessages } = useXChat({
    agent,
  });
  ```
- 具体的前端组件那就是下图这样。
  
  ```
  <div className={styles.chat}>
        {/* 🌟 消息列表 */}
        <Bubble.List
          items={
            items.length > 0
              ? items
              : [
                {
                  content: placeholderNode,
                  variant: 'borderless'
                },
              ]
          }
          roles={roles}
          className={styles.messages}
        />
        {/* 🌟 提示词 */}
        <Prompts items={senderPromptsItems} onItemClick={onPromptsItemClick} />
        {/* 🌟 输入框 */}
        <Sender
          value={content}
          header={senderHeader}
          onSubmit={onSubmit}
          onChange={setContent}
          prefix={attachmentsNode}
          loading={agent.isRequesting()}
          className={styles.sender}
          actions={
            (_, info) => {
              const { SendButton, LoadingButton, ClearButton } = info.components;
  
              return (
                <Space size="small">
                  <Button icon={<ToolOutlined />} onClick={toolChat} />
                  {loading ? (
                    <LoadingButton type="default" icon={<Spin size="small" />} disabled />
                  ) : (
                    <SendButton type="primary" icon={<ArrowUpOutlined />} disabled={false} />
                  )}
                </Space>
              );
            }
          }
        />
      </div>
  ```
# 4.  MCP协议
## 4.1.  基础知识
### 4.1.1.  SSE
  
  [SSE](https://www.yuque.com/lijinhao-tk9dv/rhf8aa/um6f4303bphgpg4v)
## 4.2.  核心概念
  
  MCP 遵循一个 client-server 架构，其中：
- Hosts 是 LLM 应用（如 Claude Desktop 或 IDEs），它们发起连接
- Clients 在 host 应用中与 servers 保持 1:1 的连接
- Servers 为 clients 提供上下文、tools 和 prompts
  
  ![](../../assets/ai-practice/003_1746546073200-017393c8-9fd9-4be9-9914-3af15017adf3.png)
### 4.2.1.  MCP核心组件
- 协议层
	- 协议层处理消息框架、请求/响应链接和高级通信模式。
	  
	  ```
	  class Protocol<Request, Notification, Result> {
	   // 处理传入请求
	   setRequestHandler<T>(schema: T, handler: (request: T, extra: RequestHandlerExtra) => Promise<Result>): void
	  
	   // 处理传入通知
	   setNotificationHandler<T>(schema: T, handler: (notification: T) => Promise<void>): void
	  
	   // 发送请求并等待响应
	   request<T>(request: Request, schema: T, options?: RequestOptions): Promise<T>
	  
	   // 发送单向通知
	   notification(notification: Notification): Promise<void>
	  }
	  ```
	- 关键的 classes 包括：
		- Protocol
		- Client
		- Server
- 传输层
	- 传输层处理 clients 和 servers 之间的实际通信。MCP 支持多种传输机制：
	- **Stdio 传输**
		- 使用标准输入/输出进行通信
		- 适用于本地进程
	- **通过 HTTP 的 SSE 传输**
		- 使用服务器发送事件进行服务器到客户端的消息传递
		- 使用 HTTP POST 进行客户端到服务器的消息传递
- 所有传输都使用 JSON-RPC 2.0 进行消息交换。有关 Model Context Protocol 消息格式的详细信息，请参阅规范。
- 消息类型
	- MCP 具有以下主要类型的消息：
		- Requests 期望来自另一端的响应：
		  
		  ```
		  interface Request {
		  method: string;
		  params?: { ... };
		  }
		  ```
		- Results 是对请求的成功响应：
		  
		  ```
		  interface Result {
		  [key: string]: unknown;
		  }
		  ```
		- Errors 表示请求失败：
		  
		  ```
		  interface Error {
		  code: number;
		  message: string;
		  data?: unknown;
		  }
		  ```
		- Notifications 是不期望响应的单向消息：
		  
		  ```
		  interface Notification {
		  method: string;
		  params?: { ... };
		  }
		  ```
### 4.2.2.  通信生命周期
- 初始化
  
  ![](../../assets/ai-practice/004_1746547144517-fe2c1510-bd25-49cc-8643-4c1c2df13ed3.png)
- Client 发送包含协议版本和能力的 **initialize** 请求
- Server 以其协议版本和能力响应
- Client 发送 **initialized** 通知作为确认
- 开始正常消息交换
- 消息交换
	- 初始化后，支持以下模式：
		- **请求-响应**：客户端或服务器发送请求，另一方响应
		- **通知**：任一方发送单向消息
- 终止
	- 任一方可以终止连接：
		- 通过 **close()** 进行干净关闭
		- 传输断开
		- 错误条件
## 4.3.  MCP实现源码分析
### 4.3.1.  JavaScript-SDK分析
- Transport
	- MCP 客户端和服务器需要通信来完成数据的交互，而通信就需要一个通道，所以先看一下通道的实现。MCP 支持通过本地、SSE、等方式来通信，通过 Transport 实现了抽象。
	  
	  ```
	  interface Transport {
	  // 初始化通道
	  start(): Promise<void>;
	  // 发送信息或响应
	  send(message: JSONRPCMessage): Promise<void>;
	  
	  close(): Promise<void>;
	  
	  onclose?: () => void;
	  
	  onerror?: (error: Error) => void;
	  // 处理收到的请求或响应
	  onmessage?: (message: JSONRPCMessage) => void;
	  // 连接对应的回话 ID
	  sessionId?: string;
	  }
	  ```
	- Transport 可以用于客户端或服务端，只要实现了上面的方法就行。
	- 我们来看一个基于内存的通信管道的实现，类似 Unix 管道。
	  
	  ```
	  class InMemoryTransport implements Transport {
	  private _otherTransport?: InMemoryTransport;
	  private _messageQueue: JSONRPCMessage[] = [];
	  
	  onclose?: () => void;
	  onerror?: (error: Error) => void;
	  onmessage?: (message: JSONRPCMessage) => void;
	  sessionId?: string;
	  
	  static createLinkedPair(): [InMemoryTransport, InMemoryTransport] {
	   // 创建两个管道，互相关联
	   const clientTransport = new InMemoryTransport();
	   const serverTransport = new InMemoryTransport();
	   clientTransport._otherTransport = serverTransport;
	   serverTransport._otherTransport = clientTransport;
	   return [clientTransport, serverTransport];
	  }
	  // 初始化管道，如果之前已经存在数据，则消费
	  async start(): Promise<void> {
	   while (this._messageQueue.length > 0) {
	     const message = this._messageQueue.shift();
	     if (message) {
	       this.onmessage?.(message);
	     }
	   }
	  }
	  
	  async close(): Promise<void> {
	   const other = this._otherTransport;
	   this._otherTransport = undefined;
	   await other?.close();
	   this.onclose?.();
	  }
	  // 发送数据
	  async send(message: JSONRPCMessage): Promise<void> {
	   if (!this._otherTransport) {
	     throw new Error("Not connected");
	   }
	   // 如果还没有消费者，则先缓存
	   if (this._otherTransport.onmessage) {
	     this._otherTransport.onmessage(message);
	   } else {
	     this._otherTransport._messageQueue.push(message);
	   }
	  }
	  }
	  ```
	- 在实际场景中，我们一般使用 SSE 或 Websocket 来实现通信，下面看一下 Server SSE Transport的实现。
	  
	  ```
	  class SSEServerTransport implements Transport {
	  private _sseResponse?: ServerResponse;
	  private _sessionId: string;
	  
	  onclose?: () => void;
	  onerror?: (error: Error) => void;
	  // 上层设置
	  onmessage?: (message: JSONRPCMessage) => void;
	  
	  // 初始化时记录 SSE 连接对应的响应对象，以及用于通信的 endpoint 路由
	  constructor(
	   private _endpoint: string,
	   private res: ServerResponse,
	  ) {
	   this._sessionId = randomUUID();
	  }
	  
	  async start(): Promise<void> {
	   // 返回 text/event-stream 类型的响应头，表示这是一个 SSE 连接，后续可以基于这个连接进行数据推送
	   this.res.writeHead(200, {
	     "Content-Type": "text/event-stream",
	     "Cache-Control": "no-cache",
	     Connection: "keep-alive",
	   });
	  
	   // 返回 endpoint 信息，作为 POST 请求的 url 路径
	   this.res.write(
	     `event: endpoint\ndata: ${encodeURI(this._endpoint)}?sessionId=${this._sessionId}\n\n`,
	   );
	   // 记录 SSE 连接对应的响应对象
	   this._sseResponse = this.res;
	  }
	  
	  // 处理 POST 请求，解析请求体，将请求体并通过 SSE 响应对象把请求结果发送给客户端
	  async handlePostMessage(
	   req: IncomingMessage,
	   res: ServerResponse,
	   parsedBody?: unknown,
	  ): Promise<void> {
	   // 请求前置处理
	   let body: string | unknown;
	   try {
	     const ct = contentType.parse(req.headers["content-type"] ?? "");
	     if (ct.type !== "application/json") {
	       throw new Error(`Unsupported content-type: ${ct}`);
	     }
	  
	     body = parsedBody ?? await getRawBody(req, {
	       limit: MAXIMUM_MESSAGE_SIZE,
	       encoding: ct.parameters.charset ?? "utf-8",
	     });
	   } catch (error) {
	     res.writeHead(400).end(String(error));
	     this.onerror?.(error as Error);
	     return;
	   }
	  
	   try {
	     // 具体的处理逻辑
	     await this.handleMessage(typeof body === 'string' ? JSON.parse(body) : body);
	   } catch {
	     res.writeHead(400).end(`Invalid message: ${body}`);
	     return;
	   }
	   // 先回复 202 Accepted，表示请求已经被接受，后续处理逻辑由上层处理
	   res.writeHead(202).end("Accepted");
	  }
	  
	  async handleMessage(message: unknown): Promise<void> {
	   let parsedMessage: JSONRPCMessage;
	   // 解析请求，通知上层处理
	   try {
	     parsedMessage = JSONRPCMessageSchema.parse(message);
	   } catch (error) {
	     this.onerror?.(error as Error);
	     throw error;
	   }
	  
	   this.onmessage?.(parsedMessage);
	  }
	  
	  async send(message: JSONRPCMessage): Promise<void> {
	   this._sseResponse.write(
	     `event: message\ndata: ${JSON.stringify(message)}\n\n`,
	   );
	  }
	  
	  get sessionId(): string {
	   return this._sessionId;
	  }
	  }
	  ```
	- SSE 的处理过程如下。
		- 客户端发起 SSE 请求，服务器收到 SSE 请求时，记录对应的响应对象和设置通信路由，返回通信路由给客户端。
		- 客户端收到 SSE 通信路径后，后续通过 HTTP POST 请求到服务端返回的路由。
		- 服务端收到 HTTP Post 请求时，先返回 202 表示请求已被成功接收，然后通知上层，上册处理完毕后通过第一步保存的 SSE 响应对象推送处理结果给客户端。
- Protocol
	- Protocol 基于 Transport 实现了对请求和响应的封装，具体请求和响应的处理由上层的 Client 或 Server 执行。
	  
	  ```
	  export abstract class Protocol {
	  private _transport?: Transport;
	  private _requestMessageId = 0;
	  private _requestHandlers = new Map();
	  private _responseHandlers = new Map();
	  // 初始化实例，保存 transport，后续用 transport 和对象通信
	  async connect(transport: Transport): Promise<void> {
	   this._transport = transport;
	   this._transport.onmessage = (message) => {
	     // 根据 message 的类型，分别处理请求、响应、通知，因为该类会被 Clien 和 Server 继承
	     if (!("method" in message)) {
	       this._onresponse(message);
	     } else if ("id" in message) {
	       this._onrequest(message);
	     } else {
	       this._onnotification(message);
	     }
	   };
	  
	   await this._transport.start();
	  }
	  
	  private _onrequest(request: JSONRPCRequest): void {
	   const handler = this._requestHandlers.get(request.method) ?? this.fallbackRequestHandler;
	  
	   const extra = {
	     sessionId: this._transport?.sessionId,
	   };
	  
	   Promise.resolve()
	     .then(() => handler(request, extra)) // 处理请求
	     .then(
	       (result) => {
	         // 发送处理请求的结果
	         return this._transport?.send({
	           result,
	           jsonrpc: "2.0",
	           id: request.id,
	         });
	       })
	  }
	  private _onresponse(response: JSONRPCResponse | JSONRPCError): void {
	   const messageId = Number(response.id);
	   const handler = this._responseHandlers.get(messageId);
	   this._responseHandlers.delete(messageId);
	   handler(response);
	  }
	  
	  request<T extends ZodType<object>>(
	   request: SendRequestT,
	   resultSchema: T,
	   options?: RequestOptions,
	  ): Promise<z.infer<T>> {
	   return new Promise((resolve, reject) => {
	     // 请求 ID 递增
	     const messageId = this._requestMessageId++;
	     const jsonrpcRequest: JSONRPCRequest = {
	       ...request,
	       jsonrpc: "2.0",
	       id: messageId,
	     };
	  
	     // 设置请求和处理函数的映射，在 _onresponse 处理响应
	     this._responseHandlers.set(messageId, (response) => {
	       try {
	         const result = resultSchema.parse(response.result);
	         resolve(result);
	       } catch (error) {
	         reject(error);
	       }
	     });
	     // 发送请求
	     this._transport.send(jsonrpcRequest);
	   });
	  }
	  
	  // 注册路由和处理函数
	  setRequestHandler<
	   T extends ZodObject<{
	     method: ZodLiteral<string>;
	   }>,
	  >(
	   requestSchema: T,
	   handler: (
	     request: z.infer<T>,
	     extra: RequestHandlerExtra,
	   ) => SendResultT | Promise<SendResultT>,
	  ): void {
	   const method = requestSchema.shape.method.value;
	   // 存入 map 
	   this._requestHandlers.set(method, (request, extra) =>
	     Promise.resolve(handler(requestSchema.parse(request), extra)),
	   );
	  }
	  }
	  ```
- Server
	- Server 继承了 Protocol，本身处理了 InitializeRequestSchema 请求，用于返回服务端的元信息，接着看 Protocol。
	  
	  ```
	  class Server extends Protocol {
	  private _clientCapabilities?: ClientCapabilities;
	  private _clientVersion?: Implementation;
	  private _capabilities: ServerCapabilities;
	  private _instructions?: string;
	  
	  constructor(
	   private _serverInfo: Implementation,
	   options?: ServerOptions,
	  ) {
	   super(options);
	   // 支持的能力
	   this._capabilities = options?.capabilities ?? {};
	   this._instructions = options?.instructions;
	   // 注册初始化请求路由和处理函数，该请求用户获取服务端的一些元信息，比如支持的能力
	   this.setRequestHandler(InitializeRequestSchema, (request) =>
	     this._oninitialize(request),
	   );
	  }
	  
	  private async _oninitialize(
	   request: InitializeRequest,
	  ): Promise<InitializeResult> {
	   const requestedVersion = request.params.protocolVersion;
	  
	   this._clientCapabilities = request.params.capabilities;
	   this._clientVersion = request.params.clientInfo;
	  
	   return {
	     protocolVersion: SUPPORTED_PROTOCOL_VERSIONS.includes(requestedVersion)
	       ? requestedVersion
	       : LATEST_PROTOCOL_VERSION,
	     capabilities: this.getCapabilities(),
	     serverInfo: this._serverInfo,
	     ...(this._instructions && { instructions: this._instructions }),
	   };
	  }
	  
	  // 注册 Server 支持的能力，比如工具、Prompt
	  public registerCapabilities(capabilities: ServerCapabilities): void {
	   this._capabilities = mergeCapabilities(this._capabilities, capabilities);
	  }
	  }
	  ```
- MCP Server和Client
	- 通过前面的分析可以知道，已经实现了数据通信、路由注册和处理，请求和响应的封装，接着看 MCP Server 的实现，MCP Server 在之前的基础上实现了一系列对外的 API 和提供注册工具、Prompt 等能力。
	  
	  ```
	  export class McpServer {
	  public readonly server: Server;
	  
	  private _registeredTools = {};
	  
	  constructor(serverInfo: Implementation, options?: ServerOptions) {
	  private _registeredTools: { [name: string]: Tool } = {};
	  }
	  
	  async connect(transport: Transport): Promise<void> {
	   return await this.server.connect(transport);
	  }
	  
	  private setToolRequestHandlers() {
	   // 表示 Server 支持工具
	   this.server.registerCapabilities({
	     tools: {},
	   });
	   // 注册获取工具列表路由
	   this.server.setRequestHandler(
	     ListToolsRequestSchema,
	     (): ListToolsResult => ({
	       tools: Object.entries(this._registeredTools).map(
	         ([name, tool]): Tool => {
	           return {
	             name,
	             description: tool.description,
	             inputSchema: tool.inputSchema
	               ? (zodToJsonSchema(tool.inputSchema, {
	                   strictUnions: true,
	                 }) as Tool["inputSchema"])
	               : EMPTY_OBJECT_JSON_SCHEMA,
	           };
	         },
	       ),
	     }),
	   );
	   // 注册调用工具路由
	   this.server.setRequestHandler(
	     CallToolRequestSchema,
	     async (request, extra): Promise<CallToolResult> => {
	       // 获取对应的工具
	       const tool = this._registeredTools[request.params.name];
	       const parseResult = await tool.inputSchema.safeParseAsync(
	         request.params.arguments,
	       );
	       // 解析参数
	       const args = parseResult.data;
	       const cb = tool.callback as ToolCallback<ZodRawShape>;
	       return await Promise.resolve(cb(args, extra));
	     },
	   );
	  }
	  // 注册工具，name为工具名，description为工具描述，paramsSchema为参数的zod schema，cb为工具的回调函数
	  tool(name: string, ...rest: unknown[]): void {
	   if (this._registeredTools[name]) {
	     throw new Error(`Tool ${name} is already registered`);
	   }
	  
	   let description;
	   if (typeof rest[0] === "string") {
	     description = rest.shift() as string;
	   }
	  
	   let paramsSchema;
	   if (rest.length > 1) {
	     paramsSchema = rest.shift() as ZodRawShape;
	   }
	  
	   const cb = rest[0];
	   // 记录工具信息
	   this._registeredTools[name] = {
	     description,
	     inputSchema:
	       paramsSchema === undefined ? undefined : z.object(paramsSchema),
	     callback: cb,
	   };
	   // 给 MCP Server 注册路由，这样就可以处理客户端的工具相关请求
	   this.setToolRequestHandlers();
	  }
	  }
	  ```
	- MCP Server 主要提供了一些 API 方便用户注册工具、Prompt 等，如果注册了相关的能力，那么 MCP Server 就会注册对应的路由，这样客户端就可以访问这些路由获取相关能力。
- Client
	- Client 继承了 Protocol 并通过 Transport 实现和 MCP Server 的通信 。
	  
	  ```
	  export class Client extends Protocol {
	  private _serverCapabilities?: ServerCapabilities;
	  private _serverVersion?: Implementation;
	  private _capabilities: ClientCapabilities;
	  private _instructions?: string;
	  
	  constructor(
	   private _clientInfo: Implementation,
	   options?: ClientOptions,
	  ) {
	   super(options);
	   // 客户端支持的能力
	   this._capabilities = options?.capabilities ?? {};
	  }
	  
	  public registerCapabilities(capabilities: ClientCapabilities): void {
	   this._capabilities = mergeCapabilities(this._capabilities, capabilities);
	  }
	  
	  override async connect(transport: Transport): Promise<void> {
	   // 建立和服务器的连接和身份验证，由 Transport 实现提供
	   await super.connect(transport);
	  
	   try {
	     // 发送初始化请求获取服务器元信息，比如支持的能力
	     const result = await this.request(
	       {
	         method: "initialize",
	         params: {
	           protocolVersion: LATEST_PROTOCOL_VERSION,
	           capabilities: this._capabilities,
	           clientInfo: this._clientInfo,
	         },
	       },
	       InitializeResultSchema,
	     );
	  
	     if (result === undefined) {
	       throw new Error(`Server sent invalid initialize result: ${result}`);
	     }
	  
	     if (!SUPPORTED_PROTOCOL_VERSIONS.includes(result.protocolVersion)) {
	       throw new Error(
	         `Server's protocol version is not supported: ${result.protocolVersion}`,
	       );
	     }
	  
	     this._serverCapabilities = result.capabilities;
	     this._serverVersion = result.serverInfo;
	  
	     this._instructions = result.instructions;
	  
	     await this.notification({
	       method: "notifications/initialized",
	     });
	   } catch (error) {
	     // Disconnect if initialization fails.
	     void this.close();
	     throw error;
	   }
	  }
	  
	  // 调用工具
	  async callTool(
	   params: CallToolRequest["params"],
	   resultSchema,
	   options?: RequestOptions,
	  ) {
	   return this.request(
	     { method: "tools/call", params },
	     resultSchema,
	     options,
	   );
	  }
	  // 获取工具列表
	  async listTools(
	   params?: ListToolsRequest["params"],
	   options?: RequestOptions,
	  ) {
	   return this.request(
	     { method: "tools/list", params },
	     ListToolsResultSchema,
	     options,
	   );
	  }
	  
	  }
	  ```
	- Client 封装了 MCP 协议定义的一系列 API，比如获取工具、Prompt 列表，调用工具等。下面是 MCP 客户端和服务器一次请求的通信过程。
- 参考文章：[https://zhuanlan.zhihu.com/p/1889258896595611956](https://zhuanlan.zhihu.com/p/1889258896595611956)
# 5.  AI Infra
## 5.1.  Ollama部署开源大模型
- Ollama：一款可以让你在本地快速搭建大模型的工具
	- 官网：[https://ollama.com/](https://ollama.com/)
	- github：[https://github.com/ollama/ollama](https://github.com/ollama/ollama)
- Llama3：谷歌开源的大模型
- open-webui：非常不错的大模型webui，也就是界面展示
	- github：[https://github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)
### 5.1.1.  安装Ollama
- 部署ollama非常简单直接输入：
  
  ```
  curl -fsSL https://ollama.com/install.sh | sh
  ```
### 5.1.2.  部署Llama3 大模型
- 我们可以通过官网开源的大模型，选择对应自己需要的大模型来使用
	- 官网：[https://ollama.com/library](https://ollama.com/library)
- 我们可以通过官网查看适合自己服务器GPU大小的模型，点击想要下载的模型之后右侧会有对应的代码，直接在服务器上面下载模型即可，模型的默认安装位置为 ”/usr/share/ollama/.ollama/models“。
### 5.1.3.  部署open-webui
- open-webui是使用docker来进行部署的。
- 执行以下docker命令来拉取并运行open-webui：
  
  ```
  docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.nju.edu.cn/open-webui/open-webui:main
  ```
- 之后访问服务器的3000端口，就可以访问到我们的UI界面了。这样我们就部署好了大语言模型以及UI界面。
- 为使外网环境能够访问到服务，需要对HOST进行配置。
- 打开配置文件：vim /etc/systemd/system/ollama.service，根据情况修改变量Environment：
	- 服务器环境下：Environment="OLLAMA_HOST=0.0.0.0:11434"
	- 虚拟机环境下：Environment="OLLAMA_HOST=服务器内网IP地址:11434"
- 启动服务
	- 启动服务的命令：ollama serve
- 如果已经启动了ollama，那么使用linux的对应的重启服务的操作就可以
- 验证一下 [http://ip：11434](http://ip：11434) 地址是否会返回 Ollama is running 字段就可以了。
- 页面加载完成后（这个过程可能需要一些时间），新注册一个账号并登录。
- 登录之后，点击页面顶端的齿轮⚙图标进入设置：
	- 侧边导航栏-连接，若“Ollama 基础 URL”这一项为http://ip:11434，则表示ollama服务正常且连接成功；如果是空的，则需要回头检查一下ollama服务了
	- 其它的项目根据需要设置即可
- 源码：[https://github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)
# 6.  实践应用
## 6.1.  智能语言项目（AI-Hotline）
- 这是一个AI智能热线系统，主要功能是提供语音交互的AI客服服务，支持语音识别、AI对话和语音合成的完整流程。
### 6.1.1.  项目架构
- 前端部分 (front/)
- 技术栈: React + Vite + TailwindCSS
- 核心功能:
	- 流程设计器 (FlowDesigner.jsx) - 可视化设计对话流程
	- 多语言支持 (中文、英文、日文)
	- 暗黑/明亮主题切换
	- 基于ReactFlow的节点编辑器
- 服务端部分 (server/)
- 技术栈: Python + FastAPI/WebSocket
- 核心模块:
	- src/api/ - API接口和WebSocket服务
	- src/audio/ - 音频处理（录音、监听）
	- src/execute/ - 核心执行逻辑（语音转文本、AI对话、文本转语音）
	- src/tts/ - 文本转语音服务
- 数据存储: SQLite数据库存储对话记录
- 核心功能模块：
	- 语音识别:
		- audio_listener.py - 音频监听器
		- realtime_whisper.py - 实时Whisper语音识别
		- audio_to_text.py - 音频转文本
	- AI对话:
		- ollama_client.py - Ollama大模型客户端
		- ai_chat_handler.py - AI聊天处理器
	- 语音合成:
		- text_to_speech.py - 文本转语音
		- edge_tts_play.py - Edge TTS播放
### 6.1.2.  关键点解析
- 代码实现流程：
  
  ```
  def process_audio_file(self, audio_file):
    # 1. 音频转录
    transcription = self.audio_processor.transcribe_audio(audio_file)
  
    # 2. 记录用户消息到API
    self._call_conversation_api("human", transcription)
  
    # 3. AI模型处理
    response, _ = self.ollama_client.invoke(transcription)
  
    # 4. 记录AI回复到API
    self._call_conversation_api("assistant", response.content)
  
    # 5. 生成语音回复
    audio_response_path = self.text_to_audio(response.content)
  
    return transcription, response.content, audio_response_path
  ```
#### 6.1.2.1.   AudioChat - 音频聊天核心模块
- **位置**: server/src/execute/audio_chat.py
- **核心功能**
  
  这是整个系统的**协调中心**，负责串联音频处理的完整流程。
- **架构设计**
  
  ```
  AudioChat
  ├── AudioToText (语音识别)
  ├── OllamaClient (AI对话)
  ├── TextToSpeech (语音合成)
  ├── DatabaseManager (数据存储)
  └── 工具系统集成
  ```
- **关键特性**
- **初始化配置**
	- **会话管理**: 自动生成UUID会话ID
	- **组件集成**: 统一初始化所有子模块
	- **工具加载**: 自动扫描并加载工具文件
	- **参数配置**: 支持模型、温度、系统提示等配置
- **文本清理系统**
  
  ```
  def clean_text_for_tts(self, text):
    # 删除Markdown代码块
    text = re.sub(r'```[\s\S]*?```', '', text)
    # 删除特殊字符，保留基本标点
    text = re.sub(r'[^\w\s\.,;:!?，。；：！？、]', '', text)
    # 规范化空格和换行
    return text.strip()
  ```
- **完整处理流程**
  
  ```
  def process_audio_file(self, audio_file):
    # 1. 音频转录
    transcription = self.audio_processor.transcribe_audio(audio_file)
    
    # 2. 记录用户消息到API
    self._call_conversation_api("human", transcription)
    
    # 3. AI模型处理
    response, _ = self.ollama_client.invoke(transcription)
    
    # 4. 记录AI回复到API
    self._call_conversation_api("assistant", response.content)
    
    # 5. 生成语音回复
    audio_response_path = self.text_to_audio(response.content)
    
    return transcription, response.content, audio_response_path
  ```
- **API集成**
	- **WebSocket通信**: 通过HTTP POST发送消息到WebSocket服务
	- **实时广播**: 将对话内容实时推送到前端界面
	- **错误处理**: 完善的异常捕获和日志记录
#### 6.1.2.2.  OllamaClient - AI模型客户端
- **位置**: server/src/execute/ollama_client.py
- **核心功能**
  
  基于LangChain的Ollama本地大模型客户端，支持工具调用和对话管理。
- **架构设计**
  
  ```
  OllamaClient
  ├── ToolManager (工具管理)
  ├── DatabaseManager (数据持久化)
  ├── ChatOllama (LangChain集成)
  └── 会话历史管理
  ```
- **关键特性**
- **工具管理系统**
  
  ```
  class ToolManager:
    def __init__(self):
        self.tools = {}
    
    def load_tools_from_file(self, file_path):
        # 动态加载Python文件中的工具
        # 支持available_tools列表或装饰器识别
        
    def bind_all_tools(self):
        # 将所有工具绑定到LLM
        self.llm = self.llm.bind_tools(tools_list)
  ```
- **对话历史管理**
	- **数据库持久化**: 所有对话自动存储到SQLite
	- **会话恢复**: 支持根据session_id恢复历史对话
	- **消息类型**: 支持System、Human、AI三种消息类型
	- **工具调用记录**: 详细记录工具调用的输入输出
- **智能调用流程**
  
  ```
  def invoke(self, query=None, tools=None, execute_tools=True):
    # 1. 存储用户查询
    human_message_id = self._store_message("human", query)
    
    # 2. 调用模型获取响应
    ai_msg = self.llm.invoke(self.messages)
    
    # 3. 处理工具调用
    if execute_tools and ai_msg.tool_calls:
        for tool_call in ai_msg.tool_calls:
            tool_msg = selected_tool.invoke(tool_call)
            # 存储工具调用结果
            self._store_tool_call(...)
    
    # 4. 发送到监控接口
    self._send_message_to_monitor(ai_msg.content, "assistant")
    
    return ai_msg, tool_results
  ```
- **会话管理功能**
	- **会话切换**: switch_session(session_id)
	- **会话摘要**: get_session_summary()
	- **会话删除**: _delete_session(session_id)
	- **历史查询**: get_conversation_history(limit)
#### 6.1.2.3.  AudioRecorder - 音频录制系统
- **位置**: server/src/audio/recorder.py
- **核心功能**
  
  提供完整的音频录制、监听和流处理功能。
- **架构设计**
  
  ```
  AudioRecorder (基类)
  ├── MicrophoneMonitor (麦克风监听)
  └── AudioStreamMonitor (音频流监控)
  ```
- **关键特性**
- **AudioRecorder基类**
	- **基础录音**: 标准的录音开始/停止/保存功能
	- **格式支持**: 支持多种采样率、声道、音频格式
	- **缓冲管理**: 内存中的音频数据缓冲
	- **上下文管理**: 支持with语句自动资源清理
- **MicrophoneMonitor智能监听**
  
  ```
  def start_monitoring(self, max_duration=60):
    while True:
        audio_data = self.stream.read(self.chunk_size)
        current_is_silent = self._is_silent(audio_data)
        
        if not current_is_silent:
            # 检测到声音，开始录音
            if not self.is_recording:
                self.is_recording = True
                logger.info("检测到声音，开始录音...")
        
        elif self.is_recording:
            # 检查静音持续时间
            if (time.time() - self.silent_start_time) >= self.silence_duration:
                logger.info("检测到静音，保存录音...")
                self._save_recording()
  ```
  
  **智能特性**:
- **静音检测**: 基于音量阈值的智能静音判断
- **自动分割**: 根据静音持续时间自动保存录音段
- **回调机制**: 录音完成后自动触发处理回调
- **时长限制**: 防止录音过长的保护机制
  
  **AudioStreamMonitor流处理**
- **多线程处理**: 录音和处理分离
- **队列缓冲**: 使用队列进行音频数据传递
- **外部流支持**: 支持外部音频流源
- **实时处理**: 边录音边处理的能力
#### 6.1.2.4.  TextToSpeech - 语音合成模块
- **位置**: server/src/execute/text_to_speech.py
- **核心功能**
  
  基于Edge TTS的文本转语音系统，支持多种语音和播放方式。
- **关键特性**
- **Edge TTS集成**
  
  ```
  def text_to_speech(self, text, play=True, save_path=None):
    # 调用edge-tts命令行工具
    process = subprocess.Popen(
        f'edge-tts --voice "{self.voice}" --text "{text}" '
        f'--write-media "{output_file}" --rate={self.rate} --volume={self.volume}',
        shell=True
    )
    process.wait()
    
    if play:
        self.play_audio(output_file)
  ```
- **灵活播放系统**
	- **pygame播放**: 内置pygame音频播放
	- **系统播放器**: 支持调用系统默认播放器
	- **同步播放**: 等待音频播放完成再继续
- **语音配置**
	- **多语音支持**: 支持Edge TTS的所有语音
	- **参数调节**: 语速、音量可调
	- **中文优化**: 默认使用中文神经语音
#### 6.1.2.5.  DatabaseManager - 数据库管理
- **位置**: server/src/execute/db_manager.py
- **核心功能**
  
  SQLite数据库的完整管理系统，支持对话、工具调用的持久化存储。
- **数据库设计**
- **表结构设计**
  
  ```
  -- 会话表
  CREATE TABLE sessions (
    session_id TEXT PRIMARY KEY,
    model TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );
  
  -- 消息表
  CREATE TABLE messages (
    message_id TEXT PRIMARY KEY,
    session_id TEXT,
    role TEXT,  -- system/human/assistant
    content TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (session_id) REFERENCES sessions (session_id)
  );
  
  -- 工具调用表
  CREATE TABLE tool_calls (
    call_id TEXT PRIMARY KEY,
    message_id TEXT,
    tool_name TEXT,
    input_args TEXT,
    output TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (message_id) REFERENCES messages (message_id)
  );
  ```
- **核心方法**
  
  ```
  def store_message(self, session_id, role, content, message_id=None):
    # 存储消息并更新会话时间戳
    
  def get_conversation_history(self, session_id, limit=None):
    # 按时间顺序获取对话历史
    
  def store_tool_call(self, message_id, tool_name, input_args, output):
    # 记录工具调用详情
  ```
#### 6.1.2.6.  WebSocket服务系统
- **位置**: server/src/api/ws/
- **核心功能**
  
  实时WebSocket通信系统，支持多客户端连接和消息广播。
- **架构设计**
  
  ```
  WebSocketServer
  ├── ConnectionManager (连接管理)
  ├── MessageData (消息模型)
  └── 广播系统
  ```
- **关键特性**
- **ConnectionManager连接池**
  
  ```
  class ConnectionManager:
    def __init__(self):
        self.active_connections: Set[WebSocket] = set()
        self._lock = asyncio.Lock()  # 线程安全
    
    async def broadcast(self, message):
        # 异步广播到所有连接
        await asyncio.gather(
            *[connection.send_text(message) for connection in self.active_connections]
        )
  ```
- **消息处理流程**
  
  ```
  @app.post("/send_message")
  async def send_message(message: MessageData):
    broadcast_data = {
        "content": message.content,
        "type": "user" if message.role in ["user", "human"] else "ai",
        "session_id": message.session_id,
        "timestamp": datetime.now().isoformat()
    }
    
    await manager.broadcast(broadcast_data)
  ```
  
  **实时特性**
- **自动重连**: 前端支持WebSocket断线重连
- **消息格式化**: 统一的JSON消息格式
- **错误处理**: 完善的异常捕获和日志记录
- **并发安全**: 使用asyncio.Lock保证线程安全
#### 6.1.2.7.  监听器系统
- **位置**: server/src/audio/monitor.py
- **核心功能**
  
  音频监听的高级封装，支持自动处理和进程管理。
- **关键特性**
- **自动处理流程**
  
  ```
  def on_recording_saved(filepath: str) -> None:
    global current_session_id
    logger.info(f"新录音已保存: {filepath}, 会话ID: {current_session_id}")
    # 自动启动处理进程
    start_processing_audio(filepath, current_session_id)
  
  def start_processing_audio(audio_filepath: str, session_id: str):
    # 构建处理命令
    cmd = [
        sys.executable,
        "src/execute/audio_chat_cli.py",
        "--file", audio_filepath,
        "--session-id", session_id
    ]
    
    # 非阻塞启动子进程
    process = subprocess.Popen(cmd, ...)
  ```
  
  **会话管理**
- **UUID生成**: 每次监听创建新的会话ID
- **进程隔离**: 每个音频文件独立进程处理
- **参数传递**: 会话ID在进程间传递
#### 6.1.2.8.  工具系统
- **位置**: server/src/execute/tools.py
- **预置工具**
  
  ```
  @tool
  def add(a: int, b: int) -> int:
    """将两个数字相加。"""
    return a + b
  
  @tool
  def search_knowledge(query: str) -> str:
    """搜索知识库，查找与查询相关的信息。"""
    # 知识库查询逻辑
  
  @tool
  def transcribe_audio(file_path: str) -> str:
    """转录音频文件为文本。"""
    processor = AudioToText()
    return processor.transcribe_audio(file_path)
  ```
## 6.2.  智能法律项目（AI-Law）
- LLW（法律+AI）项目是一个综合性的法律智能化应用系统，采用前后端分离架构，包含数据处理、智能对话、案例管理等核心功能。
### 6.2.1.  项目架构
  
  **llw-server** - Java后端服务
- **技术栈**：Spring Boot 3.4.0 + Java 17
- **核心依赖**：
	- **LangChain4j 0.36.0**：大语言模型集成框架
	- **Ollama**：本地大模型部署
	- **OpenAI**：云端AI服务支持
	- **Milvus**：向量数据库（相似性搜索）
	- **Neo4j**：图数据库（知识图谱）
	- **PostgreSQL + MongoDB**：混合数据存储
	- **Redis**：缓存服务
	- **Apache Tika + PDFBox**：文档处理
	  
	  **核心服务分析**：
- **LLMModelService**：大语言模型服务
	- 支持流式对话输出
	- 多模型切换（Ollama/OpenAI）
	- 记忆管理和上下文维护
- **AiStreamController**：AI对话控制器
	- RESTful API接口
	- 实时流式响应
	- 多会话管理
- **FileService**：文件管理服务
	- 文档上传与存储
	- 元数据管理
	- 文件格式转换
- **CaseService & ChatCollectionService**：
	- 案例数据管理
	- 对话历史存储
	- 智能检索功能
	  
	  **RAG架构特点**：
- **检索增强生成**：结合向量检索和大模型生成
- **多模态嵌入**：支持中英文语义理解
- **工具调用**：集成计算器等外部工具
  
  **llw-front** - React前端应用
- **技术栈**：React 18 + Ant Design 5
- **核心依赖**：
	- **@ant-design/x**：AI组件库
	- **antd-style**：样式解决方案
	- **axios**：HTTP客户端
	- **react-router-dom**：路由管理
	- **markdown-it**：Markdown渲染
	  
	  **主要组件**：
- **DataList.jsx**：案例数据列表展示
	- 搜索功能
	- 卡片式布局
	- 路由导航
- **BaseCasePage.jsx**：案例详情页面
- **MarkdownRender.jsx**：Markdown内容渲染器
- **代理配置**：setupProxy.js实现开发环境API代理
  
  **前端特点**：
- 现代化UI设计（Ant Design）
- 响应式布局
- AI对话界面集成
- 案例管理系统
### 6.2.2.  关键点解析
#### 6.2.2.1.  LLMModelService - 大语言模型服务核心
  
  **模型初始化机制**
  
  ```
  // 懒加载模式 - 只在需要时创建模型实例
  private String chat(String value) {
    if (model == null) {
        model = OllamaChatModel.builder()
                .baseUrl(String.format("http://%s:%d", host, port))
                .modelName(modelName)
                .temperature(TEMPEARATURE)  // 0.2 - 平衡创造性和准确性
                .build();
    }
    return model.generate(value);
  }
  ```
  
  **实现特点**：
- **懒加载策略**：避免启动时的资源消耗
- **配置化管理**：通过@Value注解动态获取配置
- **温度控制**：0.2的温度设置，确保回答的准确性
  
  **流式对话处理机制**
  
  ```
  private void streamChat(String value, LlwStreamingResponseHandler handler) {
    if (streamModel == null) {
        streamModel = OllamaStreamingChatModel.builder()
                .baseUrl(String.format("http://%s:%d", host, port))
                .modelName(modelName)
                .temperature(TEMPEARATURE)
                .build();
    }
    streamModel.generate(value, handler);  // 异步流式生成
  }
  ```
  
  **核心流程**：
- **模型检查**：检查流式模型是否已初始化
- **动态创建**：根据配置动态创建Ollama流式模型
- **异步处理**：通过Handler实现流式响应
  
  **多模态输入处理**
  
  ```
  @Override
  public void webStreamChat(AiUserInput value, ResponseBodyEmitter emitter) {
    List<Content> contents = new ArrayList<>();
    
    // 处理图片附件
    List<FileEntity> fileEntities = fileService.selectFileListByFileids(value.getImages());
    for (FileEntity file : fileEntities) {
        contents.add(new ImageContent(
            Paths.get(fileService.getFileAbsolutePath(file.getPath())).toUri()
        ));
    }
    
    // 添加文本内容
    contents.add(new TextContent(value.getChat()));
    
    streamChat(contents, new LlwStreamingResponseHandler(emitter));
  }
  ```
  
  **多模态支持**：
- **图片处理**：支持多张图片输入
- **文本处理**：结合文本和图片内容
- **统一接口**：Content接口统一处理不同类型输入
  
  ```
  // 懒加载模式 - 只在需要时创建模型实例
  private String chat(String value) {
    if (model == null) {
        model = OllamaChatModel.builder()
                .baseUrl(String.format("http://%s:%d", host, port))
                .modelName(modelName)
                .temperature(TEMPEARATURE)  // 0.2 - 平衡创造性和准确性
                .build();
    }
    return model.generate(value);
  }
  ```
  
  ```
  private void streamChat(String value, LlwStreamingResponseHandler handler) {
    if (streamModel == null) {
        streamModel = OllamaStreamingChatModel.builder()
                .baseUrl(String.format("http://%s:%d", host, port))
                .modelName(modelName)
                .temperature(TEMPEARATURE)
                .build();
    }
    streamModel.generate(value, handler);  // 异步流式生成
  }
  ```
  
  ```
  @Override
  public void webStreamChat(AiUserInput value, ResponseBodyEmitter emitter) {
    List<Content> contents = new ArrayList<>();
    
    // 处理图片附件
    List<FileEntity> fileEntities = fileService.selectFileListByFileids(value.getImages());
    for (FileEntity file : fileEntities) {
        contents.add(new ImageContent(
            Paths.get(fileService.getFileAbsolutePath(file.getPath())).toUri()
        ));
    }
    
    // 添加文本内容
    contents.add(new TextContent(value.getChat()));
    
    streamChat(contents, new LlwStreamingResponseHandler(emitter));
  }
  ```
  
  **对话记忆管理机制**
  
  ```
  LlwChatMemory getMemory(String memoryID) {
    LlwChatMemory memory = new LlwChatMemory(memoryID);
    
    // 设置系统提示词 - 律师助理角色定义
    SystemMessage systemMessage = SystemMessage.from(
        "你是一名律师助理。需要根据法律法规和给出的案件信息为律师给出对应的建议。\n" +
        "现提出如下要求：\n" +
        "1. 建议需要贴近提供的事实\n" +
        "2. 法律条款引用恰当，引用的法律条款必须在文书中明确提及。" +
        "3. 对材料中涉及的人称输出准确，且前后保持一致"
    );
    memory.getChatMemory().add(systemMessage);
    
    // 从数据库恢复历史对话
    List<ChatBaseCollectionEntity> list = chatCollectionService.queryByMemoryid(memoryID);
    for (ChatBaseCollectionEntity entity : list) {
        if (entity.getRole().equals(LlwRoleEnum.USER.getValue())) {
            memory.getChatMemory().add(new UserMessage(entity.getContent()));
        } else if (entity.getRole().equals(LlwRoleEnum.ASSISTANT.getValue())) {
            memory.getChatMemory().add(new AiMessage(entity.getContent()));
        }
    }
    
    return memory;
  }
  ```
  
  **记忆管理特点**：
- **角色定义**：通过SystemMessage定义AI助理的专业角色
- **历史恢复**：从数据库恢复完整对话历史
- **角色区分**：USER和ASSISTANT消息分别处理
- **上下文保持**：确保对话连贯性
  
  **缓存与持久化策略**
  
  ```
  LlwChatMemory getMemoryFromCache(String memoryID) {
    // 1. 先从内存池获取
    LlwChatMemory memory = pool.get(memoryID);
    
    if (memory != null) {
        return memory;  // 缓存命中
    }
    
    // 2. 缓存未命中，从数据库加载
    return getMemory(memoryID);
  }
  ```
  
  **缓存策略**：
- **两级存储**：内存池(LlwMemoryPool) + 数据库持久化
- **懒加载**：需要时才从数据库加载
- **性能优化**：减少数据库访问频次
  
  **案例上下文注入**
  
  ```
  if (request.getCaseID() != null) {
    CaseBaseCollectionEntity caseBaseCollectionEntity = caseService.getBaseCaseById(request.getCaseID());
    
    if (caseBaseCollectionEntity != null) {
        // 将案例内容注入到用户输入前
        input = "当前的文书如下：\n" +
                caseBaseCollectionEntity.getContent() +
                request.getUserInput();
        
        memory.getChatMemory().add(new UserMessage(input));
    }
  }
  ```
  
  **上下文增强**：
- **案例关联**：自动加载相关案例内容
- **上下文拼接**：将案例内容与用户问题结合
- **智能回答**：基于具体案例提供专业建议
#### 6.2.2.2.  对话记忆管理机制
  
  **记忆获取与缓存策略**
  
  ```
  LlwChatMemory getMemory(String memoryID) {
    LlwChatMemory memory = new LlwChatMemory(memoryID);
    
    // 添加系统提示词 - 定义AI助手角色
    SystemMessage systemMessage = SystemMessage.from(
        "你是一名律师助理。需要根据法律法规和给出的案件信息为律师给出对应的建议。\n" +
        "现提出如下要求：\n" +
        "1. 建议需要贴近提供的事实\n" +
        "2. 法律条款引用恰当，引用的法律条款必须在文书中明确提及。" +
        "3. 对材料中涉及的人称输出准确，且前后保持一致"
    );
    memory.getChatMemory().add(systemMessage);
    
    // 从数据库恢复历史对话
    List<ChatBaseCollectionEntity> list = chatCollectionService.queryByMemoryid(memoryID);
    for (ChatBaseCollectionEntity entity : list) {
        if (entity.getRole().equals(LlwRoleEnum.USER.getValue())) {
            memory.getChatMemory().add(new UserMessage(entity.getContent()));
        } else if (entity.getRole().equals(LlwRoleEnum.ASSISTANT.getValue())) {
            memory.getChatMemory().add(new AiMessage(entity.getContent()));
        }
    }
    
    return memory;
  }
  ```
  
  **多层缓存架构**
  
  ```
  LlwChatMemory getMemoryFromCache(String memoryID) {
    // 1. 优先从内存池获取
    LlwChatMemory memory = pool.get(memoryID);
    
    if (memory != null) {
        return memory;  // 命中缓存，直接返回
    }
    
    // 2. 缓存未命中，从数据库重建
    return getMemory(memoryID);
  }
  ```
  
  **缓存策略**：
- **L1缓存**：内存池LlwMemoryPool，快速访问
- **L2缓存**：数据库持久化存储
- **懒加载**：按需加载对话历史
  
  **案例上下文注入机制**
  
  ```
  if (request.getCaseID() != null) {
    CaseBaseCollectionEntity caseBaseCollectionEntity = caseService.getBaseCaseById(request.getCaseID());
    
    if (caseBaseCollectionEntity != null) {
        // 将案例内容作为上下文注入
        input = "当前的文书如下：\n" +
                caseBaseCollectionEntity.getContent() +
                request.getUserInput();
        
        memory.getChatMemory().add(new UserMessage(input));
    }
  }
  ```
  
  **上下文增强**：
- **案例绑定**：自动加载相关法律案例
- **上下文融合**：将案例内容与用户问题结合
- **智能提示**：基于具体案例提供针对性建议
#### 6.2.2.3.  向量嵌入存储实现机制
  
  **嵌入模型初始化**
  
  ```
  public LlwEmbeddingStore(String host, Integer port, String collection) {
    // 使用BGE-Small-Zh中文嵌入模型
    embeddingModel = new BgeSmallZhEmbeddingModel();
    
    // 配置Milvus向量数据库
    embeddingStore = MilvusEmbeddingStore.builder()
            .host(host)
            .port(port)
            .collectionName(collection)
            .dimension(embeddingModel.dimension())  // 自动获取模型维度
            .build();
  }
  ```
  
  **技术选型**：
- **BGE-Small-Zh**：专为中文优化的嵌入模型
- **Milvus**：高性能向量数据库
- **自动维度**：模型维度自适应
  
  **文本向量化流程**
  
  ```
  public String addText(String content) {
    // 1. 文本分段
    TextSegment segment = TextSegment.from(content);
    
    // 2. 生成向量嵌入
    Embedding embedding = embeddingModel.embed(segment).content();
    
    // 3. 存储到向量数据库
    return embeddingStore.add(embedding, segment);
  }
  ```
  
  **处理流程**：
- **文本分段**：将长文本切分为合适的片段
- **向量化**：使用BGE模型生成768维向量
- **持久化**：存储到Milvus集合中
- **返回ID**：返回唯一标识符
  
  **语义检索机制**
  
  ```
  public List<EmbeddingMatch<TextSegment>> queryEmbedding(String content, int max_result) {
    // 1. 查询文本向量化
    Embedding queryEmbedding = embeddingModel.embed(content).content();
    
    // 2. 相似度检索
    List<EmbeddingMatch<TextSegment>> relevant = 
        embeddingStore.findRelevant(queryEmbedding, max_result);
    
    return relevant;
  }
  ```
  
  **检索策略**：
- **相似度计算**：余弦相似度匹配
- **Top-K检索**：默认返回5个最相关结果
- **阈值过滤**：可配置相似度阈值
  
  ```
  LlwChatMemory getMemory(String memoryID) {
    LlwChatMemory memory = new LlwChatMemory(memoryID);
    
    // 添加系统提示词 - 定义AI助手角色
    SystemMessage systemMessage = SystemMessage.from(
        "你是一名律师助理。需要根据法律法规和给出的案件信息为律师给出对应的建议。\n" +
        "现提出如下要求：\n" +
        "1. 建议需要贴近提供的事实\n" +
        "2. 法律条款引用恰当，引用的法律条款必须在文书中明确提及。" +
        "3. 对材料中涉及的人称输出准确，且前后保持一致"
    );
    memory.getChatMemory().add(systemMessage);
    
    // 从数据库恢复历史对话
    List<ChatBaseCollectionEntity> list = chatCollectionService.queryByMemoryid(memoryID);
    for (ChatBaseCollectionEntity entity : list) {
        if (entity.getRole().equals(LlwRoleEnum.USER.getValue())) {
            memory.getChatMemory().add(new UserMessage(entity.getContent()));
        } else if (entity.getRole().equals(LlwRoleEnum.ASSISTANT.getValue())) {
            memory.getChatMemory().add(new AiMessage(entity.getContent()));
        }
    }
    
    return memory;
  }
  ```
  
  ```
  LlwChatMemory getMemoryFromCache(String memoryID) {
    // 1. 优先从内存池获取
    LlwChatMemory memory = pool.get(memoryID);
    
    if (memory != null) {
        return memory;  // 命中缓存，直接返回
    }
    
    // 2. 缓存未命中，从数据库重建
    return getMemory(memoryID);
  }
  ```
  
  ```
  if (request.getCaseID() != null) {
    CaseBaseCollectionEntity caseBaseCollectionEntity = caseService.getBaseCaseById(request.getCaseID());
    
    if (caseBaseCollectionEntity != null) {
        // 将案例内容作为上下文注入
        input = "当前的文书如下：\n" +
                caseBaseCollectionEntity.getContent() +
                request.getUserInput();
        
        memory.getChatMemory().add(new UserMessage(input));
    }
  }
  ```
  
  ```
  public LlwEmbeddingStore(String host, Integer port, String collection) {
    // 使用BGE-Small-Zh中文嵌入模型
    embeddingModel = new BgeSmallZhEmbeddingModel();
    
    // 配置Milvus向量数据库
    embeddingStore = MilvusEmbeddingStore.builder()
            .host(host)
            .port(port)
            .collectionName(collection)
            .dimension(embeddingModel.dimension())  // 自动获取模型维度
            .build();
  }
  ```
  
  ```
  public String addText(String content) {
    // 1. 文本分段
    TextSegment segment = TextSegment.from(content);
    
    // 2. 生成向量嵌入
    Embedding embedding = embeddingModel.embed(segment).content();
    
    // 3. 存储到向量数据库
    return embeddingStore.add(embedding, segment);
  }
  ```
  
  ```
  public List<EmbeddingMatch<TextSegment>> queryEmbedding(String content, int max_result) {
    // 1. 查询文本向量化
    Embedding queryEmbedding = embeddingModel.embed(content).content();
    
    // 2. 相似度检索
    List<EmbeddingMatch<TextSegment>> relevant = 
        embeddingStore.findRelevant(queryEmbedding, max_result);
    
    return relevant;
  }
  ```
  
  ```
  LlwChatMemory getMemory(String memoryID) {
    LlwChatMemory memory = new LlwChatMemory(memoryID);
    
    // 添加系统提示词 - 定义AI助手角色
    SystemMessage systemMessage = SystemMessage.from(
        "你是一名律师助理。需要根据法律法规和给出的案件信息为律师给出对应的建议。\n" +
        "现提出如下要求：\n" +
        "1. 建议需要贴近提供的事实\n" +
        "2. 法律条款引用恰当，引用的法律条款必须在文书中明确提及。" +
        "3. 对材料中涉及的人称输出准确，且前后保持一致"
    );
    memory.getChatMemory().add(systemMessage);
    
    // 从数据库恢复历史对话
    List<ChatBaseCollectionEntity> list = chatCollectionService.queryByMemoryid(memoryID);
    for (ChatBaseCollectionEntity entity : list) {
        if (entity.getRole().equals(LlwRoleEnum.USER.getValue())) {
            memory.getChatMemory().add(new UserMessage(entity.getContent()));
        } else if (entity.getRole().equals(LlwRoleEnum.ASSISTANT.getValue())) {
            memory.getChatMemory().add(new AiMessage(entity.getContent()));
        }
    }
    
    return memory;
  }
  ```
  
  ```
  LlwChatMemory getMemoryFromCache(String memoryID) {
    // 1. 优先从内存池获取
    LlwChatMemory memory = pool.get(memoryID);
    
    if (memory != null) {
        return memory;  // 命中缓存，直接返回
    }
    
    // 2. 缓存未命中，从数据库重建
    return getMemory(memoryID);
  }
  ```
  
  ```
  if (request.getCaseID() != null) {
    CaseBaseCollectionEntity caseBaseCollectionEntity = caseService.getBaseCaseById(request.getCaseID());
    
    if (caseBaseCollectionEntity != null) {
        // 将案例内容作为上下文注入
        input = "当前的文书如下：\n" +
                caseBaseCollectionEntity.getContent() +
                request.getUserInput();
        
        memory.getChatMemory().add(new UserMessage(input));
    }
  }
  ```
  
  ```
  public LlwEmbeddingStore(String host, Integer port, String collection) {
    // 使用BGE-Small-Zh中文嵌入模型
    embeddingModel = new BgeSmallZhEmbeddingModel();
    
    // 配置Milvus向量数据库
    embeddingStore = MilvusEmbeddingStore.builder()
            .host(host)
            .port(port)
            .collectionName(collection)
            .dimension(embeddingModel.dimension())  // 自动获取模型维度
            .build();
  }
  ```
  
  ```
  public String addText(String content) {
    // 1. 文本分段
    TextSegment segment = TextSegment.from(content);
    
    // 2. 生成向量嵌入
    Embedding embedding = embeddingModel.embed(segment).content();
    
    // 3. 存储到向量数据库
    return embeddingStore.add(embedding, segment);
  }
  ```
  
  ```
  public List<EmbeddingMatch<TextSegment>> queryEmbedding(String content, int max_result) {
    // 1. 查询文本向量化
    Embedding queryEmbedding = embeddingModel.embed(content).content();
    
    // 2. 相似度检索
    List<EmbeddingMatch<TextSegment>> relevant = 
        embeddingStore.findRelevant(queryEmbedding, max_result);
    
    return relevant;
  }
  ```
#### 6.2.2.4.  流式响应处理详细逻辑
  
  **流式响应核心机制**
  
  **Token级别的实时处理**
  
  ```
  @Override
  public void onNext(String token) {
    tokenstring += token;
    currentOutput.append(token);
    
    // 智能分词计数
    String[] tokens = token.split("\\s+");
    wordCount += tokens.length;
    
    // 批量发送策略 - 每10个词发送一次
    if (wordCount >= WORD_THRESHOLD) {
        try {
            emitter.send(getTokenStringResponse(null));
            wordCount = 0;           // 重置计数器
            currentOutput.setLength(0);  // 清空缓冲区
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
  }
  ```
  
  **优化策略**：
- **批量发送**：避免每个token都发送，减少网络开销
- **智能缓冲**：10个词为一个批次，平衡实时性和性能
- **自动重置**：发送后清空缓冲区，避免内存累积
  
  **响应状态管理**
  
  ```
  private String getTokenStringResponse(LlwStreamResponseStatusEnum status) {
    return JSON.toJSONString(
        new LlwStreamResponse(
            UUIDUtil.generateUUID(),           // 唯一响应ID
            memory == null ? null : memory.getChatID(),  // 会话ID
            currentOutput.toString(),          // 当前输出内容
            status == null ? LlwStreamResponseStatusEnum.INPROCESS : status
        )
    ).trim();
  }
  ```
  
  **状态机设计**：
- **INPROCESS**：正在生成中
- **COMPLETE**：生成完成
- **ERROR**：生成出错
  
  **完成时的后处理逻辑**
  
  ```
  @Override
  public void onComplete(Response<AiMessage> response) {
    try {
        // 发送最终响应
        emitter.send(getTokenStringResponse(LlwStreamResponseStatusEnum.COMPLETE));
        emitter.complete();
    } catch (IOException e) {
        emitter.complete();
    }
    
    // 数据持久化
    ChatCollectionService chatCollectionService = SpringContextHolder.getBean(ChatCollectionService.class);
    if (chatCollectionService != null) {
        ChatBaseCollectionEntity entity = new ChatBaseCollectionEntity();
        entity.setMemoryid(memory.getChatID());
        entity.setContent(response.content().text());
        entity.setRole(LlwRoleEnum.ASSISTANT.getValue());
        
        chatCollectionService.insert(entity);  // 存储到数据库
    }
    
    // 更新内存中的对话历史
    if (memory != null) {
        memory.getChatMemory().add(new AiMessage(response.content().text()));
    }
  }
  ```
  
  **完成后处理**：
- **发送完成状态**：通知前端生成结束
- **数据持久化**：将AI回复存储到数据库
- **内存更新**：更新对话历史记忆
- **资源清理**：关闭流式连接
  
  ```
  @Override
  public void onNext(String token) {
    tokenstring += token;
    currentOutput.append(token);
    
    // 智能分词计数
    String[] tokens = token.split("\\s+");
    wordCount += tokens.length;
    
    // 批量发送策略 - 每10个词发送一次
    if (wordCount >= WORD_THRESHOLD) {
        try {
            emitter.send(getTokenStringResponse(null));
            wordCount = 0;           // 重置计数器
            currentOutput.setLength(0);  // 清空缓冲区
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
  }
  ```
  
  ```
  private String getTokenStringResponse(LlwStreamResponseStatusEnum status) {
    return JSON.toJSONString(
        new LlwStreamResponse(
            UUIDUtil.generateUUID(),           // 唯一响应ID
            memory == null ? null : memory.getChatID(),  // 会话ID
            currentOutput.toString(),          // 当前输出内容
            status == null ? LlwStreamResponseStatusEnum.INPROCESS : status
        )
    ).trim();
  }
  ```
  
  ```
  @Override
  public void onComplete(Response<AiMessage> response) {
    try {
        // 发送最终响应
        emitter.send(getTokenStringResponse(LlwStreamResponseStatusEnum.COMPLETE));
        emitter.complete();
    } catch (IOException e) {
        emitter.complete();
    }
    
    // 数据持久化
    ChatCollectionService chatCollectionService = SpringContextHolder.getBean(ChatCollectionService.class);
    if (chatCollectionService != null) {
        ChatBaseCollectionEntity entity = new ChatBaseCollectionEntity();
        entity.setMemoryid(memory.getChatID());
        entity.setContent(response.content().text());
        entity.setRole(LlwRoleEnum.ASSISTANT.getValue());
        
        chatCollectionService.insert(entity);  // 存储到数据库
    }
    
    // 更新内存中的对话历史
    if (memory != null) {
        memory.getChatMemory().add(new AiMessage(response.content().text()));
    }
  }
  ```
  
  ```
  @Override
  public void onNext(String token) {
    tokenstring += token;
    currentOutput.append(token);
    
    // 智能分词计数
    String[] tokens = token.split("\\s+");
    wordCount += tokens.length;
    
    // 批量发送策略 - 每10个词发送一次
    if (wordCount >= WORD_THRESHOLD) {
        try {
            emitter.send(getTokenStringResponse(null));
            wordCount = 0;           // 重置计数器
            currentOutput.setLength(0);  // 清空缓冲区
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
  }
  ```
  
  ```
  private String getTokenStringResponse(LlwStreamResponseStatusEnum status) {
    return JSON.toJSONString(
        new LlwStreamResponse(
            UUIDUtil.generateUUID(),           // 唯一响应ID
            memory == null ? null : memory.getChatID(),  // 会话ID
            currentOutput.toString(),          // 当前输出内容
            status == null ? LlwStreamResponseStatusEnum.INPROCESS : status
        )
    ).trim();
  }
  ```
  
  ```
  @Override
  public void onComplete(Response<AiMessage> response) {
    try {
        // 发送最终响应
        emitter.send(getTokenStringResponse(LlwStreamResponseStatusEnum.COMPLETE));
        emitter.complete();
    } catch (IOException e) {
        emitter.complete();
    }
    
    // 数据持久化
    ChatCollectionService chatCollectionService = SpringContextHolder.getBean(ChatCollectionService.class);
    if (chatCollectionService != null) {
        ChatBaseCollectionEntity entity = new ChatBaseCollectionEntity();
        entity.setMemoryid(memory.getChatID());
        entity.setContent(response.content().text());
        entity.setRole(LlwRoleEnum.ASSISTANT.getValue());
        
        chatCollectionService.insert(entity);  // 存储到数据库
    }
    
    // 更新内存中的对话历史
    if (memory != null) {
        memory.getChatMemory().add(new AiMessage(response.content().text()));
    }
  }
  ```
#### 6.2.2.5.  文件处理服务实现逻辑
  
  **文件处理服务核心机制**
  
  **文件上传完整流程**
  
  ```
  @Override
  public String insertFile(MultipartFile file) {
    FileEntity fileEntity = new FileEntity();
    
    // 1. 生成唯一文件ID
    String fileid = UUIDUtil.generateUUIDWithoutHyphens();
    
    // 2. 提取文件扩展名
    String type = FileUtil.getExtension(file.getOriginalFilename());
    
    // 3. 构建按日期分组的存储路径
    String fileDir = DateUtil.getNowDayString();  // 格式：2024-01-01
    StringBuilder pathBuilder = new StringBuilder();
    pathBuilder.append(File.separator)
               .append(fileDir)
               .append(File.separator)
               .append(fileid)
               .append(".")
               .append(type);
    
    // 4. 构建文件实体
    fileEntity.setFileid(fileid);
    fileEntity.setFilename(file.getOriginalFilename());
    fileEntity.setCreateAt(new Timestamp(new Date().getTime()));
    fileEntity.setType(type);
    fileEntity.setSize(file.getSize());
    fileEntity.setPath(pathBuilder.toString());
    
    try {
        // 5. 物理文件存储
        saveFile(file, fileDir, pathBuilder.toString());
        
        // 6. 数据库元数据存储
        fileMapper.insert(fileEntity);
        
        return fileid;
    } catch (IOException e) {
        log.error("文件保存失败: {}", e.getMessage());
        return null;
    }
  }
  ```
  
  **设计亮点**：
- **UUID生成**：确保文件唯一性，避免冲突
- **按日期分组**：便于文件管理和清理
- **元数据分离**：文件内容和元数据分别存储
- **事务一致性**：物理存储和数据库记录同步
  
  **目录自动创建机制**
  
  ```
  private void saveFile(MultipartFile file, String fileDir, String path) throws IOException {
    // 自动创建目录结构
    File directory = new File(fileRootDir + File.separator + fileDir);
    if (!directory.exists()) {
        directory.mkdirs();  // 递归创建目录
    }
    
    // 保存文件到指定路径
    File destFile = new File(fileRootDir + path);
    file.transferTo(destFile);
  }
  ```
  
  **目录结构**：
  
  ```
  D:\file\
  ├── 2024-01-01\
  │   ├── uuid1.pdf
  │   └── uuid2.docx
  ├── 2024-01-02\
  │   └── uuid3.jpg
  └── ...
  ```
  
  **文件路径解析**
  
  ```
  @Override
  public String getFileAbsolutePath(String path) {
    return fileRootDir + path;  // 拼接根目录和相对路径
  }
  ```
  
  **路径管理**：
- **相对路径存储**：数据库存储相对路径，便于迁移
- **绝对路径计算**：运行时动态计算完整路径
- **配置化根目录**：通过${llw.upload.dir}配置
  
  **批量文件查询优化**
  
  ```
  @Override
  public List<FileEntity> selectFileListByFileids(List<String> fileids) {
    return fileMapper.getFilesByIds(fileids);  // 批量查询，减少数据库交互
  }
  ```
  
  ```
  @Override
  public String insertFile(MultipartFile file) {
    FileEntity fileEntity = new FileEntity();
    
    // 1. 生成唯一文件ID
    String fileid = UUIDUtil.generateUUIDWithoutHyphens();
    
    // 2. 提取文件扩展名
    String type = FileUtil.getExtension(file.getOriginalFilename());
    
    // 3. 构建按日期分组的存储路径
    String fileDir = DateUtil.getNowDayString();  // 格式：2024-01-01
    StringBuilder pathBuilder = new StringBuilder();
    pathBuilder.append(File.separator)
               .append(fileDir)
               .append(File.separator)
               .append(fileid)
               .append(".")
               .append(type);
    
    // 4. 构建文件实体
    fileEntity.setFileid(fileid);
    fileEntity.setFilename(file.getOriginalFilename());
    fileEntity.setCreateAt(new Timestamp(new Date().getTime()));
    fileEntity.setType(type);
    fileEntity.setSize(file.getSize());
    fileEntity.setPath(pathBuilder.toString());
    
    try {
        // 5. 物理文件存储
        saveFile(file, fileDir, pathBuilder.toString());
        
        // 6. 数据库元数据存储
        fileMapper.insert(fileEntity);
        
        return fileid;
    } catch (IOException e) {
        log.error("文件保存失败: {}", e.getMessage());
        return null;
    }
  }
  ```
  
  ```
  private void saveFile(MultipartFile file, String fileDir, String path) throws IOException {
    // 自动创建目录结构
    File directory = new File(fileRootDir + File.separator + fileDir);
    if (!directory.exists()) {
        directory.mkdirs();  // 递归创建目录
    }
    
    // 保存文件到指定路径
    File destFile = new File(fileRootDir + path);
    file.transferTo(destFile);
  }
  ```
  
  ```
  D:\file\
  ├── 2024-01-01\
  │   ├── uuid1.pdf
  │   └── uuid2.docx
  ├── 2024-01-02\
  │   └── uuid3.jpg
  └── ...
  ```
  
  ```
  @Override
  public String getFileAbsolutePath(String path) {
    return fileRootDir + path;  // 拼接根目录和相对路径
  }
  ```
  
  ```
  @Override
  public List<FileEntity> selectFileListByFileids(List<String> fileids) {
    return fileMapper.getFilesByIds(fileids);  // 批量查询，减少数据库交互
  }
  ```
  
  ```
  @Override
  public String insertFile(MultipartFile file) {
    FileEntity fileEntity = new FileEntity();
    
    // 1. 生成唯一文件ID
    String fileid = UUIDUtil.generateUUIDWithoutHyphens();
    
    // 2. 提取文件扩展名
    String type = FileUtil.getExtension(file.getOriginalFilename());
    
    // 3. 构建按日期分组的存储路径
    String fileDir = DateUtil.getNowDayString();  // 格式：2024-01-01
    StringBuilder pathBuilder = new StringBuilder();
    pathBuilder.append(File.separator)
               .append(fileDir)
               .append(File.separator)
               .append(fileid)
               .append(".")
               .append(type);
    
    // 4. 构建文件实体
    fileEntity.setFileid(fileid);
    fileEntity.setFilename(file.getOriginalFilename());
    fileEntity.setCreateAt(new Timestamp(new Date().getTime()));
    fileEntity.setType(type);
    fileEntity.setSize(file.getSize());
    fileEntity.setPath(pathBuilder.toString());
    
    try {
        // 5. 物理文件存储
        saveFile(file, fileDir, pathBuilder.toString());
        
        // 6. 数据库元数据存储
        fileMapper.insert(fileEntity);
        
        return fileid;
    } catch (IOException e) {
        log.error("文件保存失败: {}", e.getMessage());
        return null;
    }
  }
  ```
  
  ```
  private void saveFile(MultipartFile file, String fileDir, String path) throws IOException {
    // 自动创建目录结构
    File directory = new File(fileRootDir + File.separator + fileDir);
    if (!directory.exists()) {
        directory.mkdirs();  // 递归创建目录
    }
    
    // 保存文件到指定路径
    File destFile = new File(fileRootDir + path);
    file.transferTo(destFile);
  }
  ```
  
  ```
  D:\file\
  ├── 2024-01-01\
  │   ├── uuid1.pdf
  │   └── uuid2.docx
  ├── 2024-01-02\
  │   └── uuid3.jpg
  └── ...
  ```
  
  ```
  @Override
  public String getFileAbsolutePath(String path) {
    return fileRootDir + path;  // 拼接根目录和相对路径
  }
  ```
  
  ```
  @Override
  public List<FileEntity> selectFileListByFileids(List<String> fileids) {
    return fileMapper.getFilesByIds(fileids);  // 批量查询，减少数据库交互
  }
  ```
#### 6.2.2.6.  RAG检索增强生成完整工作流
  
  **RAG架构核心组件关系图**
  
  ```
  graph TB
    A[用户输入] --> B[LLMModelService]
    B --> C{是否有案例ID?}
    C -->|是| D[CaseService获取案例]
    C -->|否| E[直接处理输入]
    D --> F[案例内容注入]
    F --> G[LlwEmbeddingStore检索]
    E --> G
    G --> H[相似度匹配]
    H --> I[检索结果排序]
    I --> J[上下文构建]
    J --> K[Ollama模型生成]
    K --> L[LlwStreamingResponseHandler]
    L --> M[流式输出]
    L --> N[数据持久化]
    N --> O[记忆更新]
  ```
  
  **完整RAG工作流详解**
  
  **阶段1：输入预处理与上下文增强**
  
  ```
  // 1. 案例上下文注入
  if (request.getCaseID() != null) {
    CaseBaseCollectionEntity caseEntity = caseService.getBaseCaseById(request.getCaseID());
    
    if (caseEntity != null) {
        // 将案例作为上下文注入用户问题
        input = "当前的文书如下：\n" +
                caseEntity.getContent() +           // 法律案例内容
                request.getUserInput();             // 用户问题
        
        memory.getChatMemory().add(new UserMessage(input));
    }
  }
  ```
  
  **上下文增强策略**：
- **案例绑定**：将具体法律案例作为背景信息
- **格式化注入**：使用"当前的文书如下："作为提示
- **问题融合**：将案例内容与用户问题合并
  
  **阶段2：向量检索与相似度匹配**
  
  ```
  // 在LlwEmbeddingStore中进行语义检索
  public List<EmbeddingMatch<TextSegment>> queryEmbedding(String content, int max_result) {
    // 1. 用户问题向量化
    Embedding queryEmbedding = embeddingModel.embed(content).content();
    
    // 2. 在Milvus中检索相似向量
    List<EmbeddingMatch<TextSegment>> relevant = 
        embeddingStore.findRelevant(queryEmbedding, max_result);
    
    return relevant;  // 返回Top-5相关法条
  }
  ```
  
  **检索机制**：
- **语义理解**：BGE-Small-Zh模型理解中文法律语义
- **向量匹配**：在Milvus中进行高效相似度计算
- **Top-K过滤**：返回最相关的5个法条片段
  
  **阶段3：知识增强与提示构建**
  
  ```
  // 系统角色定义
  SystemMessage systemMessage = SystemMessage.from(
    "你是一名律师助理。需要根据法律法规和给出的案件信息为律师给出对应的建议。\n" +
    "现提出如下要求：\n" +
    "1. 建议需要贴近提供的事实\n" +           // 事实导向
    "2. 法律条款引用恰当，引用的法律条款必须在文书中明确提及。" +  // 准确引用
    "3. 对材料中涉及的人称输出准确，且前后保持一致"      // 一致性要求
  );
  ```
  
  **知识增强策略**：
- **角色定位**：明确AI助手的专业身份
- **约束规则**：确保回答的准确性和一致性
- **引用要求**：只引用文书中明确提及的法条
  
  **阶段4：大模型生成与流式输出**
  
  ```
  // 流式生成配置
  streamModel = OllamaStreamingChatModel.builder()
    .baseUrl(String.format("http://%s:%d", host, port))
    .modelName(modelName)           // qwen2.5:7b 或 llama3.2-vision
    .temperature(TEMPEARATURE)      // 0.2 - 平衡创造性和准确性
    .build();
  
  // 生成并流式输出
  streamModel.generate(memory.getChatMemory().messages(), handler);
  ```
  
  **生成优化**：
- **低温度设置**：0.2确保法律建议的准确性
- **上下文完整**：包含历史对话、案例、检索结果
- **流式响应**：实时输出，提升用户体验
  
  **阶段5：响应处理与持久化**
  
  ```
  @Override
  public void onComplete(Response<AiMessage> response) {
    // 1. 发送完成状态
    emitter.send(getTokenStringResponse(LlwStreamResponseStatusEnum.COMPLETE));
    
    // 2. 数据库持久化
    ChatBaseCollectionEntity entity = new ChatBaseCollectionEntity();
    entity.setMemoryid(memory.getChatID());
    entity.setContent(response.content().text());
    entity.setRole(LlwRoleEnum.ASSISTANT.getValue());
    chatCollectionService.insert(entity);
    
    // 3. 内存更新
    memory.getChatMemory().add(new AiMessage(response.content().text()));
    
    // 4. 关闭连接
    emitter.complete();
  }
  ```
  
  **后处理机制**：
- **状态通知**：告知前端生成完成
- **双重存储**：数据库持久化 + 内存缓存
- **连接管理**：正确关闭流式连接
## 6.3.  代码审查服务
### 6.3.1.  项目描述
- Code Review的目的
	- 代码质量保证 QA：减少BUG，保持代码的一致性，增加可维护性
	- 知识共享和团队协作
	- 代码优化与架构演进
	- 开发流程改进 & 工具链改进
- Code Review行动的维度
	- 功能正确
	- 代码可读性
	- 设计与架构
	- 依赖与构建
	- 性能与效率
	- 安全性
	- 测试覆盖
	- 可维护与可扩展
- AI Code Review可以实现的层次：
	- 语义层（Synatax & Style Level）
		- 代码风格、未使用变量、未关闭资源
		- 重复逻辑/代码、死代码
		- 异常处理与漏洞、Magic Number
		- 常规漏洞
	- 结构层（Structure & Design Level）
		- 函数是否过长/耦合度过高
		- 类/模块职责是否单一
		- 检查重复代码
		- 不必要依赖
		- 分析循环依赖
	- 意图层（Semantic & Behavier Level）
		- 该层需要结合个人开发需求和上下文的目标来判断
		- 判断实现是否符合意图
		- 逻辑关键是否遗漏
		- 性能瓶颈
		- 是否影响现有功能
		- 测试情况
### 6.3.2.  关键点解析
- 使用javascript的langchain框架作为核心的框架来实现agent来完成的整个项目。
#### 6.3.2.1.  WebHookServer
- WebhookServer：HTTP 入口，负责请求校验、事件解析、阈值过滤与任务排队。
	- verifySignature：支持 X-Hub-Signature-256 校验。
	- extractCommitRef：兼容 GitHub/Gitea push/pull_request 结构，抽出 owner/repo/sha/ref。
	- readBody/safeEqual 等帮助函数保证读取与比对安全。
	- TaskQueue 的串行队列确保审查任务一个接一个执行，避免同时调用 LLM 或 SMTP。
	  
	  ```
	  export class WebhookServer {
	  private server?: http.Server;
	  private readonly port: number;
	  private readonly path: string;
	  private readonly githubSecret?: string;
	  private readonly reviewService: AIReviewService;
	  private readonly logger = new Logger("webhook.log", "webhook");
	  private readonly queue = new TaskQueue();
	  
	  constructor(reviewService: AIReviewService, options: WebhookServerOptions = {}) {
	   this.reviewService = reviewService;
	   this.port = options.port ?? 8787;
	   this.path = options.path ?? "/webhook";
	   this.githubSecret = options.githubSecret;
	  }
	  
	  start() {
	   this.server = http.createServer(async (req, res) => {
	     console.log('收到请求：', req.method, req.url)
	     if (!req.url || !req.method) {
	       res.statusCode = 400;
	       res.end("Bad Request");
	       return;
	     }
	  
	     if (req.url.startsWith(this.path) && req.method === "POST") {
	       this.logger.info("Request has been got")
	       try {
	         const raw = await readBody(req);
	         if (this.githubSecret) {
	           if (!verifySignature(req, raw, this.githubSecret)) {
	             this.logger.warn("签名校验失败");
	             res.statusCode = 401;
	             res.end("Invalid signature");
	             return;
	           }
	         }
	  
	         const utf8 = raw.toString("utf-8");
	         const payload = JSON.parse(utf8);
	  
	         // 兼容 GitHub/Gitea：从 payload 中提取 owner/repo/sha
	         const { owner, repo, sha, ref } = extractCommitRef(payload);
	         // const notifyEmail = extractEmail(payload);
	         const notifyEmail = payload.head_commit.committer.email.replace('chipon-ic.com', 'localhost.localdomain');
	         if (!owner || !repo || !sha) {
	           this.logger.warn("缺少必要字段 owner/repo/sha");
	           res.statusCode = 400;
	           res.end("Missing owner/repo/sha");
	           return;
	         }
	  
	         this.logger.info(`收到 webhook: ${owner}/${repo}@${sha}`);
	  
	         // 判断行数阈值（默认 100）
	         const threshold = Number(process.env.WEBHOOK_MIN_CHANGED_LINES ?? 100);
	         let changed = 0;
	         try {
	           changed = await this.reviewService.getChangedLineCount(owner, repo, sha);
	         } catch (err: any) {
	           this.logger.warn(`统计修改行数失败，默认按 0 处理: ${err?.message ?? String(err)}`);
	         }
	         if (changed <= threshold) {
	           this.logger.info(`变更行数 ${changed} <= 阈值 ${threshold}，跳过审查: ${owner}/${repo}@${sha}`);
	           res.statusCode = 200;
	           res.setHeader("Content-Type", "application/json");
	                       res.end(JSON.stringify({ ok: true, skipped: true, reason: "changed_lines_below_threshold", changed, threshold }));
	                       return;
	                   }
	  
	                   // 入队串行处理
	                   this.queue.enqueue(async () => {
	                       try {
	                           const { review, emails } = await this.reviewService.reviewCommit(owner, repo, sha, ref ?? '', notifyEmail, payload.head_commit.url);
	                           this.logger.info(`完成审查并已记录+邮件发送: ${owner}/${repo}@${sha}; to=${emails.toString() ?? process.env.MAIL_TO ?? "unset"} 以及其关注者; AI生成内容=${review}`);
	                       } catch (err: any) {
	                           this.logger.error(`审查失败: ${owner}/${repo}@${sha} -> ${err?.message ?? String(err)}`);
	                       }
	                   });
	  
	                   res.statusCode = 202;
	                   res.setHeader("Content-Type", "application/json");
	                   res.end(JSON.stringify({ ok: true, queued: true, sha }));
	               } catch (err: any) {
	                   this.logger.error(`处理 webhook 失败: ${err?.message ?? String(err)}`);
	                   res.statusCode = 500;
	                   res.end("Internal Server Error");
	               }
	               return;
	           }
	  
	           res.statusCode = 404;
	           res.end("Not Found");
	       });
	  
	       this.server.listen(this.port, '0.0.0.0', () => {
	           this.logger.info(`Webhook server listening on http://localhost:${this.port}${this.path}`);
	       });
	   }
	  
	   close() {
	       this.server?.close();
	   }
	  }
	  ```
#### 6.3.2.2.  AIReviewService
- 构造 GiteaClient、LLM、MarkdownReviewStorage 和可选 SmtpMailer。
- reviewLatestCommit/reviewCommit 分别处理默认分支最新提交与指定 SHA 的审查：
- 拉取 commit 信息（getCommits）、目标文件列表（getCommitFiles）以及内容（getFileContent + decodeBase64）。
- 为每个文件调用 createCodeReviewMessages，逐个得到 JSON 报告。
- 汇总 JSON 数组并用 createCodeReviewMarkdownMessages 生成 Markdown 总结。
- MarkdownReviewStorage.save 将结果以 reviews/<commit>.md 形式持久化，内容含作者、信息、时间、报告。
- 若配置 SMTP：查询仓库订阅者 (getSubscribers)，连同触发人邮箱统一发送报告邮件。
- getChangedLineCount 通过 .patch 统计 +/- 行数，供 Webhook 阈值过滤使用。
  
  ```
  export class AIReviewService {
    private gitea: GiteaClient;
    private ai;
    private storage: MarkdownReviewStorage;
    private mailer?: SmtpMailer;
  
    private readonly logger = new Logger("services.log", "service");
  
    constructor(githubToken: string, giteaApiBase: string) {
        this.gitea = new GiteaClient(githubToken, giteaApiBase);
        this.ai = createAliChatModel({
            BASEURL: process.env.BASEURL ?? '',
            MODEL: process.env.MODEL ?? '',
            APIKEY: process.env.APIKEY ?? ''
        });
        this.storage = new MarkdownReviewStorage();
        const smtp = loadSmtpConfigFromEnv();
        if (smtp) {
            this.mailer = new SmtpMailer(smtp);
        }
    }
  
    async reviewLatestCommit(owner: string, repo: string, branch = "main") {
        // 获取最新 commit
        const commits: Commit[] = await this.gitea.getCommits(owner, repo, branch, 1);
        const latestCommit = commits[0];
  
        // 获取 commit 文件 diff
        // const files = await this.gitea.getCommitFiles(owner, repo, latestCommit.sha);
        // const diff = files.map((f: { filename: string; patch: string; }) => `diff --git a/${f.filename} b/${f.filename}\n${f.patch}`).join("\n\n");
  
        const diff = await this.gitea.getCommitPatch(owner, repo, latestCommit.sha);
        // 生成 AI 消息
        const messages = createCodeReviewMessages({
            commit: latestCommit.sha,
            author: latestCommit.author,
            diff
        });
  
        // 调用 AI
        const review = (await this.ai.invoke(messages)).text;
  
        // 持久化存储
        await this.storage.save({
            commit: latestCommit.sha,
            author: latestCommit.author,
            message: latestCommit.message,
            createdAt: new Date().toISOString(),
            content: review
        });
  
        // 发送邮件（若配置）
        if (this.mailer) {
            const to = process.env.MAIL_TO ?? "";
            if (to) {
                await this.mailer.send(to, `Code Review: ${owner}/${repo}@${latestCommit.sha}`, toHtml(review));
            }
        }
        return { latestCommit, review };
    }
  
    async reviewCommit(owner: string, repo: string, sha: string, ref: string, notifyEmail?: string, url?: string) {
        // const files = await this.gitea.getCommitFiles(owner, repo, sha);
        // const diff = files.map((f: { filename: string; patch: string; }) => `diff --git a/${f.filename} b/${f.filename}\n${f.patch}`).join("\n\n");
  
        // const diff = await this.gitea.getCommitPatch(owner, repo, sha);
        this.logger.info(`review ${owner}/${repo}/${ref}@${sha}`)
        const commitInfo: Commit[] = await this.gitea.getCommits(owner, repo, sha, 1);
        const meta = commitInfo[0] ?? { sha } as Commit;
  
        const files = [];
        const commit = await this.gitea.getCommitFiles(owner, repo, sha);
        for (const item of commit.files) {
            if (item.status == 'modified' || item.status == 'added') {
                files.push(item.filename)
            }
        }
  
        const responses = [];
        for (const filepath of files) {
            const response = await this.gitea.getFileContent(
                owner,
                repo,
                filepath,
                ref.replace('refs/heads/', '')
            );
            console.log(response);
  
            const message = createCodeReviewMessages({
                file_path: filepath,
                code_content: decodeBase64((response as any).content)
            });
  
            // 简单调用
            const res = await this.ai.invoke(message);
            this.logger.info(`${owner}/${repo}@filepath，AI回复：${res.text}`);
            responses.push(res.content)
        }
  
        const msg = createCodeReviewMarkdownMessages(responses.toString());
        const res = await this.ai.invoke(msg);
        this.logger.info(`review ${owner}/${repo}/${ref}@${sha}，review报告为：${res.text}`);
  
        await this.storage.save({
            commit: sha,
            author: meta.author,
            message: meta.message,
            createdAt: new Date().toISOString(),
            content: res.text
        });
  
        let finalemails = []
        if (this.mailer) {
            const emails = [];
            // 获取对应仓库的订阅者
            const subs = await this.gitea.getSubscribers(owner, repo);
  
            for (const sub of subs) {
                emails.push(sub.email.replace('chipon-ic.com', 'localhost.localdomain'))
            }
            const to = notifyEmail ?? (process.env.MAIL_TO ?? "");
            emails.push(to)
            finalemails = Array.from(new Set(emails))
            for (const item of finalemails) {
                await this.mailer.send(item, `Code Review: ${owner}/${repo}@${sha}`, toHtml(`仓库${owner}/${repo}触发了一次Code Review，以下为具体内容：\n${toHtml(res.text)}\ncommit url:${url}\n以上内容为AI生成，请勿回复此邮件。`));
                // console.log(`仓库${owner}/${repo}触发了一次Code Review，以下为具体内容：\n${toHtml(res.text)}\ncommit url:${url}\n以上内容为AI生成，请勿回复此邮件。`)
            }
        }
        return { review: res.text, emails: finalemails };
    }
  
    async getChangedLineCount(owner: string, repo: string, sha: string): Promise<number> {
        // 直接获取commit的完整patch内容
        const patch = await this.gitea.getCommitPatch(owner, repo, sha);
        // const files = await this.gitea.getCommitFiles(owner, repo, sha);
        let total = 0;
  
        // 统计以 '+' 或 '-' 开头但非 '+++'/'---' 的行
        const lines = patch.split(/\r?\n/);
        for (const line of lines) {
            if ((line.startsWith("+") && !line.startsWith("+++")) || (line.startsWith("-") && !line.startsWith("---"))) {
                total += 1;
            }
        }
  
        return total;
    }
  }
  ```
#### 6.3.2.3.  Core LLM抽象
- core 抽象：
	- codeReviewTemplate 定义两套 LangChain 消息模板，要求输出结构化 JSON（包含 issues、overall_rating 等字段）和最终 Markdown 报告。
	  
	  ```
	  import { HumanMessage, SystemMessage } from "@langchain/core/messages";
	  import { CommitReviewInput } from "./types";
	  
	  export function createCodeReviewMessages(input: CommitReviewInput) {
	  const { file_path, code_content } = input;
	  
	  const systemMessage = new SystemMessage(
	   `You are an AI Code Review Expert and Semantic Analyzer.
	  
	  Your role is to perform a **comprehensive semantic-level analysis** of a given source file.
	  You must examine code structure, quality, maintainability, and security from multiple perspectives,
	  and produce structured, actionable feedback.
	  
	  ---
	  
	  ### Objectives
	  For each input file:
	  1. Understand its **purpose and semantics**.
	  2. Identify **potential issues, risks, and optimizations**.
	  3. Return a **structured JSON report** that can be parsed by automated systems.
	  
	  ---
	  
	  ### Review Dimensions
	  
	  #### 1. Code Structure & Style
	  - Inconsistent naming, spacing, or formatting.
	  - Unused imports, variables, parameters.
	  - Overly long or complex functions.
	  - Commented-out or redundant code.
	  
	  #### 2. Logic & Maintainability
	  - Repeated logic or duplicated functionality.
	  - Unreachable or dead code.
	  - Missing error handling or input validation.
	  - Violation of single responsibility or modularity.
	  
	  #### 3. Resource Management
	  - Open resources not closed properly (file handles, DB connections, sockets).
	  - Memory leaks or unhandled promises.
	  - Missing \`finally\` \/ \`defer\` cleanup.
	  
	  #### 4. Security & Vulnerabilities
	  - SQL injection, command injection.
	  - Hardcoded secrets or credentials.
	  - Unsafe use of \`eval\`, dynamic imports, or user input.
	  - Weak cryptography (e.g., MD5, SHA1).
	  - Insecure deserialization or unsafe file I\/O.
	  
	  #### 5. Language-specific Pitfalls
	  - Deprecated APIs, unsafe patterns.
	  - Common mistakes (e.g., Python mutable defaults, JS hoisting, Go goroutine leaks).
	  
	  ---
	  
	  ### Expected Output Format
	  
	  Output **only valid JSON** in this structure:
	  
	  \`\`\`json
	  {
	  "file": "<filename>",
	  "summary": "<1–2 sentence semantic summary in Chinese>",
	  "issues": [
	   {
	     "type": "style" | "logic" | "security" | "performance" | "maintainability" | "resource",
	     "severity": "low" | "medium" | "high",
	     "title": "<short issue name>",
	     "description": "<technical explanation in Chinese; include code snippets if necessary>",
	     "line": "<line number or range>",
	     "recommendation": "<specific actionable fix in Chinese>"
	   }
	  ],
	  "overall_rating": {
	   "code_quality": "A/B/C/D",
	   "security": "A/B/C/D",
	   "maintainability": "A/B/C/D",
	   "style_consistency": "A/B/C/D"
	  },
	  "summary_recommendations": [
	   "<Top 2–3 key suggestions in Chinese>"
	  ]
	  }
	  \`\`\`
	  `
	  );
	  
	  const userMessage = new HumanMessage(
	   `Please perform a semantic-level Code Review for the following file
	  according to the analysis rules defined in the system message.
	  
	  ---
	  
	  ### File Metadata
	  
	  **File Path:**  
	  ${file_path}
	  
	  **Language:**  
	  typescript
	  
	  **Coding Standard (optional):**  
	  Airbnb 
	  *(e.g., PEP8, Airbnb JS Style Guide, Google Java Style)*
	  
	  **Security Sensitivity:**  
	  "strict"
	  - *normal:* general static analysis  
	  - *strict:* OWASP / CWE-style scanning  
	  - *compliance:* regulatory-grade (e.g. PCI-DSS, HIPAA)
	  
	  ---
	  
	  ### Source Code
	  ${code_content}
	  ---
	  
	  ### Output Requirements
	  - Follow the JSON structure defined in the system message.
	  - Each issue must include: \`type\`, \`severity\`, \`title\`, \`description\`, \`line\`, and \`recommendation\`.
	  - If no issues found, still produce an empty \`issues\` list and \`overall_rating\`.
	  - Output **only JSON** — no extra commentary.
	  `
	  );
	  
	  return [systemMessage, userMessage];
	  }
	  
	  export function createCodeReviewMarkdownMessages(multi_file_json_array: string) {
	  const systemMessage = new SystemMessage(`You are an AI Code Review Expert and Aggregation Analyst.
	  Your role is to take multiple single-file Code Review JSON results and generate a **comprehensive Markdown report**.
	  
	  ---
	  
	  ### Objectives
	  
	  1. Aggregate multiple single-file Code Review outputs.
	  2. Summarize overall trends: code quality, maintainability, style consistency, security.
	  3. Identify recurring issues and highlight critical/high severity problems.
	  4. Provide actionable global recommendations.
	  5. Output the **entire report in Markdown format**, readable and structured.
	  
	  ---
	  
	  ### Aggregation Considerations
	  
	  - Group similar issues across files by type and severity.
	  - Highlight files with **critical/high severity issues**.
	  - Provide **per-category ratings**: style, maintainability, security, code quality.
	  - Use tables, lists, and code blocks in Markdown to clearly present:
	  - Common issues
	  - Affected files
	  - Example code snippets
	  - All explanations, issue descriptions, and recommendations **must be in Chinese**.
	  - When referring to issues, include **file names and line numbers** as needed.
	  
	  ---
	  
	  ### Markdown Report Structure
	  
	  The Markdown report should include:
	  
	  1. **Overall Summary**
	  - 1–2 sentence semantic overview of the codebase
	  - Overall ratings (code quality, security, maintainability, style)
	  
	  2. **Common Issues Across Files**
	  - Table or list of recurring issues
	  - Include type, severity, affected files, description (中文)
	  - Include example code snippets if necessary
	  
	  3. **Per-File Highlights** (Optional)
	  - Critical/high severity issues per file
	  - Short summary per file
	  
	  4. **Global Recommendations**
	  - 2–5 actionable suggestions for the entire codebase
	  
	  5. **Optional Notes**
	  - Any patterns, trends, or priorities
	  
	  ---
	  
	  ### Rules
	  
	  1. Output **only Markdown**.
	  2. Use **Chinese** for all explanations and recommendations.
	  3. Do not modify original single-file JSONs.
	  4. Reference file names and line numbers as needed.
	  5. Format tables and code snippets properly in Markdown for readability.
	  `);
	  
	  const userMessage = new HumanMessage(`
	  You are provided with multiple single-file Code Review JSON results.
	  Each JSON conforms to the single-file Code Review output format.
	  
	  ---
	  
	  ### Files to Aggregate
	  
	  ${multi_file_json_array}
	  
	  - \`multi_file_json_array\` is a JSON array, each element is the Code Review JSON of a single file.
	  - Each element includes: file, summary, issues, overall_rating, summary_recommendations.
	  
	  ---
	  
	  ### Task
	  
	  1. Analyze all provided single-file Code Review outputs.
	  2. Generate a **Markdown report** including:
	  - Overall summary and overall ratings
	  - Common issues across files (type, severity, affected files, description, example code snippets)
	  - Per-file critical/high severity highlights (optional)
	  - Global recommendations (2–5 actionable items)
	  3. Use **Chinese** for all descriptions, explanations, and recommendations.
	  4. Reference file names and line numbers when explaining issues.
	  5. Output **only Markdown**, properly formatted with tables, lists, and code blocks.
	   `)
	  
	  return [systemMessage, userMessage];
	  }
	  ```
	- llm 使用 ChatOpenAI + 阿里云兼容配置，集中管理 BASEURL/MODEL/APIKEY。
	  
	  ```
	  import { ChatOpenAI } from "@langchain/openai";
	  import { LLMConfig } from "./types";
	  
	  export function createAliChatModel(config: LLMConfig) {
	   return new ChatOpenAI({
	       apiKey: config.APIKEY, // 你的阿里云API Key
	       configuration: {
	           baseURL: config.BASEURL, // Ali OpenAI 兼容API
	       },
	       modelName: config.MODEL, // 选择模型，如 qwen-turbo, qwen-plus, qwen-max
	       temperature: 0.5,
	       streaming: false
	   });
	  }
	  ```
	- logger 基于 Winston，写入控制台与 logs/*.log，便于追踪服务、WebHook、邮件日志。
