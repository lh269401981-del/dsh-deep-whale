# 深鲸 · Deep Whale 1.5.0 — 静海 / Quiet Sea

深鲸是 DeepSeek Harness 的第三方桌面主题。巨鲸在聊天区背后缓游、摆尾。点空白水域会泛起涟漪，发送时鲸鱼加速，长文时则淡出。深色和浅色都保留原有的标题、消息和输入区布局。

`@lihao/dsh-deep-whale` · DeepSeek Harness `^0.3.0-rc.5 || ^0.4.0-rc.1` · 仅桌面端 / Desktop only

## 安装与首次使用

1. 在桌面端打开 **插件 → 添加插件**，粘贴下方安装包地址，核对包名和版本后安装并启用。

   ```text
   https://github.com/lh269401981-del/dsh-deep-whale/releases/download/v1.5.0/dsh-deep-whale-1.5.0.tgz
   ```

2. 打开 **设置 → 通用 → 深鲸** 或深鲸插件设置，选好外观后点击 **应用**。**首次应用后才会出现悬浮球**，之后点击球即可打开设置。

备用方式：已启用「发现」时，可添加[深鲸独立索引](https://raw.githubusercontent.com/lh269401981-del/dsh-deep-whale/main/index.json)并搜索「深鲸」。也可下载上面的 `.tgz`，无需解压，把文件的本机绝对路径粘贴到「添加插件」。已有旧版请按客户端提示操作；如需停用或卸载，请先在深鲸设置中点击 **恢复原外观**。

## 静海的五项改进

1. **让出阅读空间**：打开「吸边与闲置半收」，拖动悬浮球后松手，它会吸附到左边或右边，闲置约 4 秒后收起一半。也可以关闭「显示悬浮球」，在「设置 → 通用 → 深鲸」重新打开。
2. **一键专注**：按住 Shift 点击球，或在球获得键盘焦点时按 Shift+回车，保留配色、暂停动效。再次操作即可退出。已隐藏的球不会重新出现。
3. **场景预览**：在「首页」「对话」「长文与代码」之间切换，看看文字配上背景是否好读。预览使用内置示例，不读取当前聊天。
4. **独立草稿与撤销**：深浅色各自保留调色进度，关闭设置再打开也可继续修改。刷新前记得点「应用」，未应用的调色不会跨重启保存。点「恢复原外观」会同时移除悬浮球。
5. **版本与日志**：面板底部显示版本号，点「更新日志」可离线查看本版改动。点「查看公开版本」才会打开 GitHub，不自动检查更新。

## 外观与动效

点击预览里的鲸鱼可试演，不会发送消息。可调整强调色、底色、图案浓度和动效，保留水线；浓度调至零只保留配色。「重置本款」可恢复推荐值。

拖动球可换位置，聚焦后用方向键移动、回车打开、Esc 关闭设置。「悬浮球设置」可调整大小、不透明度或重置位置，即时生效。球内三只小鲸默认每 8 秒游一圈；「轻柔」使游速减半，「静止」或系统「减少动态效果」让三鲸保持静止。

切到其他窗口时，聊天背景、悬浮球和预览都会暂停绘制。切回后仍遵守专注模式和系统的「减少动态效果」设置。

## 权限与边界

- 适用于 Windows、macOS、Linux 桌面浏览器及 HarmonyOS/OpenHarmony 鸿蒙电脑自带浏览器。手机、平板和移动 App 不加载。
- 主题使用外观、通用设置和插件管理入口，根据焦点、输入事件、指针位置及会话运行状态驱动动效。不读取输入文字或消息正文，不自动回复、发送或修改消息。
- 素材内置，偏好仅存本机。主题本身不发起网络请求，不自动检查或下载更新。

## English

Deep Whale is a third-party desktop theme for DeepSeek Harness. A giant whale glides behind your chat, swishing its tail. Click open water for ripples. The whale speeds up when you send and fades behind long messages. Both palettes keep the original title, messages and composer layout.

### Install and apply

Paste the package URL above into **Plugins → Add plugin**, check the name and version, then install and enable it. Open **Settings → General → Deep Whale** or the plugin settings and choose **Apply**. **The orb appears only after you first apply the theme.** Click it to reopen settings.

Alternatively, add the [standalone index](https://raw.githubusercontent.com/lh269401981-del/dsh-deep-whale/main/index.json) in Discover and search for Deep Whale, or download the `.tgz` and paste its absolute local path into **Add plugin** without unpacking it. Follow the host prompts for older versions. Choose **Restore original** before disabling or uninstalling.

### Five changes in Quiet Sea

1. **Make room to read:** With **Dock & idle tuck** on, drag and release the orb to dock it on the left or right. It tucks halfway away after about four idle seconds. Toggle **Show floating orb** in **Settings → General → Deep Whale** to hide or bring it back.
2. **Focus:** Shift-click the orb or press Shift+Enter with the orb focused to pause motion and keep your colors. Repeat to exit. A hidden orb stays hidden.
3. **Scene previews:** Check readability against built-in Home, Chat and Long text & code samples, without using your conversations.
4. **Separate drafts and undo:** Edit light and dark palettes independently. Reopen settings to pick up where you left off. Choose **Apply** to save edits across reloads. **Restore original** removes the orb as well as the theme.
5. **Version and changelog:** The panel shows your version and an offline changelog. **View public releases** opens GitHub on demand. There are no automatic update checks.

Click the preview whale to rehearse without sending a message. Adjust the accent, background, artwork strength and motion while keeping the waterline. Set strength to zero for colors only or reset the palette to its defaults.

Drag the orb or use arrow keys to move it, Enter to open settings and Esc to close. Size, opacity and position changes under **Floating button** take effect immediately. The three little whales swim in an eight-second loop. Gentle halves their speed; Still or system reduced motion keeps them stationary.

Switching to another window pauses the chat background, orb and preview. Returning to the window respects Focus and the system reduced motion setting.

### Permissions and limits

Desktop browsers on Windows, macOS and Linux and the built-in browser on HarmonyOS/OpenHarmony PCs are supported. The theme does not load on phones, tablets or mobile apps.

The plugin integrates with theme, general and plugin settings. Motion responds to focus, input events, pointer position and session status. It never reads drafts or message text, replies, sends or edits messages. Artwork is bundled, preferences stay on this device, and the theme makes no network requests or automatic update checks.
