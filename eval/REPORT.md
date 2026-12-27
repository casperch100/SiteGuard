# SiteGuard 偵測評估報告

> 產生時間：2026-12-27 07:43 UTC　評估範圍：最近 28 天收集的詐騙網域

## 是否達標

| 指標 | 目標 | 只用規則 | 加上 165 名單 |
|---|---|---|---|
| 偵測率（可疑＋危險） | ≥ 50.0% | 44.5% ❌ | 44.5% ❌ |
| 其中判為「危險」 | — | 17.8% | 17.8% |
| 誤判率（正常網站被判可疑或危險） | ≤ 1.0% | 0.0% ✅ | 0.1% ✅ |
| 誤判率（只看查得到註冊日期的 716 個正常網站） | ≤ 1.0% | 0.1% ✅ | 0.1% ✅ |
| 誤判率（保留組：調整規則時沒看過的 20503 個熱門網站） | ≤ 1.0% | 0.2% ✅ | 0.2% ✅ |
| 樣本數 | — | 詐騙 3389／正常 11987 | 詐騙 3389／正常 11987 |

兩欄使用**同一批**樣本：收集時仍在線的詐騙網域（PhishTank 等），不含 165 樣本。「只用規則」代表新詐騙網站還沒進任何名單時的表現，是第一階段的主要目標。

參考：165 樣本 8122 個（多半在公布時已被刪除、查不到註冊日期），只用規則的偵測率 33.0%；它們本來就在 165 名單中，所以不列入上表比較。

## 最近的資料收集

| 時間（UTC） | 執行環境 | 來源 | 結果 | 下載筆數 | 近期通報 | 新增網域 | 查到註冊日期 | 備註 |
|---|---|---|---|---|---|---|---|---|
| 2026-12-27 07:38 | GitHub Actions | phishtank | ✅ 成功 | 39906 | 15 | 3 | 2 |  |
| 2026-12-26 07:39 | GitHub Actions | phishtank | ✅ 成功 | 40015 | 23 | 2 | 2 |  |
| 2026-12-25 07:57 | GitHub Actions | phishtank | ✅ 成功 | 40184 | 28 | 11 | 5 |  |
| 2026-12-24 07:44 | GitHub Actions | phishtank | ✅ 成功 | 40429 | 24 | 12 | 12 |  |
| 2026-12-23 07:41 | GitHub Actions | phishtank | ✅ 成功 | 40747 | 59 | 6 | 6 |  |
| 2026-12-22 07:49 | GitHub Actions | phishtank | ✅ 成功 | 40989 | 173 | 8 | 8 |  |
| 2026-12-21 07:42 | GitHub Actions | phishtank | ✅ 成功 | 41322 | 355 | 348 | 157 |  |
| 2026-12-20 06:55 | GitHub Actions | phishtank | ✅ 成功 | 41545 | 459 | 518 | 434 |  |
| 2026-12-19 06:47 | GitHub Actions | phishtank | ✅ 成功 | 41563 | 456 | 507 | 459 |  |
| 2026-12-18 06:59 | GitHub Actions | phishtank | ✅ 成功 | 41704 | 580 | 506 | 442 |  |

「近期通報」：PhishTank 是最近 72 小時內通報、已驗證且仍在線的網址數；165 是最新月份新增的網域數。「新增網域」不含之前已收集過的。

## 偵測率細項（只用規則）

| 分組 | 樣本 | 偵測率 | 危險 |
|---|---|---|---|
| 165 | 8122 | 33.0% | 1.0% |
| phishtank | 3389 | 44.5% | 17.8% |
| 獨立網域 | 11143 | 37.5% | 6.1% |
| 共用平台子網域 | 368 | 2.4% | 0.0% |
| 查得到註冊日期 | 8399 | 49.6% | 8.1% |
| 查不到註冊日期 | 3112 | 0.6% | 0.0% |

## 網域年齡（獨立網域，收集當下查詢）

- 查得到註冊日期：8399／11143　（RDAP 狀態：ok 8399、no_rdap 162、not_found 101、error 2234、http_403 245、no_date 2）
- 中位數：57 天
- 30 天內：16.7%　90 天內：73.9%　一年內：89.2%

## 漏抓的詐騙網域（範例）

- `login-xfitylogin-xfiity.weebly.com`
- `xfiikj87.weebly.com`
- `xfinitydesktoplogin.weebly.com`
- `freeloginxfinity.weebly.com`
- `hillcrestlogin.com`
- `newstatue.com`
- `welshmore.co.za`
- `afshisabkitab.com`
- `allegro-lokalnie.iuj772.sbs`
- `allegro-lokalnie.bm521.cc`
- `allegrolokalnie.pi-8758721.lat`
- `allegro.pi-8758721.lat`
- `mymaxis-i.web.id`
- `galicia-online.vercel.app`
- `tfinr.me`

## 被誤判的正常網站（共 5 個，列出前 30 個）

- ficbook.net（suspicious 50：網址「ficbook.net」和「Facebook」官方網站（facebook.com）只差 2 個字）
- googll.store（suspicious 50：網址「googll.store」和「Google」官方網站（google.com）只差 1 個字）
- hdhub4u.free（suspicious 40：網域註冊未滿 3 個月（89 天）；網址含有可疑字詞：free）
- 1-apple.com.tw（suspicious 40：網址含有「apple」字樣，但不是「Apple」的官方網站）
- mmctaishin.com.tw（suspicious 40：網址含有「taishin」字樣，但不是「台新銀行」的官方網站）

---
資料來源：[PhishTank](https://phishtank.org/)（Cisco Talos）、內政部警政署 165 反詐騙諮詢專線、[Tranco](https://tranco-list.eu/) 熱門網站排行。
