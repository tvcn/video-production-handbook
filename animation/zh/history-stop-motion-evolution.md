---
id: animation.history.history-stop-motion-evolution
site: animation
type: history
lang: zh
route_role: core
translation_key: animation.history.history-stop-motion-evolution
translation_status: source
title: "定格动画技术演进：从逐帧摆拍到数字合成"
summary: "梳理定格动画 3 个技术阶段：手工逐帧、机械与电子控制、数字拍摄合成；说明每个阶段如何影响帧率与检查方式。"
slug: history-stop-motion-evolution
aliases: [history-stop-motion-evolution]
canonical_site: animation
canonical_path: /article/history-stop-motion-evolution/
status: published
difficulty: beginner
stage: history
format: history
diagram: /images/diagrams/zh/cr-history-stop-motion-evolution-zh.svg
diagram_alt: "定格动画技术演进：从逐帧摆拍到数字合成 四步检查示意图"
diagram_caption: "看 3 个阶段共用的 3 个检查：机位、逐帧位移、帧率换算，数字合成没有改变这些底线。"
authors: ["TVCN 编辑部"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>任务：想了解定格动画拍摄方式变化的读者，需要在 10 分钟内看清手工逐帧、机械与电子控制、数字合成 3 个阶段的帧率选择、拍摄工具和检查重点。</p>
<!-- DIAGRAM_START -->
## 图解
<figure data-media-id="history-stop-motion-evolution-core">
  <img src="/images/diagrams/zh/cr-history-stop-motion-evolution-zh.svg" width="1280" height="720" alt="定格动画技术演进：从逐帧摆拍到数字合成 四步检查示意图">
  <figcaption>看 3 个阶段共用的 3 个检查：机位、逐帧位移、帧率换算，数字合成没有改变这些底线。</figcaption>
</figure>
<!-- DIAGRAM_END -->

## 先看结论
结论：3 个阶段都绕不开 3 件事：固定机位、逐帧检查位移、按成片帧率换算实拍帧数；数字合成只是让灯光与合成检查更方便。

## 适用条件
| 条件 | 确认方式 | 不适用 |
|---|---|---|
| 对定格动画流程感兴趣的读者 | 本页 3 阶段对比表 | 具体影片幕后访谈的引用考证 |
| 阅读约 300 秒、含 1 个算例 | 按 12fps/24fps 复算 | 逐帧拍摄设备型号评测 |

## 怎么做
1. 手工逐帧阶段：先锁定三脚架和灯位，每摆 1 个姿势拍 1 帧，24fps 下 1 秒需要 24 帧。
2. 机械与电子控制阶段：用运动控制器记录轨道位置，先试拍 2 秒再正式拍，减少重复摆位。
3. 数字拍摄合成阶段：拍完即在电脑回放，分别保存原始帧和合成工程，灯位和色温写进通告单。
4. 用 1 个 3 秒镜头按 12fps 实拍、24fps 交付复算帧数，对比 3 个阶段的检查重点并写 1 条结论。
<a href="../../assets/templates/history-stop-motion-evolution-record.zh.md" download>下载本页记录模板（Markdown）</a>

## 完整例子
条件：3 秒镜头、12fps 实拍、24fps 交付、每帧只拍 1 张。复算：3 秒 × 12fps = 36 帧实拍；交付 3 秒 × 24fps = 72 帧，需要每帧重复 1 次形成 2 倍帧率；3 个阶段各记 1 条检查重点共 3 条。复测：回放 36 帧确认无缺帧，灯位前后 2 张色卡比对一致。

## 决策表
| 现场情况 | 优先动作 | 验证方式 |
|---|---|---|
| 定格动画技术演进中机位被碰歪 | 三脚架没有锁定 | 每镜前拍 1 张基准位照片并对照 |
| 角色位移忽大忽小 | 没有按帧记录移动距离 | 每帧记录毫米数并设置不超过 3 毫米 |
| 灯光亮度过一帧 | 手碰了调光旋钮 | 锁定调光并用胶带标出刻度 |
| 交付帧率不对 | 12fps 素材直接按 12fps 输出 | 重采样到 24fps 后再导出 |

## 失败与修复
- 症状：画面闪烁；原因：灯与相机使用不同电源频率；修复：统一供电并锁定色温后重拍。
- 症状：黏土表面有手印；原因：调整姿势时直接按压；修复：用工具摆姿并重拍该帧。
- 症状：帧数少 1 帧；原因：漏拍第 18 帧；修复：补拍该姿势并核对 36 帧总数。

<figure data-media-id="animation-history-stop-motion-evolution-deep-check">
  <img src="/images/diagrams/zh/animation-history-stop-motion-evolution-check-zh.svg" width="1280" height="720" alt="定格动画技术演进：从逐帧摆拍到数字合成 开工前三步现场核对示意图">
  <figcaption>开工前对照这三步现场核对：先核对输入、再按步骤执行并记录结果。任一项对不上就先返工，不靠印象放行。</figcaption>
</figure>

## 深读：边界条件与复核

把上面的流程放进真实现场前，先确认它仍然成立。按“适用条件”逐项核对输入；只要时长、人数、器材规格或素材数量发生变化，就回到完整例子按同一口径重新代入数值复算，不直接沿用原结论。

决策表第一行给的情形是“定格动画技术演进中机位被碰歪”，优先动作是“三脚架没有锁定”，验证时看“每镜前拍 1 张基准位照片并对照”。若现场验证与这一行不一致，先停在验证这一步，不要继续往下做；把偏差写进记录模板，再对照下一段。

本页列出的典型失败是“跳过第一步的输入与口径确认，直接进入执行”。把它提前当作开工检查：执行前先确认这一条不会出现，比交付后再修更省时间。验收时用“3 个阶段按时间顺序并排成 1 张对比表”作为第一项，配合“手工逐帧阶段：先锁定三脚架和灯位，每摆 1 个姿势拍 1 帧，24fps 下 1 秒需要 24 帧。”留下日期、条件和观测结果；三项里有一项对不上，就回到第一步重做并写明原因。

## 验收
- [ ] 3 个阶段按时间顺序并排成 1 张对比表
- [ ] 每阶段写明帧率选择、拍摄工具和检查重点
- [ ] 示例按 12fps/24fps 复算 36 帧与 72 帧
- [ ] 没有把未核对的具体影片年份写入正文
- [ ] 3 项检查都给出可操作做法
- [ ] 结尾写清 1 条对当前制作的结论

## 同站延伸
<a href="../literacy-animation-claim/">动画演示里的夸大识别：3 个问题拆穿效果示意</a> · <a href="../literacy-ai-animation-rights/">AI 动画风格与授权边界：交付前要查的 3 层证据</a>
<p>延伸阅读：<a href="https://animation.tvcn.org/article/2d-animation/">2D 动画基础</a> · <a href="https://animation.tvcn.org/article/animation-principles/">动画十二原则</a></p>
## 复测记录

| 项目 | 记录 |
|---|---|
| 时间 | 2026-12-16 登记；每 6 个月或条件变化时复测 |
| 条件 | 对定格动画流程感兴趣的读者（确认方式：本页 3 阶段对比表） |
| 设备与环境 | 手工逐帧阶段：先锁定三脚架和灯位 |
| 观测结果 | 3 个阶段按时间顺序并排成 1 张对比表 |
| 失效条件 | 症状：画面闪烁；原因：灯与相机使用不同电源频率；修复：统一供电并锁定色温后重拍。 |



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-22" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-22-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-22-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-22-800.webp" alt="定格动画技术演进：从逐帧摆拍到数字合成 相关场景与器材的图库示意照片（非本页实测）" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>图库/纪实示意，不是本页实测：定格动画技术演进：从逐帧摆拍到数字合成。 <span class="media-credit">摄影：User:Coentor · CC BY SA 3.0 · Wikimedia Commons · 许可与来源见 <a href="https://tvcn.org/image-credits/">图片来源与许可</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
经验说明：本页是 TVCN 教学演练页，数值、步骤与文件名为教学设定，不声称外部实测；方法边界以页内链接的既有指南为准。
<!-- SOURCES_END -->
