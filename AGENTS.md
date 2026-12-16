# AGENTS.md — github-profile 维护规范

本仓库是 **JawneX GitHub Profile 特殊仓库**（`Jawnex/Jawnex`），README 直接渲染在 <https://github.com/Jawnex> 个人主页。任何 AI 协作修改前，先读本文件。

## 目录结构

```
github-profile/
├── README.md          # 英文版（GitHub 主页渲染入口，第一人称叙事）
├── README.zh-CN.md    # 中文版（独立自然表达，非逐句翻译）
├── AGENTS.md          # 本文件：维护规范
├── .gitignore
└── assets/
    ├── banner-light.svg   # 品牌横幅（浅色主题）
    └── banner-dark.svg    # 品牌横幅（深色主题，经 <picture> 自动切换）
```

## 唯一维护源

本目录（`个人项目/github-profile/`）是唯一维护源。GitHub 上的 `Jawnex/Jawnex` 是发布目标，不直接在 GitHub 网页端编辑（避免双源漂移）。

## 修改红线（任何情况下不得违反，仅约束公开内容）

1. **不泄露凭证**：任何 API Key、Secret、token、内网地址、企业内部资料一律不得出现。
2. **不公开私人联系方式**：邮箱/微信/电话等未经本人明确确认不得加入 Contact 区。
3. **不虚构**：不编造访问量、用户量、商业成果、性能提升；不把"AI 说过完成"写成完成；不把历史测试数字相加为个人质量指标。
4. **不虚构岗位**：职业定位表述的是能力与方向；描述经历时只用真实发生过的角色（产品经理、运维工程师、开发工程师），AI Application Engineer 是定位而非历史头衔。
5. **事实以仓库实测为准**：修改涉及五个工程的事实（测试数、Release、Demo 等）时，必须先对当前仓库重新核实，不得沿用旧数字。
6. **链接先验证后发布**：新增任何外部链接，发布前必须实测可达（HTTP 200）。

## 公开表达风格（README 双版本共同遵守）

- **第一人称自然表达**：像人写给同行看的个人主页，不写成简历、审计报告或验收报告。
- **章节结构**：Hero / About Me / What I'm Working On / Selected Projects / Technologies I Work With / How I Build / Beyond the Code / Contact。不加报告式章节编号。
- **技术栈写法**：只按真实使用程度与场景描述（当前在用 / 此前项目用过 / 正在探索），不使用内部证据等级标记（如 E/W/L）。
- **不出现内部治理语言**：发布门禁、验收流程、"本人确认后添加"、"以某版本为准"等面向内部流程的表述不出现在公开 README 中——它们属于本文件与内部报告。
- **中英文各自自然**：中文版不是英文版的逐句翻译，两版内容对齐但各自符合母语表达习惯。
- **横幅与正文分工**：横幅承载品牌识别（名称+定位+主张），正文 Hero 不再重复横幅上的同一句主张。

## 风格禁令（保持简洁专业）

禁止：大量无意义技能徽章、贪吃蛇贡献图、动态打字效果、第三方统计服务、装饰性 GIF、虚构 GitHub 贡献数据、依赖 JavaScript 的交互、GitHub 不支持的复杂布局。

允许：GitHub 原生 Markdown、受支持的少量 HTML（`<picture>`、`<details>`）、静态 SVG 本地资产、适度 emoji 作视觉锚点。

## 更新流程（低成本维护约定）

1. **小更新**（改一句话、换链接）：直接改 `README.md`，同步 `README.zh-CN.md`，提交推送。
2. **事实更新**（测试数/Release/项目状态变化）：先实测仓库 → 改英文版 → 同步中文版 → 在 commit message 注明"re-verified"。
3. **新增项目卡片**：按现有五卡片统一结构（项目名+定位行 → 自然叙事描述 → 技术标签行 → 链接行：Repository / Demo / 产品设计仓，按项目实际提供），插入 Selected Projects 相应位置，并同步中文版。
4. **每次修改后自查**：
   - [ ] 中英文表达自然、内容对齐
   - [ ] 所有链接实测有效
   - [ ] 无凭证、无私人信息、无未经授权的企业资料
   - [ ] 无夸大表述、无内部治理语言外泄
   - [ ] GitHub 原生渲染兼容（不用不被支持的 HTML/JS）
   - [ ] Light/Dark 模式下横幅文字清晰

## Git 约定

- 默认分支：`main`
- 提交署名：沿用本人确认的仓库级 Git 身份配置（不用全局配置）
- 提交信息：英文祈使句，例：`Rewrite profile in first-person narrative voice`
- 本仓库不创建 GitHub Release（Profile 特殊仓库无此需要）

## 关联资产

- 开源工程资产工作台（事实母本）：`00_JawneX开源工程资产工作台/`
- 五个公开工程唯一维护源：`个人项目/homeflow-ai/`、`个人项目/AI树洞/08-代码工程/`、`WorkCodeSpace/AI素材资产自动生成工作流/`、`个人项目/ai-automation/`、`个人项目/ai-coding-playbook/`
- Portfolio 站点：<https://jawnex-portfolio.jawnex.workers.dev>
