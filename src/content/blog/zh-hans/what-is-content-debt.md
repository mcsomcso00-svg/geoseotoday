---
title: 内容负债是什么？90 天 0 点击页面正在拖垮你
description: 内容负债指网站上长期没有带来点击、却持续消耗爬取资源与稀释站内权重的页面。本文定义内容负债、解释它如何拖垮整站排名，并给出「先修 30 页再新增」的处理顺序。
target_keyword: 内容负债
intent: informational
cluster: On-page & 技术 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-13
date_updated: 2026-12-10
enhanced: true
---
# 内容负债是什么？90 天 0 点击页面正在拖垮你

**内容负债（content debt）是指网站上「已发布、但长期不产生点击或转化」的页面——最典型的判定标准是 90 天内自然搜索 0 点击。** 这些页面不是中性的存在：它们消耗 crawl budget、稀释站内权重、拉低 Google 对整个域名的质量评价。

## 为什么「放着不管」比你想的更贵

很多站长的直觉是：「这些页面又没害处，放着说不定哪天会有流量。」实务上刚好相反。Google 在官方文档（Search Central 的 [crawl budget 说明](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)）指出，花在不该爬的 URL（重复页、已移除页、不重要页、soft 404 等）上的爬取时间是浪费，可能让网站其他部分没被探索。要注意的是，该文档是写给大型网站的进阶指南（约 1 万页以上且每日更新，或大量 URL 处于「Discovered - currently not indexed」），小型站通常不必担心 crawl budget 本身。至于点击分布，依我们的经验，多数内容网站的少数页面贡献了绝大多数自然点击，长尾页面近乎零（这是经验观察，不是官方统计，各站不同）。

当一个站有 500 页、其中 300 页 90 天 0 点击时，Google 看到的是一个「大部分内容没人需要」的网站。这会影响三件事：

1. **爬取排程**：（对大型站较明显）Googlebot 把时间花在爬没人看的旧页，新文章可能排队等索引。
2. **权重分配**：内部链接把 PageRank 平均洒进一堆死页，赚钱页分到的变少。
3. **整站质量信号**：Google 说明 helpful content system 已在 2024 年 3 月[并入核心排名系统](https://developers.google.com/search/docs/appearance/ranking-systems-guide)，并表示排名也会使用整站层级的信号与分类器；因此一批空壳页可能拖累好页面（拖累幅度没有官方数字）。

## 内容负债的四种常见型态

| 型态 | 特征 | 常见来源 |
|---|---|---|
| 空壳文 | 有标题、有段落结构，但没有任何具体信息 | AI 批量产文未经人工补料 |
| 重复／蚕食页 | 多篇文章打同一个关键词，互相抢排名 | 没有主题群集规划就乱写 |
| 过期内容 | 讲的活动、价格、版本早已失效 | 新闻式、促销式文章 |
| 孤儿页 | 站内没有任何链接指向它 | 改版后遗留、标签页、测试页 |

## 怎么判定一页是不是内容负债？

用 Google Search Console 的成效报表即可，不需要付费工具：

1. 打开 **成效 → 搜索结果**，日期设「过去 3 个月」。
2. 切到「网页」分页，按点击数由小到大排序。
3. 点击 = 0 且曝光极低（例如 < 50）的页面，就是第一批嫌疑犯。
4. 再对照 **索引 → 网页** 报表里的「Crawled - currently not indexed」与「Discovered - currently not indexed」——出现在这两区的页面，依 [Google 的说明](https://support.google.com/webmasters/answer/7440203)，前者是「已抓取但未索引」、后者是「已知道但尚未抓取」；这种状态很常见，不一定是问题，但出现在你重要页面上就值得检查。

详细的三步骤操作流程，见 GSC 三个地方揪出内容负债一文。

## 找到之后怎么办？三选一

每一页 0 点击页面，只有三条路：

- **合并**：主题有价值但内容太薄、或和其他页重复 → 并入主题页或支柱页，原网址 301 跳转过去。
- **移除**：主题本身就没人搜、也没有转化价值 → 直接删除（回 410 或 404），并清掉指向它的内部链接。
- **补真材料**：主题对、意图对，只是内容空 → 补上真实案例、价格区间、规格限制、客户实际会问的问题，让它从空壳变成有血有肉。

决策流程与每条路的操作细节，见「0 点击页面该合并、删除还是补料？」一文。

## 「先修最碍事的 30 页，再新增内容」

这是处理内容负债最重要的顺序原则。多数人发现流量停滞时的反射动作是「再多写一点」，结果是往一个漏水的桶子里加水。正确做法：

1. 从 GSC 导出 90 天 0 点击页面清单。
2. 按「曝光量 × 主题重要性」排序，挑出**最碍事的 30 页**——通常是曝光有一点但点击挂零、又刚好卡在你重要关键词上的页面。
3. 这 30 页逐一执行合并／移除／补料。
4. 处理完、观察 2–4 周索引与排名变化后，才开始新增内容。

每季重跑一次这个循环，内容负债就不会再堆积。

## 参考资料

- [Managing crawl budget for large sites](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)（Google Search Central）
- [A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide)（Google Search Central）
- [Page indexing report](https://support.google.com/webmasters/answer/7440203)（Google Search Console Help）

## 常见问题（FAQ）

**Q1：删掉一堆页面，网站规模变小，排名会不会反而掉？**
不会因为「页数变少」而掉。Google 评估的是质量而非数量；依业界经验，大规模剪枝（content pruning）后，剩余页面的排名有时会上升（无官方保证，也因站而异）。前提是删的确实是没流量、没外链、没转化的页。

**Q2：90 天 0 点击是绝对标准吗？**
不是，它是一个实用的起点门槛。季节性内容（例如报税、节庆）要拉长观察窗口到一年；刚发布不满 90 天的新文章也不算负债。

**Q3：页面有曝光但 0 点击，算内容负债吗？**
算「轻度负债」，但处理方式不同——有曝光代表 Google 认得这页的主题，问题多半出在标题与 meta description 不吸引人，先改写这两项再观察，不必急着删。

**Q4：内容负债和 GEO（AI 引用）有关系吗？**
可能有。这是我们的推论，并非官方数据：AI 引擎选择引用来源的机制未公开，但质量低落的空壳页无助于被引用；清负债对 SEO 与 GEO 都不会有坏处。

---

GeoSeoToday把「内容负债稽核」列为所有 SEO 健检的第一步——先止血，再进补。你可以用 [GEO 就绪度检测器](/zh-hans/geo/) 逐篇检查既有文章是否够格留下，整个群集的方法论则整理在「On-page & 技术 SEO 完整指南」一文。
