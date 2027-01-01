# SiteGuard 偵測評估報告

> 產生時間：2027-01-01 08:48 UTC　評估範圍：最近 28 天收集的詐騙網域

## 是否達標

| 指標 | 目標 | 只用規則 | 加上 165 名單 |
|---|---|---|---|
| 偵測率（可疑＋危險） | ≥ 50.0% | 44.2% ❌ | 44.2% ❌ |
| 其中判為「危險」 | — | 16.8% | 16.8% |
| 誤判率（正常網站被判可疑或危險） | ≤ 1.0% | 0.0% ✅ | 0.1% ✅ |
| 誤判率（只看查得到註冊日期的 716 個正常網站） | ≤ 1.0% | 0.1% ✅ | 0.1% ✅ |
| 誤判率（保留組：調整規則時沒看過的 20503 個熱門網站） | ≤ 1.0% | 0.2% ✅ | 0.2% ✅ |
| 樣本數 | — | 詐騙 3259／正常 11987 | 詐騙 3259／正常 11987 |

兩欄使用**同一批**樣本：收集時仍在線的詐騙網域（PhishTank 等），不含 165 樣本。「只用規則」代表新詐騙網站還沒進任何名單時的表現，是第一階段的主要目標。

## 最近的資料收集

| 時間（UTC） | 執行環境 | 來源 | 結果 | 下載筆數 | 近期通報 | 新增網域 | 查到註冊日期 | 備註 |
|---|---|---|---|---|---|---|---|---|
| 2027-01-01 08:47 | GitHub Actions | 165 | ✅ 成功 | 104541 | 0 | 0 | 0 | 資料月份 11510 |
| 2027-01-01 08:47 | GitHub Actions | phishtank | ✅ 成功 | 39749 | 306 | 55 | 47 |  |
| 2026-12-31 08:25 | GitHub Actions | phishtank | ✅ 成功 | 39874 | 351 | 103 | 73 |  |
| 2026-12-30 08:22 | GitHub Actions | phishtank | ✅ 成功 | 39955 | 309 | 127 | 109 |  |
| 2026-12-29 08:43 | GitHub Actions | phishtank | ✅ 成功 | 40103 | 227 | 171 | 128 |  |
| 2026-12-28 08:40 | GitHub Actions | phishtank | ✅ 成功 | 39933 | 7 | 3 | 3 |  |
| 2026-12-27 07:38 | GitHub Actions | phishtank | ✅ 成功 | 39906 | 15 | 3 | 2 |  |
| 2026-12-26 07:39 | GitHub Actions | phishtank | ✅ 成功 | 40015 | 23 | 2 | 2 |  |
| 2026-12-25 07:57 | GitHub Actions | phishtank | ✅ 成功 | 40184 | 28 | 11 | 5 |  |
| 2026-12-24 07:44 | GitHub Actions | phishtank | ✅ 成功 | 40429 | 24 | 12 | 12 |  |

「近期通報」：PhishTank 是最近 72 小時內通報、已驗證且仍在線的網址數；165 是最新月份新增的網域數。「新增網域」不含之前已收集過的。

## 偵測率細項（只用規則）

| 分組 | 樣本 | 偵測率 | 危險 |
|---|---|---|---|
| phishtank | 3259 | 44.2% | 16.8% |
| 獨立網域 | 2876 | 49.9% | 19.0% |
| 共用平台子網域 | 383 | 2.1% | 0.0% |
| 查得到註冊日期 | 2489 | 57.6% | 21.9% |
| 查不到註冊日期 | 770 | 1.0% | 0.0% |

## 網域年齡（獨立網域，收集當下查詢）

- 查得到註冊日期：2489／2876　（RDAP 狀態：ok 2489、error 91、no_rdap 121、not_found 11、no_date 2、http_403 162）
- 中位數：20 天
- 30 天內：51.9%　90 天內：62.7%　一年內：72.3%

## 漏抓的詐騙網域（範例）

- `att-103830-104993.square.site`
- `bancol-three.vercel.app`
- `concave-mercury-608652.framer.app`
- `comcastbhdj.weebly.com`
- `onlineepaiy.weebly.com`
- `xfinity-account-access.weebly.com`
- `xfinitysigninpages.weebly.com`
- `solicitudesgnbenlinea.vercel.app`
- `sympla.vercel.app`
- `sympla-app.vercel.app`
- `olx-pagamentos.vercel.app`
- `simulations-administrator-given-technical.trycloudflare.com`
- `rich-media-alpha.vercel.app`
- `mi-agente-bantrab.vercel.app`
- `atendimentochatacordo.vercel.app`

## 被誤判的正常網站（共 5 個，列出前 30 個）

- ficbook.net（suspicious 50：網址「ficbook.net」和「Facebook」官方網站（facebook.com）只差 2 個字）
- googll.store（suspicious 50：網址「googll.store」和「Google」官方網站（google.com）只差 1 個字）
- hdhub4u.free（suspicious 40：網域註冊未滿 3 個月（89 天）；網址含有可疑字詞：free）
- 1-apple.com.tw（suspicious 40：網址含有「apple」字樣，但不是「Apple」的官方網站）
- mmctaishin.com.tw（suspicious 40：網址含有「taishin」字樣，但不是「台新銀行」的官方網站）

---
資料來源：[PhishTank](https://phishtank.org/)（Cisco Talos）、內政部警政署 165 反詐騙諮詢專線、[Tranco](https://tranco-list.eu/) 熱門網站排行。
