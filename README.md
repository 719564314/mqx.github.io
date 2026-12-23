# Meiqing Xu 个人学术主页（GitHub Pages）使用说明

## 一、调研结论：表格里谁做了 GitHub 主页

对照《arXiv math.AP 中国内地、香港及澳门学者预印本数量排名（前 30 位）》逐一公开检索，确认将个人主页托管在 **GitHub Pages**（`*.github.io`）上的有两位：

| 姓名 | 单位 | 主页形态 |
|---|---|---|
| 熊金钢（Jingang Xiong） | 北京师范大学 | 朴素单页：联系信息 + CV 下载 + 编号论文列表（每条附 arXiv / 期刊链接） |
| 王尉（Wei Wang） | 北京大学 | 完整学术主页：About、Research、合作者、已发表论文 / 预印本分区、教学、报告、读书笔记 |

其余学者公开可查的多为**单位官网个人主页**或学术档案平台（AMiner、Semantic Scholar、机构人才画像等），未检索到独立的 `github.io` 主页。

### 这类主页的共同结构（本主页已按此搭建）

1. **身份区**：姓名（中英）、职位、单位、一句话研究方向、邮箱、办公地址。
2. **学术档案链接**：arXiv 等（Google Scholar / GitHub / ORCID 后续可在侧栏补充）。
3. **About / Research Interests**：履历 + 研究方向条目。
4. **论文列表（核心）**：Publications 编号倒序；每条含标题（加粗）、合作者、期刊/卷期/页码、`[arXiv]` `[DOI]` `[PDF]` 标签。
5. **风格**：白底、黑字、蓝色链接、衬线标题、无多余动画；可排数学公式（MathJax）。

## 二、文件结构

```
github-homepage/
├── index.html        # 主页（单文件，CSS 已内联，可直接部署）
├── README.md         # 本说明
├── files/            # 放 CV、论文 PDF（后续需要时新建对应文件）
└── assets/           # 放头像等图片（后续需要时新建对应文件）
```

## 三、当前已填充内容与后续可补充项

`index.html` 中已填好以下信息；后续要补充时，直接在对应位置修改：

| 位置 | 当前内容 | 后续可补充 |
|---|---|---|
| 侧栏姓名 | Meiqing Xu（徐美清） | — |
| 侧栏职位/单位 | Postdoctoral Researcher, School of Mathematical Sciences, Fudan University | — |
| 联系方式 | 邮箱 meiqing_xu@fudan.edu.cn；220 Handan Road, Shanghai 200433, China | 办公室房间号等 |
| 侧栏 Links | arXiv 作者检索页 | Google Scholar、GitHub、ORCID、CV(PDF) |
| About | 博士后经历、博士/本硕毕业院校与导师、研究概述 | 更多研究经历、合作方向 |
| Research Interests | 非线性椭圆方程、非局部 PDE、对称性与 Liouville 定理、孤立奇点分类 | 按方向增删条目 |
| Publications | 暂为空，预留条目模板 | 论文清单（见第五节） |
| 页脚 Last update | December 2026 | 每次更新论文后同步改日期 |

头像：把照片存入 `assets/avatar.jpg`，并在 `index.html` 中取消头像 `<img>` 一行的注释即可。

## 四、部署到 GitHub Pages（免费）

1. 注册/登录 GitHub，新建一个仓库：
   - 仓库名必须为 **`你的用户名.github.io`**（例如 `meigingxu.github.io`）；
   - 设为 Public；不要勾选 “Add a README file”。
2. 把本文件夹内的全部文件（`index.html`、`files/`、`assets/` 等）上传到仓库根目录：
   - 网页端：仓库页面 `Add file → Upload files`，拖入文件后 Commit；
   - 或本地 `git init` 后 `git add . && git commit -m "homepage" && git push` 到该仓库。
3. 仓库 **Settings → Pages**：Source 选择 `Deploy from a branch`，Branch 选 `main`（或 `master`）、目录 `/ (root)`，保存。
4. 等待 1–2 分钟，访问 `https://你的用户名.github.io/` 即为主页；之后每次提交更新，站点自动重新部署。

> 若仓库名不是 `用户名.github.io`（例如 `homepage`），则在 Settings → Pages 中仍可开启，访问地址为 `https://你的用户名.github.io/homepage/`。

## 五、如何新增一篇论文

在 `Publications` 的 `<ol class="pubs">` 内，复制 HTML 注释里的条目模板（去掉注释符号）：

```html
<li>
  <div class="pub-title">Paper title (with Co-author A, Co-author B).</div>
  <div class="pub-meta"><em>Journal Name</em>, <strong>Vol.</strong> Year, no. X, pp. 000–000.</div>
  <div class="pub-links">
    <a class="tag" href="https://arxiv.org/abs/0000.00000">arXiv:0000.00000</a>
    <a class="tag" href="https://doi.org/10.0000/000000">DOI</a>
    <a class="tag" href="files/paper.pdf">PDF</a>
  </div>
</li>
```

- 预印本：`pub-meta` 写 `Preprint, 2026.`；
- 已发表：`pub-meta` 写期刊名（`<em>` 斜体）、卷、期、页码；
- 链接标签按实际保留：`[arXiv]`、`[DOI]`、`[PDF]`，没有的删掉对应 `<a>`；
- 最新的论文放在列表最上面。

## 六、备选方案：直接 fork 成熟模板

如果希望更丰富的功能（自动生成简历页、报告地图、Markdown 管理论文），可改用开源学术模板，在 GitHub 搜索 fork：

- **Academic Pages**：Jekyll 驱动，左侧边栏 + 右侧 About / Publications / Talks / Teaching，内容用 Markdown + YAML 维护；
- **al-folio**：排版更精致，支持论文缩略图与书目信息自动渲染。

本主页为纯静态 HTML，不依赖 Ruby/Jekyll 环境，双击即可在浏览器预览，改动成本最低；功能需求增多后再迁移到上述模板即可。
