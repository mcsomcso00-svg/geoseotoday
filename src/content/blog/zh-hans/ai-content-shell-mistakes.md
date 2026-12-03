---
title: AI 内容常见错误：article-shaped shell 空壳文
description: 空壳文（article-shaped shell）是 AI 内容最大的隐形杀手：结构完整、文字流畅，却没有任何一句话值得引用。本文列出空壳文的 6 个特征、成因，以及每篇发布前的除壳检查法。
target_keyword: ai 内容 错误
intent: informational
cluster: AI 内容产线（群集 2）
author: GeoSeoToday
date_published: 2026-07-12
date_updated: 2026-12-03
enhanced: true
translations:
  zh-hant: ai-content-shell-mistakes
  en: ai-content-shell-mistakes
---
# AI 内容常见错误：article-shaped shell 空壳文

**空壳文（article-shaped shell）指「长得像文章的壳」：标题、段落、结论一应俱全，文字流畅无错，却不含任何具体数据、第一手经验或可执行的答案——读者读完什么也带不走。** 这是 AI 内容最大宗的错误，比水印问题更普遍：水印影响的是收录，空壳影响的是你整个站的存在价值。

## 空壳文为什么是 AI 时代的默认产物

AI 模型的训练目标是「生成看起来对的文字」，所以一句话的 prompt（「帮我写一篇关于 X 的文章」）得到的必然是：所有公开信息的平均值，套上标准文章格式。它不会错，也不会有用——因为**每个竞争对手用同一个模型，拿到的是几乎同一篇**。

这件事可能有站级后果。Google 的排名系统主要以页面为单位，但也会用站级信号与分类器理解页面（[排名系统指南](https://developers.google.com/search/docs/appearance/ranking-systems-guide)）；2024 年 3 月起更把「规模化内容滥用」明文列入垃圾政策，并点名「用生成式 AI 大量产页却没有为用户增加价值」（[垃圾内容政策](https://developers.google.com/search/docs/essentials/spam-policies)）。至于 AI 引擎（ChatGPT、Perplexity）如何挑引用来源，各家没有公开完整规则；我们的观察是它们倾向引用有具体信息的段落。一个站累积几十篇空壳，会不会拖累好文章，Google 没有公开数字，这里是风险判断而非官方结论。

## 空壳文的 6 个特征（对照自检）

1. **零具体数字**：通篇「大幅提升」「显著改善」，没有一个百分比、价格、日期。
2. **可替换性测试失败**：把文中的主题词换成别的词，文章居然还通顺——代表内容跟主题根本没咬合。
3. **空话开场与空话收尾**：「在当今数字时代…」开头，「总而言之，这是值得重视的议题」结尾。
4. **没有立场**：每个方法都「各有优缺点，视情况而定」，不敢给任何明确建议。
5. **FAQ 是猜的**：问题不是真实用户问过的，答案在正文早就讲过一遍。
6. **一句话讲不出这页的工作**：问「这篇替谁解决什么问题」，答不出来。

命中 3 条以上，就是空壳。

## 空壳的成因：省掉了产线的头尾

空壳文不是模型的错，是产线的错。Google 对 AI 内容的立场也一致：重点是质量与是否为用户增加价值，而不是用不用 AI（[Google 的生成式 AI 内容指引](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)）。对照完整产线就看得出来省了哪里：

| 产线环节 | 完整做法 | 空壳做法 |
|---|---|---|
| 选题 | 意图矩阵：每篇绑一个真实微意图 | 关键字清单直接开写 |
| 大纲 | 分析模型读 SERP 产语义大纲＋数据点 | 没有大纲，一句话 prompt |
| 成文 | 写作模型按大纲成文（与分析模型不同） | 单一模型直出 |
| 终审 | 真人查证数据、注入第一手经验、删空话 | 直接发布 |

省掉头（选题与大纲）产出的是「没有工作的页面」；省掉尾（终审）产出的是「没有增量的文字」。两头都省，就是标准空壳。

## 除壳三步：发布前的最低标准

1. **注入至少 3 个具体事实**：数字、价格区间、规格限制、实测结果——AI 引擎引用事实，不引用形容词。
2. **加一段只有你写得出来的内容**：自己的案例、客户真的问过的问题、你踩过的坑。判准：「竞争对手用同一个 AI 生得出这段吗？」
3. **通过工具验收**：用结构检测工具打分（答案优先开头、数据点、FAQ、内链），低于门槛退回。本站的门槛是 75 分。

三步做完大约多花 30 分钟，却是「可发布」与「内容负债」的分界。

## 已经发了一堆空壳怎么办

不用全删。每季用 GSC 拉出 90 天零点击页面，三选一处理：意图对但内容空 → 按除壳三步补料；多篇空壳打同一意图 → 并成一篇后 301；意图根本不存在 → 删除。

## 参考资料

- [Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies)（Google 搜索中心）
- [Google Search's guidance on using generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)（Google 搜索中心）
- [A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide)（Google 搜索中心）

## 常见问题（FAQ）

**Q1：文章写得很长，还会是空壳吗？**
会，而且长空壳更常见——AI 最擅长把 500 字的信息量摊成 3,000 字。空壳的判准是信息增量，不是字数；一篇 1,200 字、含 5 个具体数据与一个实测案例的文章，胜过 3,000 字的平均值重组。

**Q2：空壳文会被 Google 惩罚吗？**
单篇通常不会被「惩罚」，它只是沉底：不被引用、没有点击。危险在累积——站上空壳比例过高，可能被站级信号判为低价值而拖累全站（helpful content 已并入核心排名系统，Google 未公开具体门槛），这比单页问题更难救。

**Q3：怎么快速筛查全站有没有空壳？**
两个信号交叉：GSC 里发布超过 90 天、曝光极低或零点击的页面；再抽查这些页面是否命中本文 6 特征中的 3 条以上。两者都中的页面优先处理。

**Q4：用更好的模型能避免空壳吗？**
能改善文笔，不能解决本质。空壳的根因是「没有输入独有信息」——再强的模型也变不出你的第一手经验。解法在产线（大纲＋终审），不在模型。

---

「不发空壳」是 GeoSeoToday 产线的底线，也是 [GEO 就绪度检测器](/zh-hans/geo/) 的设计目的——它检查的答案优先、数据密度、结构完整性，正是空壳文最缺的东西。想看同源的、会挡住 AI 引用你的错误，读〈[7 个最常见的 GEO 错误](/zh-hans/blog/geo-common-mistakes/)〉，或浏览完整[博客](/zh-hans/blog/)。
