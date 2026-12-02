# SiteGuard 偵測評估報告

> 產生時間：2026-12-02 23:19 UTC　評估範圍：最近 28 天收集的詐騙網域

## 是否達標

| 指標 | 目標 | 只用規則 | 加上 165 名單 |
|---|---|---|---|
| 偵測率（可疑＋危險） | ≥ 50.0% | 55.2% ✅ | 55.2% ✅ |
| 其中判為「危險」 | — | 26.2% | 26.2% |
| 誤判率（正常網站被判可疑或危險） | ≤ 1.0% | 0.0% ✅ | 0.0% ✅ |
| 誤判率（只看查得到註冊日期的 739 個正常網站） | ≤ 1.0% | 0.1% ✅ | 0.1% ✅ |
| 誤判率（保留組：調整規則時沒看過的 20529 個熱門網站） | ≤ 1.0% | 0.2% ✅ | 0.2% ✅ |
| 樣本數 | — | 詐騙 1161／正常 11986 | 詐騙 1161／正常 11986 |

兩欄使用**同一批**樣本：收集時仍在線的詐騙網域（PhishTank 等），不含 165 樣本。「只用規則」代表新詐騙網站還沒進任何名單時的表現，是第一階段的主要目標。

參考：165 樣本 3664 個（多半在公布時已被刪除、查不到註冊日期），只用規則的偵測率 19.4%；它們本來就在 165 名單中，所以不列入上表比較。

## 最近的資料收集

| 時間（UTC） | 執行環境 | 來源 | 結果 | 下載筆數 | 近期通報 | 新增網域 | 查到註冊日期 | 備註 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-02 23:11 | GitHub Actions | phishtank | ✅ 成功 | 42160 | 493 | 24 | 0 |  |
| 2026-12-01 17:56 | GitHub Actions | 165 | ✅ 成功 | 104541 | 8122 | 644 | 431 | 資料月份 11510 |
| 2026-12-01 17:56 | GitHub Actions | phishtank | ✅ 成功 | 42194 | 398 | 201 | 172 |  |
| 2026-11-30 10:22 | GitHub Actions | phishtank | ✅ 成功 | 42222 | 375 | 103 | 88 |  |
| 2026-11-29 09:10 | GitHub Actions | phishtank | ✅ 成功 | 42378 | 442 | 102 | 90 |  |
| 2026-11-28 09:15 | GitHub Actions | phishtank | ✅ 成功 | 42459 | 467 | 181 | 163 |  |
| 2026-11-27 00:24 | GitHub Actions | 165 | ✅ 成功 | 104541 | 9444 | 1322 | 951 | 資料月份 11510 |
| 2026-11-27 00:24 | GitHub Actions | phishtank | ✅ 成功 | 42532 | 514 | 0 | 0 |  |
| 2026-11-27 00:24 | GitHub Actions | phishtank | ✅ 成功 | 42532 | 514 | 16 | 15 |  |
| 2026-11-27 00:14 | 本機 | phishtank | ✅ 成功 | 42527 | 499 | 0 | 0 |  |

「近期通報」：PhishTank 是最近 72 小時內通報、已驗證且仍在線的網址數；165 是最新月份新增的網域數。「新增網域」不含之前已收集過的。

## 偵測率細項（只用規則）

| 分組 | 樣本 | 偵測率 | 危險 |
|---|---|---|---|
| 165 | 3664 | 19.4% | 0.5% |
| phishtank | 1161 | 55.2% | 26.2% |
| 獨立網域 | 4579 | 29.4% | 7.0% |
| 共用平台子網域 | 246 | 2.4% | 0.0% |
| 查得到註冊日期 | 3575 | 37.6% | 9.0% |
| 查不到註冊日期 | 1250 | 0.6% | 0.0% |

## 網域年齡（獨立網域，收集當下查詢）

- 查得到註冊日期：3575／4579　（RDAP 狀態：ok 3575、no_rdap 52、error 945、not_found 7）
- 中位數：79 天
- 30 天內：17.7%　90 天內：63.7%　一年內：89.8%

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

## 被誤判的正常網站（共 3 個，列出前 30 個）

- ficbook.net（suspicious 50：網址「ficbook.net」和「Facebook」官方網站（facebook.com）只差 2 個字）
- googll.store（suspicious 50：網址「googll.store」和「Google」官方網站（google.com）只差 1 個字）
- 1-apple.com.tw（suspicious 40：網址含有「apple」字樣，但不是「Apple」的官方網站）

---
資料來源：[PhishTank](https://phishtank.org/)（Cisco Talos）、內政部警政署 165 反詐騙諮詢專線、[Tranco](https://tranco-list.eu/) 熱門網站排行。
