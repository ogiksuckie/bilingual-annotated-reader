# Bilingual Annotated Reader (`bilingual-annotated-reader`)

> **v1.0.2** · 将外文原版与中译本 EPUB（或双语对照文本）制作为“古籍笺注风”单文件交互式 HTML 精读网页的 Agent Skill。纯 Python 3 标准库实现，零第三方依赖。
>
> Turn bilingual EPUB chapters into a self-contained, classical-commentary HTML reader with zero external dependencies.

---

## 核心特性

- **零第三方依赖**：`scripts/inspect_epub.py` 与 `scripts/build_reader.py` 仅使用 Python 3 标准库。
- **双语双向高亮联动**：点击原文或译文中带编号下划线的批注词句，另一侧语言同步高亮，右侧笺注栏（窄屏下自动于段下展开）即时定位对应解析。
- **五类学术笺注**：
  - `original_note`（原书译注）
  - `culture`（科普·时代）
  - `allusion`（典故·神思）
  - `translation`（校勘·译笔）
  - `critique`（细读·文法）
- **阅读与排版体验**：素笺纸色（昼）与暖灯暗色（夜）双主题；双栏对照 / 逐段交错 / 仅原文 / 仅中文四种版式；小中大字号切换；卷首导读与人物/时代图谱卡片；卷末总跋；支持打印与导出 PDF。
- **严格校验机制**：自动检查 `en.json` 与 `zh.json` 段落数 1:1 对齐、`en_match`/`zh_match` 精确命中与非重叠、以及 `<em>`/`<sup>` 行内标签平衡，防止伪造原注文本与坏 HTML。

---

## 目录结构

```text
bilingual-annotated-reader/
├── SKILL.md                  # Skill 主入口与四步工作流规范
├── references/
│   └── spec-schema.md        # spec.json 结构说明
└── scripts/
    ├── inspect_epub.py       # EPUB 目录查看与章节正文/脚注无损抽取
    └── build_reader.py       # 校验对齐、注入批注并拼装单文件 HTML
```

---

## 快速使用（命令行脚本示例）

1. **查看 EPUB 目录**：
   ```bash
   python3 scripts/inspect_epub.py --epub original.epub --toc
   ```
2. **抽取章节原文与译文**（隔离存放在工作子目录中）：
   ```bash
   python3 scripts/inspect_epub.py --epub original.epub --entry OEBPS/Text/Section0004.xhtml --polish-en --out ./_reader_work/ch02/en.json
   python3 scripts/inspect_epub.py --epub translated.epub --entry OEBPS/Text/part0005.xhtml --start-id sec002 --end-id sec003 --strip-sup-notes --show-notes --out ./_reader_work/ch02/zh.json
   ```
3. **编写 `spec.json` 并生成单文件精读网页**：
   ```bash
   python3 scripts/build_reader.py --en ./_reader_work/ch02/en.json --zh ./_reader_work/ch02/zh.json --spec ./_reader_work/ch02/spec.json --out ./篇次_篇名_双语笺注精读.html
   ```

完整 Agent 协作流程与批注规范见 [SKILL.md](./SKILL.md) 与 [references/spec-schema.md](./references/spec-schema.md)。

---

## 安装为 Agent Skill

- **Codex / Antigravity / WorkBuddy**：将本目录复制或软链到你的 skills 目录（如 `~/.codex/skills/bilingual-annotated-reader` 或 `~/.gemini/config/skills/bilingual-annotated-reader`）。
- **ClawHub**：可在 ClawHub 搜索并安装 `bilingual-annotated-reader`。

---

## License

MIT
