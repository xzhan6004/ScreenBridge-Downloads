# 屏桥 · ScreenBridge

**1.3.1**　用一套 Windows 键鼠操作 Mac。把屏幕拖到桌面上的实际位置，指针可以沿相邻边缘跨屏。支持局域网内双向传输文字、图片和文件。

**仅限个人免费使用，禁止商用。** 下载前请阅读[使用许可](LICENSE.txt)。欢迎分享本页链接，请勿转载或重新打包。

## 下载安装包

两台电脑各安装对应版本。Windows 提供键鼠，Mac 接收输入。Windows 可连接一块扩展屏，Mac 反向主控和 Intel 版暂未提供。

| 下载 | 系统要求 | 解压后打开 |
| --- | --- | --- |
| [Windows x64](https://github.com/xzhan6004/ScreenBridge-Downloads/raw/refs/heads/main/ScreenBridge-1.3.1-Windows-x64.zip) | .NET Framework 4.8 和 Microsoft Edge WebView2 运行时 | `ScreenBridgeSetup.exe` |
| [macOS · Apple Silicon](https://github.com/xzhan6004/ScreenBridge-Downloads/raw/refs/heads/main/ScreenBridge-1.3.1-macOS-arm64.zip) | M 系列芯片，macOS 13 或更高版本 | `屏桥安装.app` |

**签名与校验**　此版 Windows 安装器未做发布者签名。Mac 端仅有本地签名，未使用 Developer ID 签名，也未经 Apple 公证。系统可能提示来源未知或阻止启动。请核对 [SHA-256 校验值](SHA256SUMS.txt) 并保留系统安全检查。文件来源或校验结果有疑问时请停止安装。

## 首次连接

1. 让两台电脑连接同一个可信局域网。若已安装旧版，先从托盘和菜单栏退出旧程序。
2. 在 Windows 点击「配对设备」，选择本机网络地址，填写 Mac 的局域网地址，保存邀请文件。通过可信渠道交给目标 Mac。
3. 在 Mac 打开邀请，核对 Windows 显示的证书指纹。两分钟内比对八位配对码，一致后在 Windows 确认。过期可重新发起配对。
4. 在 Mac 的「系统设置 → 隐私与安全性 → 辅助功能」中，仅向核实过的 `ScreenBridge.app` 接收端授权。在 Windows 开始共享，拖动屏幕匹配实际位置。

**按 Ctrl + Alt + F12 返回 Windows 并暂停共享。** 关闭窗口可能保留后台进程。完全停止请从两端菜单退出。

## 传输与隐私

- 屏桥在局域网直连，不传输屏幕画面。配对后 Windows 可以操作 Mac 上当前账号能访问的应用。只连接可信设备。
- 文字、图片和文件剪贴板默认关闭。两端都开启相同类型后才会同步新复制的内容。复制密码、验证码等敏感信息前请先暂停共享。
- 手动发送文件需要双方确认。对方在接收前会看到文件名和大小，文件本身的元数据会保留。单批最多 32 个文件、合计 4 GiB。接收位置在下载目录的 `ScreenBridge` 文件夹。
- 解除信任时，请在 Windows 取消配对，在 Mac 移除邀请，并检查辅助功能权限。卸载后可能保留配置、下载文件和剪贴板历史。
- 公开反馈请勿附带配对文件、地址、身份令牌、原始日志或个人截图。
