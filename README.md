# i-figma-spec

**版本：** v1.0.0  
**状态：** 公开首版  
**定位：** 一个支持 Codex 的 Figma 工作流 Skill。

**一句话：** 安装到 Codex 后，可以用 `$i-figma-spec` 让 AI 从参考页、`DESIGN.md` 或组件库出发，提取规则、搭建页面、检查对齐，并在页面确认后沉淀规则。

![i-figma-spec workflow](docs/images/workflow.svg)

## 这个 Codex Skill 是做什么的？

`i-figma-spec` 是一个给 Codex 使用的本地 skill。它不是 Figma 万能助手，也不是让 AI 重新发挥审美。

安装后，你可以在 Codex 里直接说：

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。
```

Codex 会读取这个 skill 的规则，再按当前上下文选择 `extract / build / check / learn`。

如果当前 Codex 环境没有连接 Figma，或用户没有提供 Figma 节点、截图、`DESIGN.md`、参考页等材料，它仍然可以帮助你整理规则和提示词，但不能直接读取或修改 Figma 文件。

它解决的是一个很常见的问题：

> 第一页已经满意了，第二页、第三页、组件文档页或规范页怎么继续做，才能保持同一套产品风格和 Figma 结构？

它会要求 AI 先找到参考系统，再区分：

- **reference system**：真正的规范来源，比如 `DESIGN.md`、Figma 规范页、已满意页面、组件库
- **source content**：源页提供的内容、表格、图示、组件示例、说明文字
- **current output**：当前正在被搭建、检查或修正的 Figma 页面

这样可以避免 AI 只看截图、凭感觉移动图层、把旧页面样式误带进新规范里。

## 它适合哪些人？

适合：

- UX / UI 设计师
- 产品体验设计师
- 用 AI 先做网页或原型，再复刻到 Figma 的人
- 需要从一页设计延展到多页设计的人
- 需要维护 Figma 规范页、组件文档页、设计系统说明页的人
- 经常遇到 “第一页好看，第二页开始跑偏” 的人

## 它解决哪些具体问题？

AI 或人工继续做 Figma 页面时，常见问题可能包括：

- 第二页和第一页字体层级不一致
- 间距节奏变了，页面不像同一个产品
- 表格、卡片、导航、状态层、页面收尾各做各的
- 旧 Figma 页迁移时，把旧字体、旧颜色、旧分割线、旧背景一起带过来了
- Figma 看起来差不多，但节点结构、Auto Layout、Group、Instance 很乱
- 图示、标注、组件实例被拆散，关系丢了
- 页面改好了，但经验没有写进 `DESIGN.md`，下次又重新踩坑

`i-figma-spec` 会让 AI 明确检查这些 Figma 证据：

- Frame / Group / Instance / Component
- Auto Layout
- navigation / page shell / content regions
- hidden legacy layers
- negative coordinates
- overflow
- node drift
- bottom whitespace
- example group / annotation group

## 四个模式怎么用？

这个 skill 有四个模式：`extract / build / check / learn`。

如果你懒得判断，直接复制后面的万能 prompt，让 AI 自己判断就行。

![mode picker](docs/images/mode-picker.svg)

### 1. extract：提取规范

**什么时候用：**

- 项目刚开始
- 已经有一个满意页
- 已经有 Figma 规范页或组件库
- 想把参考页里的规则提炼到 `DESIGN.md`

这几条是并列入口，不是二选一：有规范页/组件库时可以从规范源提炼；只有满意页时，也可以先把满意页提炼成项目规则。

**它会做什么：**

- 提取页面结构
- 提取字体、颜色、间距、组件、状态
- 先判断这是移动端 App、移动端网页、桌面 Web、后台、表单流、营销页、组件库还是规范页
- 再提取适用于该媒介的结构规则，例如导航/页面外壳、内容区、数据展示、表单、卡片/列表、示例/图示、状态、响应式或设备约束、页面收尾
- 区分可复用规则和项目专属数值
- 不确定的规则标记为待确认，不瞎编

**直接复制这个 prompt：**

```text
请使用 $i-figma-spec，模式：extract。

请从当前项目的 Figma 规范页、已满意页面、组件库、截图或 DESIGN.md 中提取可复用规则，并更新或建议更新 DESIGN.md。

重点提取：
- 目标媒介和页面类型
- 页面/屏幕结构
- 导航与页面外壳
- 字体层级
- 颜色系统
- 间距规则
- 组件、状态、数据展示、表单、卡片/列表
- 示例、图示、标注或组件说明
- 响应式、设备约束和页面/屏幕收尾
- Auto Layout 和组件结构
- 禁止改变的设计边界

不要写死无法从当前项目依据中确认的规则。
如果有不明确的地方，请列为待确认。
```

### 2. build：搭建页面

**什么时候用：**

- 要从参考页延展第二页、第三页
- 要把旧 Figma 页面迁移到新规范模板
- 要根据 `DESIGN.md` 新建一页规范页或组件文档页
- 页面内容结构和参考页不同，但产品风格要一致

**它会做什么：**

- 先读取 `DESIGN.md`、Figma 规范页、已满意页面或组件库
- 判断是迁移模式还是新建模式
- 源页只取内容、素材和图示关系
- 旧字体、旧颜色、旧间距、旧背景、旧分割线不带入
- 使用 Figma Frame 和 Auto Layout
- 先判断当前媒介和页面类型，再把适用的导航、页面区域、内容模块、数据展示、表单、示例图示、状态层和收尾区域当结构处理
- 完成后进入 check

**直接复制这个 prompt：**

```text
请使用 $i-figma-spec，模式：build。

请先判断这是迁移模式还是新建模式：
- 如果我提供了源 Figma 页面，请把源页内容迁移到当前项目规范页中。
- 如果我没有提供源页，请根据我提供的内容，按当前项目 DESIGN.md、Figma 规范页、已满意页面或组件库新建页面。

要求：
- 先读取参考系统，不要从当前输出倒推规范
- 不重新设计视觉
- 源页只取内容、素材和图示相对关系
- 旧源页字体、颜色、间距、边框、背景、分割线不要带入
- 使用 Figma Frame 和 Auto Layout
- 导航/页面外壳、内容区域、数据展示、表单、示例图示、反馈状态和页面收尾都要作为结构处理；只检查当前媒介真实存在的部分
- 图示、标注、组件实例、说明如果属于同一组，必须整体处理
- 完成后自动进入 check
```

### 3. check：检查对齐

**什么时候用：**

- 第二页已经做出来了，但感觉和第一页不一致
- Figma 规范页已经搭了，需要验收
- 想检查 Auto Layout、节点结构、导航/页面外壳、内容区、数据展示、表单、状态或页面收尾是否跑偏
- 想确认页面是否真的符合 `DESIGN.md`

**它会做什么：**

- 找参考系统
- 检查当前 Figma 页面的结构和截图
- 检查字体、颜色、间距、组件、状态、Auto Layout
- 检查 hidden layers、负坐标、溢出、底部空白
- 输出一致性评分和 P0/P1/P2/P3 问题
- 如果要改，只做规范对齐，不重新设计

**直接复制这个 prompt：**

```text
请使用 $i-figma-spec，模式：check。

请基于当前项目 DESIGN.md、Figma 规范页、已满意页面或组件库，先判断当前目标是移动端 App、移动端网页、桌面 Web、后台、表单流、营销页、组件库还是规范页，再检查当前 Figma 页面是否与参考系统一致。

重点检查：
- Frame 结构
- Auto Layout
- 字体、颜色、间距
- 导航/页面外壳
- 内容区域、数据展示、表单、卡片/列表
- 示例区、图示标注或组件说明
- 交互状态和反馈状态
- 页面/屏幕收尾
- 隐藏旧元素
- 负坐标、溢出和元素漂移

请先输出一致性评分和 P0/P1/P2/P3 问题。
如果需要修改，只做规范对齐，不重新设计。
```

### 4. learn：沉淀规则

**什么时候用：**

- 某一页你已经确认 OK
- 某个页面结构、组件结构、间距、状态或导航/收尾规则被确认了
- AI 之前犯过错，现在你想让下次别再犯
- 准备把经验写回 `DESIGN.md` 或交接文档

**它会做什么：**

- 总结本页最终确认规则
- 总结 AI 出错原因
- 提炼下次可复用的处理方式
- 建议写入 `DESIGN.md` 的内容
- 输出新对话可复制的交接信息

**直接复制这个 prompt：**

```text
请使用 $i-figma-spec，模式：learn。

当前 Figma 页面已经验收 OK。
请总结本页打磨过程中确认的规则、AI 出错原因、后续检查清单，并建议哪些内容应该写入 DESIGN.md 或项目交接说明。

请区分：
- 通用 Figma 工作流规则
- 当前项目专属规则
- 仍待确认的问题

不要继续修改页面。
```

## 最傻瓜式用法

如果你不知道现在该用哪个模式，直接复制这一段。

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。

如果我没有明确说明当前要提取、搭建、检查还是沉淀，请先根据上下文判断；如果上下文不足，请只问我一个问题：这次要做 extract、build、check 还是 learn？

四种模式含义：
- extract：提取规范
- build：搭建页面
- check：检查对齐
- learn：沉淀规则

不要重新设计视觉，不要写死项目参数。
所有具体宽度、颜色、节点、组件名称、导航结构、页面收尾、页面结构，都必须来自当前项目 DESIGN.md、Figma 参考页、组件库、满意页面或用户明确指令。
```

它解决的是“不知道该怎么开口”的问题。你可以只说：

- “我想基于第一页做第二页”
- “帮我看这页和规范页对不对齐”
- “这页 OK 了，以后都按这个来”
- “先把这个页面里的规则提炼出来”

AI 应该根据上下文判断模式；如果判断不了，只问你一个问题，而不是把四个模式的解释重新丢回来。

## 常见场景示例

### 场景 A：第一页满意了，要做第二页

你可以说：

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。
我想基于第一页和 DESIGN.md 做第二页，第二页内容结构不同，但要保持同一产品风格。
```

AI 应该判断为：`build`。

### 场景 B：第二页已经做了，但总觉得不统一

你可以说：

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。
帮我看看当前第二页和第一页/规范页是否对齐。
```

AI 应该判断为：`check`。

### 场景 C：旧规范页内容要搬到新模板

你可以说：

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。
我要把旧 Figma 页面内容迁移到新的规范页模板里，旧样式不要带过去。
```

AI 应该判断为：`build` 的迁移模式。

### 场景 D：这页终于对了，以后都按这个来

你可以说：

```text
请使用 $i-figma-spec，处理当前 Figma 规范页工作流。
当前页面已经 OK，请把这次确认的规则沉淀下来。
```

AI 应该判断为：`learn`。

## 为什么它会更稳？

因为它要求 AI 在动手前先过一个结构归属检查。

![structure ownership gate](docs/images/structure-gate.svg)

这一步会先判断一个图层到底属于：

- Shell / Navigation：顶栏、侧栏、底部导航、Tab、页面外壳、Footer 等当前媒介真实存在的导航结构
- Page / Screen Region：Hero、表单步骤、后台工作区、设置面板、规范 Section 等主要内容区域
- Content Header：标题、副标题、操作、元信息、边界分割线组成的头部组
- Body Content：正文、说明、规则、列表、卡片、字段或产品内容
- Data Display：表格、图表、指标组、对比矩阵、筛选、分页或密集列表
- Example / Diagram Group：示例容器、组件实例、截图、标注、标签、连线等有意义的一组
- Feedback / State Layer：空、加载、成功、失败、禁用、选中、hover/focus、弹窗、toast、校验状态
- Legacy Residue：旧分割线、旧背景、隐藏 Group、过时 Frame

没有完成这个判断前，不应该直接移动位置、改 Auto Layout、改高度或改分割线。

## 和系统自带 skill 有什么区别？

它不是替代这些 skill：

- `i-system`：提炼设计系统
- `i-consistency`：检查多页面一致性
- `i-recap`：复盘和沉淀
- `i-handoff`：整理交付说明

区别是：

> `i-figma-spec` 把这些能力组织成一个 Figma 专用闭环，并要求 AI 用 Figma 节点证据说话。

它特别关注：

- Frame / Group / Instance / Component
- Auto Layout 是否真的承载结构
- source content / reference system / current output 是否被区分
- 当前媒介里的导航、页面外壳、内容区、状态层、收尾区域是否是结构，而不是散装图层
- 图示、标注、组件示例是否被拆散
- hidden old layers、negative coordinates、overflow、node drift 是否存在

一句话：

> 通用 skill 会分别做；`i-figma-spec` 把它们按 Figma 的真实工作方式串起来。

## 安装方法

这是一个 Codex Skill。把仓库里的 `i-figma-spec` 文件夹复制到你的 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills/i-figma-spec
cp -R i-figma-spec/. ~/.codex/skills/i-figma-spec/
```

然后新开一个 Codex 对话，让 skill 列表刷新。之后在 Codex 中输入 `$i-figma-spec` 或“请使用 i-figma-spec”，就可以调用它。

> 注意：这个仓库提供的是 Codex skill 文件，不是独立桌面 App，也不是 Figma 插件。它需要在支持 skills 的 Codex 环境中使用。

## 仓库结构

```text
.
├── README.md
├── docs/
│   └── images/
│       ├── mode-picker.svg
│       ├── structure-gate.svg
│       └── workflow.svg
└── i-figma-spec/
    ├── SKILL.md
    └── references/
        ├── checklist.md
        ├── examples.md
        └── workflow.md
```

## 核心原则

不要让 AI 靠视觉猜 Figma 页面。

先识别参考系统、源内容和当前输出；再判断结构归属；最后才允许搭建、对齐或检查页面。
