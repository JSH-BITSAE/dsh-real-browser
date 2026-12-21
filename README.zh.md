# dsh-real-browser · 真实浏览器接管

[English](README.md)

> 非官方项目，由社区成员独立开发和维护，与 DeepSeek 官方无关。

DSH Web GUI 的独立「真实浏览器接管」插件：通过 CDP 接管用远程调试端口启动的 Chrome / Edge，复用该 profile 的登录态与全部标签页。Agent 工具统一使用 `realbrowser_*` 前缀，可与 `@anweat/dsh-browser`（`browser_index` / `browser_call`）在同一宿主共存。

当前版本：`0.1.0`。要求：DSH `>=0.3.0-rc.4`。

## 来源

Fork 自 [`zhu1090093659/dsh-web`](https://github.com/zhu1090093659/dsh-web) 的 `packages/dsh-browser-view`，基线版本 `@linxin666/dsh-client-ui-browser-view@0.4.33`（上游包清单声明 BSD-3-Clause；上游仓库根本身的 [LICENSE](LICENSE) 文件为 Apache-2.0，本仓库保留该文件）。

## 相对上游的改动

- 包名 `@jsh-bitsae/dsh-real-browser`；插件行 id、内部插件名与右侧栏 tab kind 改为 `real-browser`；配置命名空间 `@jsh-bitsae/dsh-real-browser#real-browser`。
- 16 个 agent 工具全部由 `browser_*` 改为 `realbrowser_*`：`realbrowser_navigate`、`realbrowser_click`、`realbrowser_hover`、`realbrowser_type`、`realbrowser_press`、`realbrowser_scroll`、`realbrowser_snapshot`、`realbrowser_find`、`realbrowser_wait`、`realbrowser_evaluate`、`realbrowser_screenshot`、`realbrowser_console`、`realbrowser_network`、`realbrowser_network_request`、`realbrowser_tabs`、`realbrowser_close`。
- 路由、WebSocket、截图路径标记、临时 profile 前缀和默认配置行随新命名空间一起改名；插件自带默认配置为 `realBrowserEnabled: true`、`cdpEndpoint: http://127.0.0.1:9222`、`idleCloseDays: 3`。
- 修复 `realbrowser_evaluate`：CDP 客户端返回的 `Runtime.evaluate` 结果已经解开外层信封，旧代码再读一层 `response.result.result` 导致所有成功表达式都显示 `undefined`；现在读取 `response.result`，对应单元测试夹具同步更正。
- 构建与测试改为独立仓库布局（`shared/` 在仓库根目录），并补齐 `lightningcss` 与 `@typescript/native-preview` 构建依赖。

## 接管前提

浏览器必须由你自己带着远程调试端口和非默认用户目录启动，插件不会替你拉起真实浏览器：

```bat
"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\edge-cdp-profile"
```

或 Chrome：

```bat
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\chrome-cdp-profile"
```

首次在该 profile 登录需要的站点。Chrome / Edge 136 以后会忽略默认数据目录上的远程调试开关，所以 `--user-data-dir` 必填。插件只接受 loopback 端点；连接失败直接报错，不会退回隔离浏览器。

## 安装到 web profile

### 从 GitHub 安装

```sh
dsh plugin --profile web add "github:JSH-BITSAE/dsh-real-browser"
```

作为 **bundle** 启用（包名 `@jsh-bitsae/dsh-real-browser` 会进入 `dsh.profile.bundles`）。不要手工往 profile 的 `cordis.patch.yml` 里插 `insert` 行，否则官方插件页的开关会显示关闭但插件仍在跑；插件行 `real-browser` 由本包自带的 `cordis.patch.yml` 插入。安装后重启 DSH。

如果 profile 里启用了全家桶的原版 `web-ui-browser-view`（`@linxin666/dsh-client-ui-browser-view`），请先在插件页停用它，两者不要同时启用。`@anweat/dsh-browser` 与 `dsh-web-search-pro` 无需改动，可同时运行。

### 本地开发安装

```sh
dsh plugin --profile web add "link:<本仓库检出目录>"
```

或手动在 profile 的 `package.json` 的 `dependencies` 写入 `"@jsh-bitsae/dsh-real-browser": "link:<本仓库检出目录>"`，加入 `dsh.profile.bundles` 后执行 `pnpm install` 并重启 DSH。仓库默认不提交构建产物，安装前需在本仓库执行 `pnpm install && pnpm build` 生成 `lib/index.js`、`lib/client.js`。

## 安全与关闭契约

- 面板 socket 与状态路由都声明匿名准入，但只接受本机回环请求；CDP 端点也只允许 loopback。
- 所有 DSH 会话都能枚举并操作被接管浏览器的全部标签页，登录态留在那个专用 profile 里，不导入 cookie。
- `realbrowser_close` 不带 tab id 只关闭本会话自己打开的标签页；接管来的标签页必须显式点名 id 才会关闭，且闲置回收永远不会关闭它们。
- 屏幕帧、DOM 文本、控制台与网络记录只保存在内存或宿主附件服务中；截图通过宿主附件服务落盘。
- 关闭或重载插件时只断开与外部浏览器的连接，不关闭浏览器，也不关闭它的标签页；隔离模式下插件自己拉起的 Chromium 会被结束。

## 开发

```sh
pnpm install
pnpm typecheck
pnpm test
pnpm build
```

产物：`lib/index.js`、`lib/client.js`、`lib/types/`。

同步上游：在临时目录取 `zhu1090093659/dsh-web` 的 `packages/dsh-browser-view` 与 `shared/` 新版本，对照本仓库 `README.zh.md` 的改动清单合并；重点保持 `realbrowser_*` 工具前缀、`real-browser` 行 id / tab kind、以及 `evaluate.ts` 的返回值修复。
