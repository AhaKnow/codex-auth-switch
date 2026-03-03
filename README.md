# Auth Switch Desktop

本地优先的 Codex 账号切换工具。你可以在多个 `auth.json` 档案之间一键切换，并查看当前账号的使用窗口（Usage）。

![软件截图](./apps/desktop/assets/Main.png)

## 下载

1. 打开 Releases 页面：`https://github.com/AhaKnow/codex-auth-switch/releases`
2. 下载与你系统匹配的安装包（macOS / Windows / Linux）。
3. 安装后启动 `Auth Switch Desktop`。

## 使用

1. 准备档案目录：将多个账号文件（`*.json`）放入同一个目录。
2. 启动软件后，在 `Profile Dir` 填写你的档案目录路径。
3. 在 `Target Auth` 填写当前生效文件路径（默认 `~/.codex/auth.json`）。
4. 点击 `Refresh Profiles` 加载账号列表。
5. 在目标账号行点击 `Switch` 完成切换。
6. 点击 `Refresh Current` 验证当前生效账号。

## 隐私开关

- `Mask email`：只隐藏邮箱。
- `Mask all (except usage)`：除 Usage 外，其余信息全部打码。
