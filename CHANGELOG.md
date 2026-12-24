# Changelog

## 2026-12-24

- 2026-12-24 09:42｜Claude Opus 5.6｜cf.html 默认填写的物件名与金额换成虚构示例，计算逻辑不变。
- 2026-12-24 09:34｜Claude Opus 5.6｜vercel.json 全站加防嵌套响应头（仅允许本站自己嵌入）；cf.html 的 Chart.js 4.4.0 加完整性校验（integrity，已与 npm 官方包核对一致）。
- 2026-12-24 09:14｜Claude Opus 5.6｜删除无人引用的旧联系表单备份页 fly/contact_backup.html（页内仍有 Apps Script 提交地址，且可公开访问）。

## 2026-11-25

- 2026-11-25 21:21｜Claude Opus 5.5（assets/starfield.js 由 AI 池 Qwen3.8-27B 按规格编写，审查后退回返修 1 次）｜首页首屏背景改为 canvas 星空（藏青底、约一成金色星、鼠标视差、偶发流星；按面积 60–220 颗；光晕贴图预渲染；滚出视野/切走标签页即停）。系统开「减少动态效果」或不支持 canvas 时保留原照片。实测每帧 0.5ms（电脑）/0.08ms（手机 CPU 降 4 倍），60 帧；自动验收全绿，种错（滚走不停、照片照下）均报警。
- 2026-11-25 21:13｜Claude Opus 5.5（替换片段由 AI 池 Qwen3.8-27B 两台并行生成后审核）｜四个公开页加分享配图 og:image（img/og-image.jpg 1200×630）、og:site_name/locale、twitter:card；首页与会社概要加 RealEstateAgent 结构化数据（地址・电话・执照与会社概要原文一致）；sitemap.xml 去掉已跳转的 rental-form.html、更新 lastmod；首屏背景 8 张改用 img/hero/ 1280px WebP（2.9MB→1.8MB）；物件页「物件資料(PDF)」按钮加边框（btn-line）。自动验收全绿（种错验证会报警）、手机 390px 无横向溢出、原有 27 项测试通过。

## 2026-11-18

- 2026-11-18 10:59｜Claude Opus 5.5（土地概要表初稿由本机 Qwen3.8-27B 生成后审改）｜新增 v4（fly/flyer-maker-v4.html + fly/v4/，v3 不动）：表单最上方新增「物件属性」切换（区分マンション / 土地）。土地字段：面积（公簿/実測，坪数小数第2位截断）、権利・地目・地勢・舗装・接道・セットバック、建ぺい率・容積率・用途地域・高度地区・防火指定・都市計画・地区計画・計画道路・区画整理、水道・ガス・汚水・雑排水、現況・引渡時期、備考；税默认非課税。新增土地专用风格「土地概要表」（land.js / land.css），原 7 种风格在土地模式改用区画図、坪数、建ぺい率/容積率等措辞，主图优先外观。マンション模式输出不变。15 项测试通过（含种错验证）；8 种土地样张无溢出。

## 2026-11-15

- 2026-11-15｜Claude Opus 5.5｜v3 新增第七种风格「都心レジデンス」（residence）：左侧竖长主照片叠明朝体标题＋物件概要，售价横栏（所在地、最多两条交通）、核心卖点前 4 行配图标、照片格用照片说明当藏青标签、户型图与備考。公司栏内容不变，只换配色字体。12 项测试通过；オリオ渋谷实资料渲染无溢出。

## 2026-10-11

- Add independent Property Studio v3 for sales and investment flyers with four candidate compositions.
- Select photo subsets by role, caption, aspect ratio and primary-photo preference; adapt column widths to floorplan proportions.
- Add per-composition photo replacement, containment/crop positioning and zoom; protect full floorplans and support reversible white-border trimming.
- Add local JSON drafts, grouped input sections, A4 landscape printing and stale-data/overflow export checks.
- Add layout/financial/escaping regression tests. Keep private property test materials outside tracked source.

- 2026-10-11：v3 改为六套独立视觉风格，一键生成；JSON 按风格 ID 保存照片调整及选中风格，保留旧草稿导入。南池袋六风格 PDF 与 JSON 往返验证通过。

- 2026-10-11：重做四种独立页面结构（照片海报、杂志跨页、建筑图纸、销售广告），保留两种传统图面；南池袋改用 1219×1290 高清 間取り.png，更新 PDF 与自包含 JSON。

- 2026-10-11：v3 六种模板公司区左侧加入官网 logo-header.png，保持比例并为深色页脚提供白底；六版打印尺寸渲染验证通过。

- 2026-10-11：重排 v3 公司栏为 Logo / 公司资料 / TEL与FAX / 交易资料四区，放大字体。新增传真（官网核对03-5358-9296）和公司网站字段，随 JSON 保存复用。六版 A4 版面及公司栏溢出检查通过。

## 2026-10-19
- Close the public contact inquiry form and remove its submission script; retain phone, email, WeChat, and business hours.

## 2026-10-24
- Disable the remaining rental inquiry form and legacy inquiry pages, redirect them to contact details, and remove the homepage rental-form link. Backend Apps Script deployment must also be deactivated to reject direct submissions.
