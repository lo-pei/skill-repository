<div align="center">
  <img src="assets/banner.svg" alt="我的 Skill 仓库 · 法律人的 AI 工具箱" width="100%" />
  <br/><br/>

  <a href="#技能清单"><img src="https://img.shields.io/badge/SKILLS-12%20%E4%B8%AA%E6%8A%80%E8%83%BD-1F3B57?style=for-the-badge" alt="skills" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-2E7D32?style=for-the-badge" alt="license" /></a>
  <a href="%E5%91%BD%E5%90%8D%E8%A7%84%E5%88%99%E4%B8%8E%E7%89%88%E6%9C%AC%E7%AE%A1%E7%90%86.md"><img src="https://img.shields.io/badge/SEMVER-X.Y.Z-9A7B2F?style=for-the-badge" alt="semver" /></a>
  <a href="#%E4%B8%89%E6%AD%A5%E4%B8%8A%E6%89%8B"><img src="https://img.shields.io/badge/STANDALONE-%E5%8D%B3%E8%A3%85%E5%8D%B3%E7%94%A8-2F6F73?style=for-the-badge" alt="standalone" /></a>

  <br/>

  [能力地图](#能力地图) · [按场景选技能](#按场景选技能) · [技能清单](#技能清单) · [三步上手](#三步上手) · [规范与许可](#规范与许可)
</div>

> **十二件趁手工具，一个仓库取用。** 面向法律实务、法律英语、文档安全、学术写作与资讯生产 —— 每个技能都独立完整，装上就能干活，不用拼装，也无需搭配其他技能。

<table>
<tr>
<td width="33%" align="center" valign="top">
<h3>懂业务</h3>
<p>行业规范、格式标准与常见坑，全部写进技能规则；不用反复交代要求。</p>
</td>
<td width="33%" align="center" valign="top">
<h3>守边界</h3>
<p>不改写原文、不编造信息、不越权操作；关键决定始终留给你。</p>
</td>
<td width="33%" align="center" valign="top">
<h3>好上手</h3>
<p>对话里说出需求即可触发；DOCX、PDF、PNG、SVG 等常用格式直接交付。</p>
</td>
</tr>
</table>

## 能力地图

```mermaid
flowchart TB
    R["我的 Skill 仓库<br/>12 个独立技能"]

    R --> G1["文书格式 · 4"]
    R --> G2["法律英语 · 3"]
    R --> G3["文档安全 · 3"]
    R --> G4["学术写作 · 1"]
    R --> G5["内容生产 · 1"]

    G1 --> A1["判决书排版"]
    G1 --> A2["判决书排版（密集）"]
    G1 --> A3["公文格式排版"]
    G1 --> A4["红头公文排版"]

    G2 --> B1["英文判例跨源取证"]
    G2 --> B2["判例英汉对照与法律翻译"]
    G2 --> B3["句子结构拆分图"]

    G3 --> C1["提示词注入安全审核"]
    G3 --> C2["提示词注入"]
    G3 --> C3["法律文书脱敏"]

    G4 --> D1["法学论文引注格式自查"]
    G5 --> E1["法律日报"]
```

## 按场景选技能

```mermaid
flowchart LR
    S["你手上的任务"] --> Q1["判决书 / 公文<br/>要排版成稿？"]
    S --> Q2["判例要取证、翻译<br/>长难句要讲清？"]
    S --> Q3["文档要交给 AI<br/>先做安全审查？"]
    S --> Q4["法学论文要投稿？"]
    S --> Q5["每天要出法律 AI 资讯？"]

    Q1 --> A1["判决书排版<br/>判决书排版（密集）<br/>公文格式排版 · 红头公文排版"]
    Q2 --> A2["英文判例跨源取证<br/>判例英汉对照与法律翻译<br/>句子结构拆分图"]
    Q3 --> A3["提示词注入安全审核<br/>提示词注入 · 法律文书脱敏"]
    Q4 --> A4["法学论文引注格式自查"]
    Q5 --> A5["法律日报"]
```

## 技能清单

**每个技能独立成包、互不依赖**，点开名称即可下载对应压缩包；版本号与包内 `SKILL.md`、`VERSION` 一致。

### 文书格式 · 从初稿到成稿 <sub>4 个技能</sub>

<table>
<tr>
<th align="left" nowrap>技能 · 点击下载</th>
<th align="center" nowrap>版本</th>
<th align="left" nowrap>它能为你做什么</th>
</tr>
<tr>
<td nowrap><a href="skills/[文书格式]判决书排版-v1.3.0.zip"><b>判决书排版</b></a></td>
<td align="center" nowrap><code>v1.3.0</code></td>
<td>一段文字、一份文档，交给它，就能得到一份格式规范、可直接提交的判决书或裁定书。法院名称、案号、审判人员自动认领，标题、正文、落款、页码一次到位；DOCX 或 PDF 任选，原稿只读不改。</td>
</tr>
<tr>
<td nowrap><a href="skills/[文书格式]判决书排版（密集）-v1.2.0.zip"><b>判决书排版（密集）</b></a></td>
<td align="center" nowrap><code>v1.2.0</code></td>
<td>卷宗太厚、打印太费？密集版式把字号、行距、页边距收得更紧凑，长文书也能轻装上阵，批量打印与归档更省心。</td>
</tr>
<tr>
<td nowrap><a href="skills/[文书格式]公文格式排版-v1.1.0.zip"><b>公文格式排版</b></a></td>
<td align="center" nowrap><code>v1.1.0</code></td>
<td>通知、请示、报告、函，一键穿上标准公文“正装”：字体字号、行距网格、标题层级、落款格式处处合规，交出去体面又放心。</td>
</tr>
<tr>
<td nowrap><a href="skills/[文书格式]红头公文排版-v1.1.0.zip"><b>红头公文排版</b></a></td>
<td align="center" nowrap><code>v1.1.0</code></td>
<td>红头文件也能一键成稿：版头、红线、发文字号、主体、版记一应俱全，严格对标 GB/T 9704—2012，再不用为版式反复返工。</td>
</tr>
</table>

### 法律英语 · 读懂判例，译准条文 <sub>3 个技能</sub>

<table>
<tr>
<th align="left" nowrap>技能 · 点击下载</th>
<th align="center" nowrap>版本</th>
<th align="left" nowrap>它能为你做什么</th>
</tr>
<tr>
<td nowrap><a href="skills/[法律英语]英文判例跨源取证-v1.4.0.zip"><b>英文判例跨源取证</b></a></td>
<td align="center" nowrap><code>v1.4.0</code></td>
<td>拿到一个引注，就帮你找到最权威、最完整的那一版判例原文，还告诉你不同来源差在哪。定位、下载、交叉核验一站完成，引用更有底气。</td>
</tr>
<tr>
<td nowrap><a href="skills/[法律英语]判例英汉对照与法律翻译-v1.1.0.zip"><b>判例英汉对照与法律翻译</b></a></td>
<td align="center" nowrap><code>v1.1.0</code></td>
<td>法律翻译的较真搭档：先锁术语、再理逻辑、逐句自检，译得准也译得稳；还能把判例做成一段一译、脚注齐全、注释清晰的双语精读笔记，教学研读两相宜。</td>
</tr>
<tr>
<td nowrap><a href="skills/[法律英语]句子结构拆分图-v1.3.0.zip"><b>句子结构拆分图</b></a></td>
<td align="center" nowrap><code>v1.3.0</code></td>
<td>再长的英文判决句，也能拆成一张清清楚楚的语法结构图：主谓宾定状补一目了然，从句层级逐层展开。黑白线稿，PNG、PDF、SVG 任选，讲义课件都拿得出手。</td>
</tr>
</table>

### 文档安全 · 先看得清，再放心用 <sub>3 个技能</sub>

<table>
<tr>
<th align="left" nowrap>技能 · 点击下载</th>
<th align="center" nowrap>版本</th>
<th align="left" nowrap>它能为你做什么</th>
</tr>
<tr>
<td nowrap><a href="skills/提示词注入安全审核-v0.1.0.zip"><b>提示词注入安全审核</b></a></td>
<td align="center" nowrap><code>v0.1.0</code></td>
<td>把 PDF、Word 交给 AI 之前，先替你做一次全面体检：正文、批注、修订、隐藏内容、文档属性逐项排查。全程静态检测，不触发任何宏与链接，读得明白，交得放心。</td>
</tr>
<tr>
<td nowrap><a href="skills/提示词注入-v0.1.0.zip"><b>提示词注入</b></a></td>
<td align="center" nowrap><code>v0.1.0</code></td>
<td>专捉文档里的隐形指令：白字、极小字、元数据、批注、深色模式下才显形的小动作，一处都跑不掉。按位置分层报告、证据安全留痕，批改作业、筛选简历时再不怕文档“使坏”。</td>
</tr>
<tr>
<td nowrap><a href="skills/法律文书脱敏-v1.0.0.zip"><b>法律文书脱敏</b></a></td>
<td align="center" nowrap><code>v1.0.0</code></td>
<td>把真实案卷交出去做检索、外发或教学之前，先把姓名、身份证号、案号、地址统统换成代号，还附一份要素清单供人工复核；需要时凭字典一键还原，脱敏不伤原文。</td>
</tr>
</table>

### 学术写作 · 引注严谨，投稿安心 <sub>1 个技能</sub>

<table>
<tr>
<th align="left" nowrap>技能 · 点击下载</th>
<th align="center" nowrap>版本</th>
<th align="left" nowrap>它能为你做什么</th>
</tr>
<tr>
<td nowrap><a href="skills/[学术写作]法学论文引注格式自查-v1.4.0.zip"><b>法学论文引注格式自查</b></a></td>
<td align="center" nowrap><code>v1.4.0</code></td>
<td>按《法学引注手册》逐条体检脚注、参考文献与正文引注，顺带查黑刊、揪错字、校标点，还能借助权威数据库核对法条、案例、论文与著作是否真实存在；内置 150 条规则全量索引与覆盖台账，逐条有交代、依据可回查；交付 Markdown + PDF 双版本的精简报告说清全部问题，投稿前心里有数。</td>
</tr>
</table>

### 内容生产 · 每日资讯，准时送达 <sub>1 个技能</sub>

<table>
<tr>
<th align="left" nowrap>技能 · 点击下载</th>
<th align="center" nowrap>版本</th>
<th align="left" nowrap>它能为你做什么</th>
</tr>
<tr>
<td nowrap><a href="skills/法律日报-v2.0.0.zip"><b>法律日报</b></a></td>
<td align="center" nowrap><code>v2.0.0</code></td>
<td>每天为公众号「法律日报 · AI LAW DAILY」备好一整套素材：精选法律 AI 与数据合规资讯、核实一手来源、精炼摘要、生成双规格封面，再配一个可勾选调序、一键复制的选稿台，编辑只需挑稿发布。</td>
</tr>
</table>

## 三步上手

<table>
<tr>
<td align="center" nowrap><b>01</b></td>
<td nowrap><b>下载</b></td>
<td>从<a href="#技能清单">技能清单</a>点开所需技能，下载对应 <code>.zip</code>（每个技能独立完整，无需同时安装）。</td>
</tr>
<tr>
<td align="center" nowrap><b>02</b></td>
<td nowrap><b>放入</b></td>
<td>解压后，把得到的技能文件夹整个放入客户端 skills 目录；WorkBuddy 用户级目录为 <code>~/.workbuddy/skills/</code>。</td>
</tr>
<tr>
<td align="center" nowrap><b>03</b></td>
<td nowrap><b>开用</b></td>
<td>回到对话，直接说出你的需求即可触发；规则、脚本、模板都已内置在技能包中。</td>
</tr>
</table>

## 规范与许可

- **作者**：[lopei](https://github.com/lo-pei) ｜ GitHub：https://github.com/lo-pei
- **许可**：[MIT License](LICENSE) © 2026 lopei
- **版本**：每个技能独立采用语义化版本号，包内置 `VERSION`、`VERSION_HISTORY.md` 与版本自检脚本

<details>
<summary><b>仓库结构与命名规范</b></summary>
<br/>

```text
skill-repository/
├── README.md                    # 技能介绍与下载清单
├── LICENSE                      # MIT License
├── 命名规则与版本管理.md        # 技能打包、署名与版本规范
├── assets/
│   └── banner.svg               # 顶部横幅
└── skills/                      # 12 个技能压缩包，解压即用
    ├── [文书格式]判决书排版-v1.3.0.zip
    ├── [文书格式]判决书排版（密集）-v1.2.0.zip
    ├── [文书格式]公文格式排版-v1.1.0.zip
    ├── [文书格式]红头公文排版-v1.1.0.zip
    ├── [法律英语]英文判例跨源取证-v1.4.0.zip
    ├── [法律英语]判例英汉对照与法律翻译-v1.1.0.zip
    ├── [法律英语]句子结构拆分图-v1.3.0.zip
    ├── 提示词注入安全审核-v0.1.0.zip
    ├── 提示词注入-v0.1.0.zip
    ├── 法律文书脱敏-v1.0.0.zip
    ├── [学术写作]法学论文引注格式自查-v1.4.0.zip
    └── 法律日报-v2.0.0.zip
```

- 压缩包命名：`<中文书名>-v<主版本>.<次版本>.<修订号>.zip`；包内根目录与 `SKILL.md` 的 `name` 统一用英文 `skill-id`。
- 署名固定为 `author: lopei`、`github: https://github.com/lo-pei`。
- 每次实质改动须运行 `scripts/version_check.py --bump ...` 升版，并写入 `VERSION_HISTORY.md`。

完整规则见 [`命名规则与版本管理.md`](命名规则与版本管理.md)。

</details>

<br/>

<div align="center">

**我的 Skill 仓库 · 把专业写进技能里**

<sub>12 standalone skills · built for legal work</sub>

</div>
