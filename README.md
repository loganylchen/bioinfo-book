# 生物信息学手记

[在线阅读](https://loganylchen.github.io/bioinfo-book/) · [下载 EPUB](https://loganylchen.github.io/bioinfo-book/bioinfo-book.epub) · [图版与授权](https://loganylchen.github.io/bioinfo-book/rights.html)

这是独立的 Quarto Book 仓库。`chapters/` 包含入选章节的完整 Markdown（`.qmd`）和正文引用的图片，`_quarto.yml` 是书的目录。使用 Quarto 1.8.27 和 Python 3.10+（`pip install lxml==6.0.2`），运行 `quarto render` 即可在 `_book/` 生成带搜索、上一章／下一章和图版的网页及 EPUB。无需访问原始笔记库。

`publishing/reader.py` 在构建结束时统一排版。文献章从研究问题开始，原归档封面和核验记录移至章末；方法章保留原有的使用条件和顺序。网页使用可折叠的章节目录，EPUB 无需脚本即可阅读全文。旧版样章网址会转到正式章节。

## 更新与选稿

图稿通常放在原笔记旁的 `assets/<笔记名>/`。独立附件目录与已审读的 SVG、Python 示例在 `publishing/attachments.yml` 中逐文件登记；内容变化须重新核对摘要。示例以代码文本进入网页和 EPUB，不在构建时执行。

- 每天香港时间 **07:17**（调度可能延后），从源库 `main` 检查 `References/` 和 `Statistics/`。`Daily/`、`Projects/` 不收。也可在 Actions 手动运行 **Build and publish book**。没有出版变化就不产生提交。
- **文献默认收录，无需 `book_publish: true`。** `References/公众号解读/` 中的文章、`References/` 底下带文献类别、DOI、PMID、论文标题或 citekey 的笔记都能识别；普通 Markdown 也可在开头用 `doi:` 或 DOI 链接。跳过目录、收件箱、附件和模板。「私人研读」「仅供私人学习」及 `archive_scope` 中的私人归档说明不影响文献收录。要连书目也不公开，请设 `book_publish: false`；草稿（`draft: true` 或 `status: draft`）以及 `private: true`、`visibility: private` 仍跳过。
- **先收录，再归类。** 把文稿推送到 vault 的 `main` 分支即可。下次定时同步时，未指定有效分篇的新文献以题名和已有 DOI 进入[未分类](https://loganylchen.github.io/bioinfo-book/chapters/papers/unclassified.html)，自动发布到网页与 EPUB。这个入口始终可见，无需人值守或调用 AI。个人研读笔记不拷贝批注、项目链接或附件；审读过的专题解读在 `publishing/paper-sections.yml` 中登记 `text: true` 就能同步全文与图版，不必同时指定分篇。
- **独立解读。** 在 `publishing/readings/` 下保存与章节同名的 `.md` 文件，以二级标题开篇，只写解读正文。同步时，获准导出的专题全文优先。其余条目如有独立解读，就用它替代书目占位文字，不复制个人笔记或附件。Actions 摘要分别列出待补解读的页面和待归类的数量。
- 要整理目录时，再在同一文件按 DOI（没有则用 citekey 或源相对路径）填写 `part`；也可在源稿中给新条目指定 `book_part`。归类后条目会移出「未分类」，网址不变。同 DOI 优先保留首版、其次是专题解读。
- 首版固定网址在 `publishing/selection.yml`，篇序在 `publishing/sections.yml`。非文献的统计稿仍采用原有选稿或 `book_publish: true` 机制。删除源文后，独有条目随下次同步撤下。公共书仓未配置 PR 触发的私库访问流程。
- 选稿保留 DOI、图注、已记载的授权信息。许可尚未明确的图版标记为**授权待确认**，由书主跟进。`publication_authorized: false` 或注明不得公开转载的文献从源库只取书目信息，可在书仓另写解读，不转载受限正文与图版。常规撤稿不等于清除 Git 历史。
- 改原稿请在源库修改，否则下次同步会覆盖导出版。改主题、排版、目录、选稿规则请在本仓库修改。同步脚本需 Python 3.10+ 和 PyYAML，构建已提交的书稿不需要它们。
