# Skill: webhid-mouse-light-mode

Cursor Agent Skill：在 WebHID / 方案商 HID 协议下实现或迁移**鼠标灯光模式（`light_mode`）**读写与 UI 同步。

## 使用方式

### 作为本仓库内的项目 Skill

路径：`.cursor/skills/webhid-mouse-light-mode/`。克隆本仓库后 Cursor 会在项目内加载（取决于 Cursor 版本与设置）。

### 作为个人全局 Skill

将整个文件夹复制到：

- **Windows**：`%USERPROFILE%\.cursor\skills\webhid-mouse-light-mode\`
- **macOS / Linux**：`~/.cursor/skills/webhid-mouse-light-mode/`

确保目录内包含 `SKILL.md`。

## 单独发布到 GitHub

1. 在 GitHub 新建空仓库（例如 `cursor-skill-webhid-mouse-light-mode`）。
2. 本地任选一种方式：
   - **只发布 skill**：新建目录，把本文件夹内容拷入仓库根目录，提交并 `git remote add origin …` 后 `git push`；或
   - **随本 monorepo 一起**：直接推送 `永佳盛web-hub`，skill 在 `.cursor/skills/...` 下。

3. 建议在仓库根 `README.md` 中说明安装路径（上节「个人全局 Skill」）。

无需向维护者提供 GitHub 账号密码；使用个人 **Personal Access Token** 或 **SSH 密钥** 完成推送即可。
