# Writing & Publishing Guide (`samanhappy.com`)

站点本地的写作、配图、双语与发布约定。通用写作与评审方法见 `samanhappy/skills` 中的 `write-blog`、`review-blog` 与 `editorial-cover`。

## 1. 文风与内容基线

- **克制、重边界**：讲清技术解决什么问题，也明确它不解决什么问题，避免宣传腔与“踩一捧一”。
- **一手信源核查**：版本号、发布日期、规范/SEP/RFC 编号、协议方法名、HTTP Header 与生命周期阶段，发布前必须核对官方文档。
- **元数据精炼**：
  - `description` 控制在 40–50 个汉字（英文约 110–140 字符），避免列表页和社交卡片截断。
  - `category` 仅使用站点稳定的分类值（`AI Engineering`、`Building`、`Independent`）。
  - `date` / `updated`、`category` 和文件名 slug 在 `zh` / `en` 两版中必须完全一致。

## 2. 双语与草稿约定

- 公开文章必须中英文成对存在：
  - `content/writing/zh/<slug>.md`
  - `content/writing/en/<slug>.md`
- 翻译或改写未完成前，两版均保持 `draft: true`；双方定稿后再同步切为 `draft: false`。
- 英文版按母语技术博客重写，不逐字直译；外链中文原帖时在链接后标注 `(in Chinese)`。

## 3. 视觉与配图约定

- **视觉体系**：延续站点暖纸底（`#FAFAF8`）、炭墨字（`#202020`）、黛绿主色（`#3F6654`），正文示意图可用蓝/绿语义区分核心与扩展，并配温和琥珀色作状态或人工确认高亮。
- **文件命名与路径**（统一放在 `public/images/`，优先 WebP）：
  - 共享无文字封面：`public/images/<slug>-cover.webp`（优先 2.35:1 宽幅、左→右叙事构图，兼顾公众号 1:1 裁切安全区）。
  - 本地化正文示意图：`public/images/<slug>-01-<topic>.zh.webp` 与 `.en.webp`。
- **尺寸登记**：每新增或替换图片，同步在 `src/lib/image-dimensions.json` 中记录真实宽高。
- **图注规范**：概念图或假想流程需在图注中显式说明；如有颜色编码或架构归属易误解处，在图注中点明。

## 4. 发布前校验门禁

提交或合并 PR 前，至少运行以下检查：

```bash
npm run prebuild      # 校验 zh/en 成对 slug、元数据一致、本地图片存在
npm run typecheck     # TypeScript 类型检查
```

涉及页面组件或样式修改时，补跑：

```bash
npm run format:check
npm run build
```
