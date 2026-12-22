# Paul · hamanpaul

Embedded systems engineer · [繁體中文](https://github.com/hamanpaul)

**I build the tools I wish I had. Then I build the tools to test them.**

## One UART. Who has to close their terminal?

I'm watching a board boot. An AI agent needs to send a command. I built [serialwrap](https://github.com/hamanpaul/serialwrap#english) so I can keep my terminal open. People and agents share one serial port, queue their writes, and see what the board sends back. It runs on Linux, WSL, and Windows.

**[Install serialwrap](https://github.com/hamanpaul/serialwrap#install)** · [Watch the demo](https://github.com/hamanpaul/serialwrap/blob/main/brag-output/brag.mp4) · [Explore the architecture](https://hamanpaul.github.io/serialwrap/architecture/architecture.html)

<a href="https://github.com/hamanpaul/serialwrap"><img src="https://raw.githubusercontent.com/hamanpaul/serialwrap/main/brag-output/brag.gif" alt="A human console and multiple AI agents sharing a UART through serialwrap" width="640"></a>

## The command finished. Where did the 50 lines go?

I built [TestPilot](https://github.com/hamanpaul/testpilot-core) to run repeatable tests on devices using plugins. Then I turned it on serialwrap itself. One test in the [regression plugin](https://github.com/hamanpaul/serialwrap/blob/main/docs/regression-plugin.md) asks a board to print `L1` through `L50` in the background and reads the output back in chunks.

```mermaid
flowchart LR
  T["TestPilot plugin"] -->|"Submit command"| S["serialwrap"]
  S -->|"UART"| D["Board"]
  D -->|"Print 50 lines"| S
  S -->|"Read in chunks"| T
```

On one run, serialwrap reported `done` and `lost: False`. [The list of chunks was empty.](https://github.com/hamanpaul/serialwrap/issues/159) A second run reproduced it.

The [fix](https://github.com/hamanpaul/serialwrap/pull/163) started capturing output before sending the command. The same test passed on the board. The [regression test](https://github.com/hamanpaul/serialwrap/blob/e556224ab3d656acff3c8700205a4b834910d55f/regression/serialwrap_regression/cases/f04_session_semantics.py#L95-L165) still checks that **every marker from `L1` to `L50` appears exactly once.**

[No board handy? Try the TestPilot sample plugin.](https://github.com/hamanpaul/testpilot-core/tree/main/examples/sample_echo#try-it)

## When several agents work on the same project

| Question | What I built |
| --- | --- |
| Who writes the code and who reviews it? | [Thala](https://github.com/hamanpaul/paulsha-thala), the Rust successor to [Cortex](https://github.com/hamanpaul/paulsha-cortex), coordinates planning, implementation, independent review, and testing in one container. People make the key decisions. |
| Can a new agent pick up where another left off? | [Hippo](https://github.com/hamanpaul/paulsha-hippo) turns work logs from different agents into searchable notes for future tasks. |
| Which model should tackle this kind of bug? | [PatchMUD](https://github.com/hamanpaul/paulsha-patchmud) turns issues into replayable challenges and compares coding agents on test results and cost. |
| Who checks the docs, version, and branch before a merge? | [Conventions](https://github.com/hamanpaul/paulsha-conventions) runs shared checks across my repositories. |

**Does orchestration pay off?** In [five matched pairs from Thala's M5 experiment](https://github.com/hamanpaul/paulsha-thala/blob/d5546dd0fb9b59e717279c8ce64cc56034b241fb/docs/m5-exit-report.md#L24-L41), Thala did better on completion but needed more rework. Normalized cost was **2.9×** that of direct subagent assignment, above my 1.5× ceiling. The comparison favored Thala because it left out its only withdrawn task, also its most expensive one. In two of the five pairs, the direct-assignment run failed its integration gate and was never merged.

<details>
<summary>Why let a model rank notes but keep it out of acceptance decisions?</summary>

In [Hippo's offline experiment](https://github.com/hamanpaul/paulsha-hippo/blob/b76eefdf564a5de0e592485ab0ca28279b738f56/docs/h2-offline-baseline.md#L313-L333), each of the 60 queries had relevant notes. Reranking the candidates with JEV raised NDCG@3 from 0.525 to 0.725. Whether better rankings lead to better work is a separate question.

[PatchMUD ran three rounds of experiments](https://github.com/hamanpaul/paulsha-patchmud/pull/43) on using JEV for acceptance decisions. In one scenario, a license scan had skipped two dependencies. JEV still accepted the claim that none of the dependencies were GPL-licensed. It did so three times across the case and its variants. I kept the experiments and left JEV out of acceptance decisions.

</details>

## Away from the bench

- **[嘸．改 (liu-kai)](https://github.com/hamanpaul/liu-kai)** is an unofficial Boshiamy Chinese input method for [Android](https://github.com/hamanpaul/liu-kai/blob/main/README.md#L39-L43) and [Windows](https://github.com/hamanpaul/liu-kai/blob/main/windows/README.md). Forgot the code for 蝦? Type its pronunciation in Zhuyin (ㄒㄧㄚ), pick the character, see the code, and keep typing.
- **[ocr-from2xlsx](https://github.com/hamanpaul/ocr-from2xlsx)** is a Windows prototype for a cancer resource center. Staff can photograph handwritten service records in batches, correct the OCR results, and fill in their existing Excel report. [Watch the workflow](https://github.com/hamanpaul/ocr-from2xlsx/blob/main/example/ocr-from2xlsx_example.mp4)

---

[Thala architecture guide](https://github.com/hamanpaul/paulsha-thala/tree/main/docs/architecture) · [How the tools fit together](https://hamanpaul.github.io/hamanpaul/)

<details>
<summary>Sources and build instructions for the map</summary>

[HTML](docs/index.html) · [Facts](docs/facts.json) · [Layout](docs/architecture.json) · [Sources](docs/source-manifest.json) · [Build instructions](docs/BUILD.md)

</details>
