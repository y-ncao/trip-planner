# Trip Planner · 旅行计划网站

纯静态网站，托管在 GitHub Pages。**根目录永远放「当前行程」**，旧行程搬进 `archive/<行程名>/` 归档。

- 当前行程（2026-12 越南，和爸妈三个人，12/15–12/21 待定）：https://y-ncao.github.io/trip-planner/
- 已归档（2026-12 京都 + 关西）：https://y-ncao.github.io/trip-planner/archive/kyoto-kansai-2026/
- 已归档（2026 巴黎 + 南法）：https://y-ncao.github.io/trip-planner/archive/paris-nice-2026/
- 已归档（2026 东京）：https://y-ncao.github.io/trip-planner/archive/tokyo-2026/

## 文件夹结构

```text
trip-planner/
├── index.html            当前行程页面（单文件，CSS / JS 内联）
├── assets/photos/        当前行程图片（Wikimedia Commons，作者与协议列在页面最后一节）
├── data/                 查询快照（酒店积分价等），不渲染到页面，供下次比对
├── archive/
│   ├── kyoto-kansai-2026/ 2026-12 京都 + 关西：index.html + assets/，自包含
│   ├── paris-nice-2026/  2026 巴黎 + 南法：index.html + assets/，自包含
│   └── tokyo-2026/       2026 东京：index.html + assets/ + scripts/，自包含
├── publish.sh            提交并推送，GitHub Pages 自动更新
├── .nojekyll             让 GitHub Pages 跳过 Jekyll，按原样托管
└── README.md
```

页面结构沿用东京版和巴黎版：左侧导航、旅程总览、机票、酒店、每日行程表（模块 / 地点 / 图片 / 备注）、必吃榜、景点清单、天气、交通票券、出发前准备、Archive。越南版在前面多加了一节**签证**，因为它是那趟的关键路径。

**归档一个行程时记得改相对链接**：根目录的页面用 `archive/<name>/` 指向归档，搬进 `archive/` 之后要改成 `../<name>/`，同时把各归档页顶部的「（当前）」那一行指向 `../../`。

- **每日地图**读取当天行程表里地点链接的 `data-lat` / `data-lng`。改了表格里的地点，地图编号和「Google Maps 路线」按钮会自动跟着变，不用单独维护地图数据。底图来自 OpenStreetMap / CARTO，Leaflet 从 cdnjs 加载。
- **图片**全部存在本地 `assets/`，不引用远程图片。

## 更新并发布

直接编辑 `index.html`（或往 `assets/` 加图片），然后运行：

```bash
./publish.sh "更新说明"
```

脚本只提交网站相关的文件（`index.html`、`assets/`、`archive/`、`data/`、`README.md`、`publish.sh`、`.nojekyll`）。推送后大约 1 分钟线上生效。

> **别用 `git add -A`。** 它会把 `.claude/` 一起提交进来，而里面的 `worktrees/` 是指向本机的 git worktree —— 提交后仓库里会出现一个指向外部 commit 的 submodule 引用，**GitHub Pages 的构建会直接失败**（Pages 界面只写一句 "Page build failed."，不说原因）。`.gitignore` 现在挡掉了 `.claude/`，但手动 `git add` 时还是按 `publish.sh` 那份清单来。

本地预览：

```bash
python3 -m http.server 8765
```

然后打开 http://localhost:8765/ 。

## 归档当前行程，开始下一个

```bash
mkdir -p archive/<行程名>
git mv index.html archive/<行程名>/index.html
git mv assets archive/<行程名>/assets
```

搬完记得把旧页面左侧导航里的相对链接改掉（`archive/xxx/` → `../xxx/`），并在新旧页面的「Trip Planner」区块里互相加上链接。

然后在根目录放新行程的 `index.html` 和 `assets/`，并在新旧两个页面左侧导航的「Trip Planner」区块里互相加上链接。页面里的图片都用相对路径，整个文件夹一起搬过去就不会断图。

## 注意

- GitHub Pages 免费版的页面是**公开**的，拿到 URL 的人都能打开。确认号、护照号这类敏感信息尽量不要写进页面。
- 这个仓库原名 `tokyo-trip`，2026-09 改名为 `trip-planner`。旧地址 `https://y-ncao.github.io/tokyo-trip/` 已经失效，东京行程改在上面的 archive 地址访问。
