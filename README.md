# 定制审核开发发布手册

更新时间：2026-07-14

## 1. 开发协作规则

### 1.1 默认不要编译或启动服务

代码修改完成后，默认只做静态检查，然后停止。

除非用户明确要求，否则不要执行：

```text
1. 不运行 Maven、Gradle、npm、pnpm 等编译、构建或测试命令。
2. 不启动前端 dev server（开发服务）或后端服务。
3. 不为了编译额外下载或安装 JDK、Node、依赖包等环境。
4. 不做浏览器页面验证。
```

#### 测试类修改约定

定制开发过程中，默认不新增或修改测试类。只有用户明确要求编写或调整测试类时，才处理测试代码；不要仅为了补齐覆盖率或满足个人习惯擅自增加测试类。

默认只检查：

```text
1. 本次修改的文件路径和代码引用是否正确。
2. 前后端接口地址、参数和字段是否对应。
3. import（导入）、路由、SQL 和配置是否明显有误。
4. git diff（代码差异）里是否混入无关改动。
```

只有用户明确说“编译、构建、测试、启动服务、打开页面验证”时，才执行对应操作。

### 1.2 代码修改原则

```text
1. 先判断项目和模块职责，再改代码。
2. 先搜索已有实现，能复用或扩展就不要另起一套。
3. 优先不改 pom.xml；必须修改时先说明原因。
4. 调用方只依赖 API 包，不要随便增加 xxx-server 实现依赖。
5. 用户明确不要兜底时，不要私自增加默认值、默认结果或默认文案。
6. MQ 和异步任务必须有状态校验、幂等控制和失败处理。
7. 关键异常必须记录日志、更新状态并返回明确失败结果。
8. 文档、SQL、代码统一使用 UTF-8。
9. commit message（提交说明）使用中文并写清改动内容。
```

### 1.3 API 依赖规则

```text
1. iai-agent-api 不依赖 iai-task-api。
2. iai-task-api 不依赖 iai-agent-api。
3. 谁提供接口，谁维护自己的 DTO 和 POJO。
4. 跨项目对象转换放在 biz、server 或 task 执行层。
5. 不要在一个 API 包中直接使用另一个 API 包的对象。
```

### 1.4 分支合并规则

```text
1. 当前开发分支先提交并 push。
2. 切到 dev，执行 git pull --ff-only origin dev。
3. 合并前检查冲突；有冲突必须通知，不能自行乱合。
4. 无冲突后，把开发分支合并到 dev 并 push。
5. 完成后停留在 dev，不要自动切回原分支。
6. 禁止把 dev 反向合并回开发分支。
7. 严禁在开发分支上执行 `git merge dev`、`git pull origin dev` 或其他把 dev 历史带回 feature 的操作；这会污染开发分支提交记录。
8. 如果开发分支落后 dev，不要反向合并 dev；优先从最新 dev 新拉短分支，或只 cherry-pick 本次确实需要的单个提交。
```

## 2. 项目和职责

涉及仓库：

```text
D:\code\iai-agent
D:\code\iai-task
```

主要模块：

```text
iai-agent
  iai-agent-api       对外 RPC 契约和 DTO
  iai-agent-biz       进件、落库、结果回调
  iai-agent-server    智能体服务

iai-task
  iai-task-api        任务 RPC 契约和 DTO
  iai-task-general-job
  iai-task-executor   执行任务树和大模型调用
```

职责总结：

```text
iai-agent：接收请求、保存数据、接收最终结果。
iai-task：执行任务树、调用大模型、回调 agent。
```

知识召回调用链：

```text
iai-task
  -> iai-agent-api
  -> agent-server
  -> yudao-module-ai-server
```

注意：

```text
1. iai-task 不直接依赖 yudao-module-ai-api。
2. yudao-module-ai 是父 pom，不是业务 jar。
3. ai-server 不单独部署，AI 能力随 agent-server 发布。
4. infra-server 不单独部署，相关能力随 system-server 发布。
```

## 3. 分支和版本

```text
feature/custom-audit -> 1.1.0-SNAPSHOT
dev                  -> 1.2.0-SNAPSHOT
```

Jenkins dev 环境使用 `1.2.0-SNAPSHOT`，因此给 dev 使用的 API 包必须在 dev 分支 deploy（发布私服）。

不要在 `feature/custom-audit` 上 deploy 给 dev 使用，否则 Jenkins 可能找不到新类。

典型报错：

```text
cannot find symbol
CustomAuditDataApi
CustomAuditDataQueryDTO
```

遇到这类错误，先确认 Jenkins 拉取的 `iai-agent-api` 版本是否正确。

## 4. 发布顺序

只发布本次有改动的 API 包，不要重复发布未修改模块。

推荐顺序：

```text
1. 在 iai-agent 的 dev 分支 deploy iai-agent-api。
2. 如果 iai-task-api 有修改，在 iai-task 的 dev 分支 deploy iai-task-api。
3. 发布 agent-server。
4. 发布 iai-task-executor。
```

一句话：先发 API，再发服务；先发 agent-server，再发 task-executor。

## 5. 发布命令

发布 `iai-agent-api`：

```powershell
cd D:\code\iai-agent
git checkout dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl iai-agent-api -am clean deploy `
  -DskipTests -Psz-maven-repo
```

发布 `iai-task-api`：

```powershell
cd D:\code\iai-task
git checkout dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl iai-task-api -am clean deploy `
  -DskipTests -Psz-maven-repo
```

成功标志：

```text
BUILD SUCCESS
Uploaded to sz-snapshots
版本号为 1.2.0-SNAPSHOT
```

### 5.0.1 `iai-task-framework` 私服发布（运行时框架有修改时）

`iai-task-framework` 是任务执行框架，不属于 API 包。若修改了任务上下文、并行执行、分片执行、跳过逻辑、重试逻辑等框架代码，必须在 `dev` 分支将该包发布到私服，然后重新部署 `task-executor`（K8s 应用名通常为 `task-server`）。

本次资质审核动态路由涉及 `Context` 的 `skipSet` 上下文传递，因此需要发布该包。

```powershell
cd D:\code\iai-task
git switch dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl iai-task-framework clean deploy `
  -DskipTests -Psz-maven-repo
```

成功标志：

```text
BUILD SUCCESS
Uploaded to sz-snapshots
iai-task-framework:1.2.0-SNAPSHOT
```

注意：这里不要使用 `-am`，只发布本次修改的 `iai-task-framework`，避免将未修改的上游模块一起上传。发布完成后，再重新构建、部署 `iai-task-executor`/`task-server`，否则运行中的服务仍可能使用旧框架包。

### 5.1 portal-server 缺包

Jenkins 构建 `yudao-module-system-server` 时，如果提示找不到：

```text
cn.iocoder.cloud:yudao-module-portal-server:2026.01-SNAPSHOT
```

在 `iai-cloud` 的 dev 分支执行：

```powershell
cd D:\code\iai-cloud
git checkout dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl yudao-module-portal/yudao-module-portal-server `
  clean deploy -DskipTests -Psz-maven-repo
```

### 5.1.1 iai-cloud 单模块发布禁止使用 `-am`

`iai-cloud` 向私服发布单个业务服务包时，`-pl` 后面**禁止追加 `-am`**。

原因：`-am` 会把上游基础模块一并执行 `deploy`，并非只构建依赖。本机曾因此尝试上传无关的 `yudao-spring-boot-starter-biz-ip`，被私服以 `413 Request Entity Too Large` 拒绝，目标业务包没有开始发布。

正确规则：

```text
1. 只发布本次实际变更的 xxx-server 包。
2. 不使用 -am；依赖由私服已有 SNAPSHOT 包提供。
3. 先确认当前在 dev 分支且工作区干净，再执行发布。
4. 发布成功后，以 BUILD SUCCESS 和 Uploaded to sz-snapshots 为准。
```

产品化服务包示例：

```powershell
cd D:\code\iai-cloud
git checkout dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl yudao-module-productization/yudao-module-productization-server `
  clean deploy -DskipTests -Psz-maven-repo
```

售卖方案服务包示例：

```powershell
cd D:\code\iai-cloud
git checkout dev
git pull --ff-only origin dev

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  -pl yudao-module-commerce/yudao-module-commerce-server `
  clean deploy -DskipTests -Psz-maven-repo
```

如果发布命令提示缺少某个同版本依赖，先确认该依赖是否已经在私服存在；只有确认确实缺包时，才单独发布那个缺失模块，仍不能通过 `-am` 批量带出基础模块。

### 5.2 前端本地代理远端域名验证

前端页面样式、布局、交互改完后，如果只是自己或同事先看效果，不一定要马上发布前端包。可以本地启动 `iai-fe`，页面代码使用本地最新代码，接口通过 Vite 代理请求远端域名。

典型场景：

```text
1. 前端代码已提交或在本地工作区。
2. 后端接口和数据库已经在远端环境可用。
3. 只想验证页面展示效果，不想等前端重新发版。
```

关键配置在 `D:\code\iai-fe\.env.local`：

```properties
VITE_BASE_URL='https://iai.jd.com'
VITE_API_URL=/admin-api
```

含义：

```text
1. 浏览器访问本地前端地址。
2. 页面代码来自 D:\code\iai-fe 当前分支。
3. /admin-api 请求由 Vite dev server 代理到 VITE_BASE_URL。
4. 例如 /admin-api/portal/page/published 会代理到 https://iai.jd.com/admin-api/portal/page/published。
```

启动方式：

```powershell
cd D:\code\iai-fe
npm run dev
```

如果本机安装了 `pnpm`，也可以使用：

```powershell
cd D:\code\iai-fe
pnpm dev
```

#### 5.2.1 固定启动模式和端口（重要）

本地使用远端开发环境后端时，必须使用 `env.dev` 模式。项目中的 `npm run dev` 已经固定为 `vite --mode env.dev`。

为了保持浏览器访问地址为 `http://localhost/`，统一使用以下命令启动：

```powershell
cd D:\code\iai-fe
npm run dev -- --host 127.0.0.1 --port 80
```

如使用 `pnpm`：

```powershell
cd D:\code\iai-fe
pnpm dev --host 127.0.0.1 --port 80
```

不要使用以下启动方式：

```powershell
npm run dev-server
vite --mode dev
```

原因：`dev` 模式会加载 `.env.dev`，其中 `VITE_BASE_URL` 为空；`/admin-api` 会被 Vite 错误代理到本机默认后端，而不是 `.env.local` 中配置的远端开发环境。

典型现象：

```text
页面一直显示“正在加载中”
GET http://localhost/admin-api/system/dict-data/simple-list 返回 500
```

排查和修复：

```text
1. 先关闭错误模式启动的 Vite 进程。
2. 使用 npm run dev -- --host 127.0.0.1 --port 80 重新启动。
3. 刷新浏览器并重新登录。
4. Network 中未登录时接口返回 401 属于正常现象；登录后应返回业务数据或 200。
```

启动成功后看控制台输出的 Local 地址，例如：

```text
http://localhost/
```

常用验证地址：

```text
http://localhost/portal/home
http://localhost/portal/solution
http://localhost/portal/market
http://localhost/portal/announcements
http://localhost/operation-center/portal/portal
```

注意：

```text
1. 这种方式只用于本地验证，不等于线上或 dev 环境已经发布。
2. 如果接口需要登录态，localhost 可能拿不到生产域名 Cookie，需要重新登录或用远端环境可识别的登录方式。
3. 如果要让所有人通过 dev 域名看到改动，仍然需要发布前端包。
4. 不要为了本地验证提交 .env.local 的个人临时改动。
```

### 5.3 工品查前端（jdi-gpc）本地启动与登录验证

工品查前端项目为 `D:\code\jdi-gpc`，不能沿用 `iai-fe` 的 `localhost` 启动方式。该项目的开发脚本会将 Vite 绑定到 `web.jd.com:8000`，用来保持 JD 域名下的登录回跳和 Cookie 作用域。

首次启动前，以管理员身份编辑 hosts 文件 `C:\Windows\System32\drivers\etc\hosts`，加入：

```text
127.0.0.1 web.jd.com
```

启动命令：

```powershell
cd D:\code\jdi-gpc
npm run dev
```

启动成功后，浏览器必须访问：

```text
http://web.jd.com:8000/
```

不要访问 `http://localhost:8000/`。若从 localhost 发起接口请求返回 401，前端会跳转京东 Passport；Passport 回跳后不能在 localhost 上复用 `.jd.com` 域的登录态，容易最终落到京东商城。

当前 `dev` 模式的业务接口指向 beta 环境：

```text
VITE_APP_API_BASE=//beta-mkt-galaxy.jd.com
VITE_APP_AI_API_BASE=//beta-mkt-galaxy-ai.jd.com
```

登录或接口仍返回 401 时，按以下顺序排查：

```text
1. 确认地址栏是 http://web.jd.com:8000/，不是 localhost。
2. 确认 hosts 中 web.jd.com 指向 127.0.0.1；修改 hosts 后重新打开浏览器页面。
3. 在该地址重新完成京东登录，再刷新页面。
4. 若浏览器或公司代理没有绕过本机 hosts，给 web.jd.com 配置本机代理绕过后重试。
5. 在 Network 中确认请求实际发往 beta-mkt-galaxy.jd.com，并检查该账号是否具备工品查权限。
```

本机验证完成后，使用 Ctrl+C 停止 Vite 开发服务；hosts 配置仅用于本机，不提交到代码仓库。

### 5.4 智能体前端（tdc-iai-intellect web）local-mock 本地启动

项目路径 `D:\code\tdc-iai-intellect\web`，pnpm workspace 两个应用：

```text
web-client   客户端，local-mock 端口 3000
web-ops      运营端，local-mock 端口 3001
```

local-mock 模式不含后端：manage 请求（登录/菜单/字典）由 mock 数据拦截，业务 CRUD 页面骨架可见但接口会失败，仅用于验证前端页面本身。

启动前确认三件事：

```text
1. 分支：feature/client-iai-fe-master-baseline-v2（该分支目录为 web-client/web-ops，与 master 的 tdc-iai-intellect-web-* 目录名不同）。
2. env 文件：web-client/.env.local-mock 与 web-ops/.env.local-mock 必须存在。.gitignore 忽略了 .env.*，换机器或重新 clone 后需要手动补建：
   VITE_RUN_MODE=local-mock
   VITE_PORT=3000（client）/ 3001（ops）
   VITE_BASE_PATH=/
   VITE_OPEN=false
   VITE_LOGIN_MODE=mock
3. 依赖：web 根目录执行 pnpm install。
```

启动命令：

```powershell
cd D:\code\tdc-iai-intellect\web
# 确认 pnpm 已加入 PATH 后执行
node scripts/dev.mjs 1 all    # 同时启动 client(3000) + ops(3001)
node scripts/dev.mjs 1 client # 只启动 client
node scripts/dev.mjs 1 ops    # 只启动 ops
```

### 5.4.1 智能体前端本地连接测试环境

如果需要使用本地最新前端代码，同时验证测试环境的真实登录和业务接口，不要使用 `local-mock`，应使用 `gateway` 模式。

当前测试环境配置如下：

```text
前端网关：http://dev.iai.jingcaiyun.com
管理端 API 前缀：/admin-api
登录接口：/admin-api/system/auth/login
默认租户：1
```

启动运营端：

```powershell
cd D:\code\tdc-iai-intellect\web\web-ops
npm run dev -- --mode gateway --host 127.0.0.1 --port 3002
```

浏览器访问：

```text
http://localhost:3002/login
```

请求链路：

```text
localhost:3002/admin-api/**
  -> Vite 代理
  -> http://dev.iai.jingcaiyun.com/admin-api/**
```

说明：浏览器地址显示 `localhost` 是正常的，接口由 Vite 代理转发到测试环境。登录请求会自动携带 `tenant-id: 1`。如果后端分配的租户不是 `1`，修改 `web/web-ops/.env.gateway` 中的 `VITE_APP_DEFAULT_LOGIN_TENANT_ID`。

两种模式的区别：

```text
local-mock：登录、菜单、字典使用假数据，只验证页面和交互
gateway：登录和业务接口请求测试环境，验证真实账号、权限和后端数据
```

本地连接测试环境只用于联调，不代表代码已经发布到测试环境。

如果 PowerShell 提示 `pnpm` 不是命令，可先临时补充 npm 全局命令目录：

```powershell
$env:Path += ";$env:APPDATA\npm"
node scripts/dev.mjs 1 all
```

也可以绕过组合脚本，分别启动两个应用：

```powershell
cd D:\code\tdc-iai-intellect\web\web-client
npm run dev -- --mode local-mock --host 127.0.0.1 --port 3000

cd D:\code\tdc-iai-intellect\web\web-ops
npm run dev -- --mode local-mock --host 127.0.0.1 --port 3001
```

验证地址：

```text
http://localhost:3000/   client
http://localhost:3001/   ops
```

本次踩坑记录（Windows）：

```text
1. 端口 3000/3001 被残留 vite 僵尸进程占用时，页面会一直 404；先用 netstat -ano 找到 PID，taskkill 掉再启动。
2. scripts/dev.mjs 曾把包名（tdc-web-client）当目录名（web-client）拼 env 路径，报"缺少 env 文件"是误报，env 实际存在。
3. 本机 pnpm 未加入 PATH 时，dev.mjs 内的 spawn('pnpm') 会报 `pnpm is not recognized`；可按上面的方式临时补充
   `%APPDATA%\npm`，或直接使用 npm 分别启动两个应用。当前 dev.mjs 仍直接调用 `pnpm`，没有自动解析完整路径。
4. vite.config.ts 引用 `./build/vite` 插件目录（createVitePlugins + optimize），但仓库根 `.gitignore` 的
   `build/` 规则仍会忽略两个应用的 build/ 目录。当前目录在本机存在，但未纳入 Git；重新 clone 或执行 git clean 后，
   可能报 `Could not resolve "./build/vite"`，需要先恢复该目录或调整 `.gitignore` 后再启动。
5. dev.mjs 的 --filter 参数走 pnpm --filter <包名>，包名即目录名（tdc-iai-intellect-web-client/ops），
   env 校验直接用 filter 拼路径即可，不要再做 replace('tdc-','') 之类的目录名换算。
```

## 6. Maven 配置

统一使用：

```text
D:\code\工品查接口对接\settings-iai.xml
```

不要把 `effective-settings-iai.xml` 当成正式发布配置，它只是排查时的生效配置快照。

私服返回 `401 Unauthorized` 时，优先检查上传权限，不要先怀疑代码。

发布验证需要隔离本机缓存时，可在用户明确要求后使用临时 Maven 仓库：

```powershell
$m2 = "D:\code\.tmp-m2-release-check"
New-Item -ItemType Directory -Force -Path $m2

mvn -s "D:\code\工品查接口对接\settings-iai.xml" `
  "-Dmaven.repo.local=$m2" -U `
  -pl iai-agent-server -am clean package `
  -DskipTests -Psz-maven-repo
```

临时 Maven 目录不用提交，也不用长期保留。

## 7. 定制审核接口

两步接口：

```text
POST /app-api/agent/custom-audit/execute/data/submit
保存明细并返回 batchId，不启动审核。

POST /app-api/agent/custom-audit/execute/job/submit
根据 batchId 创建 job 并启动任务树。
```

一步接口：

```text
POST /app-api/agent/custom-audit/execute/submit
保存明细并创建 job。
```

注意：

```text
1. /data/submit 不会真正执行审核。
2. /job/submit 才会启动任务。
3. 同一个 batchId 不要重复调用 /job/submit。
4. 第一次创建任务后，detail 中的 job_id 会从 0 更新为真实 jobId。
```

## 8. 数据表

当前通用结果表：

```text
general_job_data_detail       保存每条进件数据和最终结果
general_job_data_detail_item  保存拆分后的模块结果
```

关键字段：

```text
customer_job_code  客户任务编码
data_code          数据编码，同一客户任务内唯一
data_name          数据名称
additional_info    扩展信息
```

`custom_audit_result` 是旧结果表，新功能优先使用通用 detail/item 表。

## 9. 任务树执行链

```text
readCustomAuditData
  -> 读取 detail 数据

llmTrademarkAudit / llmBrandAuthAudit / llmQualityAudit
  -> 分别执行商标、品牌授权、质检审核

saveTrademarkAudit / saveBrandAuthAudit / saveQualityAudit
  -> 保存模块结果到任务上下文

mergeCustomAuditResult
  -> 合并结果

finishJob 回调
  -> agent-server 保存最终结果
```

`save` 节点不是最终落库点，真正的最终写库发生在任务结束回调。

## 10. agentId 选择

三节点定制审核使用：

```text
agentId = 55
```

不要用 `agentId = 52` 验证三节点任务树：

```text
52：基础版旧单节点任务树。
55：标准任务树 V1，包含商标、授权、质检三条审核线。
```

任务正常时，`job_task_record` 应出现：

```text
llmTrademarkAudit
saveTrademarkAudit
llmBrandAuthAudit
saveBrandAuthAudit
llmQualityAudit
saveQualityAudit
mergeCustomAuditResult
```

## 11. 分片任务不回填结果

现象：

```text
任务执行成功，大模型也有返回，但最终结果为空、DEFAULT，
或者 process_result_data 仍是原始入参。
```

原因：`distributeTask` 只等待子任务完成，不会把子任务最终结果合并回父任务。

正确配置：

```text
splitCustomAudit        customAudit           splitTask      enabled = 0
partitionCustomAudit    customAudit           partitionTask  enabled = 1, partition_size = 50, concurrency = 3
flowCustomBatchAudit    partitionCustomAudit  flowTask       enabled = 1
```

修正 SQL：

```sql
UPDATE agent_task_config
SET enabled = 0
WHERE agent_id = 55
  AND code = 'splitCustomAudit'
  AND deleted = 0;

UPDATE agent_task_config
SET type = 'partitionTask',
    seq = 0,
    partition_size = 50,
    concurrency = 3
WHERE agent_id = 55
  AND code = 'partitionCustomAudit'
  AND deleted = 0;

SELECT code, parent_code, type, enabled, seq, partition_size, concurrency
FROM agent_task_config
WHERE agent_id = 55
  AND code IN ('splitCustomAudit', 'partitionCustomAudit', 'flowCustomBatchAudit')
  AND deleted = 0
ORDER BY seq, code;
```

## 12. 联调排查 SQL

查询任务节点：

```sql
SELECT id, job_id, agent_id, task_code, task_status,
       parent_id, seq, llm_request_id, start_time, end_time
FROM job_task_record
WHERE job_id = 真实jobId
ORDER BY create_time, seq, id;
```

旧链路仍使用旧表时，可查询：

```sql
SELECT id, batch_id, job_id, biz_id, data_status, create_time, update_time
FROM custom_audit_data_detail
WHERE batch_id = '真实batchId';

SELECT id, job_id, detail_id, biz_id, audit_status,
       audit_result, audit_result_remark, create_time, update_time
FROM custom_audit_result
WHERE job_id = 真实jobId;
```

如果代码已经迁移到 `general_job_data_detail` 和 `general_job_data_detail_item`，排查时必须改查新表。

## 13. 联调判断

```text
test-custom-001：只有商标注册证，品牌授权和质检材料缺失属于预期。
test-custom-002：只有品牌授权书，商标注册证和质检材料缺失属于预期。
```

商标有效期判断需要统一日期时，可传：

```json
"ext": {
  "auditDate": "2026-06-10",
  "warningDays": 90
}
```

## 14. 发布和排查检查表

```text
1. 确认代码改在正确项目和模块。
2. 确认 dev 分支版本是 1.2.0-SNAPSHOT。
3. 只 deploy 本次修改过的 API 包。
4. 使用 settings-iai.xml。
5. 先发布 agent-server，再发布 task-executor。
6. 三节点联调用 agentId = 55。
7. 同一个 batchId 不重复调用 /job/submit。
8. 任务树异常先查 agent_task_config 和 job_task_record。
9. 结果异常先确认查询的是新通用表还是旧表。
10. 未经用户明确要求，代码写完后不编译、不构建、不启动服务。
```

## 15. 开放 API 客户端无法获取 Token

### 15.1 现象

调用开放 API 的客户端取 Token 接口时：

```text
POST /app-api/system/oauth2/access-token
Body: { "clientId": "客户端编号", "clientSecret": "客户端密钥" }
```

返回：

```text
code = 1002020003
msg  = 不支持该授权类型
```

此时业务接口尚未开始调用，问题发生在获取 Token 阶段。

### 15.2 如何定位

1. 对照一个可正常取 Token 的客户端：同样只传 `clientId` 和 `clientSecret` 能返回 `code = 0`，说明接口、工具包和平台整体可用。
2. 查看后端 `OAuth2OpenAppController`：`/access-token` 未传 `refreshToken` 时，固定按 `client_credentials`（应用凭证模式）处理；传了 `refreshToken` 时才按 `refresh_token` 处理。
3. 查看 `OAuth2ClientServiceImpl`：错误码 `1002020003` 只会在客户端的 `authorizedGrantTypes` 不包含当前授权类型时抛出。它不是密钥错误，也不是租户请求头错误。
4. 在“开放接入 -> 应用管理”中搜索对应客户端，检查“令牌授权模式”。本次实际看到该客户端只配置了“密码模式”，没有“应用凭证”，因此无法用 `clientId + clientSecret` 换取 Token。

### 15.3 正确处理方式

在“开放接入 -> 应用管理”中，搜索目标客户端并点击“编辑”：

```text
保留：密码模式（password）
新增：应用凭证（client_credentials）
新增：刷新令牌（refresh_token）
```

保存后，客户端的授权类型应至少包含：

```text
password
client_credentials
refresh_token
```

重新使用原来的 `clientId + clientSecret` 调用 `/app-api/system/oauth2/access-token`。返回 `code = 0` 后，再继续调业务接口。

### 15.4 容易走错的地方

```text
系统管理 -> 三方登录 -> 三方应用
```

这是第三方登录（社交登录）配置，不是开放 API 的 OAuth2 客户端配置，修改它不会解决取 Token 问题。

正确页面的组件路径是：

```text
system/oauth2/client/index
SystemOAuth2Client
```

如果左侧没有“开放接入 -> 应用管理”，可在“菜单管理”中搜索 `应用管理`，确认组件名称为 `SystemOAuth2Client` 的菜单及其父菜单已启用，并刷新菜单缓存。

### 15.5 缓存说明

通过页面保存客户端配置时，后端会清理 OAuth 客户端缓存，通常不需要重启服务。若直接修改数据库，则必须清理对应 Redis 缓存或重启全部应用节点，否则服务仍可能读取旧的授权类型。

## 16. 工品查商品分批推送参数规范

### 16.1 问题场景

工品查同品类接口的 `productInfos` 单次最多传 100 条商品。当一个任务包含 120 条商品时，需要拆成两次请求，例如第一批 100 条、第二批 20 条。

联调时容易产生以下疑问：

```text
两次请求是否使用相同的 customerTaskId 和 traceId？
是否只有 taskSkuBatchNum 和 taskSkuSyncStatus 不同？
```

### 16.2 发生原因

根本原因是没有区分“任务级标识”和“请求级标识”：

1. `customerTaskId` 是任务级标识，用于把多批商品归并为同一个业务任务。
2. `traceId` 是请求级链路标识，用于定位某一次 HTTP 请求，每次调用都应生成新值。
3. `taskSkuTotalNum` 描述整个任务的商品总数，不是当前批次的商品数量。
4. `taskSkuBatchNum` 描述当前请求是该任务的第几批。
5. `taskSkuSyncStatus` 用于通知工品查商品是否已经全部传完；只有最后一批传 `1` 才会触发后续计算。

如果两批使用不同的 `customerTaskId`，工品查会将其识别为两个任务，无法合并计算。如果最后一批仍传 `taskSkuSyncStatus = 0`，任务会一直处于等待数据同步完成的状态。

### 16.3 正确入参规范

以 120 条商品拆成两批为例：

| 字段 | 第一批 100 条 | 第二批 20 条 | 规则 |
| --- | --- | --- | --- |
| `customerTaskId` | `TASK_20260715_001` | `TASK_20260715_001` | 同一任务的所有批次必须完全一致，并保证任务 ID 全局唯一 |
| `traceId` | `TRACE_20260715_001` | `TRACE_20260715_002` | 每次 HTTP 请求使用新的唯一值 |
| `taskSkuTotalNum` | `120` | `120` | 始终填写整个任务的商品总数 |
| `taskSkuBatchNum` | `1` | `2` | 按实际推送顺序递增 |
| `taskSkuSyncStatus` | `0` | `1` | 非最后一批传 `0`，最后一批传 `1` |
| `productInfos` | 当前批次 100 条 | 当前批次 20 条 | 单次不超过 100 条 |

除上述字段外，两批请求的 `appCode`、`customerPoolCode` 和业务接口类型也应保持一致。每批请求都需要根据该批完整请求体重新生成 `signature`，不能复用上一批签名。

### 16.4 请求示例

第一批：

```json
{
  "traceId": "TRACE_20260715_001",
  "appCode": "YOUR_APP_CODE",
  "customerPoolCode": "YOUR_POOL_CODE",
  "customerTaskId": "TASK_20260715_001",
  "taskSkuTotalNum": 120,
  "taskSkuBatchNum": 1,
  "taskSkuSyncStatus": 0,
  "apiVersion": "2.0",
  "productInfos": [
    "第一批的 100 条商品"
  ],
  "signature": "根据第一批请求体生成的签名"
}
```

第二批：

```json
{
  "traceId": "TRACE_20260715_002",
  "appCode": "YOUR_APP_CODE",
  "customerPoolCode": "YOUR_POOL_CODE",
  "customerTaskId": "TASK_20260715_001",
  "taskSkuTotalNum": 120,
  "taskSkuBatchNum": 2,
  "taskSkuSyncStatus": 1,
  "apiVersion": "2.0",
  "productInfos": [
    "第二批的 20 条商品"
  ],
  "signature": "根据第二批请求体生成的签名"
}
```

### 16.5 当前转接实现风险

当前 `iai-agent` 工品查转接代码尚未完整支持上述分批语义：

1. `GpcHttpClient.syncCustomerProductInfo` 使用当前批次的 `products.size()` 填写 `taskSkuTotalNum`，120 条拆批后会分别变成 100 和 20，而不是两次都传 120。
2. `taskSkuBatchNum` 当前固定写为 `1`，第二批无法表达为第 2 批。
3. 当前工品查请求体没有设置 `traceId`。
4. 对外的 `GoodsSubmitReqVo` 只开放了 `taskSkuSyncStatus`，没有开放 `taskSkuTotalNum` 和 `taskSkuBatchNum`，调用方无法将完整的分批信息传入转接层。

因此，在修复转接代码前，不能仅通过两次调用 `/agent/sku/v1/submit` 并修改 `taskSkuSyncStatus`，就认为已经完整满足工品查分批入参规范。

### 16.6 联调检查项

```text
1. 同一任务所有批次的 customerTaskId 是否完全一致。
2. 每次请求的 traceId 是否不同。
3. 每一批的 taskSkuTotalNum 是否都等于任务总商品数。
4. taskSkuBatchNum 是否从 1 开始按顺序递增。
5. 是否只有最后一批的 taskSkuSyncStatus 为 1。
6. productInfos 单次是否不超过 100 条。
7. 每批 signature 是否根据本批请求体重新生成。
8. 最后一批提交后，再调用 queryJobStatusMap 查询任务状态。
```

## 17. 工品查 sameProducts 返回口径和分数说明

### 17.1 问题场景

甲方可能会问：

```text
根据任务查询响应结果中 sameProducts 字段，是否需要达到一定得分才会返回？
比如 60 分以上才返回？
```

### 17.2 发生原因

`queryRelationsByTaskMap` 和 `queryRelationsByIdsMap` 的响应里，`sameProducts[]` 每条结果都有 `score` 字段，文档说明为同品得分，范围是 `0~100`。

看到 `score` 后，调用方容易理解成接口有一个固定返回阈值，例如“60 分以上才返回”；但当前接口文档只说明了返回结果中的得分含义，没有说明固定阈值，也没有开放调用方可传的阈值参数。

### 17.3 正确解释口径

当前口径按下面说明对外解释：

```text
sameProducts 是工品查算法侧已经判定后的同品/匹配结果列表。
接口会返回每条结果的 score，供业务侧参考。
当前查询接口没有开放 minScore、scoreThreshold 这类可配置分数阈值入参。
是否进入 sameProducts，由工品查算法侧的同品判定逻辑决定。
太璞转接层只透传工品查结果，不额外按 score 做过滤。
```

因此，不能对外承诺“60 分以上才返回”或“阈值固定为 60”。如果甲方业务页面需要只展示 60 分、80 分以上的结果，应在拿到 `sameProducts[].score` 后，由调用方按业务规则自行过滤。

### 17.4 回复甲方模板

```text
目前接口没有开放可配置的分数阈值入参，sameProducts 是工品查算法侧判定后的结果列表；
响应里会返回 score 供业务参考，但不能通过查询参数动态控制“60 分以上才返回”。
如业务侧需要该展示规则，可以在拿到 sameProducts[].score 后自行过滤。
```

### 17.5 联调检查项

```text
1. queryRelationsByTaskMap 请求参数中是否没有传 minScore、scoreThreshold 等自定义阈值。
2. 响应中的 sameProducts[].score 是否只是结果得分，不代表接口开放了阈值控制。
3. 太璞转接链路是否为工品查原始响应透传，没有在本地二次过滤。
4. 如果页面只展示高分结果，确认过滤逻辑是在调用方或前端业务侧完成。
```

## 18. 工品查上传后 sameProducts 全为空排查案例

### 18.1 问题场景

甲方反馈：通过工品查开放接口上传了 158 条商品数据，任务查询结果里每条数据的 `sameProducts` 都为空。

本次甲方使用的是：

```text
functionId=upsertCustomerProductInfoMap
customerTaskId=TA260715134200001
customerPoolCode=data29190232
taskSkuTotalNum=158
```

分两批推送：

```text
第一批：taskSkuBatchNum=1，taskSkuSyncStatus=0，productInfos=100 条
第二批：taskSkuBatchNum=2，taskSkuSyncStatus=1，productInfos=58 条
```

### 18.2 甲方真正想问什么

甲方不是单纯问接口有没有调通，而是在问：

```text
1. 我明明上传了 158 条商品，为什么没有任何 sameProducts？
2. 是不是物料池里没有数据导致匹配不到？
3. 如果第一次上传就入池，是否应该能识别本批数据内部的同品？
4. upsertCustomerProductInfoMap 和 mappingCustomerProductInfoMap 的差别是什么？
```

### 18.3 先确认接口类型

看上传请求的 `functionId`。

```text
upsertCustomerProductInfoMap：入池 + 同品识别
mappingCustomerProductInfoMap：仅匹配，不入池
queryRelationsByTaskMap：查询任务结果
```

注意：只看 `queryRelationsByTaskMap` 的查询入参，不能判断原始任务是“入池+识别”还是“仅匹配”。必须看创建任务时的 `functionId`。

本次甲方创建任务使用的是 `upsertCustomerProductInfoMap`，所以属于“入池 + 同品识别”。

### 18.4 本次分批参数结论

本次 158 条拆成两批推送，从参数上看基本正确：

```text
1. 两批 customerTaskId 保持一致。
2. 两批 customerPoolCode 保持一致。
3. taskSkuTotalNum 都是 158。
4. 第一批 taskSkuBatchNum=1，taskSkuSyncStatus=0。
5. 第二批 taskSkuBatchNum=2，taskSkuSyncStatus=1，用于表示最后一批并触发后续处理。
```

`traceId` 可以每次请求不同，它主要用于链路追踪，不要求分批保持一致。

### 18.5 排查过程

本次排查按下面顺序进行：

```text
1. 先确认甲方创建任务接口是 upsertCustomerProductInfoMap，不是 mappingCustomerProductInfoMap。
2. 再确认两批请求的 customerTaskId、customerPoolCode、taskSkuTotalNum、taskSkuBatchNum、taskSkuSyncStatus 是否符合分批规范。
3. 再粗看 158 条商品数据，判断是否存在明显重复或高度一致的同品。
4. 再查客户物料池，确认数据是否已经入池。
5. 再查是否已经形成同品关系或同品组。
```

本次粗看商品数据，更多是同品牌、同系列、不同规格的商品，例如不同尺寸的扳手、钳子等，不像明显重复同品。

因此不能简单认为“名称相似、品牌相同、系列相同”就一定应该返回 `sameProducts`。

### 18.6 数据库排查口径

客户物料池主表不是 `sku_pool`，不要查错表。

当前代码里对应的客户物料池表是：

```text
mkt_galaxy_customer_material_pool
```

常用字段：

```text
material_pool_code     客户物料池编码，对应 customerPoolCode
customer_material_id   客户侧商品 ID，对应 productInfos[].productId
material_id            系统内部物料 ID
material_group_id      同品组 ID
material_desc          商品/物料描述
```

可以先查这个池子里是否有数据：

```sql
SELECT
  customer_material_id,
  material_id,
  material_group_id,
  material_desc,
  create_time
FROM mkt_galaxy_customer_material_pool
WHERE material_pool_code = 'data29190232'
  AND deleted = 0
LIMIT 20;
```

再查是否存在已经形成同品组的数据：

```sql
SELECT
  customer_material_id,
  material_id,
  material_group_id,
  material_desc,
  create_time
FROM mkt_galaxy_customer_material_pool
WHERE material_pool_code = 'data29190232'
  AND deleted = 0
  AND material_group_id IS NOT NULL
  AND material_group_id <> ''
LIMIT 20;
```

如果是分库分表环境，复杂聚合 SQL 未必能执行，优先用 `material_pool_code` 精准过滤并加 `LIMIT`。

### 18.7 本次初步结论

本次可以按下面口径理解：

```text
1. 甲方的分批上传参数基本没有问题。
2. 本次走的是 upsertCustomerProductInfoMap，属于入池 + 同品识别。
3. 数据入池不代表 sameProducts 一定有值。
4. sameProducts 只有在系统识别出明确同品关系后才会返回。
5. 本批数据更像同品牌、同系列、不同规格，不一定会被判定为同品。
6. 当前库里如果没有查到同品组或同品关系，那么 sameProducts 为空与库内结果是一致的。
```

注意不要对外说“肯定没有同品”。更稳妥的说法是：

```text
从当前数据和库内结果看，暂未形成同品关系；如果甲方认为其中有应识别为同品的商品，请提供具体两条 productId 作为样例继续核查。
```

### 18.8 入池和仅匹配的解释口径

可以这样解释：

```text
upsertCustomerProductInfoMap 是入池 + 同品识别。
如果物料池原来为空，但本次上传的数据内部确实存在真正同品，理论上本次也有机会识别出来。

mappingCustomerProductInfoMap 是仅匹配，不入池。
它不用于沉淀客户物料池内的长期同品组关系。
如果池子本来为空，走仅匹配通常就没有可匹配的池内数据。
```

### 18.9 回复甲方模板

```text
本次任务我们看了下，创建任务接口走的是 upsertCustomerProductInfoMap，属于“入池 + 同品识别”，分批参数也基本正常。

sameProducts 不是上传或入池后一定返回，只有系统识别出明确同品关系时才会有值。

目前从这批 158 条数据粗看，更多是同品牌、同系列、不同规格的商品，不一定会被判定为同品；结合当前库内结果看，暂未形成同品关系，所以 sameProducts 为空与当前识别结果一致。

如果贵方认为其中有应识别为同品的样例，请提供两条具体 productId，我们可以按样例继续核查。
```

### 18.10 以后遇到同类问题的检查项

```text
1. 先看创建任务 functionId，不要只看查询任务接口。
2. 确认是否最后一批 taskSkuSyncStatus=1。
3. 确认 customerTaskId 是否所有批次一致。
4. 确认 customerPoolCode 是否所有批次一致。
5. 确认 productInfos[].productId 是否唯一且符合甲方商品 ID 预期。
6. 查询客户物料池是否入池成功。
7. 查询是否形成同品组或同品关系。
8. 让甲方提供明确的两条 productId 样例，不要只按“看起来像”判断。
```

## 19. productization 模块发布归属说明

### 19.1 场景

在 dev 环境排查“商业化运营 -> 产品资产管理 -> 产品包装 / 产品展示”相关功能时，容易看到 Kubernetes 里存在 `productization-server` 应用，但当前副本数可能是 `0/0`。这时不要直接认为 productization 接口没有运行，也不要只按名称去部署 `productization-server`。

### 19.2 当前 dev 环境实际承接方式

当前 `iai-cloud` 代码里，`yudao-module-system-server` 依赖了：

```text
yudao-module-productization-server
```

因此 productization 的后台接口会随 `system-server` 一起启动。也就是说，`/admin-api/productization/**` 这类接口在当前 dev 环境里通常是由 `system-server` 承接，而不是独立的 `productization-server` Deployment。

可以用浏览器 F12 的 Network 验证，例如：

```text
GET /admin-api/productization/asset-import/page
GET /admin-api/productization/item/page
GET /admin-api/productization/marketing-profile/page
```

## 客户物料池使用红线（重要）

**不得为了联调、验签或排查方便，随意使用其他项目、其他客户或历史测试任务的 `customerPoolCode`。**

`customerPoolCode` 不是普通测试参数，它决定任务归属的客户物料池，并且通常与调用方权限、任务数据和结果隔离相关。本项目品牌归一的甲方指定物料池为：

```text
data26634550
```

执行规则：

1. 创建任务前，先由甲方或项目负责人明确本次应使用的物料池；未确认时不能猜测、不能沿用旧 Postman 参数。
2. 已用于其他项目的池（例如历史联调用的 `data29190232`）只能作为结构参考，不能作为本项目真实测试或验收任务的池。
3. `customerPoolCode` 被纳入签名原文。更换物料池后，创建、状态查询、结果查询三条请求都必须重新签名；不能在旧请求中只改池编码。
4. 每次生成 Postman 参数时，在文件名、说明和任务记录中同时写明物料池编码，便于复核任务归属。
5. 若误用了错误物料池，立即停止继续创建任务；记录错误任务号、实际物料池和影响范围，并由项目负责人决定是否需要清理或重新测试。

如果这些接口返回 `200 OK`，同时 Kuboard 中 `productization-server` 仍为 `0/0`，基本可以判断当前接口不是独立 `productization-server` 在承接，而是随 `system-server` 运行。

### 19.3 发布判断

涉及 productization 后端代码变更时，优先判断变更是否会随 `system-server` 打包发布。

当前 dev 环境建议：

```text
1. 后端重新构建部署 system-server。
2. 前端如有 iai-fe 改动，再部署 iai-fe。
3. 不要因为接口路径包含 /productization 就直接部署 productization-server。
```

如果 Jenkins 构建 `system-server` 时会从当前源码 reactor 一起构建依赖模块，则直接部署 `system-server` 即可。

如果 Jenkins 构建 `system-server` 时不是源码全量构建，而是从私服拉依赖 jar，则需要先在 `iai-cloud` 的 `dev` 分支 deploy：

```text
yudao-module-productization/yudao-module-productization-server
```

然后再重新构建部署 `system-server`，否则 `system-server` 可能仍然使用旧的 productization jar。

### 19.4 快速确认清单

```text
1. 先看浏览器 Network，请求是否为 /admin-api/productization/**。
2. 再看该请求是否 200 OK。
3. 如果 productization-server 是 0/0 但接口仍 200，说明当前接口随其他服务运行，优先看 system-server。
4. 查代码依赖：yudao-module-system-server/pom.xml 是否依赖 yudao-module-productization-server。
5. 发布时优先部署实际启动服务 system-server，而不是历史保留的 productization-server。
```
