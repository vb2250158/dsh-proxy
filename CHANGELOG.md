## 0.1.21 (2026-12-23)

- 插件安装清单新增 DSH 0.4.0-alpha.1、Cordis 4.2.2-alpha.1、Schemastery 3.20.2-alpha.1，保留原版本范围。
- The plugin manifest now accepts DSH 0.4.0-alpha.1, Cordis 4.2.2-alpha.1, Schemastery 3.20.2-alpha.1. Previous version ranges remain in the manifest.

## 0.1.20

- Merge upstream 0.1.7 licensing and release metadata; retain maintained Host-owned authentication and current APIs.
- Adopt the upstream-merged controller fixture port fix; keep upstream-token URL exchange retired.
- 合入上游 0.1.7 许可与发布资料，保留维护版 Host 认证及现有接口；采用已上游合并的控制器测试端口修正，继续退役启动令牌 URL 交换。

# Changelog

## 0.1.19 (2026-10-21)

- Integrate the upstream first-visit authentication review with the existing Host-owned cookie exchange. Keep the DSH 0.2 Fetch routes, Basic Auth gate, HTTP/WebSocket access, and server-only credentials; no duplicate launch-token retry or older Connection registration is introduced.
- 对照上游首次访问认证更新，保留现有宿主端 Cookie 交换、DSH 0.2 Fetch 接口、Basic Auth 与 HTTP/WebSocket 访问；认证凭据仍只留在服务端，不引入重复的启动令牌重试或旧版 Connection 注册。

- Controller tests use the HTTP client for OS-assigned ports, including ports the Fetch standard reserves. Runtime authentication and browser behavior remain unchanged.
- 控制器测试通过 HTTP 客户端访问系统分配的端口，覆盖 Fetch 标准保留端口；运行认证及浏览器行为保持不变。

## 0.1.18 (2026-10-20)

- Reconcile upstream owner-registration and trust documentation with the newer DSH 0.2 Fetch registry implementation. Keep caller ownership, browser authentication, automatic upstream-port selection and existing LAN configuration. Rebuild host/client artifacts.
- 对照上游注册与访问校验更新，保留已迁移的 DSH 0.2 Fetch 接口、调用者归属、浏览器认证和自动端口跟随。

## 0.1.17 (2026-10-11)

- Default forwarding follows the DSH web server's actual bound port, including after a port change. Legacy `dsh-proxy.json` target ports no longer override automatic mode; saving settings removes that stale field. Automatic mode rejects target-port RPC updates without changing credentials or restarting.
- Nonzero profile `upstreamPort` retains explicit target configuration and legacy runtime overrides. See [upgrade notes](docs/dsh-proxy-0.1.17.md).
- Complete development type dependencies for DSH 0.2.1-alpha.2 and declare esbuild build permission in the pnpm workspace settings.
- 默认转发跟随 DSH 实际监听端口；旧文件中的目标端口不再覆盖自动模式，保存设置时清除旧字段。自动模式拒绝目标端口修改，手工指定目标继续兼容。

## 0.1.16 (2026-10-07)

- 缩小图标绘制内容约三分之一，增加方框内的留白。
- Reduce icon artwork by one third with a centered, padded viewBox.

## 0.1.15 — 2026-10-07

- Open this plugin from the Plugins list to access its existing configuration and controls. Settings no longer duplicates its navigation entry.
- 在插件列表中点击本插件进入详情页，即可使用原有配置和操作界面；设置菜单不再重复显示该插件入口。

## 0.1.14 (2026-10-07)

- 为插件列表提供中英文名称与说明，并发布独立的 SVG 图标。
- Publish English and Chinese plugin display metadata and a dedicated SVG icon.

## 0.1.12

- Align maintenance lockfiles and peer versions with the DSH 0.2 runtime.

## 0.1.11

- Update DSH compatibility requirements and interfaces for 0.2.1-alpha.1.

## 0.1.10 — 2026-10-03

- Add a collapsible bilingual ZeroTier installation guide to LAN Proxy settings, with official downloads, network authorization, HTTPS access and mobile-data verification.
- Keep network IDs and device addresses out of shipped guidance; explain that ONLINE does not guarantee P2P connectivity.
- Validation: typecheck, 87 tests and rebuilt client artifacts. No configuration migration.

## 0.1.9

- Add an optional authenticated HTTPS listener for LAN browser microphone access, with HTTPS QR codes and a public CA download/fingerprint.
- Close both listeners atomically on start failure and stop. Keep certificate private keys outside profile responses and repositories.

## 0.1.8

- Show live LAN browser URLs and locally generated QR codes in proxy settings. Codes contain only the URL; browser login still uses the configured username and password.
- Exclude loopback, link-local and duplicate addresses; hide links when the proxy stops.

## 0.1.7

- Replace the shared /api interceptor with four exact POST routes. Version 0.1.6 prevented Typert methods such as webviewArchive/setup and session/list from dispatching, leaving the frontend on its plugin-loading error screen.
- Preserve request-envelope validation and caller RPC IDs. Route teardown removes only proxy-owned registrations.
- Validation: typecheck, 82 tests including unrelated endpoint delegation, and rebuilt artifacts.

## 0.1.6

- Register settings endpoints under /api/dsh-proxy through the shared Connection interceptor. Dedicated-channel registration in 0.1.4 and 0.1.5 fails against current Cordis; use 0.1.6 or later.
- Host and client endpoint constants move together; unrelated API methods remain delegated.
- Validation: typecheck, 81 tests and rebuilt host/client artifacts.

## 0.1.5

- Resolve the Connection service through the caller context before registering RPC routes, preserving the webServer injection on current Cordis.
- Validation: typecheck, 81 tests and rebuilt artifacts.

## 0.1.4

- Bridge successful Basic Auth logins to the current DSH Host Connection browser authentication for HTTP and WebSocket forwarding.
- Mint upstream credentials through the public Host API; keep launch tokens and session cookies on the server. Reject failed exchanges and remove incoming credentials before forwarding.
- Preserve the existing settings page, configurable port, username and password, and persisted settings file.
- Fork of smanx/dsh-proxy. Install from the fixed Git commit of this repository; no registry publication is required.
- Validation: typecheck, 81 unit/component tests and committed host/client builds.
