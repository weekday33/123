# Dev Environment Setup

> 开发环境初始化记录 — 当前目录已初始化为 Git 仓库，并配置了常用开发工具链。

## Git

```bash
git version 2.55.0.windows.2
```

已关联远程仓库：`https://github.com/weekday33/123.git`

- `git init` 初始化本地仓库
- `git remote add origin <url>` 配置远程
- `git push -u origin master` 推送代码

---

## Node.js / npm

| 工具 | 版本 | 说明 |
|------|------|------|
| Node.js | 24.18.0 | JavaScript 运行时 |
| npm | 11.16.0 | 包管理器，已切换至国内 npmmirror 镜像 |

### npm 全局安装的工具

| 工具 | 版本 | 用途 |
|------|------|------|
| TypeScript (tsc) | 6.0.3 | TypeScript 编译器 |
| tsx | 4.23.0 | TypeScript 直接执行（零配置） |
| http-server | 14.1.1 | 静态文件开发服务器 |
| serve | 14.2.6 | 轻量级静态服务器 |
| nodemon | 3.1.14 | 文件变更自动重启进程 |

**使用示例：**

```bash
# 启动 dev server
npx http-server .

# 执行 TypeScript 文件
tsx src/index.ts

# 编译 TypeScript
tsc

# 开发（nodemon + tsx）
nodemon --exec tsx src/index.ts
```

---

## Python

| 工具 | 版本 | 说明 |
|------|------|------|
| Python | 3.14.6 | 由 Codex 运行时自带 |
| pip | 26.1.2 | Python 包管理器，已配置 TUNA 镜像 |
| Flask | 3.1.3 | Web 框架 |
| pytest | 9.1.1 | 测试框架 |
| requests | 2.34.2 | HTTP 客户端库 |

---

## Java

| 工具 | 版本 |
|------|------|
| Java (JDK) | 21.0.8 LTS |

---

## 包镜像配置

国内访问外网较慢，已配置以下镜像加速：

| 工具 | 镜像源 | 地址 |
|------|--------|------|
| npm | npmmirror | https://registry.npmmirror.com/ |
| pip | TUNA | https://pypi.tuna.tsinghua.edu.cn/simple |
| Python 安装包 | TUNA | https://mirrors.tuna.tsinghua.edu.cn/python/ |

---

## 已知限制

- **npm 命令**：若遇到 npm.ps1 加载失败，改用 npm.cmd 或在提升权限模式下运行
- **GitHub CLI (gh)**：未安装，GitHub 国内下载速度较慢，后续需要时可通过 scoop 或下载安装包手动安装
- **Docker / Go / Rust / .NET SDK**：当前环境未安装

---

## Git 仓库

```bash
git remote -v
# origin  https://github.com/weekday33/123.git (fetch)
# origin  https://github.com/weekday33/123.git (push)
```

---

*文档自动生成于 2026-07-08*
