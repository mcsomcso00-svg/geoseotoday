---
title: 如何檢測一段內容是 AI 還是人寫的
description: 檢測內容是 AI 還是人寫的方法有三類：統計型檢測器、浮水印偵測（如 SynthID，僅嵌入方可靠偵測）、人工特徵判讀。本文比較三者的準確度與極限，並說明 SEO 實務上真正該檢測的是什麼。
target_keyword: ai 內容 檢測
intent: commercial
cluster: AI 內容產線（群集 2）
author: GeoSeoToday
date_published: 2026-07-12
date_updated: 2026-12-10
enhanced: true
translations:
  zh-hans: detect-ai-content
  en: detect-ai-content
---
# 如何檢測一段內容是 AI 還是人寫的

**檢測一段內容是 AI 還是人寫的，目前有三條路：統計型 AI 檢測器（快但誤判率高）、浮水印偵測（如 SynthID，原理上可靠，但需要對應的浮水印設定與偵測器，一般人難以使用）、人工特徵判讀（看空話密度與資訊增量）。** 先講結論：沒有任何公開工具能給你 100% 的答案，而對 SEO 實務來說，「是不是 AI 寫的」也不是最該問的問題——「有沒有價值」才是。

## 方法一：統計型 AI 檢測器

市面上的 AI 檢測工具（GPTZero、Originality.ai、Copyleaks 等）原理大同小異：分析文字的**困惑度**（perplexity，用詞可預測性）與**爆發度**（burstiness，句長變化）。AI 文字傾向用詞平均、句式穩定；人類寫作忽長忽短、偶有奇怪選詞。

極限也很明確：

- **誤判率不可忽視**：各家宣稱準確率 85–99%，但獨立測試普遍顯示實際表現低於宣稱，特別是「把人寫的判成 AI」的偽陽性——OpenAI 自家的檢測器就因準確率太低，在 2023 年 7 月下架；它當時公布的數字是[只正確辨識 26% 的 AI 文字，並把 9% 的人類文字誤判為 AI](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/)。
- **非母語者最容易被誤傷**：用詞保守、句式規整的人類文字，統計特徵跟 AI 很像。一項 arXiv 研究發現，常見的 GPT 檢測器會[一致地把非英語母語者的寫作誤判為 AI 生成](https://arxiv.org/abs/2304.02819)。
- **混合內容幾乎測不準**：AI 初稿＋人工改寫、或人寫＋AI 潤飾，分數會落在灰色地帶。

實務定位：**當參考訊號可以，當證據不行**。任何拿檢測分數當唯一依據的決策（例如判定學生作弊、退稿）都站不住腳。

## 方法二：浮水印偵測（SynthID）

Google DeepMind 的 SynthID 是另一種思路：不在事後猜，而在**生成當下把額外資訊嵌進 token 機率分布**（[Google DeepMind 說明](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)），之後比對統計模式來估計文字是否由該模型產生。理論上這是最可靠的方法——但關鍵限制是：偵測器必須對應特定的浮水印設定，而[該設定需保密](https://huggingface.co/blog/synthid-text)；公開釋出的只是工具與範例，並非通用偵測器。**對一般人而言，實際上沒有現成工具可用**；Google 自己能否、如何在搜尋中使用，官方並未公開。

這件事對 SEO 有實際後果。業界實測顯示，20 多個全用 Gemini 3.0 產文的新站被 Google 幾乎不收錄，推斷（非 Google 官方說法）是 SynthID 讓 Google「驗得出」純 Gemini 輸出；改用其他模型寫最終稿後收錄恢復。也就是說：**你測不出來的東西，Google 可能測得出來**。細節見〈[SynthID 浮水印是什麼？](/zh-hant/blog/what-is-synthid/)〉。

需要注意：Google 公開的政策重點是內容價值，而非製作方式——[垃圾內容政策](https://developers.google.com/search/docs/essentials/spam-policies)指出規模化內容濫用「無論如何製作」都適用。Google 並未公開說明 SynthID 是否、如何用於搜尋收錄；官方說法與業界實測之間的落差，自己權衡。另外，DeepMind 也指出，文字經[徹底改寫或翻譯成其他語言，偵測信心分數會大幅降低](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)。

## 方法三：人工特徵判讀

不靠工具，看內容本身的特徵。AI 直出文字的可辨識訊號：

1. **零具體事實**：沒有數字、價格、日期，全是「顯著提升」「值得重視」。
2. **對稱的段落結構**：每個 H2 段落長度幾乎一樣，每段都是「定義＋三個要點＋小結」。
3. **沒有第一手痕跡**：沒有案例細節、沒有失敗經驗、沒有「我們實際測了之後發現」。
4. **立場中立到沒有立場**：所有選項「各有優劣，視需求而定」。
5. **空話開頭結尾**：「在當今快速變化的時代…」。

人工判讀測不出「用沒用 AI」，但測得出「有沒有人管過」——而後者才是品質問題的所在。

## 三種方法比較

| 方法 | 準確度 | 可近性 | 適用場景 |
|---|---|---|---|
| 統計型檢測器 | 中，偽陽性風險高 | 人人可用 | 大量內容初篩、參考訊號 |
| 浮水印（SynthID） | 高（徹底改寫會降低） | 需對應設定的偵測器，一般人難取得 | 平台端偵測；SEO 上是風險來源而非工具 |
| 人工特徵判讀 | 測品質而非來源 | 需要經驗 | 發布前終審、外包稿驗收 |

## SEO 實務：你真正該檢測的是什麼

回到動機。多數人想檢測 AI 內容，其實是想回答兩個問題：

- **「這篇發出去會不會有收錄風險？」** → 該檢查的是產線：發布文字是否為單一模型（尤其 Gemini）原生輸出？有沒有經過拆分工作流？見〈[拆分工作流：分析與寫作為何要用不同模型](/zh-hant/blog/split-model-workflow/)〉。
- **「這篇的品質夠不夠發布？」** → 該檢測的是結構與資訊增量：答案優先開頭、具體數據、FAQ、一頁一個工作——這些是可以用工具客觀打分的。

「AI 還是人寫」是來源問題；搜尋引擎與讀者最終懲罰的是品質問題。把檢測力氣花在品質上，投資報酬率高得多。

## 參考資料

- [New AI classifier for indicating AI-written text](https://openai.com/index/new-ai-classifier-for-indicating-ai-written-text/)（OpenAI, 2023，頁面載明 2023-07-20 下架）
- [GPT detectors are biased against non-native English writers](https://arxiv.org/abs/2304.02819)（arXiv, 2023）
- [Watermarking AI-generated text and video with SynthID](https://deepmind.google/discover/blog/watermarking-ai-generated-text-and-video-with-synthid/)（Google DeepMind, 2024）
- [SynthID Text](https://huggingface.co/blog/synthid-text)（Hugging Face, 2024）
- [Google Search's guidance on using generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)（Google Search Central）
- [Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies)（Google Search Central）

## 常見問題（FAQ）

**Q1：有沒有工具能 100% 檢測 AI 內容？**
沒有。統計型檢測器有不可忽視的誤判率；SynthID 類浮水印原理上最可靠，但需要對應設定的偵測器，且徹底改寫會降低信心分數。任何宣稱 100% 準確的工具，本身就值得懷疑。

**Q2：把 AI 文字改寫一遍，檢測器就測不出來了嗎？**
統計型檢測器：大量人工改寫確實會讓分數下降。浮水印：輕度改寫、改幾個字通常仍可偵測，但 DeepMind 指出徹底改寫或翻譯會讓信心分數大幅降低——所以「洗稿躲檢測」不是可靠策略，更重要的是改寫後的內容有沒有真實價值。

**Q3：我收外包稿，該怎麼驗收？**
別只跑 AI 檢測器（誤判會冤枉人）。更有效的是品質驗收：要求稿件含可查證的具體數據、第一手細節，跑結構打分工具設門檻，再抽查事實正確性。品質過線的稿，用沒用 AI 輔助其實不重要。

**Q4：Google 會用 SynthID 懲罰 AI 內容嗎？**
Google 沒有公開說明 SynthID 會用於懲罰或排名；其公開指引是：[AI 適合用於研究與為原創內容加結構，但用它大量產頁而沒有為使用者增加價值，可能違反規模化內容濫用政策](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)。但業界實測觀察到純 Gemini 產文的新站收錄極差。兩面資訊都在這裡，風險自己管理：Google 優先的站建議採拆分工作流。

---

與其糾結「是不是 AI 寫的」，不如直接檢測「夠不夠格發布」——GeoSeoToday把可量化的品質標準做成了免費的 [GEO 就緒度檢測器](/zh-hant/geo/)，貼上文章 30 秒拿到 0–100 分與逐項建議。從產線源頭避免檢測焦慮的完整方法，見〈[AI 內容產線完整指南](/zh-hant/blog/ai-content-pipeline-guide/)〉。
