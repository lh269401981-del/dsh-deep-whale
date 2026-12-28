# 深鲸 · Deep Whale

一款为 DeepSeek Harness 桌面端设计的第三方主题，仅桌面端（Windows、macOS、Linux 桌面浏览器，以及 HarmonyOS/OpenHarmony 鸿蒙电脑自带浏览器；手机、平板与移动 App 不加载）。原聊天区背后只有一头巨鲸持续缓游、摆尾：点空白水域泛水纹，发送时加速，长文变淡。深色与浅色都保留原来的标题、消息和输入区布局。

插件 `@lihao/dsh-deep-whale` · 版本 `1.2.1` · 适用 DSH `^0.3.0-rc.5 || ^0.4.0-rc.1` · 仅桌面端

## 安装

在桌面客户端的「插件 → 添加插件」中粘贴下方安装包地址。核对包名和版本，安装后选择「立即启用」。

```text
https://github.com/lh269401981-del/dsh-deep-whale/releases/download/v1.2.1/dsh-deep-whale-1.2.1.tgz
```

如已启用「发现」，也可以添加[深鲸独立索引](https://raw.githubusercontent.com/lh269401981-del/dsh-deep-whale/main/index.json)，搜索「深鲸」。两种安装方式任选一种。

## 使用

打开「设置 → 通用设置 → 深鲸」：

1. 选深色或浅色，点击预览区的鲸鱼试演。试演不会发送消息。
2. 调整强调色、底色、图案浓度和动效（灵动、轻柔或静止），水线会随主题保留。浓度调至零只保留配色；系统开启减少动态效果时不播放完整动效。
3. 点击「应用」确认。想重新调色，点击「重置本款」即可回到推荐值。

停用或卸载前，请在同一位置点击「恢复原外观」。

## 权限与边界

- 仅桌面端（含 HarmonyOS/OpenHarmony 鸿蒙电脑自带浏览器），手机、平板与移动 App 不加载。素材内置，外观偏好保存在本机。主题本身不发起网络请求，不联网。
- 仅根据焦点、输入动作、指针位置和会话运行状态驱动动效。不读取输入文字和消息正文，不自动回复、发送或修改消息。
- 保留客户端原有标题、消息和输入区布局，不包含手机应用或演示对话。

## English

Deep Whale **1.2.1** is a third-party desktop-only theme for DeepSeek Harness `^0.3.0-rc.5 || ^0.4.0-rc.1`, including the built-in browser on HarmonyOS/OpenHarmony PCs while phones, tablets and mobile apps stay excluded. Paste the release URL above into **Plugins → Add plugin**, install and enable it. Open **Settings → General → Deep Whale**, choose dark or light, click the whale for a rehearsal and apply the look. One giant whale slowly cruises and wags its tail behind the original chat area; tapping blank water makes ripples, sending speeds it up, and long messages fade it. Tune accent, background, pattern strength and motion (lively, gentle or still), with the waterline kept. Set artwork strength to zero for colors only. Restore the original appearance before disabling or uninstalling.

The theme reacts to focus, input events, pointer position and session status without reading drafts or message text, never sends messages, and makes no network requests. All artwork is bundled and preferences stay local. It is desktop only (including HarmonyOS/OpenHarmony PC browsers; never phones, tablets or mobile apps) and preserves the original title, messages and composer layout.
