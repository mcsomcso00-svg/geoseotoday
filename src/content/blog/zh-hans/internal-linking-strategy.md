---
title: 内部链接策略：把权重灌进赚钱页
description: 内部链接是你唯一能完全控制的权重分配工具。本文解释农文→支柱页→转换页的灌权重模型、微上下文链接写法、锚文本原则，以及最常见的权重漏水点与修法。
target_keyword: 内部链接 策略
intent: informational
cluster: On-page & 技术 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-14
date_updated: 2026-12-10
enhanced: true
translations:
  zh-hant: internal-linking-strategy
  en: internal-linking-strategy
---
# 内部链接策略：把权重灌进赚钱页

**内部链接策略的核心是「方向性」：让大量信息型文章（农文）的权重，沿着设计好的链接路径，集中灌进少数负责转换的赚钱页（Boss 页／服务页）。** 外链你只能争取，内部链接你可以 100% 控制——它是多数网站最被浪费的排名资源。

## 为什么内部链接这么重要？

三个原因（发现与语义信号有 Google 官方文档支持；权重传递是业界通用的 PageRank 模型，Google 文档并未逐项量化）：

1. **发现**：Google [使用链接来发现要抓取的新页面](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)，并建议每个你在意的页面都至少有一个来自站内其他页面的链接。没有内部链接的「孤儿页」较难被发现，也可能停在[「Discovered - currently not indexed」](https://support.google.com/webmasters/answer/7440203)之类的状态。
2. **权重传递**：PageRank 沿着链接流动。一页获得的内部链接越多、来源页越强，它分到的权重越高。
3. **语义信号**：[锚文本告诉 Google 与用户「被链接的那页在讲什么」](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)。这是你能直接写给算法看的关键词信号。

一个常见的业界经验（非 Google 官方数据，结果因站而异）：把一页从「站内 0 个内部链接」提升到「10 个来自相关文章的链接」，在中低竞争关键词上有时能在 1–2 个月内看到排名前移——不花一毛外链预算。

## 灌权重模型：三层金字塔

把网站页面分成三层，链接永远**由下往上灌**：

| 层级 | 角色 | 数量 | 链接方向 |
|---|---|---|---|
| Layer 3：农文 | 长尾信息文，吸曝光、洗主题覆盖度 | 最多（数十到数百篇） | 连到同集群农文＋该集群支柱页 |
| Layer 2：支柱页 | 集群总整理，承接农文权重 | 每集群 1 篇 | 连到集群内所有农文＋Boss 页 |
| Layer 1：Boss 页 | 服务／转换页，赚钱的地方 | 全站个位数 | 几乎只收不发（收权重） |

农文本身不需要排名很好——它们的任务是各自抓一点长尾曝光，然后**把权重和主题相关性签名统一交给支柱页与 Boss 页**。主题集群的规划方法见〈主题集群怎么规划〉。

## 微上下文链接：最有效的链接写法

不是把链接堆在侧栏或页脚——**正文段落中、有上下文包裹的链接**权重与语义价值最高。实作模板：

> 在文章结尾（或相关段落）用 2–3 句话自然带出目标页解决的问题，再放链接。例：「找出这些页面之后，下一步是逐页决定去留——完整的判断流程我们整理在〈0 点击页面该合并、删除还是补料〉。」

三个原则：

1. **每篇农文至少 3 条站内链接**：1 条到支柱页、1–2 条到同集群相关农文。
2. **链接放在读者「刚好需要它」的位置**，不是硬塞。
3. **同一页对同一目标通常放一条最自然的链接就够**——Google 文档没有说明同页多条链接如何计算锚文本，所以不要靠重复链接取巧。

## 锚文本怎么写？

站内锚文本比外链锚文本风险低得多，可以放心使用关键词，但[仍应写得恰当、让人一看就懂被链接页的内容](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)，并保持多样化：

- **主用**：目标页的核心关键词或标题（例：「内容负债是什么」）。
- **搭配**：语义变体与长尾（例：「90 天 0 点击页面的处理方式」）。
- **避免**：整站用一模一样的锚文本、或「点这里」「更多」这种零信息锚。

## 最常见的四个权重漏水点

1. **孤儿页**：发了文没人连它。每发一篇新文，回头从 2–3 篇旧文加链接进来。
2. **权重灌错方向**：Boss 页大量往外连、农文之间互不相连。记住方向：下往上。
3. **依赖标签页／分类页当枢纽**：自动生成的标签页通常是薄内容，用手写的支柱页取代它的枢纽角色。
4. **旧 URL 的链接没更新**：合并或搬家后，站内链接还指向 301 旧址——直接改连新址，别让权重过转址折损。

## 实作节奏：每月一次链接巡检

1. 用爬虫工具（Screaming Frog 免费版可爬 500 URL）列出每页的内部链接数（inlinks）。
2. 找出 inlinks = 0 或 1 的重要页面，补链接。
3. 检查 Boss 页的 inlinks 是否为全站最高群之一——不是的话，代表灌权重模型没有落实。
4. 新发布的文章确认：发出至少 3 条、收到至少 2 条。

## 参考资料

- [Link best practices for Google](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)（Google Search Central）
- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)（Google Search Central）
- [Qualify your outbound links to Google](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)（Google Search Central）
- [Page indexing report](https://support.google.com/webmasters/answer/7440203)（Google Search Console Help）

## 常见问题（FAQ）

**Q1：一页放几条内部链接算太多？**
没有官方上限，原则是「每条都对读者有用」。一篇 1,500 字文章放 3–8 条正文链接很正常；放 50 条就是稀释——每条链接分到的权重是递减的。

**Q2：面包屑（breadcrumb）算内部链接策略的一部分吗？**
算，而且值得做：它给每一页稳定的层级信号，配合 BreadcrumbList Schema 还能出现在搜索结果。但面包屑是地基，正文的微上下文链接才是灌权重主力。

**Q3：nofollow 可以用来控制站内权重流向吗？**
不建议。Google 说明 [nofollow](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) 只是表示不想与被链接页产生关联、一般不会跟随该链接，而且该页仍可能经由 sitemap 或其他网站被抓取到；文档对站内页面建议的做法是用 robots.txt disallow 来阻止抓取。文档没有说 nofollow 的权重会如何重新分配，所以别把它当作站内权重调节器。想让某页不吃权重，最简单的做法是不要连它。

**Q4：内部链接对 GEO（AI 引用）有帮助吗？**
可能有间接帮助（这是推论，非官方说法）：清楚的集群链接结构让爬虫与读者更容易理解你的主题范围；支柱页被引用时，整个集群的可信度可能受益。

---

GeoSeoToday的整站架构就是照这套三层模型搭的——你现在读的这篇农文，正在把权重灌向支柱页〈On-page & 技术 SEO 完整指南〉。想确认你的文章结构是否同时满足 AI 引用条件，可以用 [GEO 就绪度检测器](/zh-hans/geo/) 快速打分，也建议搭配〈内容负债是什么〉先清掉不值得连的页面。
