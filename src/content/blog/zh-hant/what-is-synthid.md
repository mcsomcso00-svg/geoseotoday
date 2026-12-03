---
title: SynthID 浮水印是什麼？對 Google 收錄的影響
description: SynthID 是 Google DeepMind 開發的 AI 內容浮水印技術，文字版以 token 機率模式嵌入、肉眼不可見。本文解釋它的原理、官方「不影響排名」的立場，以及業界實測觀察到的收錄差異與應對方法。
target_keyword: synthid 是什麼
intent: informational
cluster: AI 內容產線（群集 2）
author: GeoSeoToday
date_published: 2026-07-09
date_updated: 2026-12-03
enhanced: true
translations:
  zh-hans: what-is-synthid
  en: what-is-synthid
---
# SynthID 浮水印是什麼？對 Google 收錄的影響

**SynthID 是 Google DeepMind 開發的 AI 生成內容浮水印技術：在 AI 產出的文字、圖片、音訊、影片中嵌入人眼無法察覺、但機器可偵測的標記。** 文字版的做法是在生成時微調 token 的機率分布，讓輸出帶有統計上可辨識的模式——你讀不出差別，Google 卻可能認得出「這段文字出自 Gemini」。

## SynthID 的運作原理（文字版）

大型語言模型每產生一個字，都是從一堆候選 token 的機率分布中抽樣。SynthID 文字浮水印在這個抽樣步驟動手腳：**依照一個祕密的模式，系統性地微調某些 token 被選中的機率**。單看一句話看不出來，但整篇文章累積起來，就形成一個可以用統計方法驗出的簽章。

三個關鍵特性：

- **不可見**：不改變文意、不影響可讀性，人類讀者完全無感。
- **輕度改寫洗不掉，徹底改寫才會大幅削弱**：Google DeepMind 說明，裁切、改幾個字、輕度改寫後浮水印仍可偵測，但文字被徹底改寫或翻譯時，偵測信心分數可能大幅下降（[DeepMind，2024](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)）。
- **偵測要對照浮水印設定**：每一組浮水印設定都需要對應的偵測器，設定本身也應保密，否則可能被他人複製（[Hugging Face 說明](https://huggingface.co/blog/synthid-text)）。

Google 在 2023 年 8 月先以測試版把 SynthID 用在 Imagen 生成的圖片上（[DeepMind，2023](https://deepmind.google/discover/blog/identifying-ai-generated-images-with-synthid/)），之後擴展到文字、音訊與影片；Gemini app 與網頁版的文字輸出即帶有此浮水印（[Google DeepMind](https://deepmind.google/models/synthid/)）。2024 年 10 月，SynthID Text 隨 Hugging Face Transformers 4.46.0 釋出，開發者可用自己的設定為自家模型的輸出加浮水印（[Hugging Face，2024](https://huggingface.co/blog/synthid-text)）。

## 官方立場：評判看品質，SynthID 定位是透明度工具

先把 Google 的官方說法放在桌上：**Google 搜尋一貫的立場是評判內容看品質，不看是人寫還是 AI 寫**，並明說「不是所有使用自動化（包括 AI 生成）的做法都是垃圾內容」（[Google 搜尋中心，2023](https://developers.google.com/search/blog/2023/02/google-search-and-ai-content)）。SynthID 本身是為 AI 內容的辨識與透明度而設計；我們沒有找到 Google 文件把它列為排名訊號，也沒有找到明確否認的文字，所以「不影響排名」只能算合理推論，不是官方明文。依這個口徑，一篇帶浮水印但真正有幫助的文章，不應該因此排不上去。

## 業界實測：新站全用 Gemini 產文，收錄近乎歸零

但 2026 年初的一則業界實測給出了另一面：

1. 20 多個新站，最終文章**全部由 Gemini 3.0 直接產出** → Google 幾乎不收錄、無法排名。
2. 實測者推斷原因是 SynthID 文字浮水印讓 Google 能直接認出「純 Gemini 輸出」，對新站採取冷處理。
3. 改成「Gemini 只做分析與大綱、換 Kimi 或 Claude 寫最終文章」的拆分工作流之後，**收錄與排名立刻恢復**。
4. 有趣的對照組：**Bing 完全相反**，同樣的 Gemini 文章在 Bing 上表現很好，部分站點單月自然流量突破 3 萬。

要誠實地說：這是業界實測的觀察與推斷，不是 Google 承認的機制。可能的解釋不只一種（新站信任度、內容品質、抽樣偏差都可能參與其中）。但「官方說不影響」與「實測看到強相關」同時存在時，務實的做法是把風險管理掉，而不是賭官方說法。

## 對 SEO 實務的三個含義

| 情境 | 建議做法 |
|---|---|
| Google 優先的網站 | 採拆分工作流：分析模型 ≠ 寫作模型，發布文字避免 Gemini 原生輸出 |
| Bing 優先的網站 | Gemini 直出目前反而占優，可直接用 |
| 已發布大量 Gemini 直出文章 | 觀察 GSC 收錄狀況；若收錄異常，用非 Gemini 模型重寫重點頁面再觀察 |

注意「重寫」的細節：因為浮水印模式未知，讓 Gemini 自己改寫自己的文章可能洗不掉；**用另一個模型從大綱重新產出**比較可靠。完整流程見〈[用 AI 寫 SEO 文章不被 Google 降權的工作流](/zh-hant/blog/ai-seo-writing-workflow/)〉。

## 參考資料

- [SynthID](https://deepmind.google/models/synthid/)（Google DeepMind）
- [Identifying AI-generated images with SynthID](https://deepmind.google/discover/blog/identifying-ai-generated-images-with-synthid/)（Google DeepMind，2023）
- [Watermarking AI-generated text and video with SynthID](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)（Google DeepMind，2024）
- [SynthID Text（Hugging Face 部落格文章）](https://huggingface.co/blog/synthid-text)（Hugging Face，2024）
- [Google Search and AI-generated content](https://developers.google.com/search/blog/2023/02/google-search-and-ai-content)（Google 搜尋中心，2023）

## 常見問題（FAQ）

**Q1：SynthID 會讓我的文章被 Google 懲罰嗎？**
Google 公開的立場是看品質、不看產出方式，SynthID 定位是辨識與透明度工具；我們沒有找到把它當排名訊號的官方文字。但業界實測觀察到純 Gemini 產文的新站收錄極差，改用其他模型寫作後恢復。兩面都要知道，然後自己控管風險。

**Q2：把 Gemini 的文章改寫一遍能移除 SynthID 嗎？**
視改寫程度而定。Google DeepMind 表示輕度改寫後浮水印仍可偵測，徹底改寫或翻譯才會大幅降低偵測信心；你無法確認自己改到了哪個程度。比較可靠的做法是只拿 Gemini 的分析與大綱，最終文字由另一個模型產出。

**Q3：ChatGPT、Claude 的輸出也有 SynthID 嗎？**
沒有。SynthID 是 Google DeepMind 的技術，用在 Gemini 等 Google 自家模型上。其他公司有各自的研究方向，但我們撰文時沒有找到跨廠商的統一文字浮水印標準。

**Q4：一般人有工具能偵測 SynthID 嗎？**
每組浮水印設定都需要對應的偵測器，不握有設定的一般人無法可靠偵測（見 [Hugging Face 說明](https://huggingface.co/blog/synthid-text)）。市面上的「AI 內容檢測器」是用文風統計猜測，和 SynthID 是兩回事，誤判率也高得多。

---

GeoSeoToday的內容產線正是因為 SynthID 的實測風險，才把分析與寫作拆給不同模型。想檢查自己的文章結構是否達到可發布水準，用 [GEO 就緒度檢測器](/zh-hant/geo/) 打個分；整條產線的方法論見〈[AI 內容產線完整指南](/zh-hant/blog/ai-content-pipeline-guide/)〉，或先看〈[為什麼全用 Gemini 產文會被 Google 冷處理](/zh-hant/blog/gemini-content-indexing/)〉了解實測全貌。
