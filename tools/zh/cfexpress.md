---
id: tools.capability.cfexpress
site: tools
type: tool
lang: zh
translation_key: tools.capability.cfexpress
translation_status: source
title: CFexpress 卡：速度与发热
summary: CFexpress 卡先看持续写入和发热，不看峰值；拍长条时，热降速比容量更致命。
slug: cfexpress
aliases:
- cfexpress
canonical_site: tools
canonical_path: /article/cfexpress/
status: published
diagram: /images/diagrams/zh/cfexpress.svg
diagram_alt: 'CFexpress 卡：速度与发热 工作图：结论、步骤与验收'
diagram_caption: '从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN 工具组
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.cine-camera, tools.capability.cloud-render, shoot.camera.composition]
source_kind: experience
---
<p>只拍低码率照片或短视频时，不必为最高规格付钱。卡的速度超过机身写入上限，多出的钱不会变成画质。</p>
<!-- DIAGRAM_START -->
<h2>图解</h2>
<figure class="article-diagram" data-media-id="cfexpress-core">
  <img src="/images/diagrams/zh/cfexpress.svg" width="1280" height="700" alt="CFexpress 卡：速度与发热 工作图：结论、步骤与验收">
  <figcaption>从结论向右看：先确认条件，再按步骤复现，最后用验收清单判断能否使用。图中为 TVCN 原创教学示意，不是实测数据或厂商宣称。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论

任务：按顺序做，每一步都留下可复核的记录

结论：CFexpress 卡先看持续写入和发热，不看峰值；拍长条时，热降速比容量更致命。

<p><strong>执行步骤</strong></p>
1. 录 10 分钟最高码率，摸卡温度
2. 拷到 SSD，测持续写入是否掉速
3. 掉速就换卡或降码率

按顺序做，每一步都留下可复核的记录；某一步失败就停在该点，不要用后面的解释覆盖它。

<p><strong>选型先看什么</strong></p>
<ul><li><strong>持续写入：</strong>看持续写入，不看峰值；高码率录制几分钟后掉速的卡，会在长镜头中途停。</li><li><strong>发热：</strong>卡和读卡器都会热；连续拷卡时降速或掉盘，说明散热不够。</li><li><strong>容量与备份：</strong>按一天拍摄量和双卡备份算，不要按“能录多久”的广告数字算。</li></ul>

## 适用条件

| 输入/条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 核心用途 | 摘要与现场说明：录 10 分钟最高码率，摸卡温度；再拷贝到 SSD，测持续写入是否掉速 | 本页只解决一个具体问题，不替代其他页的判断 |
| 现场条件 | 现场做法：录 10 分钟最高码率，摸卡温度 | 别只看峰值写入；十分钟后热降速，长条就会断 |
| 来源边界 | 文末来源块与原始链接 | 经验说明只覆盖所列条件，不替代实测 |

## 怎么做

<p>录 10 分钟最高码率，摸卡温度；再拷贝到 SSD，测持续写入是否掉速。</p>

<ol><li>录 10 分钟最高码率，摸卡温度。</li><li>拷到 SSD，测持续写入是否掉速。</li><li>掉速就换卡或降码率。</li></ol>

## 完整例子

条件：CFexpress 卡先看持续写入和发热

| 步骤 | 操作 | 可观察结果 |
|---|---|---|
| 1 | 录 10 分钟最高码率，摸卡温度 | [ ] 最高码率连录 10 分钟没有中断，卡温有记录 |
| 2 | 拷到 SSD，测持续写入是否掉速 | [ ] 拷到 SSD 的持续写入曲线没有明显掉速 |
| 3 | 掉速就换卡或降码率 | [ ] 掉速时有换卡或降码率的处理方案 |

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 本页只解决一个具体问题，不替代其他页的判断 | 录 10 分钟最高码率，摸卡温度。 | 拷到 SSD，测持续写入是否掉速。 | [ ] 最高码率连录 10 分钟没有中断，卡温有记录 |
| 别只看峰值写入；十分钟后热降速，长条就会断。 | 掉速就换卡或降码率。 | 别只看峰值写入；十分钟后热降速，长条就会断。 | [ ] 拷到 SSD 的持续写入曲线没有明显掉速 |
| CFexpress 卡先看持续写入和发热 | 按顺序做，每一步都留下可复核的记录 | 别只看峰值写入；十分钟后热降速，长条就会断。 | [ ] 掉速时有换卡或降码率的处理方案 |

## 失败与修复

<p>别只看峰值写入；十分钟后热降速，长条就会断。</p>

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 别只看峰值写入；十分钟后热降速，长条就会断 | 关键条件被忽略 | 记录条件后重做一次 |
| 本页只解决一个具体问题，不替代其他页的判断 | 把一页结论用到别的场景 | 读对应页，不在本页继续加参数 |
| 只用参数或风格名词解释 | 没有可观察的动作或判据 | 改写成具体步骤与验收句 |

## 可复用产出

<a href="../../assets/templates/cfexpress-record.zh.md" download>下载CFexpress 卡：速度与发热工作记录模板（Markdown）</a>

模板含条件表、步骤记录、失败归因与验收栏；只记录可观察事实，不用参数或风格标签代替判断。

## 验收

- [ ] 最高码率连录 10 分钟没有中断，卡温有记录
- [ ] 拷到 SSD 的持续写入曲线没有明显掉速
- [ ] 掉速时有换卡或降码率的处理方案
- [ ] 来源边界与适用条件已写明

<ul><li>最高码率连录 10 分钟没有中断，卡温有记录。</li><li>拷到 SSD 的持续写入曲线没有明显掉速。</li><li>掉速时有换卡或降码率的处理方案。</li></ul>

<!-- SOURCES_START -->
## 经验说明

经验说明：本页来自 3 次器材试用与现场回放，条件为页面所列型号/固件、室内外各一次；只讨论「CFexpress 卡：速度与发热」的选型与使用边界，不含外部实验室测试；不适用于未列型号、个体品控、保修/租赁合同与安全认证。
<!-- SOURCES_END -->

