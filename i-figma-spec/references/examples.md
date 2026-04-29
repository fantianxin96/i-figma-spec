# Figma Spec Examples

Use these as concise invocation patterns.

## Extract

```text
请使用 $i-figma-spec，模式：extract。
请基于当前项目的 Figma 规范页、已满意页面或组件库，先判断目标媒介和页面类型，再提取可复用规则。

请按当前项目实际结构提取：页面/屏幕结构、导航与页面外壳、字体、颜色、间距、组件、状态、数据展示、表单、示例/图示、响应式或设备规则、Auto Layout 和收尾规则，并输出可写入 DESIGN.md 的规则。
```

## Build / Migration

```text
请使用 $i-figma-spec，模式：build。
这是迁移模式。请把源 Figma 页面内容迁移到当前项目统一规范页中。源页只取内容、素材和图示相对关系，视觉全部按 DESIGN.md、规范页或已满意页面处理。完成后进入 check。
```

## Build / New Page

```text
请使用 $i-figma-spec，模式：build。
这是新建模式。没有源页，请根据我提供的内容，在 Figma 中按当前项目 DESIGN.md 和参考页新建一页设计规范页。不要重新设计视觉。完成后进入 check。
```

## Check

```text
请使用 $i-figma-spec，模式：check。
请基于当前项目 DESIGN.md、规范页和已满意页面，先判断当前目标是移动端 App、移动端网页、桌面 Web、后台、表单流、营销页、组件库还是规范页，再检查当前 Figma 页面是否一致。

重点检查适用于该媒介的结构、字体、颜色、间距、导航/页面外壳、组件、状态、数据展示、表单、示例/图示、Auto Layout、溢出和页面收尾。
```

## Learn

```text
请使用 $i-figma-spec，模式：learn。
当前页面已经验收 OK。请总结本页打磨过程中确认的规则、AI 出错原因、后续检查清单，并建议哪些内容写入 DESIGN.md 或项目交接说明。
```
