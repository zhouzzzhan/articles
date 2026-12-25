# 硅光计算 · Nature / Science 及子刊 正文图集（公开网站）

把 Nature、Science、Optica 及其子刊上与硅光计算 / 片上集成光计算相关的**开放获取**论文的正文图（Fig. 1…N）连同图注纵向拼成一张长图，方便快速翻阅。

- `index.html`：画廊（筛选、搜索、排序；搜索覆盖标题、摘要、全部作者、编号、DOI、期刊、公司/课题组；每张卡片同时标出**一作**与**通讯/末位作者**，弹窗标题也用“一作 / 通讯·末位”显示；点卡片看摘要并打开整篇拼图，仅题录/缺图卡片点开看摘要；`#编号` 可直接分享到某篇，如 `index.html#N0069`）
- `abstracts/`：**每篇摘要的单独文本文件** `abstracts/<编号>.txt`（共 239 篇，纯英文摘要），`abstracts/index.csv` 为索引（标题/作者/期刊/DOI/机构/许可/字数），`abstracts/README.md` 为说明；弹窗中的“摘要文本文件（TXT）”即链接到这里
- `img/`：网页版长图（宽 1100 px）与缩略图
- 论文全文 PDF 不在本仓库内，"PDF"按钮链接到对象存储上已上传的开放获取 PDF
- `LICENSE-NOTICE.txt`：每篇论文的许可清单

收录情况（更新于 2026-12-25）：共 239 篇——有图 190 篇 / 1084 张正文图；未获取到图 10 篇；付费论文仅列题录 39 篇（画廊中以“仅题录”卡片显示，不提供正文图与 PDF）。

## 版权
图片为原论文正文图与图注的原样汇编（仅整体缩放），版权归作者所有；各篇许可为 CC BY / CC BY-NC / CC BY-NC-ND 或 Optica OA License 等（均要求非商业使用并注明出处），转载请遵循对应许可并注明论文 DOI。
付费论文不提供图片与 PDF，只列题录卡片并链接到出版社页面。

## 发布(静态托管, 二选一)
**A. GitHub Pages**
1. 在 GitHub 新建一个空仓库（公开）。
2. 在本目录执行：`git init && git add -A && git commit -m "publish"`，再添加远程仓库并 `git push`。
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存后几分钟内可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

**B. Gitee 仓库 + 腾讯云 EdgeOne Pages**（Gitee 自身的 Pages 服务自 2024 年起暂停，不能单独当网站托管）
1. 在 Gitee 新建一个空仓库（公开），把本目录推送到该仓库。
2. 在 EdgeOne Pages（`https://edgeone.ai/` 或腾讯云控制台）新建项目，选择从 Git 仓库导入并授权 Gitee；分支 `main`，输出目录留空。
3. 部署完成后得到默认域名（形如 `https://xxxx.edgeone.app`），无需备案；之后每次推送自动更新。

网站由脚本自动生成（`G:/phd/airticle/sreach/.tools/scripts/build_site.py`），请勿手改 `index.html`。
