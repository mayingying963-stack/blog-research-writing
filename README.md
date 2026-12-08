# 博客调研与英文写作

`blog-research-writing` 是一个 Codex 技能，适用于希望从官网和同行内容中找选题、再撰写英文博客的团队。它先调研目标站的产品定位、读者、网站风格及已有博客，再分析同类网站的内容，用产品资料和可核实的需求信号提出新题目。

## 安装

使用 Git 将仓库克隆到 Codex 的用户技能目录。以下命令适用于 PowerShell，已设置 `CODEX_HOME` 时会使用该目录。

```powershell
$codexSkillRoot = if ($env:CODEX_HOME) {
    Join-Path $env:CODEX_HOME 'skills'
} else {
    Join-Path $env:USERPROFILE '.codex/skills'
}
$skillPath = Join-Path $codexSkillRoot 'blog-research-writing'
git clone https://github.com/mayingying963-stack/blog-research-writing.git $skillPath
```

在 Codex 中用 `$blog-research-writing` 调用。已有 Git 克隆时，可以运行 `git -C $skillPath pull --ff-only` 获取更新。

## 用法

**从网址开始找选题**

> 用 $blog-research-writing 调研 https://www.hiitio.com/ 和同类网站。面向北美储能工程师和采购人员，先给我 10 个英文博客选题审批。

技能会先给出 10 个编号候选，优先考虑目标客户经常搜索、比较或询问的主题。每个候选附读者与搜索意图、官网产品或案例、同行需求证据，以及最接近的站内旧文和差异。收到你明确批准的编号或标题后，才为获批题目写正文。

**围绕已定题目写作**

> 用 $blog-research-writing 为 https://www.hiitio.com/ 写一篇常规英文博客，主题是储能系统如何核对直流接触器的双向分断能力。

直接指定题目并要求写作时，技能围绕该题完成调研后写稿。提供主推产品页、目标市场或可引用的规格书和案例，有助于核对产品细节和应用场景。

## 文章格式

| 格式 | 正文要求 |
| --- | --- |
| 常规英文博客 | 约 2,000 英文词，段落与列点相结合，配 2 张表、`Q:` / `A:` FAQ 和约 150 词的结尾产品 CTA。 |
| Top 10 公司榜单 | 目标约 2,000 英文词，按相关市场影响力排序。逐家给出成立时间、地点、核心产品、官网及品类链接，另附不少于 150 词的公司简介及独立产品段落。配 2–3 张表和约 150 词的结尾产品 CTA。 |

英文标题默认以 50–60 字符为目标，用一句话表达，避开冒号。两种格式都附英文 Excerpt、Meta Description 和事实核对记录。正文自然嵌入 5 条权威外链，以及经过核实的官网产品、案例或相关文章内链。交稿前逐条打开核对落地内容。引言直接进入主题，第三方品牌只在相关技术点简短引用，产品推介放在正文中后段或结尾。交稿前通读润色，删掉套话和重复表达，再对照来源复核技术事实。具体规格、选型及应用结论以工程师结合实际工况确认的结果为准。

## 技能文件

- [SKILL.md](SKILL.md) 记录调用方式、工作顺序和交付规则。
- [调研与选题](references/research.md) 说明官网与同行调研、需求证据、站内查重和选题审批。
- [写作与核对](references/article-formats.md) 记录两种英文稿件的要求、链接验证和事实核对。
- [英文博客成稿润色](references/editorial-review.md) 说明如何精简套话、改善阅读节奏并保留技术细节。
