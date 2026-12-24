# 穗知（SuiZhi）

> 名称寓意：穗知教研，让每一道题归仓，让每一次错题被看见。SuiZhi Edu: Every question stored, every mistake seen.

面向教师、学生、家长的桌面工具：把图片、PDF、Office 文档识别为结构化题目，公式以 LaTeX 保存并导出为 Word 原生公式（OMML）。识别没有文件大小上限，PDF 自动按页拆分处理；Word 导出的中文字体、英文字体与正文字号可在「系统设置 → Word 导出」中单独指定。

在此基础上提供学情错题系统：学生档案、错题本、AI 学情分析、针对性训练作业、复习试卷与学情报告，全部导出为 Word（每个学生一个文件），直接打印分发。题目不在软件内作答。

技术栈：MyGo（Go + 系统 WebView）桌面外壳，Vue 3 + TypeScript + Vite 前端（Naive UI 组件库、vue-router、Pinia），SQLite 持久化。

## 学情错题系统

### 一台主机部署，多台电脑浏览器访问

- 主机安装完整版，在「系统设置 → 主机服务」开启服务（默认端口 8477，监听局域网）。
- 其他老师、家长无需安装，在浏览器打开主机给出的地址（如 `http://192.168.1.10:8477`）即可使用；账号由管理员在「系统设置 → 账号与权限」创建（管理员 / 老师 / 家长）。
- 所有电脑共用主机上的同一个 SQLite 数据库；升级只需升级主机。
- 主机需放行防火墙入站端口；服务关闭时其他电脑无法访问。

### 桌面端与浏览器端的分工

- 桌面端（主机）：试题录入、切题录题、智能题库（含导入导出）、系统设置（识别引擎、识别参数、Word 导出、授权与更新）、AI 题目录入，以及全部学情功能。
- 浏览器端：智能题库、学生档案、错题本、AI 分析、作业与试卷、学情报告；导出结果以 ZIP 下载。

### 演示数据

「系统设置 → 演示数据」可一键导入示例学生、题库、错题、作业与报告，并可随时清除（不影响自己的数据）。演示账号为 `admin` / `teacher1` / `teacher2` / `parent1` / `parent2`，密码 `demo123456`。

## 环境准备

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Go | 1.27.4（`go.mod` 要求 ≥ 1.27.3） | 后端与桌面构建 |
| Bun | 1.4.5 | 前端依赖安装与脚本执行 |
| MyGo CLI | 1.0.0-beta.6 | 由 `devDependencies` 安装，无需全局安装 |
| Vue | 3.5.46 | 前端框架 |
| TypeScript | 5.9.3 | 类型检查 |
| Vite | 8.x | 前端构建 |
| pandoc | 3.14 | 完整版内置；源码目录为 `resources/tools/pandoc`，安装后与 full/lite 版统一位于安装目录 `tools/pandoc` |
| WebView2 | Windows 10/11 自带 | MyGo 运行依赖 |

补充：Office 文档（DOC/DOCX/PPT/PPTX/XLS/XLSX）输入依赖本机已安装的 WPS 或 Microsoft Office，用于转换为 PDF。

安装依赖：

```powershell
bun install
```



## 下载

- 完整安装包（含 pandoc）：[v0.16.0 Release](https://gitcode.com/tabortao/SuiZhi/releases/v0.16.0)
- lite 升级包（不含 pandoc，适合已安装用户）：[v0.16.0 Release](https://gitcode.com/tabortao/SuiZhi/releases/v0.16.0)
- GitHub 备用下载：[v0.16.0 Release](https://github.com/tabortao/SuiZhi/releases/tag/v0.16.0)

应用内「设置 → 更新」可检查并安装新版本；GitCode 限流时自动切换 GitHub 备用源。
