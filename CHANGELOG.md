# 更新记录

## 0.1.4 — 2026-12-21

- 改为宽兼容：移除 `engines.dsh` 与 `peerDependencies` 中的 `@deepseek-ai/dsh` 版本门禁，DSH 更新后不再仅因版本号变化被拦截。
- Host 增加 WebServer、Settings 与注入回调的能力检查；客户端外观页增加渲染错误边界，并在主题/配置表单服务不可用时温和停用，不阻断 DSH 其他界面。

## 0.1.3 — 2026-12-21

- 适配 DSH 0.3.0-rc.4：声明 `engines.dsh: "^0.3.0-rc.4"` 并更新 `peerDependencies` 兼容范围。

## 0.1.2 — 2026-11-23

- 适配 DSH 0.2.3-alpha.2：声明 `engines.dsh: "^0.2.3-alpha.2"` 并更新 `peerDependencies` 兼容范围。
- 为内置字体静态路由显式声明 `auth: 'anonymous'`，适配 DSH WebServer 默认鉴权变更。
- 改用官方 `settings.section.icon` 插槽注册设置侧栏图标，移除旧版 DOM 监听补丁。

## 0.1.1 — 2026-11-03

- 修复 Dsh 更新后因精确版本限制而被停用的问题，兼容范围覆盖 0.2.1 系列。
- 使用 Dsh 0.2.1-rc.5 验证，保留原有配置和数据。
- 测试夹具适配新版按角色区分的字体设置和异步写入，并复测旧版运行时。
- 合并重复兼容说明，更新安装示例和文档中的版本。

## 0.1.0 — 首次公开版本

- 在设置中增加“外观”入口，通过插件页面启用或停用。
- 提供 dsh light、dsh dark、Catppuccin Mocha、Dracula、One Dark 和 Codex Graphite。
- 支持自定义深色主题的强调色、背景色、文字颜色及紧凑圆角。
- 支持分别选择界面字体和代码字体，保存设置并在重启后恢复。
- 提供系统默认、Microsoft YaHei，以及随插件附带的 JetBrains Mono 和 JetBrains Mono Nerd Font。
- 提供主题预览、字体菜单预览和添加主题与字体的说明。

已验证：Dsh 0.2.0-rc.2 / Windows x64。
