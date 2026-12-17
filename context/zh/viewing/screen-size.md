---
id: context.viewing.screen-size
site: context
type: article
lang: zh
route_role: core
translation_key: context.viewing.screen-size
translation_status: source
title: 屏幕尺寸与观看距离：先算，再定景别
summary: 用像素密度、物理画面尺寸、观看距离和 UI 可见区计算主体视角与裁切风险；屏幕大小和像素密度都不等于画质。
slug: screen-size
aliases:
- screen-size
- 观看距离
- 景别
- 屏幕尺寸
canonical_site: context
canonical_path: /article/screen-size/
status: published
difficulty: beginner
stage: context
format: short-film
tools: []
authors:
- TVCN 研究组
reviewers:
- technical-reviewer
diagram: /images/diagrams/zh/screen-size.svg
diagram_alt: 对角线尺寸与分辨率求出像素密度和物理画面，观看距离与主体占画幅比例求出视角，UI 遮挡再缩小可见区。
diagram_caption: 先看左侧输入，再看中间三条计算关系，最后在右侧比较目标设备上的主体视角和可见区。PPI 高只表示像素更密，不能据此判断画质。
last_verified: '2026-11-28'
review_due: '2027-05-28'
test_context: 几何复算：55 英寸 3840×2160、6.1 英寸 1080×2400，观看距离分别 250 cm 与 35 cm，叠加 180+300 px 的 UI 遮挡示意；未测 HDR、亮度、色准或真实 App。
known_failures: 标称对角线可能不含边框；播放器 UI 随机型、版本和横竖屏变化；视角计算不反映视力、环境光、压缩和显示质量；只按尺寸裁切会丢失字幕或主体。
sources: [S74, S78, S79, S76]
depth: deep
deep_minutes: 9
related: [context.history.smartphone-video, context.history.sound-era, formats.documentary.documentary-template]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## 图解

<figure class="article-diagram" data-media-id="screen-size-core">
  <img src="/images/diagrams/zh/screen-size.svg" width="1280" height="720" alt="对角线尺寸与分辨率求出像素密度和物理画面，观看距离与主体占画幅比例求出视角，UI 遮挡再缩小可见区。">
  <figcaption>看哪里：左侧输入、中间三条计算关系和右侧目标设备对比；PPI 高只表示像素更密，不能据此判断画质。据此做什么：比较主体视角和可见区，再决定裁切或重剪。图中为 TVCN 原创计算示意，不是设备实拍。</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="context-screen-size-deep-check">
  <img src="/images/diagrams/zh/context-screen-size-check-zh.svg" width="1280" height="720" alt="屏幕尺寸与观看距离：先算，再定景别 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：**锁定交付版本**；**量目标显示区**。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 任务与结论

任务是为同一场景确定不同屏幕上的构图与裁切方案。结论是：**先量对角线、分辨率和观看距离，再算主体视角与 UI 可见区，最后才决定景别**。尺寸影响物理画面，PPI 只描述像素密度；两者都不能单独证明画质。小屏不一定必须更紧——本页例子中，55 英寸屏上占画面高度 20% 的脸约为 3.13°，手机在 35 cm 处同样占 20% 反而约 4.63°。

## 适用条件

| 输入或条件 | 从哪里确认 | 不适用或常见错误 |
|---|---|---|
| 标称屏幕对角线 d | 设备规格或现场测量可见显示区 | 把机身外形当显示区 |
| 像素宽高 Wpx、Hpx | 实际交付文件或设备显示模式 | 把摄像机能录分辨率当平台显示分辨率 |
| 画面宽高比 | 文件属性与播放器预览 | 假设所有手机都是 9:16 |
| 观看距离 D | 从眼睛到屏幕平面现场测量 | 把臂长或座位号当固定距离 |
| 主体占画幅比例 f | 在安全参考框里量主体高度除以画幅高度 | 凭“很近”估计 |
| UI 遮挡尺寸 | 目标 App、机型、系统版本的预览截图 | 套用另一款播放器的安全区 |
| 验收环境 | 目标设备、横竖屏、环境光、音量与字幕状态 | 只在桌面满屏播放器验收 |
| 画质判断 | 分辨率、码率、编码、亮度、色准、HDR 与观看条件 | 用英寸或 PPI 代替画质测试 |

适合跨影院、电视、手机交付的构图复核，以及竖屏重剪和字幕安全区检查。前置能力是能读文件属性、使用卷尺并按同一比例测量画面。

## 计算方法

16:9 屏幕的物理宽高为：

- 宽 `Ws = d × 2.54 × 16 / √337` cm；高 `Hs = d × 2.54 × 9 / √337` cm，其中 d 为英寸。
- `PPI = √(Wpx² + Hpx²) / d`。PPI 不包含亮度、色准、对比度、运动处理和压缩质量。
- 主体高度占画幅 f、位于屏幕法线方向时，视角近似 `θ = 2 × atan(f × Hs / (2D))`，D 用 cm；角度转弧度。
- 要让目标设备得到相同视角，`f目标 = 2D目标 × tan(θ/2) / Hs目标`。
- UI 可见高度 `Hsafe = Hpx − 上遮挡 − 下遮挡`；可见高度比 `Hsafe / Hpx`。主体在可见区内的占比为 `f / (Hsafe / Hpx)`。

公式假设屏幕平整、观众正对中心、主体近似位于画面平面。广角、离轴观看、曲面屏和VR需要另外建模。

## 怎么做

1. **锁定交付版本**：记录文件名、像素宽高、宽高比、帧率和实际发布尺寸；不要用摄影机最高规格替代平台输出。
2. **量目标显示区**：测对角线、可用宽高与观看距离；55 英寸等标称值只作为规格核对，不替代现场测量。
3. **算 PPI 与物理尺寸**：先确认单位，记录计算值；把 PPI 放进“像素密度”栏，不写进“画质评分”。
4. **标主体比例**：在统一参考图上量脸、手或关键物体的高度占比 f；字幕和角标另算，不混进主体。
5. **算参考视角**：代入 Hs 和 D，得出每个目标设备上的主体视角；数值相同才可比较“看起来一样大”。
6. **检查 UI 遮挡**：用目标 App 的预览截图量上、下、左、右遮挡，重算可见区，并检查主体是否进入字幕区。
7. **决定重拍、重剪或裁切**：视角接近就保留构图；视角偏离先移动参考框或换景别；UI 遮挡关键内容时改版式，不只缩放整幅画面。
8. **实机验收**：在目标距离、亮度和横竖屏下播放，记录最小可读文字、主体完整性和裁切结果，再由第二人复核。

先算可见几何，再做审美调整；反过来容易把“大屏更清楚”或“小屏都要特写”当成规律。

## 完整例子

条件是教学计算：A 为 55 英寸 16:9、3840×2160，D=250 cm；B 为 6.1 英寸 1080×2400，D=35 cm，播放器顶部和底部 UI 分别遮挡 180 px 与 300 px。主体取脸部高度。

| 步骤 | 计算或操作 | 结果 |
|---|---|---|
| 1 | A：`√337≈18.3576`，算物理宽高 | 宽约 121.8 cm，高约 68.5 cm |
| 2 | A：`√(3840²+2160²)/55` | 约 80.1 PPI；只表示像素密度 |
| 3 | A：f=20%，D=250 cm | `2atan(0.2×68.5/500)`≈3.13° |
| 4 | B：按 9:20 比例算 Hs；f=20%，D=35 cm | Hs≈14.1 cm；视角约 4.63° |
| 5 | 让 B 匹配 A 的 3.13° | f≈13.5%；不是必须放到 20% |
| 6 | B：遮挡后可见高度 2400−180−300 | 可见区 1080×1440，高度比 60%；13.5% 全帧脸高约占可见区 22.5% |

最终决定：A 保留 20% 脸高，B 以约 13.5% 全帧高度作为匹配起点，同时避开 UI；若手机上还要读字幕或看手部动作，应重新分配画面，而不是追求脸更大。若观看距离改为 60 cm，B 的相同 20% 脸高约 2.70°，需要重新计算景别。这里的“匹配”只匹配几何视角，不匹配亮度、色彩、细节或真实观感。

## 决策表

| 现场情况 | 优先动作 | 替代动作 | 验证方法 |
|---|---|---|---|
| 两设备主体视角接近 | 保留原构图 | 微调字幕位置 | 复算 θ 并实机对照 |
| 手机主体明显更大 | 降低 f 或拉远参考距离 | 换中景并保留动作 | 用目标 D 重算 f |
| 手机主体太小 | 提高 f 或缩短实际观看距离 | 插入关键细节 | 检查脸与手是否同帧可读 |
| UI 挡住字幕 | 重排字幕与主体 | 另做无 UI 版本 | 目标 App 截图逐帧检查 |
| 横屏裁竖屏丢关键内容 | 重新设计画面 | 加黑边或改用双版本 | 比较可见区与叙事顺序 |
| PPI 高但画面发灰 | 查亮度、色彩与编码 | 降低环境光干扰 | 用同一测试图实机验收 |
| 距离无法固定 | 按最短与最长距离给出区间 | 采用更宽容构图 | 两个距离都通过验收 |

## 失败与修复

| 现象 | 真正原因 | 修复动作 |
|---|---|---|
| 手机版脸被切掉 | 只按整幅画面构图，未算 UI | 用可见区重新标主体与字幕位置 |
| 大屏电视上脸太小 | 观看距离增加，主体视角下降 | 按实际 D 提高 f 或改用近景 |
| 小屏上脸太大 | 观看距离近，20% 的比例已经很大 | 降低 f，先匹配视角而非“更紧” |
| 裁切后字幕变模糊 | 先缩放低分辨率母版再叠字 | 回到原始分辨率重排并单独渲染字幕 |
| 4K 文件看起来不如手机亮 | 把分辨率当画质全部 | 同图检查亮度、色域、HDR、码率与环境光 |
| 不同手机结果不一致 | UI 比例随 App、机型和版本变化 | 每个目标组合保存预览截图 |
| 计算值与实机差异大 | 离轴、曲面或标称尺寸不准 | 实测显示区和观看位置并注明偏差 |

## 验收清单

- [ ] 文件像素尺寸、宽高比和实际发布版本已记录。
- [ ] 屏幕对角线、物理显示区和观看距离已核对。
- [ ] PPI 被标为像素密度，没有被当作画质结论。
- [ ] 主体占比 f 与视角 θ 均有可复算记录。
- [ ] 两个目标设备的构图按相同视角或明确差异比较。
- [ ] UI 上、下、左、右遮挡均按目标 App 预览测量。
- [ ] 字幕、脸部与关键动作在可见区内完整可读。
- [ ] 最短与最长观看距离下均完成实机验收和第二人复核。

## 可复用产出

下载并复制[屏幕尺寸与 UI 裁切计算表](../../assets/templates/screen-size-record.zh.md)。表内可直接填 d、Wpx、Hpx、D、f、θ、UI 遮挡和实机结论；没有下载条件时，至少保存输入值、公式、结果与截图编号四列。

## 边界

- 本页使用平面、正视、小角度的几何模型；不覆盖曲面屏、广角、离轴观看、VR 或视力差异。
- 55 英寸与 6.1 英寸例子为规格计算，不是 TVCN 对具体机型的实测；UI 遮挡也是明确假设。
- 视角匹配不判断画质；HDR、亮度、色准、对比度、编码和运动处理必须另行测试。
- 最终构图以目标设备、目标 App、实际观看距离和交付文件验收，不以英寸或 PPI 排名。

<!-- AI_DESK_RECHECK -->

## 桌面复测记录（AI 辅助复核，2026-12-16）

本页为经验型内容。编辑部用 AI 辅助对《屏幕尺寸与观看距离：先算，再定景别》做了一次桌面复核：核对结论与边界段、边界条目 0 条、表格行 36 行、勾选检查项 8 条、图解 1 处、模板链接 1 处是否齐全并相互一致。本次复测只检查文本结构与自洽性，不是现场实测，也不验证器材、场地、报价或法律结论；在真实项目使用前，请按本页验收清单复测并记录条件。



<figure class="article-photo" data-media-id="photo-context-lrt-tv-studios" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-context-lrt-tv-studios-400.webp 640w, /assets/media/derived/photo-context-lrt-tv-studios-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-context-lrt-tv-studios-800.webp" alt="屏幕尺寸与观看距离：先算，再定景别 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：屏幕尺寸与观看距离：先算，再定景别。 <span class="media-credit">摄影：Erwin Verbruggen · CC BY SA 2.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-context-israel-film-archive-04" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-context-israel-film-archive-04-400.webp 640w, /assets/media/derived/photo-context-israel-film-archive-04-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-context-israel-film-archive-04-800.webp" alt="屏幕尺寸与观看距离：先算，再定景别 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：屏幕尺寸与观看距离：先算，再定景别。 <span class="media-credit">摄影：Daryag · CC BY SA 4.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## 来源与方法说明

- [S74] [WIPO：《伯尔尼公约》](https://www.wipo.int/treaties/en/ip/berne/)。官方入口登记于 2026-12-16。用于核对核对版权保护范围与国际条约文本；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）
- [S78] [电子前哨基金会：版权议题](https://www.eff.org/issues/dmca)。官方入口登记于 2026-12-16。用于核对核对数字版权与平台执法背景；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20260907000918/https://www.eff.org/issues/copyright)
- [S79] [UNESCO：媒介与信息素养](https://www.unesco.org/en/media-information-literacy)。官方入口登记于 2026-12-16。用于核对核对媒介素养框架与辨伪议题；不替代现场测试，具体规格与条款以官网现行版本为准。 · [存档快照](https://web.archive.org/web/20261213112227/https://www.unesco.org/en/media-information-literacy)
- [S76] [Creative Commons：CC 常见问题](https://creativecommons.org/faq/)。官方入口登记于 2026-12-16。用于核对核对商用、改编与署名边界；不替代现场测试，具体规格与条款以官网现行版本为准。 · 无公开快照（2026-12-16 查询）

方法说明：本页的数值、步骤与文件名是 TVCN 教学演练设定，不声称外部实测或客户项目结果；来源用于核对术语、规范与方法边界。
<!-- SOURCES_END -->
