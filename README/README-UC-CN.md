<div align="center">
  <a href="https://github.com/nondeletable/URL-Cutter">
    <img src="promo/url_cut_icon.webp" alt="Logo" width="100" height="100">
  </a>
<h2>URL Cutter</h2>
  <p>
    <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-EB244E.svg" alt="License: MIT"></a>
    <a href="https://github.com/nondeletable/URL-Cutter/releases"><img src="https://img.shields.io/github/v/release/nondeletable/URL-Cutter?color=EB244E" alt="Latest release"></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-EB244E.svg" alt="Python 3.10+">
    <img src="https://img.shields.io/badge/Platform-Windows-EB244E.svg" alt="Platform: Windows">
    <img src="https://img.shields.io/badge/Built%20with-Flet-EB244E.svg" alt="Built with Flet">
  </p>
<p>一款轻量级桌面应用，用于缩短长链接并进行高效管理——支持历史记录、搜索和快速复制。</p>
  <p>
	<a href="https://github.com/nondeletable/URL-Cutter/tree/master/README/README-UC-EN.md">English </a> |
    <a href="https://github.com/nondeletable/URL-Cutter/tree/master/README/README-UC-DE.md">Deutsch </a> |
    <a href="https://github.com/nondeletable/URL-Cutter/tree/master/README/README-UC-CN.md">简体中文 </a> |
    <a href="https://github.com/nondeletable/URL-Cutter/tree/master/README/README-UC-VN.md">Tiếng Việt </a> |
    <a href="https://github.com/nondeletable/URL-Cutter/tree/master/README/README-UC-RU.md">Русский </a>
    <br>
    <br>
    <img src="promo/url_cut_2.jpeg" alt="URL Cutter by nondeletable" width="98%"/>
    <br>
    <br>
  </p>
</div>

## 🔗 此应用的功能

- 通过几次点击即可将长链接转换为短链接。
- 一键复制生成的短链接。
- 保存可搜索的链接历史记录（避免链接丢失）。
- 支持按 URL / 服务 / 日期筛选，并可自定义表格列。
- 非常适合在聊天、社交媒体、文档或评论中分享链接。
&nbsp;
&nbsp;

## 🎨 功能特点

- 即时缩短长 URL。
- 通过 `pyshorteners` 使用 TinyURL 服务。
- 一键复制到剪贴板。
- 历史记录窗口（表格视图）。
- 响应式且极简的界面设计。
&nbsp;
&nbsp;

## 😎 隐私与安全

- ✅ 无账号、无分析、无遥测。
- ✅ 历史记录仅存储在本地设备中（SQLite + SQLAlchemy）。
- ⚠️ 在生成短链接时，URL 会被发送至 TinyURL 服务（这是缩短链接的工作方式）。
&nbsp;
&nbsp;

## ⚒ 安装

- 前往 **Releases** 下载最新的 ".exe" 文件。
- 解压到任意位置（桌面、工具文件夹、USB 设备等）。
- 运行 "URL Cutter.exe"。
&nbsp;
&nbsp;

## 🏓 使用方法

1. 粘贴一个长 URL。
2. 点击 **CUT**。
3. 点击 **Copy** 图标以复制短链接。
4. 打开 **History**，以便后续搜索、筛选和重复使用链接。

<p align="center">
  <img src="promo/url_cut.png" alt="Main window" width="60%"/>
</p>
&nbsp;
&nbsp;

## 💾 技术栈

- Python 3.10+（基于 3.13 构建）
- Flet (UI)
- pyshorteners (TinyURL)
- SQLAlchemy + Alembic（历史记录存储与迁移）
- pytest + coverage（测试）
- ruff, black, pre-commit（代码质量）
- flet pack（Windows 构建）
&nbsp;
&nbsp;

## ✅ 质量

- 测试覆盖率：**90%**
- 发布版本：**3**（总版本数：**7**）
- Windows 构建体积：约 **87 MB**
&nbsp;
&nbsp;

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](../LICENSE) 文件。

© 2025-2026 nondeletable.
&nbsp;
&nbsp;

## ☎ 支持与联系方式

如果你希望合作或讨论工作机会，请使用以下任意联系方式。
如需支持或提交问题，请使用 Discord 或 GitHub Issues。通常我会在 24 小时内回复。

- 🐙 **GitHub**（文档、发布版本、源代码）
  https://github.com/nondeletable
- 💬 **Discord**（新闻、支持、问题与 Bug 报告）
  https://discord.com/invite/6nvXwXp78u
- ✈️ **Telegram**（私信）
  https://t.me/nondeletable
- 📧 **Email**（正式或商务联系）
  nondeletable@gmail.com
- 💼 **LinkedIn**（职业主页）
  https://www.linkedin.com/in/aleksandra-gicheva-3b0264341/
- ☕ **Boosty**（支持我的工作和项目）
  https://boosty.to/codebird/donate
&nbsp;
&nbsp;

**感谢你使用 URL Cutter！**
愿你的链接更短，生活更长、更美好！🔗✨🙂
