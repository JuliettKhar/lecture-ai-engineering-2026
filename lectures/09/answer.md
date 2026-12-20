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

- 取り組んだレベル：基礎
- 仮説（実装・発展）：Not required for the Basic level.
- 結果（発展は、秒数かトークン数の前後も）：I evaluated 20 questions using open-quri with Gemini 3.5 Flash Lite. The results were 12 correct (○), 8 partially correct (△), and 0 incorrect (×). The main issues were rejected citations (4 cases), insufficient grounding or unsuccessful retrieval (2 cases), using materials from the wrong lecture (1 case), and unsupported recommendations (1 case). Some answers also required unexpectedly high token usage.
- 気づき・疑問：I learned that a correct answer does not necessarily mean the RAG system is working correctly. Even when relevant documents were retrieved, some citations were rejected or the model relied on general knowledge instead of the course materials. Examining retrieval traces was particularly useful for identifying these problems.
  I also found the environment setup unnecessarily complicated. I used a Docker Dev Container to avoid installing course-specific dependencies directly on my Mac, but additional port and proxy configuration was required to access the application. Providing a ready-to-run Docker Compose environment with clearly documented ports would help students spend more time on the actual RAG evaluation exercise.

- 取り組んだレベル：実装
- 仮説（実装・発展）：The system prompt does not sufficiently enforce the separation between information supported by retrieved materials and additional recommendations based on general knowledge. Adding an explicit instruction to label unsupported steps and commands might improve answer grounding.
- 結果（発展は、秒数かトークン数の前後も）：I evaluated 20 questions: 12 correct (○), 8 partially correct (△), and 0 incorrect (×). I then added one sentence to \_ANSWER_RULES in pydantic_ai_engine.py and compared a previously problematic question with a control question.
  Failure case (Q1): △ → ×. The modified answer still included unsupported commands and introduced an invalid git pull --no-base option. - Control case (Q2): ○ → ○. The answer remained correct. - Prompt fingerprints: e8bc154203bc → 657aa0594389. - The change did not resolve the original problem and was reverted.
- 気づき・疑問：I learned that making a prompt instruction more explicit does not necessarily improve answer quality. The modified prompt introduced a new error while preserving the correct control answer. This showed me why comparing both failure and control cases is important before accepting a change.I also observed recurring citation validation problems. In four of the 20 questions, the model referenced source IDs that were rejected as non-visible. I would like to investigate whether this is related to the handling of retrieved document IDs.
