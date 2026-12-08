# SiteGuard 偵測評估報告

> 產生時間：2026-12-08 12:20 UTC　評估範圍：最近 28 天收集的詐騙網域

## 是否達標

| 指標 | 目標 | 只用規則 | 加上 165 名單 |
|---|---|---|---|
| 偵測率（可疑＋危險） | ≥ 50.0% | 51.6% ✅ | 51.6% ✅ |
| 其中判為「危險」 | — | 24.4% | 24.4% |
| 誤判率（正常網站被判可疑或危險） | ≤ 1.0% | 0.0% ✅ | 0.0% ✅ |
| 誤判率（只看查得到註冊日期的 723 個正常網站） | ≤ 1.0% | 0.1% ✅ | 0.1% ✅ |
| 誤判率（保留組：調整規則時沒看過的 20558 個熱門網站） | ≤ 1.0% | 0.2% ✅ | 0.2% ✅ |
| 樣本數 | — | 詐騙 1248／正常 11987 | 詐騙 1248／正常 11987 |

兩欄使用**同一批**樣本：收集時仍在線的詐騙網域（PhishTank 等），不含 165 樣本。「只用規則」代表新詐騙網站還沒進任何名單時的表現，是第一階段的主要目標。

參考：165 樣本 6015 個（多半在公布時已被刪除、查不到註冊日期），只用規則的偵測率 28.1%；它們本來就在 165 名單中，所以不列入上表比較。

## 最近的資料收集

| 時間（UTC） | 執行環境 | 來源 | 結果 | 下載筆數 | 近期通報 | 新增網域 | 查到註冊日期 | 備註 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-08 12:12 | GitHub Actions | phishtank | ✅ 成功 | 42026 | 421 | 32 | 0 |  |
| 2026-12-07 10:21 | GitHub Actions | phishtank | ✅ 成功 | 41959 | 353 | 11 | 0 |  |
| 2026-12-06 09:17 | GitHub Actions | phishtank | ✅ 成功 | 42149 | 525 | 10 | 0 |  |
| 2026-12-05 09:36 | GitHub Actions | phishtank | ✅ 成功 | 42169 | 607 | 34 | 0 |  |
| 2026-12-04 02:24 | GitHub Actions | phishtank | ❌ 失敗 | 0 | 0 | 0 | 0 | HTTP 404 cdn.phishtank.com |
| 2026-12-02 23:11 | GitHub Actions | phishtank | ✅ 成功 | 42160 | 493 | 24 | 0 |  |
| 2026-12-01 17:56 | GitHub Actions | 165 | ✅ 成功 | 104541 | 8122 | 644 | 431 | 資料月份 11510 |
| 2026-12-01 17:56 | GitHub Actions | phishtank | ✅ 成功 | 42194 | 398 | 201 | 172 |  |
| 2026-11-30 10:22 | GitHub Actions | phishtank | ✅ 成功 | 42222 | 375 | 103 | 88 |  |
| 2026-11-29 09:10 | GitHub Actions | phishtank | ✅ 成功 | 42378 | 442 | 102 | 90 |  |

「近期通報」：PhishTank 是最近 72 小時內通報、已驗證且仍在線的網址數；165 是最新月份新增的網域數。「新增網域」不含之前已收集過的。

## 偵測率細項（只用規則）

| 分組 | 樣本 | 偵測率 | 危險 |
|---|---|---|---|
| 165 | 6015 | 28.1% | 0.6% |
| phishtank | 1248 | 51.6% | 24.4% |
| 獨立網域 | 6930 | 33.6% | 4.9% |
| 共用平台子網域 | 333 | 2.7% | 0.0% |
| 查得到註冊日期 | 5322 | 43.5% | 6.4% |
| 查不到註冊日期 | 1941 | 0.9% | 0.0% |

## 網域年齡（獨立網域，收集當下查詢）

- 查得到註冊日期：5322／6930　（RDAP 狀態：ok 5322、no_rdap 63、error 1519、not_found 26）
- 中位數：73 天
- 30 天內：11.9%　90 天內：69.3%　一年內：92.5%

## 漏抓的詐騙網域（範例）

- `brt-yz.eu.cc`
- `brt-ys.eu.cc`
- `brt-yc.eu.cc`
- `brt-ya.eu.cc`
- `nubank-emprestimo.vercel.app`
- `brt-ix.eu.cc`
- `brt-yx.eu.cc`
- `nubankemprestimo.vercel.app`
- `login-nubank.vercel.app`
- `vendasoboticario.vercel.app`
- `itau.granometrics.io`
- `samimer-9f859.web.app`
- `scanned.page`
- `dragonflyshipctms-nl.eu.cc`
- `ephemeral-gingersnap-739019.netlify.app`

## 被誤判的正常網站（共 4 個，列出前 30 個）

- ficbook.net（suspicious 50：網址「ficbook.net」和「Facebook」官方網站（facebook.com）只差 2 個字）
- googll.store（suspicious 50：網址「googll.store」和「Google」官方網站（google.com）只差 1 個字）
- 1-apple.com.tw（suspicious 40：網址含有「apple」字樣，但不是「Apple」的官方網站）
- mmctaishin.com.tw（suspicious 40：網址含有「taishin」字樣，但不是「台新銀行」的官方網站）

---
資料來源：[PhishTank](https://phishtank.org/)（Cisco Talos）、內政部警政署 165 反詐騙諮詢專線、[Tranco](https://tranco-list.eu/) 熱門網站排行。
