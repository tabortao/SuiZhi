# 穗知（SuiZhi）

> 名称寓意：穗知教研，让每一道题归仓，让每一次错题被看见。SuiZhi Edu: Every question stored, every mistake seen.

面向教师、学生、家长的桌面工具：把图片、PDF、Office 文档识别为结构化题目，公式以 LaTeX 保存并导出为 Word 原生公式（OMML）。识别没有文件大小上限，PDF 自动按页拆分处理；Word 导出的中文字体、英文字体与正文字号可在系统设置中单独指定。

技术栈：MyGo（Go + 系统 WebView）桌面外壳，Vue 3 + TypeScript + Vite 前端，SQLite 持久化。

## 环境准备

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Go | 1.27.4（`go.mod` 要求 ≥ 1.27.3） | 后端与桌面构建 |
| Bun | 1.4.5 | 前端依赖安装与脚本执行 |
| MyGo CLI | 0.11.1 | 由 `devDependencies` 安装，无需全局安装 |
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

- 完整安装包（含 pandoc）：[v0.12.3 Release](https://gitcode.com/tabortao/SuiZhi/releases/tag/v0.12.3)
- lite 升级包（不含 pandoc，适合已安装用户）：[v0.12.3 Release](https://gitcode.com/tabortao/SuiZhi/releases/tag/v0.12.3)
- GitHub 备用下载：[v0.12.3 Release](https://github.com/tabortao/SuiZhi/releases/tag/v0.12.3)

应用内「设置 → 更新」可检查并安装新版本；GitCode 限流时自动切换 GitHub 备用源。
