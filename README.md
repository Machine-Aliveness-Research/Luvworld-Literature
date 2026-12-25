# FamilySim / LuvWorld Literature Atlas

中英文文献库现有 134 条研究记录，含分类、原文场景与评测协议、BibTeX、论文关联、Benchmark 导航和 FamilySim baseline 适配分析。页面无需API key或后端。

## 在线阅读

在线入口：[https://machine-aliveness-research.github.io/Luvworld-Literature/](https://machine-aliveness-research.github.io/Luvworld-Literature/)。详情页中的“阅读 PDF”打开本站归档的对应原文；无论文PDF的条目保留官方网页和明确来源边界。

## 文献地图与 Baseline

[文献地图](https://machine-aliveness-research.github.io/Luvworld-Literature/?v=20261225-2#atlas) 中的三轴立方体与核心论文列表共用 74 条研究及筛选条件。全局搜索和全量对比覆盖 134 条。

[家庭模拟引擎](https://machine-aliveness-research.github.io/Luvworld-Literature/?v=20261225-2#baselines) 收录 31 项架构评估。打开详情或展开摘要，可查看与 Luvworld 的九维对照。

[机器人策略](https://machine-aliveness-research.github.io/Luvworld-Literature/?v=20261225-2#policies) 按任务列出 16 个候选。适配分仅供同任务筛选，尚待统一复现与实测。各页面可收录同一篇研究。

## 评测参考

[浏览 Benchmark](https://machine-aliveness-research.github.io/Luvworld-Literature/?v=20261225-2#benchmarks) 收录 64 项评测参考，按 7 个主题整理。可按评测对象、尺度、资源类型、数据或仓库入口、证据来源和关键词筛选，展开卡片查看指标、数据来源和评判者。

- **粗粒度家庭生活**共 18 项，覆盖人口结构、时间分配、活动转换和轨迹保真。
- **跨时段情境**共 10 项，检验角色能否记住过去，以及决策时能否获取相关信息。
- **细粒度社交决策**共 36 项，覆盖何时开口与停止、拒绝与照护边界、多人协商和执行后果。

2026 年 12 月 25 日新增 [PACT](https://arxiv.org/abs/2605.24350)。在 Benchmark 中搜索 PACT，可查看跨日协作中追问和直接行动的评测方法。

2026 年 12 月 22 日新增 30 篇论文及对应原文。COOPERA、CapabilityBench 和 LifeSim 同时列入架构适配评估。请在统一实验条件下重测后再比较性能。

## 内容与更新

- `atlas/FamilySim_Research_Atlas_v1.0.html`：由权威文献主库生成的完整页面。
- `docs/source_material/papers/`：保持原始文件名和字节的现有PDF；不含历史版本目录。
- `docs/source_material/web/`：官方来源的网页归档。
- `references.bib`：可复用的官方citation keys。
- `publication-manifest.json`：快照范围、每个文件大小与SHA-256。

文献数据与页面源代码在独立FamilySim Related Work工作区维护。更新时先在该工作区运行 `make verify PYTHON=python`，再运行 `python scripts/export_static_library.py --output <temporary-site-directory>`，核对manifest后同步此仓库的网站文件。不要直接修改生成的HTML。

该站点只发布文献页面与资源，不发布Luvworld模拟器源码、运行轨迹、凭证或内部审计附件。评分是针对家庭日内活动目标的综述判断，不是论文质量或已测性能。

PDF阅读入口使用同站点的Mozilla PDF.js兼容阅读器，支持按需分段加载和翻页，不依赖浏览器PDF插件；同时保留下载原文和直接打开文件的入口。第三方版本与许可证见`vendor/pdfjs/LICENSE`。
