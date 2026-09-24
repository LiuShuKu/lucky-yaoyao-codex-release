#  Codex 账号切换器

一键切换 Codex 账号 / 卡密激活的桌面工具,支持 Windows 与 macOS。

> 本仓库**仅用于发布安装包与使用说明**,不含源码。

## ⬇️ 下载

前往 **[Releases](../../releases/latest)** 页面下载最新版本:

| 系统 | 安装包 |
|---|---|
| Windows 10/11 (x64) | `Codex账号切换器_x.x.x_x64-setup.exe` |
| macOS (Apple 芯片 / M 系列) | `Codex账号切换器_x.x.x_aarch64.dmg` |

## 🪟 Windows 安装

1. 下载 `…_x64-setup.exe`,双击运行安装。
2. 若出现 Microsoft Defender SmartScreen 蓝色提示,点 **"更多信息" → "仍要运行"** 即可(因安装包未做商业签名,属正常提示)。
3. 安装后从开始菜单打开即可。

## 🍎 macOS 安装(Apple 芯片)

1. 下载 `…_aarch64.dmg`,双击打开,把 **Codex账号切换器** 拖进「应用程序」。
2. 首次双击会提示 **"Apple 无法验证…来自身份不明的开发者"**——这是正常的(应用未做 Apple 付费公证),按下面放行一次即可:
   - 打开 ** → 系统设置 → 隐私与安全性**
   - 滚到「安全性」一节,看到 *"…已被阻止使用"* → 点 **"仍要打开"** → 验证指纹/密码 → 再点 **"打开"**
   - 之后**双击直接运行**,不再提示。
3. 若极少数系统提示 **"已损坏"**,在「终端」执行一次后再打开即可:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/瑶瑶Codex账号切换器.app"
   ```

> 目前提供 Apple 芯片(arm64)版;如需 Intel 版请联系我们。

## 📝 更新说明

每个版本的功能与修复见对应 **[Release](../../releases)** 的发布说明。
应用内「设置 → 检查更新」也可查看最新版本并下载。
