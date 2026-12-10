# PureTune Enhanced

> 基于上游 **PureTune** 的本地增强版：补上了日常最缺的几件事——全局快捷键、后台播放、音量记忆、歌曲右键菜单。
> 上游仓库：<https://github.com/i-han9/PureTune>

轻量级 Windows 原生桌面音乐播放器 · `.NET 10 WPF` + `BASS Oms` 无缝连播引擎 · 网易云音乐 / QQ 音乐双平台自有账号接入。
纯原生 WPF，无内嵌 Chromium，低占用、无级音量、自动节能。

---

## 与上游的差异

本 fork 只做**增量**，没有删改上游原有功能与界面风格：

| 能力        | 上游     | 本 fork                      |
| --------- | ------ | --------------------------- |
| 全局快捷键     | 无      | ✅ 5 个可自定义组合键，窗口在后台也生效       |
| 键盘媒体键     | 无      | ✅ `⏯ ⏮ ⏭` 免设置直接用，且不抢系统媒体控制  |
| 关闭后播放     | 关窗口即退出 | ✅ 收进系统托盘继续播，托盘唤回 / 退出       |
| 音量与偏好     | 每次启动重置 | ✅ 音量、静音、主题、快捷键设置关掉再开都在      |
| 歌曲右键菜单    | 无      | ✅ 添加到下一首 / 增加到歌单 / 从歌单中删除   |
| 拖拽入歌单     | 详情页手动加 | ✅ 歌曲直接拖到左侧歌单条目上松手即加         |
| 单实例       | 可开多个窗口 | ✅ 第二次双击只唤醒已有窗口              |
| 便携 / 数据目录 | 固定路径   | ✅ 支持 `PURETUNE_DATA_DIR` 改道 |

---

## 界面预览

主界面（深色主题，播放中）：

![主界面](docs/screenshots/main.png)

设置 → 后台播放与全局快捷键（开关 + 可点击改键的键位胶囊）：

![快捷键设置](docs/screenshots/settings-hotkeys.png)

---

## 全局快捷键

| 默认组合              | 动作      |
| ----------------- | ------- |
| `Ctrl + Alt + 空格` | 播放 / 暂停 |
| `Ctrl + Alt + ←`  | 上一首     |
| `Ctrl + Alt + →`  | 下一首     |
| `Ctrl + Alt + ↑`  | 音量 +5%  |
| `Ctrl + Alt + ↓`  | 音量 −5%  |

设置 → 后台播放与全局快捷键里点击键位胶囊即可改键：按下新组合立即生效，`Esc` 取消。组合被其它程序占用时会提示具体是哪一个。

**键盘媒体键**走独立的低层键盘钩子，不占组合键名额，且只处理 `⏯ ⏮ ⏭` 三个键、其余按键原样放行，不影响其它播放器。
笔记本的 `Fn + F8` 类组合能否生效，取决于键盘固件是否把它翻译成标准媒体键——能翻译的直接可用。

---

## 歌曲右键菜单

在歌曲列表里右键任意一首：

| 菜单项    | 行为                             | 出现条件        |
| ------ | ------------------------------ | ----------- |
| 添加到下一首 | 插入到当前曲目之后；已在队列中只挪位置，不产生重复      | 总是          |
| 增加到歌单  | 展开自建歌单（「我喜欢的音乐」置顶，已含则置灰），点选即加入 | 总是          |
| 从歌单中删除 | 从当前云端歌单移出，列表就地刷新并保持滚动位置        | 仅当该曲就在当前歌单里 |

第三项按上下文动态生成——不在歌单里时这一项**根本不存在**，而不是灰掉占位。

---

## 构建

需要 .NET 10 SDK（`dotnet --list-sdks` 有 `10.0.4xx`）。

```bash
# 框架依赖构建
dotnet build CloudLitePlayer/CloudLitePlayer.csproj -c Release

# 单文件自包含发布（与 Release 中的 exe 一致）
dotnet publish CloudLitePlayer/CloudLitePlayer.csproj -c Release -r win-x64 --self-contained true \
  -p:PublishSingleFile=true \
  -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:EnableCompressionInSingleFile=true \
  -p:DebugType=none -p:PublishReadyToRun=false \
  -o publish
```

> 单文件自包含程序启动时需要把 .NET 运行时解压到 `%TEMP%`。若 exe 放在「低完整性标签」的受限目录（例如某些沙箱工作区），双击会**毫无反应且不写日志**——换到普通目录即可。

---

## 下载

可执行文件不打进仓库（单文件约 76 MB），请到 **Releases** 页面下载：
<https://github.com/Tweanake/PureTune-Enhanced/releases>

---

## 文档

| 文件                                 | 内容                     |
| ---------------------------------- | ---------------------- |
| [使用说明.md](使用说明.md)                 | 面向使用者：怎么装、怎么用、限制在哪     |
| [改动说明.md](改动说明.md)                 | 面向开发者：逐文件改了哪些、为什么这么实现  |
| [上传到fork-改动总结.md](上传到fork-改动总结.md) | fork 改动汇总、构建发布、PR 正文模板 |

---

## 致谢

- 上游项目与原始设计：[i-han9/PureTune](https://github.com/i-han9/PureTune)
- 播放引擎：[ManagedBass](https://github.com/ManagedBass/ManagedBass) / BASS

## 许可

跟随上游，见仓库根目录 [LICENSE](LICENSE)。
