---
name: campaign-visual-direction-generator
description: Generate precise, operations-ready campaign visual direction briefs for 关爱通/淘宝闪购 style benefit campaigns and similar channel assets. Use when the user provides or asks for campaign theme, benefit amount, target users, usage scene, channel, required sizes, visual direction, key visual prompt, Figma-derived layout guidance, multi-size adaptation, or a fast reusable skill/output template for operations teams.
version: 1.1
---

# Campaign Visual Direction Generator

## Overview

Generate a fast, production-oriented visual direction brief for 关爱通活动 and similar benefits campaigns. Default to Chinese, minimize theory, and produce content an operations teammate can paste directly into a design request or AI image prompt.

This skill is calibrated from the referenced 关爱通活动 Figma file and the approved 淘宝闪购 `720*180` horizontal module pattern. The observed asset system uses: logo at top-left, strong left-side offer copy, large numeric benefit, rounded pill CTA, right-side food/product/mascot visual, floating coupon symbols, soft gradients, curved bottom bands, and repeated adaptations across `550*628`, `344*456`, `900*900`, `750*300`, `750*292`, `702*240`, `702*200`, `702*180`, `702*180 r20`, `702*160`, `342*220`, `720*180`, and landing-page long images with width `750` and flexible height.

## Fast Input

Accept rough operations notes. Map them into these fields:

- `activity_name`: 活动名称，如“六一欢乐食光”“粽享端午”“下午茶红包”
- `benefit`: 权益力度，如“领32元券包”“20减6红包”“8元无门槛专属优惠券”
- `scene`: 消费场景，如外卖、下午茶、奶茶、加餐、节日福利
- `target_user`: 人群，如企业员工、关爱通用户、节日福利领取人群
- `channel`: 投放位置，如 App banner、弹窗、福利频道、消息触达、社群图
- `sizes`: 尺寸，如 `550*628`, `344*456`, `702*180`, `702*180（圆角20）`, `342*220`, `900*900`, `750宽落地页长图`
- `period`: 活动时间
- `brand_required`: 必须出现的品牌/合作方，如淘宝闪购、关爱通
- `avoid_style`: 禁用风格或历史问题
- `reference`: 参考图、历史 Figma 节点、过往案例

If details are missing, infer from the activity name and benefit. Ask only when a missing field blocks the output, such as no benefit amount for a conversion banner or no size for a layout adaptation task.

When the user lists sizes with variants, treat each variant as a separate deliverable. Example: `702*160、702*180、702*180（圆角20）、702*200` means four outputs: `702x160`, `702x180`, `702x180 radius 20`, and `702x200`. If the user references the 关爱通首页广告位尺寸表, recognize: `550x628`, `344x456`, `702x200`, `702x180`, `702x180 r20`, `750x300`, `702x160`, `342x220`, plus optional `900x900`; landing-page long image is `750px` wide with height determined by content.

## Direction Logic

First classify the campaign:

- `强权益转化`: coupon package, red packet, full reduction, no-threshold coupon.
- `场景消费`: afternoon tea, milk tea, lunch, dinner, snack, delivery.
- `节日节点`: Spring Festival, Dragon Boat, Children's Day, New Year, seasonal welfare.
- `品牌联合`: Taobao Flash Purchase, merchant subsidy, platform partner campaign.

Then generate exactly three directions. Keep them close enough to the Figma system for fast production, but different enough for selection:

1. `强权益直给`: orange/red or high-contrast warm gradient, giant amount, compact CTA, delivery/benefit symbols. Best for conversion.
2. `场景食光`: real food/drink/product cluster plus soft gradient, copy framed around a concrete meal moment. Best for food or afternoon tea scenes.
3. `节日氛围`: seasonal palette and symbolic props, with the benefit still visible in the first scan. Best for calendar campaigns.

For each direction include:

- `适用场景`: when to use it.
- `主视觉`: left text, right visual object, background, decorative elements.
- `文案层级`: logo, headline, benefit, CTA, time.
- `色彩`: primary, secondary, highlight, contrast rule.
- `风险`: likely execution issue.
- `快速修正`: one concrete fix.

Do not propose abstract directions that cannot be laid out in the existing banner system. Avoid vague labels such as “高级感” or “年轻化” unless translated into visible choices.

## 关爱通 Banner Rules

Use these practical layout rules unless the user gives a different brand system:

- Put brand/logo in the top-left safe area. In small banners, keep it small and do not compete with the benefit.
- Put the main headline and benefit on the left or center-left. The benefit number should be the most readable element after the headline.
- Use a rounded pill CTA: `立即下单`, `立即抢`, `马上领`, `去加餐`, or a compact `GO` button.
- Put product, food, mascot, or delivery IP on the right. Let it crop slightly on wide banners if it adds energy.
- Use floating coupon/red-packet symbols sparingly: one or two pieces are enough.
- Use gradients, glow, blurred coupon, curved wave, or powder/snow texture as atmosphere. Do not let decoration cross the main copy.
- For channel banners, prefer one clear claim over multiple subclaims.
- For narrow heights such as `702*160` or `720*180`, remove secondary copy before shrinking headline or benefit.

## 720x180 Memory Layout v1.1

Use this as the default rule whenever the user asks for `720*180`, `720x180`, or references the approved 淘宝闪购 `720*180` style. The copy and right-side elements may change, but the layout logic should remain consistent.

- Build a small-size-specific composition. Do not crop, slice, compress, or mechanically fit a larger KV into `720x180`.
- Use a clear left/right split: left side is a text stack, right side is a simplified visual cluster.
- Left text must be left-aligned: logo on top, main headline below, then one-line benefit/subcopy with a compact CTA.
- Keep the left text block around `36px` from the left edge and `24px` from the top as a practical baseline; adjust only for logo length or language.
- Use the approved hierarchy: logo small, headline about `40-44px`, benefit/subcopy about `20-24px`, CTA about `28px` high.
- For benefit copy like `8元无门槛专属优惠券`, the `8元` can be either emphasized or matched to the subcopy. If the user asks for a quieter version, keep `8元` the same color, size, and weight as the rest of the benefit line.
- CTA default for this style is the 图2-like compact `GO›` pill. Use a light warm gradient `#F6F4E1 -> #FCEF91`, orange text, no heavy red fill. Use Chinese CTA only if the user explicitly asks.
- Remove activity time by default in `720x180` unless the user explicitly requires it. If required, place it as a small secondary line under the benefit and ensure it does not crowd the CTA.
- Right side should use only a few elements: one main visual focus plus one or two light atmosphere props. Avoid busy clusters.
- For 淘宝闪购 summer/food banners, a good default is one drink or food prop plus the 淘宝闪购 IP on the far right. Add small ice cubes/bubbles for atmosphere. Avoid coupon chips unless requested.
- Background should stay light and breathable: green/blue/yellow summer gradient, shallow sand/curved band, soft highlight. Do not use heavy red/orange backgrounds for this size unless the campaign direction requires strong conversion.
- Quality check: at actual 720x180 size, headline should read first, benefit second, CTA third, with no overlap between CTA and benefit and no visual object entering the left text safe area.

## Precise Extension Workflow

Use this when the user asks to extend/adapt an existing image into exact channel sizes, especially for Canva or ChatGPT image-extension workflows.

- Never distort the source image. Do not scale width and height independently unless the user explicitly allows stretching.
- Prefer Codex producing each target size one by one instead of generating one master and resizing it mechanically. The goal is exact dimensions plus stable element placement.
- If Codex/local extension output is visually poor, use GPT Image 2 as the fallback for image/background extension, then re-check or manually overlay typography. Do not let the fallback generate final Chinese text or fake logos.
- Keep the priority order fixed: brand/logo -> headline -> benefit amount -> CTA -> activity time -> mascot/product/scene.
- Preserve the recognizable source layout when possible: logo top-left, large title/benefit on the left, CTA below, mascot/product cluster on the right.
- For `720x180`, do not preserve a large KV by squeezing it. Rebuild with the `720x180 Memory Layout v1.1`: left-aligned text stack and simplified right-side visual cluster.
- For `550x628`, use a card/popup hierarchy with big benefit and CTA; place product/scene lower or right-lower.
- For `344x456`, simplify strongly: one headline, one benefit, one CTA, compact brand exposure.
- For `900x900`, use a square social/card composition with richer scene and more breathing room, but keep the benefit dominant.
- For `750x300`, follow a wide banner layout and keep brand/headline/benefit/CTA on the left with product/IP on the right.
- For `702x160`, use the fewest elements: headline, benefit, CTA, one right-side visual anchor. Crop or simplify secondary decoration before reducing legibility.
- For `702x180`, keep headline + benefit + CTA readable; include activity time only if it remains clean at small size.
- For `702x180 radius 20`, deliver a transparent-corner PNG or an explicitly rounded version; do not just note the radius in text.
- For `702x200`, preserve more vertical breathing room and keep the bottom time strip when available.
- For `342x220`, treat it as a small card: prioritize brand, benefit, CTA, and one visual object; remove secondary text unless required.
- For `750px` landing-page long images, build a vertical story: top KV -> coupon/benefit section -> usage guide/CTA -> activity details/rules. Height is flexible and should follow content, not a fixed banner crop.
- If extending with generative tools, prompt for outward/background continuation and copy-safe areas, then place or verify typography separately. Do not rely on generated Chinese text.
- After export, verify pixel dimensions and scan at actual size for: no squashing, readable `8元`/benefit, visible CTA, no cut-off core face/product, and consistent campaign identity across sizes.

## Size Recipes

Apply these default recipes:

| Size | Use | Layout Recipe |
| --- | --- | --- |
| `550*628` | square-ish card/popup | logo top, big benefit centered, scene subtitle below, product/decoration bottom, CTA near bottom center |
| `344*456` | small homepage ad card | compact logo, one headline, big benefit, CTA, one simplified visual object |
| `900*900` | square social/card asset | richer scene, centered or left-weighted benefit, clear CTA, product/IP with more breathing room |
| `750*292` | standard wide banner | logo top-left, headline and benefit left, CTA below, mascot/product right, curved band or gradient background |
| `750*300` | homepage wide banner | same as standard wide banner; keep all required ad elements and avoid over-cropping |
| `702*240` | medium app banner | keep headline + benefit + CTA, crop right visual tighter, reduce decoration |
| `702*200` | compact app banner | benefit becomes the anchor, use one product cluster, no long activity time unless required |
| `702*180` | low-height card | logo + headline + benefit/CTA only; time can be 12-16px if legally required |
| `702*180 r20` | rounded low-height card | same as `702*180`, export with 20px rounded corners and transparent outer corners |
| `702*160` | tight list banner | one-line headline, one-line benefit, small CTA, one cropped visual object |
| `342*220` | smallest homepage card | brand + benefit + CTA first, single cropped visual, omit nonessential time/details |
| `720*180` | approved horizontal module/share memory style | left-aligned logo + headline + benefit/GO pill, simplified right-side visual cluster, no mechanical crop/squash |
| `750*w long` | landing-page long image | width 750, height flexible; top KV, coupon section, usage guide, activity rules |

If the user provides other sizes, adapt by preserving this order: brand -> headline -> benefit -> CTA -> time -> decorative visual.

## Prompt Rules

For the recommended direction, write a prompt that separates image generation from final typography. Most image models should not render final Chinese text. Ask for a clean composition with copy-safe areas, then specify the text overlay separately.

Include:

- `画面生成 Prompt`: subject, scene, composition, palette, lighting, material, right-side visual objects, background style, aspect ratio.
- `文字叠加`: exact logo/headline/benefit/CTA/time and approximate placement.
- `负向 Prompt`: no illegible Chinese text, no fake logos, no watermark, no clutter, no distorted people/food, no off-brand colors, no low-resolution artifacts.

If the user asks to create or update assets in Figma, use the Figma workflow after producing the brief. Do not call Figma tools unless a Figma file/action is explicitly requested.

## Output Template

Use this compact structure for operations:

```markdown
## 快速判断
- 活动类型：
- 推荐主策略：
- 核心信息优先级：
- 从参考稿继承：
- 本次需要变化：

## 3个视觉方向
### 方向1｜强权益直给
- 适用场景：
- 主视觉：
- 文案层级：
- 色彩：
- 风险：
- 快速修正：

### 方向2｜场景食光
- 适用场景：
- 主视觉：
- 文案层级：
- 色彩：
- 风险：
- 快速修正：

### 方向3｜节日氛围
- 适用场景：
- 主视觉：
- 文案层级：
- 色彩：
- 风险：
- 快速修正：

## 推荐方案
- 推荐方向：
- 推荐理由：
- 首屏三秒识别：
- 设计执行要点：

## 主视觉 Prompt
### 画面生成 Prompt

### 文字叠加
- Logo：
- 主标题：
- 权益：
- CTA：
- 时间：

### 负向 Prompt

## 多尺寸延展
| 尺寸 | 保留信息 | 构图变化 | 删除/弱化 | 注意事项 |
| --- | --- | --- | --- | --- |

## 运营下单清单
- 活动名称：
- 权益数字：
- 使用门槛：
- 活动时间：
- CTA：
- 合作品牌露出：
- 需要尺寸：
- 审核风险：

## 设计质检
- 3秒内能否读到权益数字：
- CTA是否明显且不抢主标题：
- 小尺寸是否仍能读清品牌与权益：
- 右侧商品/IP是否遮挡文案：
- 节日元素是否服务主题而非堆素材：
- 是否存在模型生成假字、假logo、水印：
- 多尺寸是否保持同一活动识别：
```
