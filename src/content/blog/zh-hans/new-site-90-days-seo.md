---
title: 新站前 90 天 SEO 该做什么（清单）
description: 新网站上线前 90 天的 SEO 行动清单：第 1–30 天打技术地基与 GSC 设置，第 31–60 天建第一个主题集群，第 61–90 天补内部链接与核对数据。照做能避开新站最常见的五个致命错误。
target_keyword: 新站 seo
intent: informational
cluster: On-page & 技术 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-17
date_updated: 2026-12-31
enhanced: true
translations:
  zh-hant: new-site-90-days-seo
  en: new-site-90-days-seo
---
# 新站前 90 天 SEO 该做什么（清单）

**新站前 90 天的 SEO 只做三件事：第 1–30 天把技术地基与追踪设好，第 31–60 天发出第一个主题集群的 10 篇文章，第 61–90 天接内部链接并用数据核对。** 不要在这 90 天买外链、不要追排名——新站期的目标是「被完整收录＋建立主题信号」。

## 先接受一个事实：前 90 天几乎不会有排名

新站没有历史、没有外链、没有品牌搜索，Google 需要时间观察你。Google 官方表示（[SEO 入门指南](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)）调整的效果可能数小时到数个月才显现，建议等几周再评估；实务上新站常需数个月才有稳定的自然流量，这不是你做错了什么，是机制如此。所以 90 天清单的设计逻辑是：**把所有「一次做对就不用重做」的事情做完**，让第 4 个月起的内容火力不被技术债拖累。

## 第 1–30 天：技术地基（做错要重做的都在这）

1. **网址结构定案**：语言目录（`/zh-hans/`）、内容目录（`/blog/`）、小写、连字号、不带日期。上线后改网址结构等于搬家。
2. **HTTPS＋单一标准域名**：www 或非 www 择一，另一个 301 过去（[Google 建议](https://developers.google.com/search/docs/crawling-indexing/301-redirects)选定一个偏好网址并用跳转导向它）。
3. **GSC＋Sitemap**：提交 Search Console、上传 sitemap.xml（Google 说明 [sitemap 并非必要](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)，但有助于让它知道你在意的网址），GSC 是你前 90 天最可信的数据来源。
4. **robots.txt 检查**：确认没挡 Googlebot，也确认没误挡 OAI-SearchBot、PerplexityBot 这类搜索型 AI 爬虫（挡 OAI-SearchBot 的网站[不会出现在 ChatGPT 搜索答案](https://developers.openai.com/api/docs/bots)；GPTBot 则是训练用，是否开放依你的政策，[Perplexity 的说明见此](https://docs.perplexity.ai/guides/bots)）。另外注意 robots.txt [不是把页面挡出 Google 的机制](https://developers.google.com/search/docs/crawling-indexing/robots/intro)，要用 noindex。2026 年的新站从第一天就该同时做 SEO 和 GEO。
5. **基本 Schema**：全站 Organization＋文章页 Article，把「这是谁的网站」讲清楚。
6. **速度底线**：Core Web Vitals 及格即可，不要在流量还是 0 的时候花两周调 LCP。

## 第 31–60 天：发出第一个集群

- 用意图矩阵选定**一个**主题集群，展开 10–15 个子题。
- 每周发 2–3 篇、稳定节奏，比一次灌 15 篇好——稳定发文本身就是质量信号。
- 每篇遵守：答案优先开头、至少 5 个具体数据、3 个以上 H2、文末 FAQ。
- **只做一个集群**。新站最常见的死法是五个主题各发 3 篇，每个都薄。

## 第 61–90 天：链接、支柱页、核对

- 上线支柱页，把已发的子文章全部接上双向内部链接。
- 检查 GSC 覆盖范围报告：发了 20 页，收录不到 15 页就要查原因（重复、质量、抓取问题）。
- 记录基准数据：曝光、点击、收录页数，当作第 4–6 个月的对照组。

## 前 90 天「不要做」清单

| 不要做 | 原因 |
|---|---|
| 买外链 | 新站外链突增是最显眼的操纵信号 |
| 每天查排名 | 前 90 天排名剧烈波动，查了只会焦虑 |
| 同时开多语言 | 单语言先跑通，繁简英同开会把资源摊薄三倍 |
| 大量 AI 产文不审稿 | 新站没有信任额度，空壳文的伤害是加倍的 |

## 参考资料

- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)（Google Search Central）
- [Introduction to robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro)（Google Search Central）
- [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)（Google Search Central）
- [Overview of OpenAI Crawlers](https://developers.openai.com/api/docs/bots)（OpenAI）
- [Perplexity Crawlers](https://docs.perplexity.ai/guides/bots)（Perplexity）

## 常见问题（FAQ）

**Q1：90 天内完全不能碰外链吗？**
自然发生的不用挡（别人主动连你），主动去「建」的先缓。顶多做基本的目录与社群个人资料链接，把重心放在内容。

**Q2：第 90 天结束时，怎样算及格？**
三个指标：发文 15–20 篇且收录率 8 成以上、GSC 曝光曲线开始爬升（哪怕绝对值很小）、至少一个集群含支柱页完整上线。

**Q3：新站该先做 SEO 还是 GEO？**
同时做，因为做法重叠 8 成：结构化内容、具体数据、实体清晰。差别只在多检查 AI 爬虫访问与答案优先写法，边际成本极低。

**Q4：预算有限，前 90 天最值得花钱的是什么？**
内容质量。工具用免费的就够（GSC＋免费检测器），钱留给「把 10 篇文章写到真的有料」。

---

这份清单的每一项，GeoSeoToday都在自己的站上照做过一轮。发文前的质量关卡可以直接用免费的 [GEO 就绪度检测器](/zh-hans/geo/) 把关；更完整的主题集群与内部链接打法，可浏览[博客](/zh-hans/blog/)里的技术 SEO 系列，把这 90 天接续成第 4 个月的动能。
