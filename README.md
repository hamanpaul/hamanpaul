# Paul · hamanpaul

Embedded systems engineer · [Read in English](https://github.com/hamanpaul/hamanpaul/blob/main/README.en.md)

**我把自己需要的工具做出來，然後再做一套工具驗證它們。**<br>
*I build the tools I wish I had. Then I build the tools to test them.*

## 一條 UART，我和 AI agent 都想用

我想讓 agent 在板子上跑指令，自己也能開著終端機看 log。於是我做了 [serialwrap](https://github.com/hamanpaul/serialwrap)，讓大家共用同一條 UART。寫入時排隊，板子的回應大家都看得到。支援 Linux、WSL 和 Windows。

**[安裝 serialwrap](https://github.com/hamanpaul/serialwrap#install)** · [看完整示範](https://github.com/hamanpaul/serialwrap/blob/main/brag-output/brag.mp4) · [互動架構圖](https://hamanpaul.github.io/serialwrap/architecture/architecture.html)

<a href="https://github.com/hamanpaul/serialwrap"><img src="https://raw.githubusercontent.com/hamanpaul/serialwrap/main/brag-output/brag.gif" alt="serialwrap 示意動畫。多個 AI agent 與人的終端機共用一條 UART。" width="640"></a>

## 指令跑完了，50 行輸出去哪了？

為了反覆測試開發板，我做了 [TestPilot](https://github.com/hamanpaul/testpilot-core)，一套能用外掛擴充的測試框架。後來我用它來測 serialwrap 本身。[實機回歸外掛](https://github.com/hamanpaul/serialwrap/blob/main/docs/regression-plugin.md)裡有一個測試，讓板子在背景印出 `L1` 到 `L50`，再把結果分批讀回來。

```mermaid
flowchart LR
  T["TestPilot 外掛"] -->|"送出指令"| S["serialwrap"]
  S -->|"UART"| D["開發板"]
  D -->|"印出 50 行"| S
  S -->|"分批讀回"| T
```

有一次，serialwrap 回報 `done`、`lost: False`。[實際讀到的卻是空陣列](https://github.com/hamanpaul/serialwrap/issues/159)。重跑一次，還是空的。

把順序改成[先啟動輸出擷取，再送出指令](https://github.com/hamanpaul/serialwrap/pull/163)，同一個測試就在實板上通過了。[這條回歸測試](https://github.com/hamanpaul/serialwrap/blob/e556224ab3d656acff3c8700205a4b834910d55f/regression/serialwrap_regression/cases/f04_session_semantics.py#L95-L165)的規則很簡單，**從 `L1` 到 `L50`，每個編號都得剛好出現一次。**

[手邊沒有板子？試跑 TestPilot 的範例外掛](https://github.com/hamanpaul/testpilot-core/tree/main/examples/sample_echo#try-it)

## 當好幾個 agent 一起寫程式

| 我想解決的問題 | 我做的工具 |
| --- | --- |
| 誰負責實作，誰獨立審查？ | [Thala](https://github.com/hamanpaul/paulsha-thala) 是我用 Rust 重寫的派工系統，接替 [Cortex](https://github.com/hamanpaul/paulsha-cortex)。它在一個容器裡協調規劃、實作、審查與測試，關鍵決定留給人。 |
| 換了模型，還找得到上次的經驗嗎？ | [Hippo](https://github.com/hamanpaul/paulsha-hippo) 把不同 agent 的工作紀錄整理成筆記，讓下一次任務能找回相關經驗。 |
| 哪個模型適合修這類 bug？ | [PatchMUD](https://github.com/hamanpaul/paulsha-patchmud) 把軟體 issue 做成能重玩的關卡，用測試結果和成本比較 coding agent。 |
| 合併前，誰核對文件、版號與分支？ | [Conventions](https://github.com/hamanpaul/paulsha-conventions) 把跨專案共用的規則做成自動檢查。 |

**多一層派工，值得嗎？** [Thala 的 M5 實驗](https://github.com/hamanpaul/paulsha-thala/blob/d5546dd0fb9b59e717279c8ce64cc56034b241fb/docs/m5-exit-report.md#L24-L41)有 5 組配對。Thala 完成度較好，重工也較多，標準化成本是直接指派子代理的 **2.9 倍**，超過我訂的 1.5 倍上限。唯一撤回、成本最高的那題沒算進配對，結果對 Thala 有利。另外，5 組裡有 2 組的對照組沒通過整合檢查，也沒有合併。

<details>
<summary>同一個模型，我為什麼讓它排筆記，卻不讓它決定驗收？</summary>

[Hippo 的離線實驗](https://github.com/hamanpaul/paulsha-hippo/blob/b76eefdf564a5de0e592485ab0ca28279b738f56/docs/h2-offline-baseline.md#L313-L333)選了 60 題，每題都有相關筆記。用 JEV 重排搜尋結果後，前三筆的排序指標 NDCG@3 從 0.525 升到 0.725。這只量到排序，還得另外驗證工作成果。

[PatchMUD 做了三輪驗收實驗](https://github.com/hamanpaul/paulsha-patchmud/pull/43)。其中一題還有兩個相依套件沒掃描，JEV 卻在這題和變體上三次接受了「所有相依套件都不是 GPL」的結論。我保留了實驗，沒把驗收交給它。

</details>

## 離開實驗桌

- **[嘸．改](https://github.com/hamanpaul/liu-kai)** 是一套使用嘸蝦米字碼的非官方輸入法。忘了「蝦」怎麼拆？用注音打「ㄒㄧㄚ」，選字、看字碼，接著打。支援 [Android](https://github.com/hamanpaul/liu-kai/blob/main/README.md#L39-L43) 和 [Windows](https://github.com/hamanpaul/liu-kai/blob/main/windows/README.md)。
- **[ocr-from2xlsx](https://github.com/hamanpaul/ocr-from2xlsx)** 是給癌症資源中心整理月報的 Windows 原型。連拍手寫服務紀錄，批次辨識、人工校正，直接填回原有的 Excel 月報。[看操作示範](https://github.com/hamanpaul/ocr-from2xlsx/blob/main/example/ocr-from2xlsx_example.mp4)

---

[Thala 功能導覽](https://github.com/hamanpaul/paulsha-thala/tree/main/docs/architecture) · [這些工具怎麼接在一起](https://hamanpaul.github.io/hamanpaul/)

<details>
<summary>架構圖的來源與重建方式</summary>

[網頁檔](docs/index.html) · [架構事實](docs/facts.json) · [版面](docs/architecture.json) · [來源索引](docs/source-manifest.json) · [重建方式](docs/BUILD.md)

</details>
