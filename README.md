# 深鲸 1.8.0 · 鲸息 / Deep Whale · Whale Breath

`@lihao/dsh-deep-whale` · DeepSeek Harness `^0.3.0-rc.5 || ^0.4.0-rc.1` · 仅桌面端 / Desktop only

首选固定版 / Recommended pinned package:

```text
https://github.com/lh269401981-del/dsh-deep-whale/releases/download/v1.8.0/dsh-deep-whale-1.8.0.tgz
```

[长期地址 / Latest package](https://github.com/lh269401981-del/dsh-deep-whale/releases/latest/download/dsh-deep-whale.tgz) · [独立索引 / Standalone index](https://raw.githubusercontent.com/lh269401981-del/dsh-deep-whale/main/index.json)

深鲸是 DeepSeek Harness 的第三方桌面主题。暗色「自动」模式下，从首页进入对话，巨鲸始终在画面中。鲸身边缘更柔和，尾旁六条小鱼各自游动。光束穿过海面时折射，照亮漂浮的微粒。侧栏突出当前选中的对话，层级更清楚。

上翻阅读时动效暂停，回到底部继续。**专注** 保留配色并暂停动效；也可选择 **静止**，或用 **仅水线** 隐藏巨鲸、保留输入框水线。浅色沿用原有画面。

## 安装与升级

1. **已有旧版**：先在深鲸设置点 **恢复原外观**，再到 **插件管理** 卸载旧版。仅停用不够。
2. 在 **插件 → 添加插件** 粘贴上方固定版地址，核对包名和版本，按提示安装并启用。若无法直接添加，可尝试下载 `.tgz`，不解压，改填本机绝对路径。
3. 打开 **设置 → 通用 → 深鲸**，点 **应用深鲸**。首次应用后才会出现鲸球；若曾隐藏，请打开 **显示悬浮球**。

### 鲸球 → 额度 → 开启额度联动

- 联动默认关闭，深鲸不读取额度。需要时请另装并启用可选插件 `dsh-quota`。开启联动后，深鲸通过同源接口读取该插件的本机快照。手动刷新时由 `dsh-quota` 访问平台；该插件独立进行后台更新。
- 将鼠标移到鲸球上，或用键盘聚焦鲸球，即可速览剩余额度。单击鲸球，选 **额度** 查看详情。
- 球内水位取当前模型各可用窗口（如 5 小时、每周）中最低的剩余百分比。默认低于 30% 变金色，低于 10% 变珊瑚色，阈值可调。只有余额、没有百分比时不画水位。金额默认隐藏，点 **本次显示金额** 仅临时查看。
- 切换模型后重新匹配，不沿用旧水位。缺少插件、暂无快照或平台不匹配时，额度面板会提示原因，鲸球不显示水位，主题仍可使用。

## 主题操作

- **快捷菜单**：单击悬浮球，在紧凑菜单里切换专注、明暗和动效，或打开 **更多设置**。Shift+单击或聚焦后按 Shift+回车可直接切换专注，暂停动效并保留配色。拖动或用方向键移位，隐藏后 6 秒内可撤销。
- **先试再应用**：用内置示例试演输入、发送和收尾时的水线，不会发送消息。深浅色各有独立草稿。主题生效后，长按「按住看当前」对比，松开回到草稿。切换场景不会应用草稿。调好后点 **应用更改**；跨明暗切换时，按钮会写明 **应用深色** 或 **应用浅色**。
- **回退与偏好**：停用或卸载前点 **恢复原外观**，悬浮球也会移除。偏好仅存本机；若本机禁止存储，则仅本次会话有效。

支持 Windows、macOS、Linux 桌面浏览器和 HarmonyOS/OpenHarmony 鸿蒙电脑自带浏览器。手机、平板和移动 App 不加载。主题不读取输入文字或聊天正文，不发送或修改消息。打开公开版本链接会访问外部网站。

## English

Deep Whale is a third-party desktop theme for DeepSeek Harness. In dark mode with Auto selected, the whale stays in view from Home to chat. Its outline is softer, and six fish swim independently beside its tail. Light refracts at the surface and catches drifting particles. The sidebar highlights the selected chat and makes the hierarchy clearer.

Motion pauses when you scroll up to read and resumes at the bottom. **Focus** pauses motion without changing your colors. You can also choose **Still** or use **Waterline only** to hide the whale and keep the composer waterline. Light mode retains its own design.

### Install or upgrade

1. **Upgrading?** Choose **Restore original** in Deep Whale settings, then uninstall the old version in **Plugin Manager**. Disabling it alone is not enough.
2. Paste the pinned URL into **Plugins → Add plugin**. Check the package name and version, then follow the prompts to install and enable it. If the URL fails, try downloading the `.tgz` and entering its absolute local path without unpacking it.
3. Choose **Settings → General → Deep Whale → Apply Deep Whale**. The orb appears after the first application. If you hid it, turn on **Show floating orb**.

### Whale orb → Quota → Enable quota tracking

- Tracking is off by default. Deep Whale reads no quota while it is off. To use it, install and enable the optional `dsh-quota` plugin separately. Once enabled, tracking reads local snapshots through a same-origin endpoint. On manual refresh, `dsh-quota` contacts the provider. Its background updates run independently.
- Hover over the orb or focus it with your keyboard for a quick look. Click the orb and choose **Quota** for details.
- The water level shows the lowest remaining percentage across the current model’s available windows, such as five hours and a week. It turns gold below 30% and coral below 10% by default. Both thresholds are adjustable. A balance alone is not converted to a percentage. Amounts are masked by default. Choose **Show amounts this time** for a temporary view.
- Switching models clears the old level and looks for a new match. If the plugin or snapshot is missing or no provider matches, the panel explains why the gauge is absent. The theme still works.

### Theme controls

- **Quick menu:** Click the orb for a compact menu with Focus, light and dark modes, motion and **More settings**. Shift-click or press Shift+Enter on the focused orb to toggle Focus, which pauses motion but keeps your colors. Drag or use the arrow keys to move the orb. You have six seconds to undo hiding it.
- **Preview first:** Built-in samples show the waterline as you type, send and finish. No message is sent. Light and dark drafts are separate. Once the theme is active, use **Hold to compare** to see the applied look. Release to return to your draft. Switching scenes never applies a draft. Choose **Apply changes** when ready. When switching palettes, the button reads **Apply dark** or **Apply light**.
- **Restore and save:** Choose **Restore original** before disabling or uninstalling to remove the theme and orb. Preferences stay on this device, or last only for the session if storage is blocked.

Supported on desktop browsers for Windows, macOS and Linux and the built-in browser on HarmonyOS/OpenHarmony PCs. The theme does not load on phones, tablets or mobile apps. It never reads typed text or messages or sends or edits messages. Opening the releases link visits an external site.
