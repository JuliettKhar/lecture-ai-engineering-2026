# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2E3EZE6PD1ES2
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
  2026-12-01T07:44:12.162000+00:00 2026/12/01/[$LATEST]1f279a4825ec42668f33cc71bdd8a464 Using model: us.amazon.nova-lite-v1:0
  2026-12-01T07:44:14.536000+00:00 2026/12/01/[$LATEST]1f279a4825ec42668f33cc71bdd8a464 Bedrock response: {"output": {"message": {"content": [{"text": "Cloud deployment refers to the process of setting up and configuring cloud computing resources, such as virtual machines, storage, networks, and applications, to support an organization's IT infrastructure and operations. It involves selecting the appropriate cloud service model (e.g., Infrastructure as a Service (IaaS), Platform as a Service (PaaS), or Software as a Service (SaaS)), choosing a cloud deployment model (e.g., public, private, hybrid, or community), and provisioning the necessary resources in the cloud environment.\n\nKey aspects of cloud deployment include:\n\n1. **Cloud Service Models**:\n - **IaaS (Infrastructure as a Service)**: Provides virtualized computing resources over the internet.\n - **PaaS (Platform as a Service)**: Offers hardware and software tools over the internet, typically for application development.\n - **SaaS (Software as a Service)**: Delivers software applications over the internet, on a subscription basis.\n\n2. **Cloud Deployment Models**:\n - **Public Cloud**: Cloud services are delivered over the public internet and shared across multiple organizations.\n - **Private Cloud**: Cloud infrastructure is used exclusively by a single organization, providing greater control and security.\n - **Hybrid Cloud**: Combines public and private cloud environments, allowing data and applications to be shared between them.\n - **Community Cloud**: Shared cloud infrastructure used by a specific community of consumers with common concerns (e.g., security, compliance).\n\n3. **Provisioning**:\n - The process of setting up and configuring cloud resources, which can be automated using tools and scripts to streamline the deployment process.\n\n4. **Configuration Management**:\n - Ensuring that cloud resources are correctly configured and maintained according to organizational policies and standards.\n\n5. **Integration**:\n - Integrating cloud services with existing on-premises infrastructure and applications to create a cohesive IT environment.\n\n6. **Security and Compliance**:\n - Implementing security measures and ensuring compliance with regulatory requirements when deploying resources in the cloud.\n\n7. **Monitoring and Management**:\n - Continuously monitoring and managing cloud resources to ensure optimal performance, availability, and cost efficiency.\n\nBy carefully planning and executing cloud deployment, organizations can leverage the scalability, flexibility, and cost-effectiveness of cloud computing to meet their business needs."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 459, "totalTokens": 464, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-01T07:44:14.543000+00:00 2026/12/01/[$LATEST]1f279a4825ec42668f33cc71bdd8a464 REPORT RequestId: 9b666c05-be44-44af-a3aa-7936964f2e0a Duration: 4172.84 ms Billed Duration: 4499 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 325.58 ms
```

- 気づき・疑問：I deployed the chat application locally from my Mac using Terraform and AWS CLI, without GitHub Codespaces. Terraform allowed me to review the infrastructure changes before deployment. And not encountered in any problems.

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 発展2
- やったこと：Completed all levels: AWS deployment, configuration changes, Gemini API integration, Blue/Green deployment, canary testing, and rollback with Codex.
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：Deployed SimpleChat successfully using CloudFront, S3, Cognito, API Gateway, Lambda, and Amazon Bedrock (Nova Lite). The frontend was publicly accessible, but API requests required authentication; unauthenticated requests returned HTTP 401. CloudWatch confirmed successful execution. Estimated Bedrock inference cost: $2.21/month for 20,000 requests, excluding other AWS services.
- AI ツールを使った箇所と、自分で確かめた範囲：Used ChatGPT for troubleshooting, and cost estimation, and Codex for AI-assisted deployment. I independently reviewed Terraform plans, tested API responses, checked CloudWatch logs, and approved deployment decisions.
- 気づき・疑問：Terraform plans and monitoring are essential for safe deployment.

### 基礎 の記録

### Monthly inference cost estimate

- Model: Amazon Nova Lite (us.amazon.nova-lite-v1:0).
- Pricing: US geographic cross-region inference, Standard tier.
- Assumed usage: 100 users × 10 questions/day × 20 days = 20,000 requests/month.
- Observed token usage: 5 input tokens and 459 output tokens per request.
- Monthly input tokens: 100,000.
- Monthly output tokens: 9,180,000.
- Input cost: 100,000 / 1,000,000 × $0.06 = $0.006.
- Output cost: 9,180,000 / 1,000,000 × $0.24 = $2.2032.
- Estimated monthly inference cost: $2.21.

This estimate excludes AWS Lambda, API Gateway, CloudFront, S3, CloudWatch Logs, and any applicable free-tier discounts. Actual costs depend on traffic and conversation history length.

Source: https://aws.amazon.com/bedrock/pricing/

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：Changed maxTokens from 512 to 64 in simplechat/lambda/index.py to observe how the generation limit affects response length and execution time.
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：Used the question: "Explain the difference between cloud deployment and serverless architecture. Give three examples of AWS services and explain their roles."

Before (512 tokens): 512 output tokens, stopReason: max_tokens, Lambda duration 5232.44 ms. After (64 tokens): 64 output tokens, stopReason: max_tokens, Lambda duration 2692.83 ms.

- 戻し方と、戻した結果：Restored maxTokens from 64 to 512 in simplechat/lambda/index.py. Redeployed the Lambda function using Terraform after reviewing the change plan. The response became longer again, confirming that the original generation limit was restored.

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini API (generateContent endpoint), model gemini-3.5-flash-lite.
- API の仕様（認証・リクエストとレスポンスの形）：Lambda sends an HTTPS POST request to Gemini `generateContent` using the `x-goog-api-key` header and `contents` with `user`/`model` roles. Gemini returns generated text in `candidates` and token usage in `usageMetadata`. Lambda converts the response to the existing frontend JSON format.
- API キーの渡し方：Stored the Gemini API key in AWS Secrets Manager. Terraform passes the secret ARN to Lambda, which retrieves the key using `secretsmanager:GetSecretValue` and sends it in the `x-goog-api-key` header.
- 観測した失敗と、その原因・修正の根拠：During Terraform validation, two undeclared-resource errors occurred: a remaining reference to the removed Bedrock IAM policy document and a missing CloudWatch log group declaration. I removed the obsolete IAM policy reference and restored the log group resource. The subsequent Terraform plan succeeded.
- 動作の結果（Lambda のログなど）：CloudWatch confirmed successful Gemini execution: 9 input tokens, 19 output tokens, `finishReason: STOP`, Lambda duration 2798.84 ms, and memory usage 91 MB. No errors.
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Restored the original Bedrock configuration. Plan: 1 to add, 1 to change, 1 to destroy. CloudWatch confirmed Using model: us.amazon.nova-lite-v1:0.

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：No invocation errors, successful responses, and acceptable execution time. If Green fails these checks, roll back to Blue.
- 2-1 Green の変更：Added print("Deployment version: GREEN") to Lambda for identifying Green executions in CloudWatch. Published Green as v2 while keeping Blue as v1.
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  Alias setup: 3 to add, 3 to change, 2 to destroy.
- Canary (90/10): 0 to add, 1 to change, 0 to destroy.
- Switch to Green (100%): 0 to add, 1 to change, 0 to destroy.
- Rollback to Blue (100%): 0 to add, 1 to change, 0 to destroy.

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 invocations: Blue (v1) — 28, Green (v2) — 2. CloudWatch confirmed Deployment version: GREEN for v2. No errors appeared in the filtered logs.
- 2-1 切り替えたか、切り戻したか、その理由：Switched to Green (v2) after successful canary testing, then rolled back to Blue (v1) to verify the rollback procedure. Confirmed that the alias points to v1 with no additional routing.
- 2-1 切り戻しにかかった時間：Rollback took 8.92 seconds via Terraform, including approximately 1 second to update the Lambda alias.
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：Changed the Lambda alias directly through AWS CLI to v2. Terraform detected the drift and proposed function_version: 2 → 1 (Plan: 0 to add, 1 to change, 0 to destroy). Chose to restore AWS to the Terraform configuration (v1).
- 2-2 使った AI と、指示（貼り付け）：AI: OpenAI Codex

```text

Help me complete Lecture 7 Advanced 2-2 following lectures/07/problem.md.

Working directory: simplechat/terraform.

Create a new Green version by changing maxTokens to 16. Keep Blue v1 unchanged.

Acceptance criteria:

Zero invocation errors.

Response time no more than 2× Blue.

No truncated responses (stopReason must not be max_tokens).

Stop for explicit approval at three checkpoints:

Before deployment: report the Terraform plan and affected resources.

After Canary 90/10: report version counts, errors, response times, and truncation; recommend switching or rolling back.

Before final switch/rollback: show the plan and wait for approval.

Never use auto-approval, apply unreviewed plans, expose credentials, or run terraform destroy. Stop if unexpected changes occur.
```

- 2-2 ① デプロイの報告と、自分の判断：Codex reported 0 to add, 1 to change, 0 to destroy, affecting only the Lambda function. No deletions or replacements. I reviewed the report and approved deployment, keeping Blue v1 unchanged.
- 2-2 ② カナリアの状況の報告と、自分の判断：Codex reported 26 Blue and 4 Green invocations, with zero errors. Green was faster but all 4 responses ended with max_tokens. I accepted Codex's recommendation to roll back to Blue v1 because Green failed the response completeness criterion.
- 2-2 ③ 切り替えの報告と、自分の判断：Codex prepared a rollback plan: 0 to add, 1 to change, 0 to destroy, affecting only aws_lambda_alias.live. I approved the rollback. After applying, the alias pointed to Blue v1, the API returned 200, and Terraform reported No changes.
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：Codex initially found maxTokens = 64 instead of the expected 512 and proposed additional Terraform changes. I requested an explanation and verification before approval. No approval rules were violated.

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：The cleanup script deleted 52 object versions and 34 delete markers but failed to delete the bucket automatically. I manually deleted the empty state bucket and confirmed 404 Not Found.

The Gemini API secret was scheduled for deletion in AWS Secrets Manager.
