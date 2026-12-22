# Paul · hamanpaul

**讓 AI agent 碰得到真實硬體，也讓每一句「完成了」都有證據可查。**

*I build tools that let AI agents work on real devices, and make them prove the work is done.*

## 從 serialwrap 開始

<a href="https://github.com/hamanpaul/serialwrap"><img src="https://raw.githubusercontent.com/hamanpaul/serialwrap/main/brag-output/brag.gif" alt="serialwrap：多個 AI agent 與人類 console 共用一條 UART" width="720"></a>

一條 UART，讓多個 AI agent 和人同時使用。寫入會排隊，所有人看到同一份原始輸出，全部流量都留下紀錄。支援 Linux／WSL 與 Windows。

**[安裝 serialwrap](https://github.com/hamanpaul/serialwrap#install)** · [English](https://github.com/hamanpaul/serialwrap#english) · [架構圖](https://hamanpaul.github.io/serialwrap/architecture/architecture.html)

## 我在做的東西

**讓 agent 操作並驗證真實裝置**

- [serialwrap](https://github.com/hamanpaul/serialwrap)：多個 agent 與人共用 UART
- [testpilot-core](https://github.com/hamanpaul/testpilot-core)：以 plugin 擴充的測試框架，保存每次判定的證據

**讓 agent 的工作可以交接、檢查、累積**

- [paulsha-hippo](https://github.com/hamanpaul/paulsha-hippo)：把跨廠牌 agent 的工作紀錄整理成筆記，下次開工時帶回來
- [paulsha-conventions](https://github.com/hamanpaul/paulsha-conventions)：在 PR 合併前檢查文件、版號、分支是否一致
- [paulsha-cortex](https://github.com/hamanpaul/paulsha-cortex) → [paulsha-thala](https://github.com/hamanpaul/paulsha-thala)：派工、審查與交付的核心；thala 是接替 cortex 的 Rust 重寫版，開發中
- [paulsha-patchmud](https://github.com/hamanpaul/paulsha-patchmud)：把軟體 issue 做成關卡，評測 coding agent 的成本與能力

**給人用的工具**

- [liu-kai](https://github.com/hamanpaul/liu-kai)：使用嘸蝦米字碼的非官方輸入法，有 Android 與 Windows 版
- [ocr-from2xlsx](https://github.com/hamanpaul/ocr-from2xlsx)：把癌症資源中心的手寫服務紀錄拍照、校正後寫進月報表

## 怎麼接在一起

```mermaid
flowchart LR
  C["cortex<br/>派工與交付"] --> A["AI agents"]
  H["hippo<br/>經驗"] <--> A
  C --> V["conventions<br/>變更檢查"]
  A -. 可搭配 .-> T["testpilot-core<br/>測試與證據"]
  T -- 需要 UART 時 --> S["serialwrap<br/>UART"]
  S --> D["真實裝置"]
```

實線是各 repo 已宣告或已實作的接點，虛線是可以自行組合的用法；整條流程還沒有做過端到端的實機驗收。[完整架構與來源](https://hamanpaul.github.io/hamanpaul/)

## 結果和限制放在一起

| 量到什麼 | 還不能說什麼 |
|---|---|
| 同一件工作，agent 直接操作 raw tty 花了 serialwrap 的約 2.1 倍時間、2.3 倍 tokens（[來源](https://github.com/hamanpaul/serialwrap#core-features)） | 只測過一次（n=1），只能看方向 |
| liu-kai Android 的行覆蓋率 97.69%、分支 87.85%（[來源](https://github.com/hamanpaul/liu-kai/blob/main/RELEASES.md)） | 100% 門檻沒過，紀錄保留為 FAIL |
| thala 與直接派 subagent 的 5 組配對中，完成度較好（[來源](https://github.com/hamanpaul/paulsha-thala/blob/main/docs/m5-exit-report.md)） | 樣本小，而且 thala 唯一撤回的一題沒算進配對，對它有利；成本是 2.9 倍，超過自訂的 1.5 倍上限，重工也較多 |

---

架構圖的資料：[網頁檔](docs/index.html) · [架構事實](docs/facts.json) · [版面](docs/architecture.json) · [來源索引](docs/source-manifest.json) · [重建方式](docs/BUILD.md)
