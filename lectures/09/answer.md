# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

使った環境：open-quri (local Docker Dev Container)
使ったモデル：gemini-3.5-flash-lite

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| #   | 質問                                                                                                                                             | 判定（○・△・×） | 一言メモ                                                                                                                                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | What commands should I use to recreate the `lec08` exercise branch if it already exists?                                                         | △               | Correctly suggested `git switch lec08`, but added an unlabeled `git merge --abort` recommendation not supported by the retrieved instructions. |
| 2   | According to Lecture 8, what are Stage 0 and Stage 1 in the Quality Gate, and which stage requires an API key?                                   | ○               | Correctly explained both stages and API key requirements. Relevant materials were retrieved and both citations were accepted.                  |
| 3   | Is completing only one of Basic, Implementation, or Advanced sufficient for Lecture 7 homework? What exactly do the Lecture 7 materials require? | ○               | Correctly identified the four sequential levels. The first search missed Lecture 7, but subsequent searches retrieved the correct material.    |

- 原因がありそうなところ（一言）：System prompt / answer generation. The model added recommendations beyond the retrieved materials without labeling them as general knowledge.
- 失敗の分類と件数：Unlabeled outside content: 1/3 No observed problem: 2/3

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：Added one sentence to \_ANSWER_RULES in pydantic_ai_engine.py, requiring steps, commands, and recommendations not found in the retrieved materials to be explicitly labeled as general-knowledge supplements.
- 比べた質問：Q1 (failure case) and Q2 (control case).
- 変更前の回答（要点）とトレースの `prompt=`：
    - Prompt: e8bc154203bc
    - Q1: △ — Correct branch-switching command, but an unsupported additional recommendation.
    - Q2: ○ — Correct explanation of the Quality Gate stages.
- 変更後の回答（要点）とトレースの `prompt=`：
    - Prompt: 657aa0594389
    - Q1: × — Still added unlabeled commands, including the invalid git pull --no-base option.
    - Q2: ○ — Correct answer, with both citations accepted.
- 違い（変わらなかった場合も、そのまま書く）：The prompt change was applied successfully, but it did not fix the original problem. The failure case became worse, while the control case remained correct. The change was reverted.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
