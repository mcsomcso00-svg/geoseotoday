---
title: 內容負債是什麼？90 天 0 點擊頁面正在拖垮你
description: 內容負債指網站上長期沒有帶來點擊、卻持續消耗爬取資源與稀釋站內權重的頁面。本文定義內容負債、解釋它如何拖垮整站排名，並給出「先修 30 頁再新增」的處理順序。
target_keyword: 內容負債
intent: informational
cluster: On-page & 技術 SEO（群集 3）
author: GeoSeoToday
date_published: 2026-07-13
date_updated: 2026-12-10
enhanced: true
translations:
  zh-hans: what-is-content-debt
  en: what-is-content-debt
---
# 內容負債是什麼？90 天 0 點擊頁面正在拖垮你

**內容負債（content debt）是指網站上「已發布、但長期不產生點擊或轉換」的頁面——最典型的判定標準是 90 天內自然搜尋 0 點擊。** 這些頁面不是中性的存在：它們消耗 crawl budget、稀釋站內權重、拉低 Google 對整個網域的品質評價。

## 為什麼「放著不管」比你想的更貴

很多站長的直覺是：「這些頁面又沒害處，放著說不定哪天會有流量。」實務上剛好相反。Google 在官方文件（Search Central 的 [crawl budget 說明](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)）指出，花在不該爬的 URL（重複頁、已移除頁、不重要頁、soft 404 等）上的爬取時間是浪費，可能讓網站其他部分沒被探索。要注意的是，該文件是寫給大型網站的進階指南（約 1 萬頁以上且每日更新，或大量 URL 處於「Discovered - currently not indexed」），小型站通常不必擔心 crawl budget 本身。至於點擊分布，依我們的經驗，多數內容網站的少數頁面貢獻了絕大多數自然點擊，長尾頁面近乎零（這是經驗觀察，不是官方統計，各站不同）。

當一個站有 500 頁、其中 300 頁 90 天 0 點擊時，Google 看到的是一個「大部分內容沒人需要」的網站。這會影響三件事：

1. **爬取排程**：（對大型站較明顯）Googlebot 把時間花在爬沒人看的舊頁，新文章可能排隊等索引。
2. **權重分配**：內部連結把 PageRank 平均灑進一堆死頁，賺錢頁分到的變少。
3. **整站品質訊號**：Google 說明 helpful content system 已在 2024 年 3 月[併入核心排名系統](https://developers.google.com/search/docs/appearance/ranking-systems-guide)，並表示排名也會使用整站層級的訊號與分類器；因此一批空殼頁可能拖累好頁面（拖累幅度沒有官方數字）。

## 內容負債的四種常見型態

| 型態 | 特徵 | 常見來源 |
|---|---|---|
| 空殼文 | 有標題、有段落結構，但沒有任何具體資訊 | AI 批量產文未經人工補料 |
| 重複／蠶食頁 | 多篇文章打同一個關鍵字，互相搶排名 | 沒有主題群集規劃就亂寫 |
| 過期內容 | 講的活動、價格、版本早已失效 | 新聞式、促銷式文章 |
| 孤兒頁 | 站內沒有任何連結指向它 | 改版後遺留、標籤頁、測試頁 |

## 怎麼判定一頁是不是內容負債？

用 Google Search Console 的成效報表即可，不需要付費工具：

1. 開啟 **成效 → 搜尋結果**，日期設「過去 3 個月」。
2. 切到「網頁」分頁，依點擊數由小到大排序。
3. 點擊 = 0 且曝光極低（例如 < 50）的頁面，就是第一批嫌疑犯。
4. 再對照 **索引 → 網頁** 報表裡的「Crawled - currently not indexed」與「Discovered - currently not indexed」——出現在這兩區的頁面，依 [Google 的說明](https://support.google.com/webmasters/answer/7440203)，前者是「已爬取但未索引」、後者是「已知道但尚未爬取」；這種狀態很常見，不一定是問題，但出現在你重要頁面上就值得檢查。

詳細的三步驟操作流程，見〈[GSC 三個地方揪出內容負債](/zh-hant/blog/gsc-content-debt/)〉。

## 找到之後怎麼辦？三選一

每一頁 0 點擊頁面，只有三條路：

- **合併**：主題有價值但內容太薄、或和其他頁重複 → 併入主題頁或支柱頁，原網址 301 轉址過去。
- **移除**：主題本身就沒人搜、也沒有轉換價值 → 直接刪除（回 410 或 404），並清掉指向它的內部連結。
- **補真材料**：主題對、意圖對，只是內容空 → 補上真實案例、價格區間、規格限制、客戶實際會問的問題，讓它從空殼變成有血有肉。

決策流程與每條路的操作細節，見〈[0 點擊頁面該合併、刪除還是補料？](/zh-hant/blog/zero-click-pages/)〉。

## 「先修最礙事的 30 頁，再新增內容」

這是處理內容負債最重要的順序原則。多數人發現流量停滯時的反射動作是「再多寫一點」，結果是往一個漏水的桶子裡加水。正確做法：

1. 從 GSC 匯出 90 天 0 點擊頁面清單。
2. 按「曝光量 × 主題重要性」排序，挑出**最礙事的 30 頁**——通常是曝光有一點但點擊掛零、又剛好卡在你重要關鍵字上的頁面。
3. 這 30 頁逐一執行合併／移除／補料。
4. 處理完、觀察 2–4 週索引與排名變化後，才開始新增內容。

每季重跑一次這個循環，內容負債就不會再堆積。

## 參考資料

- [Managing crawl budget for large sites](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)（Google Search Central）
- [A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide)（Google Search Central）
- [Page indexing report](https://support.google.com/webmasters/answer/7440203)（Google Search Console Help）

## 常見問題（FAQ）

**Q1：刪掉一堆頁面，網站規模變小，排名會不會反而掉？**
不會因為「頁數變少」而掉。Google 評估的是品質而非數量；依業界經驗，大規模剪枝（content pruning）後，剩餘頁面的排名有時會上升（無官方保證，也因站而異）。前提是刪的確實是沒流量、沒外鏈、沒轉換的頁。

**Q2：90 天 0 點擊是絕對標準嗎？**
不是，它是一個實用的起點門檻。季節性內容（例如報稅、節慶）要拉長觀察窗口到一年；剛發布不滿 90 天的新文章也不算負債。

**Q3：頁面有曝光但 0 點擊，算內容負債嗎？**
算「輕度負債」，但處理方式不同——有曝光代表 Google 認得這頁的主題，問題多半出在標題與 meta description 不吸引人，先改寫這兩項再觀察，不必急著刪。

**Q4：內容負債和 GEO（AI 引用）有關係嗎？**
可能有。這是我們的推論，並非官方數據：AI 引擎選擇引用來源的機制未公開，但品質低落的空殼頁無助於被引用；清負債對 SEO 與 GEO 都不會有壞處。

---

GeoSeoToday把「內容負債稽核」列為所有 SEO 健檢的第一步——先止血，再進補。你可以用 [GEO 就緒度檢測器](/zh-hant/geo/) 逐篇檢查既有文章是否夠格留下，整個群集的方法論則整理在〈[On-page & 技術 SEO 完整指南](/zh-hant/blog/onpage-technical-seo-guide/)〉。
