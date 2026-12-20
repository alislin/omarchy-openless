# omarchy-openless

[OpenLess](https://github.com/Open-Less/openless) 语音听写在 Omarchy（Arch + Hyprland + Wayland）上的安装、配置与使用文档。

## 这是什么

OpenLess 是一款"按住说话、松开出字"的 AI 语音听写工具（hold a key, speak, release）。本文档记录在 Omarchy 上从零部署 OpenLess 2.x（egui 版）的完整实战流程，包括：

- **双通道识别管线**：语音识别（ASR）+ 语言模型（润色）均走 MiniMax 渠道，文字落位前自动润色
- **fcitx5 插件集成**：通过本地打包的 deb → PKGBUILD 安装，插件挂载到 `/usr/lib/fcitx5`
- **右 Alt push-to-talk**：Omarchy 原生听写绑定 + OpenLess CLI toggle 通路，全程无感（设置窗口安置在隐藏 special 工作区）
- **Superwhisper 共存**：OpenLess 为主、Superwhisper 为备用（`Ctrl+Alt+O`），可一键切换回退

## 文档导航

| 文档 | 内容 |
|---|---|
| [openless-reinstall.md](openless-reinstall.md) | **主文档**：重装/换机场景下从零到可用的完整指南（含踩坑总结、排障表） |

完整指南章节速览：

0. 前置认知（踩坑总结，必读）
1. 环境确认
2. 安装（下载 → 校验 → 本地打包 → pacman）
3. 启动与插件验证
4. 字体修复（egui 只认 TTF 轮廓中文字体）
5. MiniMax 双渠道配置（含密钥库直写法）
6. 热键：右 Alt 按住说话
7. 端到端验证清单
8. 开机自启 + Superwhisper 共存
9. 常用排障

## 快速参考

### 日常使用

- **听写**：按住**右 Alt** 说话 → 松开，润色后的文字自动插入光标处
- **设置界面**：**Alt + O** 显示/隐藏（平时在 `special:openless` 隐藏工作区）
- **切回 Superwhisper**：`echo superwhisper > ~/.config/omarchy/defaults/dictation && hyprctl reload`

### 常用命令

```bash
# 实时日志（转写/润色/插入全在这）
tail -f ~/.local/share/OpenLess/logs/openless.log

# 右 Alt 绑定归属
hyprctl binds | grep Alt_R

# fcitx5 插件存活
gdbus introspect --session --dest org.fcitx.Fcitx5 --object-path /openless

# 听写后端切换（openless / superwhisper）
cat ~/.config/omarchy/defaults/dictation
```

### 关键文件

| 路径 | 作用 |
|---|---|
| `~/.local/share/OpenLess/preferences.json` | 快捷键/听写热键真身（改前先停进程） |
| `~/.local/share/OpenLess/credential-metadata.json` | 渠道与密钥条目清单 |
| `~/.local/share/OpenLess/logs/openless.log` | 应用日志 |
| `~/.config/omarchy/defaults/dictation` | Omarchy 听写后端指向 |
| `~/.local/bin/omarchy-dictation-openless` | 听写适配器（桥接右 Alt → CLI） |
| `~/.config/fontconfig/conf.d/52-maple-sans-fallback.conf` | 中文字体修复规则 |
| `~/.config/hypr/hyprland.lua` | `o.window("OpenLess", …)` 隐藏工作区规则 |

## 注意事项（速记）

- 不要用 AUR 的 `openless-bin`（旧版且有打包问题），用官方 ≥2.0.4 egui 版
- 不要直接改 `~/.config/fcitx5/conf/openless.conf`（会被应用回写），改 `preferences.json` 前先 `pkill -x openless`
- 不要 `pkill` ui-client 进程（会连带主机退出），关窗口点 X 或用 `hyprctl dispatch killwindow class:OpenLess`
- MiniMax LLM 验证 400 → 多半是 `M3.1-Flash` + 关闭思考，换 `MiniMax-M3` 或打开深度思考

完整踩坑细节与排障表见 [openless-reinstall.md](openless-reinstall.md)。
