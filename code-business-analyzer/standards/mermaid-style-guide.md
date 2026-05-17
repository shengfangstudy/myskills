# Mermaid 图输出规范

本规范适用于代码业务梳理报告中的所有 Mermaid 图。

所有图必须使用 Markdown Mermaid 代码块：

```mermaid
flowchart TD
    Start["开始"] --> Process["处理业务逻辑"]
```

禁止输出普通 ASCII 图。

---

# 1. 通用规范

## 1.1 图类型选择

| 场景 | 推荐 Mermaid 类型 |
|---|---|
| 方法调用顺序 | `sequenceDiagram` |
| 业务处理流程 | `flowchart TD` |
| 数据流向 | `flowchart LR` |
| 分支判断逻辑 | `flowchart TD` |
| 对象关系 | `classDiagram` |
| 状态流转 | `stateDiagram-v2` |

Controller 接口分析中必须至少包含：

1. 核心业务时序图：`sequenceDiagram`
2. 核心业务流程图：`flowchart TD`
3. 完整逻辑流程图：`flowchart TD`
4. 关键方法流程图：`flowchart TD`
5. 数据流向图：`flowchart LR`

如果接口涉及 UAC 角色或权限判断，还需要包含：

6. UAC 权限流程图：`flowchart TD`

---

# 2. Mermaid 节点命名规范

## 2.1 节点 ID

节点 ID 必须使用英文、数字或下划线。

推荐：

```mermaid
flowchart TD
    Start["开始"] --> CheckParam["校验请求参数"]
```

不推荐：

```mermaid
flowchart TD
    开始["开始"] --> 校验参数["校验请求参数"]
```

原因：

- 中文节点 ID 在部分 Mermaid 渲染环境中可能出错；
- 英文节点 ID 更适合后续设置样式、复用节点、维护图结构。

---

## 2.2 节点文本

节点文本可以使用中文，但必须放在双引号中。

推荐：

```mermaid
flowchart TD
    Receive["接收前端查询请求"] --> CallService["调用用户服务查询详情"]
```

不推荐：

```mermaid
flowchart TD
    Receive[接收前端查询请求] --> CallService[调用用户服务查询详情]
```

---

## 2.3 节点文本长度

节点文本应当 **简洁但能说清楚业务含义**。

不要为了追求极短，把节点写得过于抽象；也不要把大段代码、SQL、JSON、复杂条件全部塞进节点中。

推荐：

```text
根据用户ID查询用户基础信息
```

```text
判断当前用户是否拥有操作权限
```

```text
更新订单状态为已取消
```

不推荐过短：

```text
查询
```

```text
判断
```

```text
处理
```

不推荐过长：

```text
根据用户请求中的用户ID调用用户服务查询用户基础信息、账户状态、角色权限、认证状态，并组装完整返回对象给前端页面展示
```

如果某一步业务逻辑很复杂，应采用：

- 图节点：写清楚核心动作；
- 正文说明：展开详细条件、字段、代码逻辑。

---

# 3. Flowchart 规范

## 3.1 方向选择

核心业务流程图、完整逻辑流程图、关键方法流程图使用：

```mermaid
flowchart TD
```

数据流向图使用：

```mermaid
flowchart LR
```

如果流程天然是横向流动，例如数据从请求流向数据库再流向响应，也可以使用 `flowchart LR`。

---

## 3.2 开始节点、结束节点、判断节点、异常节点必须有颜色标识

为了让图更容易阅读，流程图中建议使用统一颜色样式。

必须至少区分以下节点：

| 节点类型 | 推荐颜色含义 |
|---|---|
| 开始节点 | 绿色，表示流程入口 |
| 结束节点 | 绿色，表示流程正常结束 |
| 判断节点 | 橙色，表示条件判断或分支 |
| 异常 / 失败节点 | 红色，表示异常、失败、无权限、参数错误等非正常路径 |
| 普通处理节点 | 蓝色，可选，用于普通业务处理步骤 |

推荐样式定义：

```mermaid
flowchart TD
    Start["开始"] --> CheckParam{"参数是否合法"}
    CheckParam -- "否" --> ParamError["返回参数错误"]
    CheckParam -- "是" --> Process["执行业务处理"]
    Process --> End["结束"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;

    class Start,End startEnd;
    class CheckParam decision;
    class ParamError error;
    class Process process;
```

---

## 3.3 开始和结束节点

流程图应尽量包含开始节点和结束节点。

推荐：

```mermaid
flowchart TD
    Start["开始"] --> Receive["接收接口请求"]
    Receive --> End["结束"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    class Start,End startEnd;
```

如果图是某个局部片段，例如只展示数据流或某个中间分支，可以不强制包含开始和结束节点，但完整逻辑流程图必须包含开始和结束节点。

---

## 3.4 判断节点

判断节点使用菱形：

```mermaid
flowchart TD
    Receive["接收请求"] --> CheckParam{"参数是否合法"}
    CheckParam -- "是" --> Continue["继续处理"]
    CheckParam -- "否" --> ParamError["返回参数错误"]

    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    class CheckParam decision;
    class ParamError error;
```

判断分支必须标明条件，例如：

```text
是 / 否
存在 / 不存在
成功 / 失败
有权限 / 无权限
满足 / 不满足
命中 / 未命中
```

判断节点必须使用判断语气，例如：

```text
参数是否合法
是否已登录
是否拥有操作权限
业务数据是否存在
状态是否允许变更
外部调用是否成功
```

---

## 3.5 异常分支

完整逻辑流程图必须体现异常分支。

异常节点、失败节点、无权限节点、参数错误节点、数据不存在节点等都应使用红色样式。

推荐：

```mermaid
flowchart TD
    CallRpc["调用外部服务"] --> CheckRpc{"调用是否成功"}
    CheckRpc -- "成功" --> Continue["继续处理"]
    CheckRpc -- "失败" --> RpcError["记录日志并返回外部服务异常"]

    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;

    class CheckRpc decision;
    class RpcError error;
```

常见异常节点包括：

- 返回参数错误；
- 返回未登录；
- 返回无权限；
- 返回数据不存在；
- 返回状态不合法；
- 返回外部服务异常；
- 返回数据库操作失败；
- 记录日志并抛出异常；
- 事务回滚；
- 返回业务失败。

---

## 3.6 子图规范

当流程较复杂时，可以使用 `subgraph` 分层。

推荐：

```mermaid
flowchart TD
    subgraph ControllerLayer["Controller 层"]
        Receive["接收接口请求"]
        Validate["校验请求参数"]
    end

    subgraph ServiceLayer["Service 层"]
        CheckBiz["执行业务校验"]
        Process["处理核心业务逻辑"]
    end

    subgraph ExceptionLayer["异常处理"]
        ParamError["返回参数错误"]
        BizError["返回业务异常"]
    end

    Receive --> Validate --> CheckBiz --> Process
    Validate -- "不合法" --> ParamError
    CheckBiz -- "不通过" --> BizError

    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    class ParamError,BizError error;
```

子图名称应体现层级或业务阶段，例如：

- Controller 层
- UAC 权限校验
- Service 层
- Domain 层
- 数据访问层
- 缓存处理
- 外部依赖
- 异常处理
- 返回响应

---

## 3.7 流程图规模控制

不限制单张流程图的节点数量。

如果业务流程本身很长，可以输出较长流程图，尤其是完整逻辑流程图、核心方法流程图。

但是需要遵守以下原则：

1. 图必须能表达完整业务链路；
2. 节点之间的方向要清晰；
3. 节点命名要能说明业务动作；
4. 分支条件必须明确；
5. 异常路径必须清楚；
6. 如果一张图已经明显难以阅读，可以主动拆成多张图；
7. 拆图时需要说明每张图分别表达什么。

推荐拆分方式：

| 场景 | 拆分方式 |
|---|---|
| Controller 到 Service 链路很长 | 拆成接口主流程图 + 关键 Service 方法流程图 |
| 分支很多 | 拆成主流程图 + 异常分支图 |
| UAC 权限复杂 | 单独输出 UAC 权限流程图 |
| 数据转换复杂 | 单独输出数据流向图 |
| 外部依赖很多 | 单独输出外部依赖调用图 |

原则是：**不要为了控制节点数而遗漏关键业务逻辑。**

---

# 4. SequenceDiagram 规范

## 4.1 参与者命名

参与者 ID 使用英文，展示名可以是中文或类名。

推荐：

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as UserController
    participant Service as UserService
    participant DB as Database
```

---

## 4.2 调用箭头

同步调用使用：

```mermaid
A->>B: 调用方法
```

返回结果使用：

```mermaid
B-->>A: 返回结果
```

异步消息或通知可以使用：

```mermaid
A-->>B: 发送异步消息
```

---

## 4.3 时序图必须体现返回

错误示例：

```mermaid
sequenceDiagram
    Client->>Controller: 请求
    Controller->>Service: 调用
    Service->>DB: 查询
```

正确示例：

```mermaid
sequenceDiagram
    Client->>Controller: 请求
    Controller->>Service: 调用
    Service->>DB: 查询
    DB-->>Service: 返回数据
    Service-->>Controller: 返回业务结果
    Controller-->>Client: 返回响应
```

---

## 4.4 时序图是否需要激活框

建议使用激活框，但不强制所有时序图都使用。

使用原则：

1. 简单时序图可以不使用激活框，避免图过于拥挤；
2. 涉及多层调用、嵌套调用、外部依赖、异常分支时，建议使用激活框；
3. 激活框用于表达某个参与者正在执行处理逻辑；
4. 每个 `activate` 必须有对应的 `deactivate`；
5. 不要过度使用激活框，导致图难以阅读。

推荐写法：

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as UserController
    participant Service as UserService
    participant DB as Database

    Client->>Controller: 发起查询请求
    activate Controller
    Controller->>Service: queryUser(request)
    activate Service
    Service->>DB: 查询用户数据
    activate DB
    DB-->>Service: 返回用户记录
    deactivate DB
    Service-->>Controller: 返回用户详情
    deactivate Service
    Controller-->>Client: 返回接口响应
    deactivate Controller
```

不推荐：

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as UserController

    Client->>Controller: 请求
    activate Controller
    Controller-->>Client: 响应
```

上面只有一个简单请求响应，激活框价值不大，可以省略。

---

## 4.5 条件分支

时序图中出现分支时，使用 `alt`：

```mermaid
sequenceDiagram
    Client->>Controller: 请求
    Controller->>Service: 处理请求

    alt 参数非法
        Service-->>Controller: 返回参数错误
    else 参数合法
        Service-->>Controller: 返回成功结果
    end

    Controller-->>Client: 返回响应
```

如果分支中使用激活框，需要注意 `activate` / `deactivate` 成对出现。

---

## 4.6 可选逻辑

可选逻辑使用 `opt`：

```mermaid
sequenceDiagram
    Service->>Cache: 查询缓存

    opt 缓存未命中
        Service->>DB: 查询数据库
        DB-->>Service: 返回数据
        Service->>Cache: 写入缓存
    end
```

---

## 4.7 循环逻辑

循环逻辑使用 `loop`：

```mermaid
sequenceDiagram
    Service->>DB: 查询待处理列表
    DB-->>Service: 返回列表

    loop 遍历每条记录
        Service->>Service: 执行业务处理
    end
```

---

# 5. 数据流图规范

数据流图使用 `flowchart LR`。

推荐结构：

```mermaid
flowchart LR
    Request["HTTP 请求"] --> RequestDTO["RequestDTO"]
    RequestDTO --> Controller["Controller 方法"]
    Controller --> UserCtx["用户上下文或UAC上下文"]
    UserCtx --> Service["Service 方法"]
    Service --> Query["查询条件对象"]
    Query --> DB["Database"]
    DB --> Entity["Entity"]
    Entity --> ResponseVO["ResponseVO"]
    ResponseVO --> Response["HTTP 响应"]

    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;
    class Request,RequestDTO,Controller,UserCtx,Service,Query,DB,Entity,ResponseVO,Response process;
```

要求：

1. 从左到右表达数据流；
2. 不要混入过多异常分支；
3. 节点重点放对象、字段、数据载体；
4. 边表示数据传递方向；
5. 正文中解释每一步转换含义；
6. 如果涉及 UAC，需要体现用户上下文、角色、权限码或租户上下文的数据流。

---

# 6. 关键方法流程图规范

关键方法流程图必须聚焦单个方法，不要把整个接口流程全部塞进去。

推荐结构：

```mermaid
flowchart TD
    Start["进入方法"] --> ReadInput["读取请求参数和上下文"]
    ReadInput --> CheckCore{"核心条件是否满足"}
    CheckCore -- "不满足" --> Fail["返回失败或抛出业务异常"]
    CheckCore -- "满足" --> Process["执行业务处理"]
    Process --> Return["返回处理结果"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;

    class Start,Return startEnd;
    class CheckCore decision;
    class Fail error;
    class ReadInput,Process process;
```

每个关键方法流程图之前必须说明：

```text
选择该方法的原因：
```

---

# 7. Mermaid 可渲染性要求

为了保证 Mermaid 可以正常渲染，必须遵守：

1. 节点 ID 不使用中文；
2. 节点文本放在双引号中；
3. 不在节点文本中使用复杂符号；
4. 不在节点文本中直接写泛型尖括号，例如 `Result<UserVO>`；
5. 泛型类型应写成普通文本，例如 `Result of UserVO`；
6. 分支文本使用简单词语；
7. 图中不要使用 Markdown 表格；
8. 图中不要使用代码块；
9. 图中不要使用过长 SQL；
10. 图中不要直接写 JSON；
11. 每个 `activate` 必须有对应的 `deactivate`；
12. `classDef` 定义后必须通过 `class 节点ID 样式名` 应用到节点；
13. 同一张图中的样式命名应保持一致，例如 `startEnd`、`decision`、`error`、`process`。

---

# 8. 推荐图模板

## 8.1 Controller 核心时序图模板

简单版：

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as Controller
    participant Service as Service
    participant DB as Database

    Client->>Controller: 发起接口请求
    Controller->>Service: 调用业务方法
    Service->>DB: 查询或更新数据
    DB-->>Service: 返回数据结果
    Service-->>Controller: 返回业务结果
    Controller-->>Client: 返回接口响应
```

带激活框版：

```mermaid
sequenceDiagram
    participant Client as Client
    participant Controller as Controller
    participant Service as Service
    participant DB as Database

    Client->>Controller: 发起接口请求
    activate Controller
    Controller->>Service: 调用业务方法
    activate Service
    Service->>DB: 查询或更新数据
    activate DB
    DB-->>Service: 返回数据结果
    deactivate DB
    Service-->>Controller: 返回业务结果
    deactivate Service
    Controller-->>Client: 返回接口响应
    deactivate Controller
```

---

## 8.2 Controller 核心业务流程图模板

```mermaid
flowchart TD
    Start["开始"] --> Receive["接收接口请求"]
    Receive --> Validate["校验请求参数"]
    Validate --> CallService["调用业务 Service"]
    CallService --> Process["处理核心业务逻辑"]
    Process --> BuildResp["组装接口响应"]
    BuildResp --> End["返回结果"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;

    class Start,End startEnd;
    class Receive,Validate,CallService,Process,BuildResp process;
```

---

## 8.3 Controller 完整逻辑流程图模板

```mermaid
flowchart TD
    Start["接口入口"] --> CheckParam{"参数是否合法"}
    CheckParam -- "否" --> ParamError["返回参数错误"]
    CheckParam -- "是" --> CheckAuth{"是否有权限"}
    CheckAuth -- "否" --> AuthError["返回无权限"]
    CheckAuth -- "是" --> CallService["调用业务 Service"]
    CallService --> CheckData{"业务数据是否存在"}
    CheckData -- "否" --> NotFound["返回数据不存在"]
    CheckData -- "是" --> Process["执行业务处理"]
    Process --> CheckResult{"处理是否成功"}
    CheckResult -- "否" --> BizError["返回业务失败"]
    CheckResult -- "是" --> Success["返回成功响应"]
    Success --> End["结束"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;

    class Start,End startEnd;
    class CheckParam,CheckAuth,CheckData,CheckResult decision;
    class ParamError,AuthError,NotFound,BizError error;
    class CallService,Process,Success process;
```

---

## 8.4 UAC 权限流程图模板

```mermaid
flowchart TD
    Start["接口请求进入"] --> LoginCheck{"是否已登录"}
    LoginCheck -- "否" --> LoginFail["返回未登录"]
    LoginCheck -- "是" --> RoleCheck{"是否满足角色要求"}
    RoleCheck -- "否" --> RoleFail["返回无角色权限"]
    RoleCheck -- "是" --> PermCheck{"是否拥有权限码"}
    PermCheck -- "否" --> PermFail["返回无操作权限"]
    PermCheck -- "是" --> DataPermCheck{"是否满足数据权限"}
    DataPermCheck -- "否" --> DataPermFail["返回无数据权限"]
    DataPermCheck -- "是" --> Continue["继续执行业务逻辑"]
    Continue --> End["结束"]

    classDef startEnd fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20;
    classDef decision fill:#FFF3E0,stroke:#EF6C00,stroke-width:2px,color:#E65100;
    classDef error fill:#FFEBEE,stroke:#C62828,stroke-width:2px,color:#B71C1C;
    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;

    class Start,End startEnd;
    class LoginCheck,RoleCheck,PermCheck,DataPermCheck decision;
    class LoginFail,RoleFail,PermFail,DataPermFail error;
    class Continue process;
```

---

## 8.5 数据流图模板

```mermaid
flowchart LR
    HttpReq["HTTP 请求"] --> ReqDTO["RequestDTO"]
    ReqDTO --> Controller["Controller 方法"]
    Controller --> UserCtx["用户上下文或UAC上下文"]
    UserCtx --> Service["Service 方法"]
    Service --> QueryObj["查询条件对象"]
    QueryObj --> DB["Database"]
    DB --> Entity["Entity"]
    Entity --> RespVO["ResponseVO"]
    RespVO --> HttpResp["HTTP 响应"]

    classDef process fill:#E3F2FD,stroke:#1565C0,stroke-width:1px,color:#0D47A1;
    class HttpReq,ReqDTO,Controller,UserCtx,Service,QueryObj,DB,Entity,RespVO,HttpResp process;
```
