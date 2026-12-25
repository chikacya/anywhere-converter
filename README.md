# Anywhere-converter

[中文](#中文) | [English](#english)

## 中文

Anywhere-converter 是一个通用的 Loon / Surge 插件、模块、QX Rewrite、JavaScript 和规则集转换器。插件默认生成 Anywhere 模块 `.amod`（Anywhere 2.4+），纯规则集默认生成 `.arrs`；也可选择独立 `.amrs` / `.arrs`。

它会优先把稳定能力转换为 Anywhere 原生规则；远程脚本默认会下载并尝试识别，能静态确认的 JSON/请求改写会被提升为原生规则，无法安全提升的脚本会通过兼容层保留。二进制、protobuf、大型混合脚本和强应用语义的脚本会标记为需要样本或实机验证，而不是盲目承诺等价。

### 推荐部署方式

为了个人用户使用方便，也为了避免公开服务被大量远程脚本下载、动态订阅刷新和重复转换请求拖慢，建议自行部署一个属于自己的转换器实例。

作者部署的公开转换器可以用于体验和临时转换，但不建议把它作为长期订阅转换服务。自部署的好处是：

- 转换请求、远程脚本下载和缓存都由自己的 Worker 承担。
- 动态订阅链接可以稳定跟随上游模块更新。
- 可以按自己的需求调整大小限制、缓存时间和速率限制。
- 避免公开服务限流或不可用时影响自己的规则更新。

### 功能

- 支持 Loon 3.5.1 新版 Rewrite / Script 的可映射子集，兼容旧语法；条件、批量动作、类型化参数和脚本首条命中详见[支持范围](docs/loon-compatibility.md)，无法保留语义的行明确提示
- Loon / Surge 模块、插件转换为 Anywhere 模块 `.amod`，统一包含 MITM、路由规则与参数配置
- Loon / Surge 规则集转换为 Anywhere 路由规则 `.arrs`，超过 Anywhere 单文件 100,000 条上限时自动拆分
- MITM 接管列表和 URL 匹配分别处理。分组域名保留原正则及捕获顺序。Reject 域名后缀与 MITM 范围重叠时给出提示，是否需要 HTTP 兜底须按原规则判断。
- `[MITM] hostname`、`[Rule]`、`[Rewrite]`、`[Header Rewrite]`、`[Map Local]`、`[Body Rewrite]`、`[Argument]` 等常见配置转换
- 有边界地下载文本型 `Map Local data-type=file`，无响应头时原生化，有显式状态码/响应头时保留完整响应语义
- 支持自定义规则集图标：上传 PNG/JPEG/WebP/GIF，或导入公网图片 URL；自动写入 `icon-light`
- 远程 `script-path` 下载、脚本合并、参数替换、兼容层包装
- 完整脚本检查后自动原生化；简单根字段赋值/删除和静态请求改写可转原生，复杂过滤和条件保留 JS
- 默认自动选择格式：插件、模块、QX Rewrite / JS 生成 `.amod`，纯规则集保持 `.arrs`；模块超出原生模型编码预算时保留全部独立文件
- QX 支持 `[rewrite_local]` 或无 section 的 Rewrite、大小写混合的 `[mitm]`、远程 `script-request/response-body/header`、常用 body/jq rewrite；独立 JS 可读取自带的 QX 规则注释，无匹配信息时明确提示补充
- Cloudflare Worker 在线 UI、API、动态订阅链接
- 浏览器端下载单个 `.amod/.amrs/.arrs` 或打包 zip，减少后续 Worker 访问

模块支持一条订阅统一更新相关规则，打包本身不改变 JS 执行性能。若之前导入过同一插件的独立 AMRS/ARRS，请确认模块后停用重复项；相同条件下独立规则优先。上游增长导致已有模块订阅超限时，服务返回明确错误（HTTP 422），Anywhere 保留旧模块；请重新转换并使用独立文件链接，不会自动迁移订阅。规则集工坊继续提供 ARRS。

### 本地部署

本地部署适合开发、测试或临时转换。需要 Node.js 18+。

```sh
git clone https://github.com/chikacya/anywhere-converter.git
cd anywhere-converter
npm install
```

启动本地网页：

```sh
npm run dev
```

默认会启动 Wrangler 本地服务，通常地址是：

```text
http://localhost:8787/
```

本地 CLI 转换：

```sh
npm run convert -- --input path/to/module.plugin --out-dir ./out
```

添加自定义图标：

```sh
# 本地 PNG / JPEG / WebP / GIF
npm run convert -- --input path/to/module.plugin --icon-file ./icon.png --out-dir ./out

# 公网图片 URL
npm run convert -- --input path/to/module.plugin --icon-url https://example.com/icon.png --out-dir ./out
```

转换独立规则集时，需要指定规则集类型和路由：

```sh
npm run convert -- \
  --input path/to/ad.list \
  --source-kind ruleset \
  --rule-set-routing reject \
  --out-dir ./out-ruleset
```

显式生成 AMOD 模块（插件默认即为模块）；若需要旧版独立输出，将 `amod` 改为 `standalone`：

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --output-format amod \
  --out-dir ./out-module
```

覆盖模块参数：

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --argument smzdm_enable=false
```

当远程脚本无法下载时，可以手动提供脚本文本：

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --script-text 'https://example.com/script.js=/path/to/script.js' \
  --out-dir ./out
```

### Cloudflare Worker 部署

Cloudflare Worker 部署适合长期使用，可以生成在线转换页面、API 和动态订阅链接。

#### 方式一：Cloudflare Dashboard 连接 GitHub

1. Fork 或创建自己的仓库，并推送本项目代码。
2. 打开 Cloudflare Dashboard。
3. 进入 `Workers & Pages`。
4. 选择 `Create application`。
5. 选择 `Pages` 或支持 GitHub 部署的 Worker 项目入口。
6. 连接自己的 GitHub 仓库。
7. 构建命令留空或使用默认 Node 环境即可，本项目 Worker 入口是 `src/worker.mjs`。
8. 如果 Dashboard 要求 Worker 配置，请确认使用 `wrangler.toml`。
9. 部署完成后，打开 Cloudflare 分配的域名即可使用。

建议绑定 KV，用于保存快照链接：

1. 在 Cloudflare Dashboard 创建 KV namespace，例如 `CONVERTER_KV`。
2. 把 namespace 绑定到 Worker，变量名填 `CONVERTER_KV`。
3. 如果使用 `wrangler.toml`，把自己的 namespace id 填入 `kv_namespaces`。

可配置环境变量：

| 变量 | 作用 | 默认建议 |
| --- | --- | --- |
| `MAX_INPUT_BYTES` | 模块/规则集最大输入大小 | `524288` |
| `MAX_SCRIPT_BYTES` | 单个远程脚本最大大小 | `1048576` |
| `MAX_TOTAL_SCRIPT_BYTES` | 单次转换远程脚本总大小 | `5242880` |
| `MAX_SCRIPT_FETCHES` | 单次转换最多下载多少个唯一远程脚本，`0` 表示不主动限制 | `45` |
| `MAX_MAP_LOCAL_BYTES` | 单个远程 Map Local 文本文件最大大小 | `524288` |
| `MAX_TOTAL_MAP_LOCAL_BYTES` | 单次转换 Map Local 文件总大小 | `2097152` |
| `MAX_MAP_LOCAL_FETCHES` | 单次转换最多下载多少个 Map Local 文件 | `16` |
| `MAX_ICON_BYTES` | 自定义图标最大大小（Anywhere 上限为 256 KiB） | `262144` |
| `FETCH_CACHE_TTL_SECONDS` | 上游模块/脚本 fetch 缓存时间 | `900` |
| `DYNAMIC_CACHE_TTL_SECONDS` | 动态订阅转换结果缓存时间 | `900` |
| `RATE_LIMIT_PER_MINUTE` | 每分钟请求限制，`0` 表示关闭 | `60` |

#### 方式二：Wrangler CLI 部署

```sh
git clone https://github.com/chikacya/anywhere-converter.git
cd anywhere-converter
npm install
npx wrangler login
```

创建 KV：

```sh
npx wrangler kv namespace create CONVERTER_KV
```

把输出的 namespace id 写入 `wrangler.toml`：

```toml
[[kv_namespaces]]
binding = "CONVERTER_KV"
id = "your_namespace_id"
```

部署：

```sh
npm run deploy
```

部署完成后，Wrangler 会输出 Worker URL。

### 使用方法

#### 网页转换

1. 打开自己的 Worker URL。
2. 粘贴 Loon / Surge 插件、QX Rewrite 或带 QX 规则注释的 JS，或填入远程 URL。
3. 如模块包含 `[Argument]`，点击 `读取配置` 后按需调整参数。
4. 保持 `下载并保留远程脚本` 开启，转换器会下载远程 JS 并尝试原生化。
5. 安全 JS 原生化自动执行；默认自动选择格式，也可手动选择独立文件或 AMOD 模块。
6. 点击 `转换`。
7. 使用 `导入 Anywhere` 直接导入，或使用 `下载文件` / `下载全部` 保存到本地。

#### 动态订阅链接

URL 输入转换时，结果会优先生成 `/sub/*` 动态订阅链接。这类链接保留原始上游 URL，Worker 会在缓存过期后重新拉取上游并转换，适合需要跟随上游更新的模块。

示例：

```text
https://<worker-host>/sub/mitm.amrs?url=<module-url>
```

独立规则集示例：

```text
https://<worker-host>/sub/reject.arrs?url=<ruleset-url>&sourceKind=ruleset&ruleSetRouting=reject
```

如果你只想减轻 Worker 压力，不需要动态跟随上游更新，可以在网页转换后下载生成文件，并自行导入或托管。

#### API 转换

```sh
curl -sS https://<worker-host>/api/convert \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com/module.plugin","includeContent":false,"includeSource":true}'
```

规则集 API：

```sh
curl -sS https://<worker-host>/api/convert \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com/ad.list","sourceKind":"ruleset","ruleSetRouting":"reject","includeContent":false}'
```

### 验证

```sh
npm test
node --check src/core.mjs
node --check src/worker.mjs
node --check src/ui.mjs
node --check bin/cli.mjs
```

### 边界

- 兼容层覆盖常见 `$request`、`$response`、`$done`、`$argument`、`$persistentStore`、`$prefs`、Env helper、`$httpClient`、`$task.fetch`、`fetch` 等，但不是完整 Loon / Surge 运行时。
- protobuf / 二进制脚本会保留并标记为需要样本验证，通用转换器不会自动推断字段语义。
- 大型混合脚本、动态代码、复杂外部请求和强应用语义脚本仍可能需要人工转换。
- 手工转换产物用于验证通用转换器能力，不会被固化为逐模块硬编码输出。

## English

Anywhere-converter is a generic converter for Loon / Surge plugins and modules, QX rewrites, JavaScript, and rule sets. Plugins default to `.amod` modules (Anywhere 2.4+), while plain rule sets default to `.arrs`. Standalone `.amrs` / `.arrs` output remains available.

The converter is intentionally conservative. Stable Loon / Surge features are mapped to native Anywhere rules first. Remote JavaScript is fetched by default; high-confidence JSON and request rewrite patterns are lifted to native rules, while the remaining scripts are preserved through a compatibility wrapper. Binary, protobuf, large mixed bundles, and app-specific dynamic behavior are marked as needing samples or real-device validation instead of being guessed.

### Recommended Deployment

For personal use, self-deployment is strongly recommended. The maintainer's public converter is useful for demos and occasional conversions, but it should not be treated as a long-term shared subscription service.

Self-deployment is better because:

- Your own Worker handles conversion requests and remote script fetching.
- Dynamic subscription links can follow upstream module updates reliably.
- You can control size limits, cache TTLs, and rate limits.
- Your rule updates will not depend on public service availability or throttling.

### Features

- Supports a mapped subset of Loon 3.5.1 Rewrite / Script syntax alongside legacy syntax: conditions, batch actions, typed arguments and first-match HTTP scripts. See [support and limits](docs/loon-compatibility.md); unsupported semantics produce explicit diagnostics
- Convert Loon / Surge modules and plugins to Anywhere `.amod` modules containing MITM, routing rules and parameter definitions
- Convert Loon / Surge rule sets to Anywhere routing `.arrs`, automatically splitting files above Anywhere's 100,000-rule per-file limit
- Support common sections such as `[MITM]`, `[Rule]`, `[Rewrite]`, `[Header Rewrite]`, `[Map Local]`, `[Body Rewrite]`, and `[Argument]`
- Bounded remote text `Map Local data-type=file` fetching, with native output for headerless responses and semantic header/status preservation when declared
- Support custom rule-set icons from an uploaded PNG/JPEG/WebP/GIF or a public image URL, emitted as `icon-light`
- Fetch remote `script-path` files, merge scripts, substitute arguments, and wrap compatibility scripts
- Lift only complete supported JavaScript programs; complex filters and conditions stay in JavaScript
- Automatic output: plugins, modules and QX rewrite / JS produce `.amod`; plain rule sets remain `.arrs`. Excessive native model budgets fall back to complete standalone files
- QX rewrite snippets, case-insensitive MITM sections, remote request/response scripts and common body/jq rewrites; standalone JavaScript uses its own QX rule comments, never an inferred interception scope

- Cloudflare Worker UI, API, and dynamic subscription links
- Browser-side file and zip download to reduce repeated Worker hits

Modules update related sets through one subscription; packaging does not change JS execution cost. After verifying a module, disable duplicate standalone sets because standalone rules win on identical matches. If upstream growth makes a subscribed module exceed capacity, HTTP 422 preserves the existing module in Anywhere; reconvert and import the standalone alternatives. Rule Studio continues to publish ARRS.

### Local Deployment

Local deployment is useful for development, testing, and one-off conversions. Node.js 18+ is recommended.

```sh
git clone https://github.com/chikacya/anywhere-converter.git
cd anywhere-converter
npm install
```

Start the local web UI:

```sh
npm run dev
```

The local URL is usually:

```text
http://localhost:8787/
```

Run the CLI converter:

```sh
npm run convert -- --input path/to/module.plugin --out-dir ./out
```

Add a custom icon:

```sh
# Local PNG / JPEG / WebP / GIF
npm run convert -- --input path/to/module.plugin --icon-file ./icon.png --out-dir ./out

# Public image URL
npm run convert -- --input path/to/module.plugin --icon-url https://example.com/icon.png --out-dir ./out
```

Convert a standalone rule set:

```sh
npm run convert -- \
  --input path/to/ad.list \
  --source-kind ruleset \
  --rule-set-routing reject \
  --out-dir ./out-ruleset
```

Explicitly generate an AMOD module (already the plugin default); replace `amod` with `standalone` for independent files:

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --output-format amod \
  --out-dir ./out-module
```

Override module arguments:

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --argument smzdm_enable=false
```

Provide trusted script text when a remote script cannot be fetched:

```sh
npm run convert -- \
  --input path/to/module.plugin \
  --script-text 'https://example.com/script.js=/path/to/script.js' \
  --out-dir ./out
```

### Cloudflare Worker Deployment

Cloudflare Worker deployment is recommended for long-term use. It provides an online UI, API endpoints, and dynamic subscription links.

#### Option 1: Cloudflare Dashboard with GitHub

1. Fork this repository or push it to your own GitHub repository.
2. Open the Cloudflare Dashboard.
3. Go to `Workers & Pages`.
4. Create a new application.
5. Connect your GitHub repository.
6. Use the project configuration from `wrangler.toml`; the Worker entry is `src/worker.mjs`.
7. Deploy and open the generated Worker URL.

KV is recommended for durable snapshot links:

1. Create a KV namespace, for example `CONVERTER_KV`.
2. Bind it to the Worker with the variable name `CONVERTER_KV`.
3. If you use `wrangler.toml`, put your namespace id under `kv_namespaces`.

Environment variables:

| Variable | Purpose | Suggested default |
| --- | --- | --- |
| `MAX_INPUT_BYTES` | Maximum module/rule-set input size | `524288` |
| `MAX_SCRIPT_BYTES` | Maximum size for one remote script | `1048576` |
| `MAX_TOTAL_SCRIPT_BYTES` | Maximum total remote script bytes per conversion | `5242880` |
| `MAX_SCRIPT_FETCHES` | Maximum unique remote scripts fetched per conversion; `0` disables the converter-side cap | `45` |
| `MAX_MAP_LOCAL_BYTES` | Maximum size for one remote Map Local text file | `524288` |
| `MAX_TOTAL_MAP_LOCAL_BYTES` | Maximum total Map Local file bytes per conversion | `2097152` |
| `MAX_MAP_LOCAL_FETCHES` | Maximum remote Map Local files fetched per conversion | `16` |
| `MAX_ICON_BYTES` | Maximum custom icon size (Anywhere caps it at 256 KiB) | `262144` |
| `FETCH_CACHE_TTL_SECONDS` | Upstream source/script fetch cache TTL | `900` |
| `DYNAMIC_CACHE_TTL_SECONDS` | Dynamic subscription conversion cache TTL | `900` |
| `RATE_LIMIT_PER_MINUTE` | Per-client rate limit; `0` disables it | `60` |

#### Option 2: Wrangler CLI

```sh
git clone https://github.com/chikacya/anywhere-converter.git
cd anywhere-converter
npm install
npx wrangler login
```

Create KV:

```sh
npx wrangler kv namespace create CONVERTER_KV
```

Put the namespace id into `wrangler.toml`:

```toml
[[kv_namespaces]]
binding = "CONVERTER_KV"
id = "your_namespace_id"
```

Deploy:

```sh
npm run deploy
```

Wrangler will print the Worker URL after deployment.

### Usage

#### Web UI

1. Open your Worker URL.
2. Paste a Loon / Surge plugin, QX rewrite, or JavaScript with QX rule comments, or enter its remote URL.
3. If the module has `[Argument]`, click `读取配置` and adjust the generated form.
4. Keep `下载并保留远程脚本` enabled so remote JavaScript can be fetched and converted or preserved.
5. Safe JavaScript lifting runs automatically. Automatic output is the default; standalone files and explicit AMOD output are also available.
6. Click `转换`.
7. Import directly into Anywhere, or download the generated files.

#### Dynamic Subscriptions

URL-based conversions prefer `/sub/*` dynamic subscription links. These links keep the original upstream URL, so the Worker can refresh and convert updated upstream content after the cache expires.

Example:

```text
https://<worker-host>/sub/mitm.amrs?url=<module-url>
```

Standalone rule-set example:

```text
https://<worker-host>/sub/reject.arrs?url=<ruleset-url>&sourceKind=ruleset&ruleSetRouting=reject
```

If you want to reduce Worker traffic and do not need automatic upstream updates, download the generated files from the web UI and import or host them yourself.

#### API

```sh
curl -sS https://<worker-host>/api/convert \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com/module.plugin","includeContent":false,"includeSource":true}'
```

Rule-set API:

```sh
curl -sS https://<worker-host>/api/convert \
  -H 'content-type: application/json' \
  -d '{"url":"https://example.com/ad.list","sourceKind":"ruleset","ruleSetRouting":"reject","includeContent":false}'
```

### Verification

```sh
npm test
node --check src/core.mjs
node --check src/worker.mjs
node --check src/ui.mjs
node --check bin/cli.mjs
```

### Limits

- The compatibility wrapper covers common Loon / Surge APIs, but it is not a full Loon / Surge runtime.
- Protobuf and binary scripts are preserved and marked as needing validation. The generic converter does not infer schema semantics.
- Large mixed bundles, dynamic code, complex external HTTP workflows, and app-specific behavior may still need manual conversion.
- Hand-converted modules are used as validation references, not as hard-coded templates for generated output.
