---
title: 网站搬家不掉排名的 301 跳转清单
description: 网站搬家（换域名、改网址结构、改版）要不掉排名，关键在一对一的 301 跳转对照表与搬家后 90 天的监控。本文提供搬家前、当天、搬家后三阶段共 20 项检查清单。
target_keyword: 301 跳转 seo
intent: informational
cluster: On-page & 技术 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-17
date_updated: 2026-12-17
enhanced: true
translations:
  zh-hant: 301-redirect-checklist
  en: 301-redirect-checklist
---
# 网站搬家不掉排名的 301 跳转清单

**网站搬家不掉排名的核心只有一条：每一个旧网址都要 301 跳转到「内容对应」的新网址，一对一、单跳、永久。** 其余工作都是围绕这条的准备与验证。照本文三阶段共 20 项清单执行，能把搬家造成的流量波动降到最低。

## 先搞清楚：你的「搬家」是哪一种？

301 清单适用于四种情境，风险由低到高：

1. **HTTP 改 HTTPS**：风险最低，规则单纯。
2. **改网址结构**（例如网址拿掉日期）：风险中，对照表最容易出错。
3. **换域名**：风险高，牵涉 GSC 网址变更工具。
4. **换域名＋改版＋改结构同时做**：风险最高——**能拆开就拆开**，一次只变一个变量，出问题才知道是谁造成的。这条原则到 2026 年依然是搬家事故的第一大教训。

即使一切做对，搬家期间排名出现暂时波动也属正常——[Google 搬家文档](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)明确提醒要预期这种暂时波动；本文不给固定的百分比，因为官方并未提供。

## 搬家前：对照表就是一切（8 项）

1. 导出全站网址清单：爬虫全爬一次＋GSC 效果报告＋sitemap，三个来源并集。
2. 建立**一对一对照表**：旧网址 → 新网址，一行一条，存成电子表格。
3. 找出「新站没有对应页」的旧网址：跳转到最相关的上层页，**不要全部丢首页**——[Google 建议](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)不要把许多旧网址跳转到单一不相关的目的地（例如新站首页）。
4. 对照表先在测试环境验证：抽 50 条实测响应码是不是 301（不是 302、不是 200）。
5. 确认**单跳**：旧 A → 新 B 一步到位，不要 A→B→C 链式跳转。
6. 记下基准数据：搬家前 30 天的曝光、点击、前 50 名关键词，没有基准就无法判断「掉了没」。
7. 内部链接改写计划：站内链接直接指新网址，不要靠 301 撑。
8. 挑流量低的时段与月份执行，避开商业旺季。

## 搬家当天（5 项）

- 部署 301 规则，全站抽验（含首页、高流量页、带参数网址）。
- 更新 sitemap 为新网址并重新提交 GSC。
- 换域名者：在 GSC 使用「网址变更」工具通知 Google（[官方说明](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)：适用于域名或子域名变更）。
- 检查 robots.txt 没有意外封锁新站（测试站的 Disallow 忘了拿掉是经典事故）。
- canonical、hreflang、Schema 内的网址全部改指新址。

## 搬家后 90 天：监控与收尾（7 项）

| 时间点 | 检查项目 |
|---|---|
| 第 1–7 天 | GSC 覆盖范围有无 404 暴增；服务器日志确认爬虫在爬新址 |
| 第 2–4 周 | 旧网址收录数应下降、新网址上升；补漏网的 301 |
| 第 1–3 个月 | 对照基准数据；联系高价值外链来源改连新址 |

301 规则至少保留 1 年，[Google 建议](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)「尽可能长期保留，一般至少 1 年」——外部链接和用户书签不会自己更新。

## 参考资料

- [Site moves with URL changes](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)（Google Search Central，2026）
- [Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)（Google Search Central，2026）

## 常见问题（FAQ）

**Q1：301 会流失权重吗？**
[Google 的跳转文档](https://developers.google.com/search/docs/crawling-indexing/301-redirects)没有指出 301 会折损排名，只说明 301 代表永久搬移、新的跳转目标会显示在搜索结果中。实务上排名波动的主因通常是对照表错误与内容改动，这是我们的经验判断，而非官方数据。

**Q2：302 和 301 差在哪？搬家能用 302 吗？**
302 是临时跳转；依[Google 文档](https://developers.google.com/search/docs/crawling-indexing/301-redirects)，临时跳转会在搜索结果中保留来源页，永久跳转则显示新目标。永久搬家一律用 301（或 308）。

**Q3：旧域名要续费多久？**
只要还有外链指向旧域名，就继续续费并保留 301。一般建议至少 1 年，高外链网站建议永久保留。

**Q4：搬家后排名掉了，怎么判断是不是 301 出问题？**
三步排查：抽验掉排名页面的旧网址响应码是否 301 且单跳；GSC 看新网址有没有被收录；比对新旧页内容是否大幅改动。九成问题出在对照表漏了或内容变了。

---

搬家是技术 SEO 里少数「做错一次、修复半年」的操作，值得用清单逐项打勾。搬家常和网址规划一起发生，可搭配网址结构与网站架构的规划与理解 crawl budget 是什么。搬家后的新页面发布前，别忘了用 GeoSeoToday 的免费 [GEO 就绪度检测器](/zh-hans/geo/) 顺手体检一轮。
