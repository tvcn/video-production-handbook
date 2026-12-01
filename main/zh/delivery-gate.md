---
id: main.method.delivery-gate
site: main
type: article
lang: zh
route_role: core
translation_key: main.method.delivery-gate
translation_status: source
title: 交付工厂：一条素材交出六种文件
summary: 交付不是导出一次；从同一条母版交出横版、竖版、封面、字幕、审片版和回执，每份都有规格与验收动作。
slug: delivery-gate
aliases: [delivery-gate]
canonical_site: main
canonical_path: /article/delivery-gate/
status: published
diagram: /images/diagrams/zh/delivery-gate.svg
diagram_alt: 一条母版分出六种交付文件的流程图。
diagram_caption: 看母版到六种文件的分叉，比每份的验收动作，据此建立自己的交付清单。
difficulty: intermediate
stage: field-note
format: handbook
authors: [TVCN 编辑部]
last_verified: '2026-12-01'
review_due: '2027-06-01'
related: [main.method.role-handoff, post.delivery.mastering, tools.delivery.delivery-specs]
verified: 2026-12-01
source_kind: experience
sources: []
---

## 先看结论

任务：把一条已锁定的片子交付成客户能用的文件包。结论：先锁母版，再从母版派生横版、竖版、封面、字幕、审片版与回执；每一份都要能说清"从哪个版本导出、谁来验收"。

<!-- DIAGRAM_START -->
<figure data-media-id="delivery-gate-core">
  <img src="/images/diagrams/zh/delivery-gate.svg" alt="一条母版分出六种交付文件的流程图。">
  <figcaption>看母版到六种文件的分叉，比每份的验收动作，据此建立自己的交付清单。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 六种交付物表

| 交付物 | 从哪导出 | 规格判据 | 验收动作 |
|---|---|---|---|
| 横版母版 | 锁定时间线，未压缩或高码率 | 帧率、画幅、色彩空间与项目设定一致 | 抽开头、中间、结尾三点回放 |
| 竖版成片 | 同一时间线改画幅，不另起项目 | 主体在安全区内，字幕不被平台 UI 挡 | 缩到手机尺寸看一次 |
| 封面 | 母版抽帧，不另做一张 | 缩到 200 像素仍能看出主张 | 小图测试通过才交付 |
| 字幕 | 对白稿与镜头时间码 | 每屏不超过工作线，换人标注 | 静音播一遍能读懂 |
| 审片版 | 母版加水印与版本日期 | 带版本号，可评论不可冒充母版 | 文件名含 v1/v2 与日期 |
| 回执 | 交付清单勾选结果 | 列出文件名、规格、校验值与时间 | 收件人确认后归档 |

## 完整例子

条件：一条 75 秒手机短片，锁在 v2-sub 版本，交付给一个客户和平台。

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 锁定 v2-sub 时间线，导出母版 | 三点回放无掉帧、无黑帧 |
| 2 | 由母版改竖版画幅，主体居中 | 手机尺寸下字幕不被挡 |
| 3 | 从母版第 37 秒抽帧做封面 | 缩到 200 像素仍看得出人物与动作 |
| 4 | 导出字幕并静音复核 | 换人标注清楚，超时行已改 |
| 5 | 导出带版本号的审片版 | 文件名含 v2 与 2026-12-01 |
| 6 | 填写回执并归档 | 6 个文件名与校验值齐全 |

复算：1 条母版派生 6 份交付物，3 点回放通过，2 个画幅各自验收，0 份文件无版本号。

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 客户拿审片版当母版发布 | 文件名没写版本属性 | 审片版加水印并命名 review-v2 |
| 竖版字幕被平台按钮挡住 | 只按横版安全区检查 | 按竖版安全区重排字幕 |
| 封面缩略看不出内容 | 按原尺寸设计 | 缩到 200 像素重做 |

## 验收

- [ ] 六份交付物齐全
- [ ] 每份文件有版本号与来源版本
- [ ] 回执含校验值并归档
- [ ] 下一个人能按文件名找到对应版本

## 边界

这套六件套适合一个人或小团队把一条母版交清楚；它不替代平台自身的编码规格，也不替你做版权与授权判断。平台规格变化或客户另有交付表时，以对方书面要求为准，只保留本页的版本号与回执做法。

<!-- SOURCES_START -->
经验说明：六种交付物与验收动作组合自站内交付风险、字幕与无障碍方法，用于把「导出一次」拆成可检查的文件包；文件名、版本号与回执字段是教学设定，不对应单一客户流程，也不声称平台规格。
<!-- SOURCES_END -->
