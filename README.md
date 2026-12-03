# 芋道管理系统 · 移动端

基于 **uni-app + Vue 3 + TypeScript + Vite** 的多端管理后台移动端，配套 [芋道源码（ruoyi-vue-pro）](https://github.com/YunaiV/ruoyi-vue-pro) 后端使用。一套代码可编译为 **H5、微信小程序、App（Android / iOS）**，覆盖芋道后台的主要业务模块。

- 前端底座：[unibest](https://unibest.tech) 4.1.0
- 配套后端版本：yudao `2026.10.0-snapshot`（接口前缀 `/admin-api`）
- 默认应用名称：芋道管理系统

## 项目简介

- **完整的移动端管理能力**：主包提供工作台、审批、通讯录、消息、我的 5 个 Tab，并按业务拆分为 19 个业务分包（系统、基础设施、工作流、OA、CRM、ERP、财务、人力、仓储、制造、项目、商城、会员、支付、公众号、物联网、AI、IM、统计），外加 `pages-core` 基础页面分包。
- **完整的登录体系**：账号密码登录、短信验证码登录、注册、忘记密码、社交登录、PC 扫码登录，支持多租户选择与切换。
- **权限与字典**：基于角色 / 权限码的 `useAccess` 权限控制，`useDict` 字典缓存与 `dict-tag` 字典标签组件。
- **可靠的网络层**：双 Token 无感刷新（刷新期间请求排队重放）、AES 请求 / 响应加解密、SSE 流式响应（AI 对话）、文件上传（服务端上传 / S3 直传）。
- **统一的 UI 体系**：Wot UI 组件库 + UnoCSS 原子化样式 + `yudao-ui` 业务组件（上传、树选择、日期范围、地图等）+ z-paging 分页 + ECharts 图表。
- **多端适配**：自定义 TabBar（带缓存）、主题与暗黑模式、H5 / 小程序 / App 条件编译与差异化配置。

### 技术栈

| 分类 | 技术 |
| --- | --- |
| 框架 | uni-app 3、Vue 3.4、TypeScript 5.8 |
| 构建 | Vite 5、`@dcloudio/vite-plugin-uni` |
| 状态管理 | Pinia 2 + `pinia-plugin-persistedstate`（持久化到 uni storage） |
| UI 组件 | Wot UI 2（`@wot-ui/ui`）、z-paging、自定义 `yudao-ui` 组件 |
| 样式 | UnoCSS（`@uni-helper/unocss-preset-uni`）、SCSS |
| 增强插件 | `vite-plugin-uni-pages`、`uni-layouts`、`uni-manifest`、`uni-components`、`uni-platform`、`@uni-ku/root`、`@uni-ku/bundle-optimizer` |
| 其他 | ECharts 5、markdown-it、qrcode、sortablejs、dayjs、crypto-js / jsencrypt、livekit-client |
| 工程化 | ESLint 9、husky、lint-staged、commitlint、vue-tsc |

## 项目架构

### 架构总览

```text
┌─────────────────────────────────────────────────────────────┐
│ 页面层  src/pages、src/pages-*（SFC + definePage 宏）         │
├─────────────────────────────────────────────────────────────┤
│ 组件层  components/yudao-ui、Wot UI（wd-*）、z-paging        │
├─────────────────────────────────────────────────────────────┤
│ 能力层  hooks（useAccess / useDict / useRequest / useUpload）│
├─────────────────────────────────────────────────────────────┤
│ 接口层  src/api/<业务模块>/index.ts                           │
├─────────────────────────────────────────────────────────────┤
│ 请求层  http/http.ts + interceptor + sse + 加解密             │
├─────────────────────────────────────────────────────────────┤
│ 状态层  Pinia：token / user / dict / theme + tabbar store     │
├─────────────────────────────────────────────────────────────┤
│ 运行时  uni-app（H5 / 微信小程序 / App）                      │
└─────────────────────────────────────────────────────────────┘
```

### 目录结构

```text
full-ui-uniapp
├─ env/                      # 环境变量，按 mode 加载
│  ├─ .env                   # 公共配置（接口地址、租户、加解密等）
│  ├─ .env.development       # 开发环境
│  ├─ .env.test              # 测试环境
│  └─ .env.production        # 生产环境
├─ scripts/                  # 构建与辅助脚本（基础文件生成、微信上传、Eruda 等）
├─ vite-plugins/             # 自定义 Vite 插件（原生资源复制、manifest 同步）
├─ docs/                     # unibest 文档站（VitePress，可选）
├─ src/
│  ├─ api/                   # 接口定义，按后端模块划分（system / bpm / erp / ...）
│  ├─ components/            # 全局组件：yudao-ui、dict-tag、system-select
│  ├─ hooks/                 # useAccess / useDict / useRequest / useUpload / useScroll
│  ├─ http/                  # uni.request 封装、拦截器、SSE、请求类型
│  ├─ layouts/               # 全局布局（配合 @uni-ku/root）
│  ├─ pages/                 # 主包：工作台、审批、通讯录、消息、我的
│  ├─ pages-core/            # 分包：登录注册、扫码登录、个人中心、设置、404 等
│  ├─ pages-*/               # 分包：各业务模块（见下表）
│  ├─ router/                # 路由与登录拦截（config.ts / interceptor.ts）
│  ├─ static/                # 图片、图标、TabBar 等静态资源
│  ├─ store/                 # Pinia：token / user / dict / theme
│  ├─ style/                 # 全局样式与 iconfont
│  ├─ tabbar/                # 自定义 TabBar：配置、缓存、store
│  ├─ types/                 # 自动生成的类型声明
│  ├─ uni_modules/           # uni-app 原生插件（uni-wifi）
│  ├─ utils/                 # 工具函数与业务常量（枚举、上传、加密等）
│  ├─ App.ku.vue             # @uni-ku/root 根组件
│  ├─ App.vue                # 应用生命周期
│  └─ main.ts                # 应用入口
├─ manifest.config.ts        # 应用配置（App / 小程序 / H5），构建时生成 manifest.json
├─ pages.config.ts           # 全局样式、easycom、TabBar 配置，构建时生成 pages.json
├─ uno.config.ts             # UnoCSS 配置
├─ vite.config.ts            # Vite 插件、别名、代理、分包注册
├─ eslint.config.mjs         # ESLint 配置
└─ package.json
```

### 业务模块

| 分包 | 说明 |
| --- | --- |
| `pages-core` | 登录、注册、短信登录、忘记密码、扫码登录、个人资料、账号安全、设置、404 |
| `pages-system` | 系统管理：用户、角色、菜单、部门、岗位、字典、租户、通知公告等 |
| `pages-infra` | 基础设施：代码生成、定时任务、文件配置、日志、WebSocket 等 |
| `pages-bpm` | 工作流程：流程模型、表单、任务、审批记录 |
| `pages-oa` | OA 办公：请假、报销、考勤等 |
| `pages-crm` | 客户管理 |
| `pages-erp` | ERP 管理 |
| `pages-fms` | 财务会计 |
| `pages-hrm` | 人力资源管理 |
| `pages-wms` | 仓储管理 |
| `pages-mes` | 生产制造 |
| `pages-pms` | 项目管理 |
| `pages-mall` | 商城管理 |
| `pages-member` | 会员中心 |
| `pages-pay` | 支付管理 |
| `pages-mp` | 公众号管理 |
| `pages-iot` | 物联网 |
| `pages-ai1` | 人工智能（AI Agent 平台） |
| `pages-im` | 即时通讯（含音视频通话） |
| `pages-statistics` | 统计中心 |

### 关键机制

- **页面与路由**：采用文件约定 + `definePage` 宏，`vite-plugin-uni-pages` 自动生成 `pages.json`；新增分包需在 [vite.config.ts](./vite.config.ts) 的 `subPackages` 中注册。
- **登录拦截**：全局路由拦截位于 [interceptor.ts](./src/router/interceptor.ts)，登录策略（默认强制登录）与白名单位于 [config.ts](./src/router/config.ts)。
- **请求链路**：页面 → `src/api/<模块>` → [http.ts](./src/http/http.ts) → `uni.request` → 芋道后端。拦截器统一拼接 baseURL、注入 `Authorization`、`tenant-id`、`visit-tenant-id`，401 时自动刷新 Token 并重放队列。
- **状态管理**：Pinia 模块化并持久化，`token` 维护登录态，`user` 维护用户 / 角色 / 权限，`dict` 缓存字典，`theme` 维护主题，`tabbar/store` 维护 TabBar 状态。
- **组件解析**：easycom 自动解析 `wd-*`（Wot UI）、`yd-*`（`yudao-ui` 业务组件）、`fg-*`（模板组件）与 `z-paging`；本地组件由 `vite-plugin-uni-components` 自动导入。
- **自动生成文件**：`src/pages.json`、`src/manifest.json` 由插件生成且不入库，由 `pnpm install` 的 `prepare` 或 `pnpm init-baseFiles` 创建基础文件。

### 环境变量

公共配置在 `env/.env`，`dev` / `test` / `prod` 通过 `.env.development`、`.env.test`、`.env.production` 叠加覆盖。

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `VITE_APP_TITLE` | 应用名称 | 芋道管理系统 |
| `VITE_APP_PORT` | H5 开发端口 | `9000` |
| `VITE_SERVER_BASEURL` | 后端接口地址（含 `/admin-api` 前缀） | `http://localhost:48080/admin-api` |
| `VITE_APP_PROXY_ENABLE` | H5 开发代理开关 | `false` |
| `VITE_APP_PUBLIC_BASE` | H5 部署基础路径（对应 `h5.router.base`） | `/` |
| `VITE_AUTH_MODE` | Token 模式：`single` 单 Token / `double` 双 Token | `double` |
| `VITE_APP_TENANT_ENABLE` | 多租户开关 | `true` |
| `VITE_APP_CAPTCHA_ENABLE` | 登录验证码开关 | `false` |
| `VITE_APP_API_ENCRYPT_ENABLE` | 接口 AES 加解密开关 | `true` |
| `VITE_UPLOAD_TYPE` | 上传方式：`server` 后端上传 / `client` S3 直传 | `server` |
| `VITE_UNI_APPID` | uni-app 应用标识（App 打包用） | `__UNI__D1E5001` |
| `VITE_WX_APPID` | 微信小程序 AppID | 见 `env/.env` |
| `VITE_STATIC_BASEURL` | 静态资源地址 | - |
| `VITE_BAIDU_MAP_KEY` | 百度地图 Key | - |
| `VITE_COPY_NATIVE_RES_ENABLE` | App 原生插件资源复制开关 | `false` |

## 快速开始

### 环境要求

- Node.js >= 20
- pnpm >= 9（项目声明 `packageManager: pnpm@10.10.0`，安装时强制使用 pnpm）
- 微信开发者工具（运行 / 上传小程序时使用）
- HBuilderX（App 端运行与打包时使用，建议与项目 uni-app SDK 版本保持一致）

### 安装依赖

```bash
pnpm install
```

安装后会执行 `prepare` 脚本，生成 `src/pages.json` 与 `src/manifest.json` 基础文件。若文件缺失导致启动异常，可手动执行：

```bash
pnpm init-baseFiles
```

### 配置后端

编辑 [env/.env](./env/.env)，将接口地址指向已启动的芋道后端：

```dotenv
# 本地默认值
VITE_SERVER_BASEURL = 'http://localhost:48080/admin-api'
```

默认登录参数（开发环境会自动填充，可在 `env/.env` 中修改）：

- 租户 ID：`1`
- 账号：`admin`
- 密码：`admin123`
- 验证码：默认关闭（`VITE_APP_CAPTCHA_ENABLE=false`）

> `VITE_APP_PROXY_ENABLE=false` 时，H5 会直接请求 `VITE_SERVER_BASEURL`，需要后端开启 CORS；如需通过 Vite 代理请求，可将该开关设为 `true`。

### 启动开发环境

```bash
# H5（等价于 pnpm dev:h5），默认 http://localhost:9000
pnpm dev:h5

# 微信小程序，产物在 dist/dev/mp-weixin
pnpm dev:mp

# App，产物在 dist/dev/app
pnpm dev:app
```

各端运行方式：

- **H5**：命令启动后浏览器访问 `http://localhost:9000`。
- **微信小程序**：使用微信开发者工具导入 `dist/dev/mp-weixin` 目录；已配置 `VITE_WX_APPID` 时构建插件会尝试自动打开开发者工具。
- **App**：使用 HBuilderX 导入 `dist/dev/app` 运行到模拟器或真机基座。

### 常用命令

| 命令 | 说明 |
| --- | --- |
| `pnpm dev:h5` / `pnpm dev` | H5 开发 |
| `pnpm dev:h5:test` / `pnpm dev:h5:prod` | H5 测试 / 生产模式开发 |
| `pnpm dev:mp` | 微信小程序开发 |
| `pnpm dev:mp-alipay` 等 | 其他小程序平台开发 |
| `pnpm dev:app` | App 开发 |
| `pnpm build:h5` | 构建 H5 |
| `pnpm build:mp` / `pnpm build:mp:prod` | 构建微信小程序 |
| `pnpm build:app` | 构建 App 资源 |
| `pnpm upload:mp-weixin` | 构建并上传微信小程序（CI） |
| `pnpm type-check` | TypeScript 类型检查 |
| `pnpm lint` / `pnpm lint:fix` | ESLint 检查 / 自动修复 |

## 构建与部署

### 多环境构建

不同命令按 `--mode` 加载对应环境文件，部署前请先在目标环境文件中配置接口地址：

```dotenv
# env/.env.production
VITE_SERVER_BASEURL = 'https://your-domain.com/admin-api'
```

```bash
pnpm build:h5:test    # --mode test
pnpm build:h5:prod    # --mode production
```

### 部署 H5

```bash
pnpm build:h5
```

产物目录为 `dist/build/h5`，可部署到 Nginx 或任意静态服务器。

- 部署在子路径（如 `https://example.com/admin/`）时，需将 `VITE_APP_PUBLIC_BASE` 设置为 `/admin/` 并重新构建。
- 推荐使用同域名反向代理 `/admin-api`，避免跨域；Nginx 示例：

```nginx
server {
    listen 80;
    server_name your-domain.com;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        # 若使用 history 路由，需要回退到 index.html
        try_files $uri $uri/ /index.html;
    }

    location /admin-api/ {
        proxy_pass http://127.0.0.1:48080/admin-api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### 部署微信小程序

```bash
pnpm build:mp:prod
```

1. 产物位于 `dist/build/mp-weixin`，使用微信开发者工具导入后点击「上传」。
2. 在微信公众平台将后端域名配置为 `request` 合法域名（必须为 HTTPS），并确认 `VITE_WX_APPID` 正确。
3. 如需区分微信环境（开发版 / 体验版 / 正式版）的接口地址，可配置 `VITE_SERVER_BASEURL__WEIXIN_DEVELOP`、`VITE_SERVER_BASEURL__WEIXIN_TRIAL`、`VITE_SERVER_BASEURL__WEIXIN_RELEASE`。

也可使用脚本通过 `miniprogram-ci` 自动上传：

```bash
# 仅校验参数、私钥与构建产物，不上传
pnpm upload:mp-weixin --dry-run

# 正式上传
pnpm upload:mp-weixin --version=1.0.1 --desc="修复登录问题" --robot=1
```

上传私钥需放在项目根目录 `private.<appid>.key` / `private.key`，或通过环境变量 `WECHAT_UPLOAD_PRIVATE_KEY_PATH` 指定。脚本默认先执行 `pnpm build:mp:prod`，可用 `--skip-build` 复用已有产物。

### 打包 App

```bash
pnpm build:app
```

1. 使用 HBuilderX 导入 `dist/build/app`。
2. 选择「发行 → 原生 App-云打包」（或本地打包）。
3. 打包前可在 [manifest.config.ts](./manifest.config.ts) 中调整应用图标、Android 权限、iOS 隐私描述等配置。

### 部署注意事项

- 小程序与 App 生产环境的接口地址应使用 HTTPS（小程序还需配置合法域名），请勿使用 `localhost`。
- 生产构建建议保持 `VITE_DELETE_CONSOLE=true`，并按需开启 sourcemap（`VITE_SHOW_SOURCEMAP`）。
- CI 环境可设置 `SKIP_OPEN_DEVTOOLS=true` 跳过自动打开微信开发者工具。

## 开发约定

- **新增页面**：在对应 `pages-*` 目录中创建 `.vue` 并声明 `definePage`；新增分包需同步注册到 `vite.config.ts`。
- **新增接口**：在 `src/api/<业务模块>/index.ts` 中定义，请求统一走 `@/http/http`。
- **组件规范**：优先复用 Wot UI（`wd-*`）与 `yudao-ui`（`yd-*`）；业务通用组件放入 `src/components`。
- **权限控制**：使用 `useAccess().hasAccessByCodes()` / `hasAccessByRoles()` 判断，权限码与后端保持一致。
- **字典展示**：使用 `useDict()` 获取字典，配合 `dict-tag` 组件渲染。
- **TabBar 配置**：统一在 [src/tabbar/config.ts](./src/tabbar/config.ts) 维护，修改后需重新运行。
- **代码提交**：遵循 commitlint 约定式提交（如 `feat: 新增 xxx`），提交前会执行 lint-staged。

## 常见问题

| 问题 | 处理方式 |
| --- | --- |
| 启动后路由异常 / 页面为空 | 检查 `src/pages.json`、`src/manifest.json` 是否存在，执行 `pnpm init-baseFiles` 后重新启动 |
| 修改 TabBar / easycom 不生效 | `pages.json` 由插件生成，需重启开发服务 |
| H5 请求跨域失败 | 后端开启 CORS，或将 `VITE_APP_PROXY_ENABLE` 设为 `true` 使用代理 |
| 小程序请求失败 | 检查 `VITE_SERVER_BASEURL` 是否为 HTTPS、是否加入小程序合法域名、AppID 是否正确 |
| App 打包后白屏 | 检查 HBuilderX 版本与项目 uni-app SDK 是否匹配，以及 `VITE_SERVER_BASEURL` 是否可访问 |
| 登录提示租户无效 | 确认 `tenant-id` 有效，或关闭 `VITE_APP_TENANT_ENABLE` |

## 相关链接

- 芋道源码：<https://github.com/YunaiV/ruoyi-vue-pro>
- unibest 文档：<https://unibest.tech>
- uni-app 文档：<https://uniapp.dcloud.net.cn>
- Wot UI 文档：<https://wot-ui.cn>

## License

[MIT](./LICENSE)
