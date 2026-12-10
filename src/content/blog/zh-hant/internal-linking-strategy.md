---
title: 內部連結策略：把權重灌進賺錢頁
description: 內部連結是你唯一能完全控制的權重分配工具。本文解釋農文→支柱頁→轉換頁的灌權重模型、微上下文連結寫法、錨文本原則，以及最常見的權重漏水點與修法。
target_keyword: 內部連結 策略
intent: informational
cluster: On-page & 技術 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-14
date_updated: 2026-12-10
enhanced: true
translations:
  zh-hans: internal-linking-strategy
  en: internal-linking-strategy
---
# 內部連結策略：把權重灌進賺錢頁

**內部連結策略的核心是「方向性」：讓大量資訊型文章（農文）的權重，沿著設計好的連結路徑，集中灌進少數負責轉換的賺錢頁（Boss 頁／服務頁）。** 外鏈你只能爭取，內部連結你可以 100% 控制——它是多數網站最被浪費的排名資源。

## 為什麼內部連結這麼重要？

三個原因（發現與語意訊號有 Google 官方文件支持；權重傳遞是業界通用的 PageRank 模型，Google 文件並未逐項量化）：

1. **發現**：Google [使用連結來發現要爬取的新頁面](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)，並建議每個你在意的頁面都至少有一個來自站內其他頁面的連結。沒有內部連結的「孤兒頁」較難被發現，也可能停在[「Discovered - currently not indexed」](https://support.google.com/webmasters/answer/7440203)之類的狀態。
2. **權重傳遞**：PageRank 沿著連結流動。一頁獲得的內部連結越多、來源頁越強，它分到的權重越高。
3. **語意訊號**：[錨文本告訴 Google 與使用者「被連結的那頁在講什麼」](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)。這是你能直接寫給演算法看的關鍵字訊號。

一個常見的業界經驗（非 Google 官方數據，結果因站而異）：把一頁從「站內 0 個內部連結」提升到「10 個來自相關文章的連結」，在中低競爭關鍵字上有時能在 1–2 個月內看到排名前移——不花一毛外鏈預算。

## 灌權重模型：三層金字塔

把網站頁面分成三層，連結永遠**由下往上灌**：

| 層級 | 角色 | 數量 | 連結方向 |
|---|---|---|---|
| Layer 3：農文 | 長尾資訊文，吸曝光、洗主題覆蓋度 | 最多（數十到數百篇） | 連到同群集農文＋該群集支柱頁 |
| Layer 2：支柱頁 | 群集總整理，承接農文權重 | 每群集 1 篇 | 連到群集內所有農文＋Boss 頁 |
| Layer 1：Boss 頁 | 服務／轉換頁，賺錢的地方 | 全站個位數 | 幾乎只收不發（收權重） |

農文本身不需要排名很好——它們的任務是各自抓一點長尾曝光，然後**把權重和主題相關性簽名統一交給支柱頁與 Boss 頁**。主題群集的規劃方法見〈[主題群集怎麼規劃](/zh-hant/blog/topic-cluster-planning/)〉。

## 微上下文連結：最有效的連結寫法

不是把連結堆在側欄或頁尾——**正文段落中、有上下文包裹的連結**權重與語意價值最高。實作模板：

> 在文章結尾（或相關段落）用 2–3 句話自然帶出目標頁解決的問題，再放連結。例：「找出這些頁面之後，下一步是逐頁決定去留——完整的判斷流程我們整理在〈0 點擊頁面該合併、刪除還是補料〉。」

三個原則：

1. **每篇農文至少 3 條站內連結**：1 條到支柱頁、1–2 條到同群集相關農文。
2. **連結放在讀者「剛好需要它」的位置**，不是硬塞。
3. **同一頁對同一目標通常放一條最自然的連結就夠**——Google 文件沒有說明同頁多條連結如何計算錨文本，所以不要靠重複連結取巧。

## 錨文本怎麼寫？

站內錨文本比外鏈錨文本風險低得多，可以放心使用關鍵字，但[仍應寫得恰當、讓人一看就懂被連結頁的內容](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)，並保持多樣化：

- **主用**：目標頁的核心關鍵字或標題（例：「內容負債是什麼」）。
- **搭配**：語意變體與長尾（例：「90 天 0 點擊頁面的處理方式」）。
- **避免**：整站用一模一樣的錨文本、或「點這裡」「更多」這種零資訊錨。

## 最常見的四個權重漏水點

1. **孤兒頁**：發了文沒人連它。每發一篇新文，回頭從 2–3 篇舊文加連結進來。
2. **權重灌錯方向**：Boss 頁大量往外連、農文之間互不相連。記住方向：下往上。
3. **依賴標籤頁／分類頁當樞紐**：自動生成的標籤頁通常是薄內容，用手寫的支柱頁取代它的樞紐角色。
4. **舊 URL 的連結沒更新**：合併或搬家後，站內連結還指向 301 舊址——直接改連新址，別讓權重過轉址折損。

## 實作節奏：每月一次連結巡檢

1. 用爬蟲工具（Screaming Frog 免費版可爬 500 URL）列出每頁的內部連結數（inlinks）。
2. 找出 inlinks = 0 或 1 的重要頁面，補連結。
3. 檢查 Boss 頁的 inlinks 是否為全站最高群之一——不是的話，代表灌權重模型沒有落實。
4. 新發布的文章確認：發出至少 3 條、收到至少 2 條。

## 參考資料

- [Link best practices for Google](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)（Google Search Central）
- [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)（Google Search Central）
- [Qualify your outbound links to Google](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)（Google Search Central）
- [Page indexing report](https://support.google.com/webmasters/answer/7440203)（Google Search Console Help）

## 常見問題（FAQ）

**Q1：一頁放幾條內部連結算太多？**
沒有官方上限，原則是「每條都對讀者有用」。一篇 1,500 字文章放 3–8 條正文連結很正常；放 50 條就是稀釋——每條連結分到的權重是遞減的。

**Q2：麵包屑（breadcrumb）算內部連結策略的一部分嗎？**
算，而且值得做：它給每一頁穩定的層級訊號，配合 BreadcrumbList Schema 還能出現在搜尋結果。但麵包屑是地基，正文的微上下文連結才是灌權重主力。

**Q3：nofollow 可以用來控制站內權重流向嗎？**
不建議。Google 說明 [nofollow](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) 只是表示不想與被連結頁產生關聯、一般不會跟隨該連結，而且該頁仍可能經由 sitemap 或其他網站被爬到；文件對站內頁面建議的做法是用 robots.txt disallow 來阻止抓取。文件沒有說 nofollow 的權重會如何重新分配，所以別把它當作站內權重調節器。想讓某頁不吃權重，最簡單的做法是不要連它。

**Q4：內部連結對 GEO（AI 引用）有幫助嗎？**
可能有間接幫助（這是推論，非官方說法）：清楚的群集連結結構讓爬蟲與讀者更容易理解你的主題範圍；支柱頁被引用時，整個群集的可信度可能受益。

---

GeoSeoToday的整站架構就是照這套三層模型搭的——你現在讀的這篇農文，正在把權重灌向支柱頁〈[On-page & 技術 SEO 完整指南](/zh-hant/blog/onpage-technical-seo-guide/)〉。想確認你的文章結構是否同時滿足 AI 引用條件，可以用 [GEO 就緒度檢測器](/zh-hant/geo/) 快速打分，也建議搭配〈[內容負債是什麼](/zh-hant/blog/what-is-content-debt/)〉先清掉不值得連的頁面。
