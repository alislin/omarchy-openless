# OpenLess 语音输入 · Omarchy 重装完整指南

> 2026-12-20 在 Omarchy (Arch + Hyprland + Wayland) 上实战验证的完整流程。
> 适用场景：重装系统后或换机时，代理按本文可从零完成 OpenLess + MiniMax 双通道听写的安装配置。
> MiniMax key 已在密钥库，重装 OpenLess 后密钥条目仍在（keyring 与 OpenLess 程序无关），只需重新走渠道验证。

---

## 0. 前置认知（踩坑总结，必读）

1. **不要用 AUR 的 `openless-bin`**——停留在 1.3.18 旧版（无 MiniMax 集成）且有 libxdo/fcitx5 打包问题。
2. **必须用官方 ≥2.0.4 的 egui Linux 版**。MiniMax ASR 原生集成于 2.0.x；注意 2.0.1/2.0.2 及部分 beta **没有 Linux 资产**，选版前去
   <https://github.com/Open-Less/openless/releases> 确认该 tag 存在 `OpenLess-Linux-egui-*-x86_64.deb`。
3. **egui 字体引擎只认 TTF 轮廓字体**：Noto CJK 是 CFF 可变字体 TTC，会直接 panic（`Invalid index for font collection`）；指向无中文的 Liberation Sans 则界面全是豆腐块。必须有 TTF 轮廓中文字体（Maple Mono NF CN / wqy-microhei 等）。
4. **GUI 输入框的坑**：Wayland 下 Ctrl+V 粘贴可能失效；模拟键盘输入（wtype）长文本会**丢一半字符**。可靠方法见 §5 密钥库直写法。
5. **模型与思考开关**：`MiniMax-M3.1-Flash` 强制 adaptive thinking——OpenLess 发 `thinking.type="disabled"` 会被拒（HTTP 400，错误码 2013）。`MiniMax-M3` 允许关闭思考。价格 M3.1-Flash 反而便宜一半（¥1/¥4 vs ¥2.1/¥8.4 每百万 tokens）。
6. **fcitx5 退出时会回写覆盖** `~/.config/fcitx5/conf/*.conf`——改这些文件必须**先停 fcitx5 再改再启动**。
7. OpenLess 的快捷键/听写热键真身存在 `~/.local/share/OpenLess/preferences.json`，fcitx5 的 `conf/openless.conf` 只是它推送的产物——**直接改 conf 无效，会被应用回写**。
8. **2.0.4 (egui) 的听写触发只有 CLI toggle 一条完整通路**（2026-12-20 晚实测）：
   - fcitx5 插件热键（`SetHotkeyRaw`，如 modifier(RightAlt)）只能**开始**录音——松开事件不转发、再次触发=取消会话，**永远无法完成转写**；
   - 普通键（如 F9）走 `SetCustomDictationTrigger` 通道，注册返回成功但 **grab 完全失效**（重启 fcitx5 也无效）；
   - 主机无 D-Bus 接口、私有 socket 协议不可用、CLI 无 `--stop-dictation` 动词（只有 toggle/cancel）；
   - CLI 每次调用都是 "launch intent"——必然 spawn 设置窗口进程并请求焦点（`spawned UI window process`）。
   解法不是二选一，而是组合：**Omarchy 绑定走 CLI 完成听写 + Hyprland 窗口规则把设置窗口永久安置在隐藏 special 工作区**（进程常驻 → CLI 只复用不 spawn → 眼不见心不烦），见 §6。另注意：fcitx5 插件注册时若日志出现 `running addon lacks an optional extended hotkey method` 属正常（legacy 接口回退，正是上述限制的根源）。

## 1. 环境确认

```bash
omarchy version                          # Omarchy 系统确认
pgrep fcitx5 && pacman -Q fcitx5         # fcitx5 运行中且 ≥ 5.1.19
fc-list | grep -i "maple mono nf cn"     # 至少一个 TTF 轮廓中文字体
systemctl --user is-active pipewire      # PipeWire 音频正常
```

无需 root（除 pacman -U 一次）；MiniMax API key 需用户在 GUI 亲手粘贴（存系统密钥库 Secret Service）。

## 2. 安装（下载 → 校验 → 本地打包 → pacman）

```bash
mkdir -p /tmp/opencode && cd /tmp/opencode
# 版本与资产名以 releases 页为准，此处以 v2.0.4 为例
curl -sLO "https://github.com/Open-Less/openless/releases/download/v2.0.4-tauri/OpenLess-Linux-egui-2.0.4-152-x86_64.deb"
curl -sLO "https://github.com/Open-Less/openless/releases/download/v2.0.4-tauri/SHA256SUMS"
sha256sum -c <(grep "x86_64.deb" SHA256SUMS)
```

本地转制 PKGBUILD（要点：fcitx5 插件从 Debian 多架构路径挪到 `/usr/lib/fcitx5`；2.x 主程序已无 libxdo 依赖，无需 patchelf）：

```bash
mkdir -p /tmp/opencode/openless-packaging && cd /tmp/opencode/openless-packaging
ln -sf ../OpenLess-Linux-egui-2.0.4-152-x86_64.deb openless-2.0.4.deb
```

`PKGBUILD`（升级版本时同步改 pkgver/pkgsum 并重命名软链）：

```bash
pkgname=openless
pkgver=2.0.4
pkgrel=1
pkgdesc="OpenLess Linux egui host — hold a key, speak, release (AI voice dictation)"
arch=('x86_64')
url="https://github.com/Open-Less/openless"
license=('AGPL-3.0')
depends=('fcitx5' 'alsa-lib' 'pipewire' 'dbus' 'systemd-libs' 'libffi'
         'vulkan-icd-loader' 'libx11' 'libxcb' 'libxcursor' 'libxi'
         'libxkbcommon' 'libxkbcommon-x11')
provides=('openless')
source=("$pkgname-$pkgver.deb")
noextract=("$pkgname-$pkgver.deb")
sha256sums=('d489859f53761d49ff6a087e5d07ee4d78d27410ca82169f6baee80a75af9910')  # 以当版 SHA256SUMS 为准

package() {
    cd "${srcdir}"
    rm -rf deb && mkdir deb && cd deb
    bsdtar -xf "${srcdir}/$pkgname-$pkgver.deb"
    bsdtar -xf data.tar.zst -C "${pkgdir}"
    install -d "${pkgdir}/usr/lib/fcitx5"
    mv "${pkgdir}/usr/lib/x86_64-linux-gnu/fcitx5/libopenless.so" "${pkgdir}/usr/lib/fcitx5/"
    rm -rf "${pkgdir}/usr/lib/x86_64-linux-gnu"
    chmod -R u=rwX,go=rX "${pkgdir}"
}
```

```bash
makepkg -f          # 产出 openless-2.0.4-1-x86_64.pkg.tar.zst（openless-debug 包可忽略）
sudo pacman -U openless-2.0.4-1-x86_64.pkg.tar.zst     # 需 sudo 密码
```

装完检查：`/usr/bin/openless`、`/usr/lib/fcitx5/libopenless.so`、`/usr/share/fcitx5/addon/openless.conf` 三者存在。

## 3. 启动与插件验证

```bash
setsid fcitx5 -rd --disable notificationitem     # 重启 fcitx5 加载插件
sleep 2
gdbus introspect --session --dest org.fcitx.Fcitx5 --object-path /openless \
  | grep OpenLess1                               # 看到 OpenLess1 接口 = 插件就绪
nohup openless >/dev/null 2>&1 &                 # 启动主程序（托盘 + UI）
```

## 4. 字体修复（界面中文正常的前提）

创建 `~/.config/fontconfig/conf.d/52-maple-sans-fallback.conf`：

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <!-- OpenLess 查 sans-serif:lang=zh-cn，默认命中无中文的 Liberation Sans；
       Noto CJK 是 CFF 可变字体会被 egui 解析崩溃，故指向 TTF 轮廓的 Maple Mono NF CN -->
  <match target="pattern">
    <test name="family"><string>sans-serif</string></test>
    <edit name="family" mode="prepend_first" binding="strong">
      <string>Maple Mono NF CN</string>
    </edit>
  </match>
</fontconfig>
```

然后重启 openless（`pkill -x openless; nohup openless &`），界面中文应正常显示。
副作用：通用 `sans-serif` 查询全系统解析为 Maple Mono NF CN（中文为主的环境属合理行为）。

## 5. MiniMax 双渠道配置

### GUI 步骤（用户操作）

设置 → AI 服务与模型 → 识别管线选**传统模式**：

- **语音识别**：添加渠道 → MiniMax → 填 API key → 保存 → 验证（应报 验证通过，模型 `asr-1.0`）→ 移到启用列表首位
- **语言模型**：添加渠道 → MiniMax → 端点 `https://api.minimaxi.com/v1`、模型 `MiniMax-M3`、API key → 保存 → 验证

### key 输入失败的补救（密钥库直写法）

GUI 输入框对超长 key 不可靠。先让渠道以**短假 key**（如 `test123`）保存落盘，再从密钥库替换真值：

```bash
# 1) 看渠道实际存储结构（keys 列表 = 密钥条目清单，channel id 可能不叫 volcengine/ark）
python3 -m json.tool ~/.local/share/OpenLess/credential-metadata.json

# 2) 读出旧值确认格式（payload 就是纯 key 字符串）
secret-tool lookup service top.openless.linux \
  username '{"namespace":"asr","providerId":"<channel-id>","account":"asr.api_key"}'

# 3) 写入真 key（真 key 来源：密钥库里已有的其它条目，或用户重新提供）
printf '真实key' | secret-tool store \
  --label='keyring:{"namespace":"asr","providerId":"<channel-id>","account":"asr.api_key"}@top.openless.linux' \
  service top.openless.linux \
  username '{"namespace":"asr","providerId":"<channel-id>","account":"asr.api_key"}'

# 4) GUI 点「重新验证」
```

若输入框需要粘贴长文本，也可用插件自己的提交通道（光标聚焦后）：

```bash
gdbus call --session --dest org.fcitx.Fcitx5 --object-path /openless \
  --method org.fcitx.Fcitx.OpenLess1.CommitText "要输入的文本"
```

### 模型注意事项

- LLM 渠道验证报 `providerHttpStatus:400` → 九成是 **M3.1-Flash + 思考关闭**（强制 adaptive，见 §0.5）。解法二选一：换 `MiniMax-M3`，或在设置里打开深度思考开关。
- 抓真实请求的调试法：把渠道端点临时改为本地服务器捕获请求体，定位后改回。

## 6. 热键：右 Alt 按住说话（push-to-talk）

原理：Omarchy 原生在 Hyprland 层把右 Alt 按下/松开绑到 `~/.config/omarchy/defaults/dictation` 指定的听写后端；OpenLess 自带的 fcitx5 热键**挪到 F13**（物理不存在，避免双重触发）。

```bash
# 1) 适配器
cat > ~/.local/bin/omarchy-dictation-openless << 'EOF'
#!/bin/bash
# omarchy:summary=Record dictation using OpenLess
# omarchy:args=<start|stop|toggle>
# OpenLess CLI 只有 toggle：press→toggle(开始)，release→toggle(结束)。
# 若松开事件被 Hyprland 跳过导致录音悬挂，再按一次右 Alt 即可停止。
case "${1:-}" in
  start|stop|toggle) openless --toggle-dictation ;;
  *) echo "Usage: omarchy dictation openless <start|stop|toggle>" >&2; exit 1 ;;
esac
EOF
chmod +x ~/.local/bin/omarchy-dictation-openless

# 2) 指定后端并重载
printf 'openless' > ~/.config/omarchy/defaults/dictation
hyprctl reload
hyprctl binds | grep Alt_R    # 应出现 Start/Stop dictation (push-to-talk) 两条

# 3) OpenLess 内部热键挪 F13（先停进程再改偏好，否则会被回写覆盖）
#    注意：mode 必须是 toggle（CLI toggle 语义）；trigger 必须写 rightOption
#    （f13 等非法值会触发应用规范化，把整个 hotkey 结构体重置回默认）
pkill -x openless
python3 - << 'PY'
import json
p = '/home/alis/.local/share/OpenLess/preferences.json'
d = json.load(open(p))
d['dictationHotkey'] = {'modifiers': [], 'primary': 'F13'}
d['hotkey'] = {'keys': None, 'mode': 'toggle', 'trigger': 'rightOption'}
json.dump(d, open(p, 'w'), ensure_ascii=False, indent=2)
PY
setsid nohup openless >/dev/null 2>&1 < /dev/null &
grep "hotkey registration" ~/.local/share/OpenLess/logs/openless.log | tail -1
# 应显示 dictation=F13

# 4) 设置窗口安置到隐藏工作区（~/.config/hypr/hyprland.lua 末尾追加）
#    CLI 每次 toggle 都会确保设置窗口存在并请求焦点；窗口进程常驻隐藏后
#    CLI 只复用不再 spawn，听写期间完全无感
cat >> ~/.config/hypr/hyprland.lua << 'EOF'

-- OpenLess: keep its settings window parked on a hidden special workspace so
-- the dictation CLI (which force-spawns the window on every call in 2.0.4)
-- never flashes it over the current view. Alt + O shows/hides it (see
-- bindings.lua); the window also opens there when launched from the tray.
o.window("OpenLess", { workspace = "special:openless" })
EOF
hyprctl reload && hyprctl configerrors   # 均无报错
```

> - 打开/隐藏设置界面：**Alt + O**。绑定在 `~/.config/hypr/bindings.lua`：直接绑定
>   `hl.dsp.workspace.toggle_special("openless")` dispatcher（注意：dispatcher 只能以
>   「绑定对象」方式执行，运行时在函数里调用它或经 `hyprctl dispatch` 调它都是静默空操作）；
>   另配一个 `workspace.special_active` 钩子，窗口进程被关闭后再按 Alt + O 会自动补种。
>   托盘菜单打开的窗口同样落在隐藏工作区，按 Alt + O 即可看到。
> - **不要 `pkill` ui-client 进程**：SIGTERM 会被主机视为窗口故障并连带退出（`UI window process failed: signal 15`）。关窗口只点 X（优雅）或 `hyprctl dispatch killwindow class:OpenLess`；重启整个应用用 `pkill -x openless`。
> - 若想用其它键改 `dictationHotkey` 即可，fcitx5 conf 由应用自动推送，不要手改。但普通键（F9 等）走 SetCustomDictationTrigger 通道不生效，只有「挂空占位」用途可靠。

## 7. 端到端验证清单

```bash
hyprctl binds | grep Alt_R                                       # 两条 push-to-talk 绑定
grep "hotkey registration" ~/.local/share/OpenLess/logs/openless.log | tail -1
hyprctl clients -j | grep -A1 OpenLess                           # 窗口应在 special:openless 工作区
tail -f ~/.local/share/OpenLess/logs/openless.log                # 实时观察
```

实测：文本框内按住右 Alt 说中文 → 松开 → 润色文字落位，**全程无设置窗口、不抢焦点**（日志里不应出现新的 `spawned UI window process`）。日志应依次出现
`[dictation] start … asr=minimax` → `polish … provider=minimax model=MiniMax-M3` →
`insert_final result=Ok(Inserted)` → `outcome=Completed`。

## 8. 开机自启 + Superwhisper 共存

```bash
# 自启动：~/.config/hypr/autostart.lua 加一行
o.launch_on_start("openless")

# Superwhisper 转备用（程序保留、停止运行、禁自启）
systemctl --user disable --now superwhisper
superwhisper shortcuts set toggle "Ctrl+Alt+O"      # 备用热键（避免与系统键冲突）

# 紧急恢复 Superwhisper
systemctl --user start superwhisper                  # Ctrl+Alt+O 随即生效
```

> 注意：右 Alt 被指定给 OpenLess 后，Superwhisper 的 Omarchy 绑定已被解除
> （`defaults/dictation` 不再指向它）。想恢复 Omarchy 原生绑定（右 Alt 回到 Superwhisper）：
> `echo superwhisper > ~/.config/omarchy/defaults/dictation && hyprctl reload`

## 9. 常用排障

```bash
tail -30 ~/.local/share/OpenLess/logs/openless.log          # 应用日志（转写/润色/插入全在这）
systemctl --user status superwhisper                        # 备用听写状态
gdbus introspect --session --dest org.fcitx.Fcitx5 --object-path /openless   # 插件存活
hyprctl binds | grep Alt_R                                  # 右 Alt 绑定归属
python3 -m json.tool ~/.local/share/OpenLess/credential-metadata.json   # 渠道与密钥条目
```

| 症状 | 原因 | 处理 |
|---|---|---|
| 界面全是方框 | sans-serif 命中无中文字体 | 检查 §4 fontconfig 规则 |
| 界面启动即崩 (exit 101) | 字体被解析为 CFF 可变字体 | fontconfig 指向 TTF 字体（Maple/wqy），勿用 Noto CJK |
| LLM 验证 400 | M3.1-Flash + thinking disabled | 换 MiniMax-M3 或开深度思考 |
| key 粘贴/输入错乱 | egui Wayland 剪贴板 + 键盘注入丢字 | 密钥库直写法（§5）或 CommitText |
| 右 Alt 拉起 Superwhisper | `defaults/dictation` 指向 superwhisper | 改为 `openless` + `hyprctl reload` |
| 录音松开不停 | Hyprland 跳过松开事件 | 再按一次右 Alt 即停 |
| 听写时设置窗口弹出/抢焦点 | `hyprland.lua` 的 `o.window("OpenLess", …)` 规则丢失，或窗口不在隐藏工作区 | 恢复规则 → `pkill -x openless` 重启（spawn 时才应用规则） |
| 想打开设置界面但窗口"消失" | 窗口被安置在 `special:openless` 隐藏工作区 | `hyprctl dispatch togglespecialworkspace openless` |
| 改完 preferences 后 hotkey 结构体被重置 | `hotkey.trigger` 写了非法值（如 f13），应用启动时规范化回默认 | trigger 保持 `rightOption`，只改 `mode`；或直接用 GUI 改 |
| 插件热键能开始录音但无法结束 | fcitx5 legacy 接口不转发松开事件，再次触发=取消（2.0.4 固有缺陷） | 听写必须走 Omarchy 绑定 + CLI（§6 方案），插件热键只用于挂空占位 |
