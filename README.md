# opencode-timeline

OpenCode Desktop 2.6.x 右侧消息时间线插件（Psychoscript GUI）。每条用户消息对应一根刻度，当前消息高亮；鼠标移到右侧刻度区展开消息卡片，点击即可跳转到对应消息。

当前版本：**1.0.0**

## 功能

- 使用 `window.overlay` 透明全窗口覆盖层，不占用会话布局
- 刻度贴右侧 `14..32pt` 悬浮显示，展开卡片距右缘 `14pt` 并垂直居中
- 当前消息高亮，每条消息支持时间 + 摘要 tooltip
- 悬停热区覆盖窗口最右侧 `32pt`，并在刻度栈上下各留 `32pt` 缓冲，不遮挡标题栏按钮
- 历史消息独立分页加载：每页 `200` 条用户消息，后台自动预取最多 `10` 页；滚动到卡片顶部可继续加载更早消息
- 新消息实时合并进列表，并按消息 id 去重排序；支持 `revert` 复原点过滤
- 点击跳转后在宿主完成挂载与虚拟列表测量后再对齐位置，长会话会自动继续分页重试
- 深浅色与主题色跟随 OpenCode Desktop 设置
- 服务端保持只读，无 capabilities 申请

## 要求

- OpenCode Desktop 2.6.x（2.6.3、2.6.4 已实测）
- Psychoscript GUI contract `1.17`
- 仅在 OpenCode Desktop 生效

## 仓库

https://github.com/zouhhx/opencode-timeline

## 安装

本地路径加载：

```sh
opencode plugin add D:\plugin\timeline-fork
```

或在全局 `opencode.json(c)` 中写入绝对路径：

```jsonc
{
  "plugins": ["D:/plugin/timeline-fork"]
}
```

也可以直接克隆仓库后加载：

```sh
git clone https://github.com/zouhhx/opencode-timeline.git
opencode plugin add /absolute/path/to/opencode-timeline
```

安装或修改后重启 OpenCode Desktop（必要时在桌面端按 `Ctrl+R`）。

## 使用

- 右侧每条横线代表一条用户消息，从上到下按时间排列
- 当前消息对应的横线更长，并使用强调色
- 鼠标移到右侧刻度区：展开消息卡片，悬停条目可查看时间与摘要，点击跳转到对应消息
- 卡片顶部仅在加载中或加载失败时显示状态提示，平时不占空间

## 目录结构

- `gui/plugin.toml`：Psychoscript GUI 插件声明（id、version、contract）
- `gui/init.js`：GUI 实现，包含悬浮刻度、分页历史、卡片列表与跳转逻辑
- `index.ts`：服务端插件入口，保持只读

## 开发

GUI 直接由 OpenCode Desktop 从 `gui/plugin.toml` 与 `gui/init.js` 加载，不需要额外打包步骤。修改 `gui/init.js` 后重启 OpenCode 服务或刷新桌面端即可。

```sh
npm install
opencode plugin add D:\plugin\timeline-fork
```

## 已知限制

- 长会话（100+ 条消息）会自动压缩刻度间距，极端数量下整体纵向缩放，不会超出窗口
- 历史分页默认自动加载 `10 × 200` 条用户消息；超过 `2000` 条用户消息的会话需要滚动到卡片顶部继续加载
- 分页依赖服务端 `message.list` 的 `type: user` 与 `cursor` 约定，宿主分页语义变化时需要适配
- 跳转精度依赖宿主虚拟列表与滚动行为，极端情况下可能产生 1px 级误差并自动再对齐一次

## License

MIT
