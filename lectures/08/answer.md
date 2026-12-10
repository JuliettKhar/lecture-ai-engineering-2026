# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格）：
  STEP 1: Pass (28 tests, 3 regression cases).
  STEP 2: Fail (3 regression cases, exit code 1).
  STEP 3: Pass after restoring the instruction.
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：Only the instruction hash changed. Citation rate dropped from 1.00 to 0.00, while search worked correctly and returned relevant pages. The missing citation instruction caused the failure.
- 気づき・疑問：Quality gates and traces help identify and prevent silent failures.

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：Evaluated gemini-3.1-flash-lite as a fallback model over 3 runs.
- 結果：All regression cases passed (100% pass and citation rates, 0% search errors). It required 2.00 model responses per question, but was slower (mean 10.3s, median 8.6s, max 27.4s).
- 気づき・疑問：Suitable as a fallback for basic functionality, but its higher latency needs consideration.

- 取り組んだレベル：実装
- やったこと：Added a rule to verify that every cited page exists in the RAG search results.
- 結果：Valid citations passed, while references to pages not retrieved by search failed. All 28 tests and 3 regression cases passed.
- 気づき・疑問： Verifying citations against retrieved pages helps detect unsupported references.

- 取り組んだレベル：発展
- やったこと：Configured GitHub Actions to run the Quality Gate automatically on pull requests.
- 結果：Removing the citation instruction caused Stage 1 to fail all 3 regression cases, while Stage 0 passed. After reverting the change, all checks passed.
- 気づき・疑問：
