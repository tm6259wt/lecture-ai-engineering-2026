## 第7回 解答

### 演習
- STEP 3 の plan の最後の行：
  ```
  Plan: 36 to add, 0 to change, 0 to destroy.
  ```
- STEP 3 の plan のうち、aws\_lambda\_function.chat のブロック（# aws\_lambda\_function.chat will be created の行から、対応する } まで）：
  ```
   # aws_lambda_function.chat will be created
   + resource "aws_lambda_function" "chat" {
   + architectures = (known after apply)
   + arn = (known after apply)
   + code_sha256 = (known after apply)
   + filename = "./.build/chat_lambda.zip"
   + function_name = "simplechat-chat"
   + handler = "index.lambda_handler"
   + id = (known after apply)
   + invoke_arn = (known after apply)
   + last_modified = (known after apply)
   + memory_size = 128
   + package_type = "Zip"
   + publish = false
   + qualified_arn = (known after apply)
   + qualified_invoke_arn = (known after apply)
   + region = "us-east-1"
   + reserved_concurrent_executions = -1
   + response_streaming_invoke_arn = (known after apply)
   + role = (known after apply)
   + runtime = "python3.14"
   + signing_job_arn = (known after apply)
   + signing_profile_version_arn = (known after apply)
   + skip_destroy = false
   + source_code_hash = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
   + source_code_size = (known after apply)
   + tags_all = {
   + "Environment" = "Dev"
   + "ManagedBy" = "Terraform"
   + "Project" = "simplechat"
   }
   + timeout = 30
   + version = (known after apply)
   + environment {
   + variables = {
   + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
   + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
   }
   }
   + ephemeral_storage (known after apply)
   + logging_config (known after apply)
   + tracing_config (known after apply)
   }
  ```
- STEP 4 の apply の最後の行：
  ```
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
  ```
- STEP 4 の cloudfront\_distribution\_id：`E2HBC95J0STOBO`
- STEP 5 のログイン前の API の結果（curl の 1 行目）：
  ```
  HTTP/2 401
  ```
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
  ```
  2026-12-14T07:15:28.734000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 Using model: us.amazon.nova-lite-v1:0
  2026-12-14T07:15:29.577000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、遠慮なくお知らせくださいね。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-14T07:15:29.595000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 REPORT RequestId: 4c97a270-6631-4eda-a71c-877cb3d8c976 Duration: 2826.58 ms Billed Duration: 3172 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 345.20 ms
  2026-12-14T07:16:22.889000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 Using model: us.amazon.nova-lite-v1:0
  2026-12-14T07:16:23.451000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ございませんが、リアルタイムの天気情報を提供することはできません。最新の天気情報を得るには、天気予報のウェブサイトやアプリ、ニュースチャンネルをご確認ください。天気は変わりやすいので、外出の際は注意してくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 48, "outputTokens": 62, "totalTokens": 110, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
  2026-12-14T07:16:23.455000+00:00 2026/12/14/[$LATEST]1d34a2642f3141ef9f0c518fb2621ac9 REPORT RequestId: c1a0299f-0012-45ca-81a9-34e8062ca14d Duration: 566.07 ms Billed Duration: 567 ms Memory Size: 128 MB Max Memory Used: 90 MB
  ```
- 気づき・疑問：
  - plan は 36 件すべてが作成（add）で、変更・削除はなかった。Lambda は `MODEL_ID` に `us.amazon.nova-lite-v1:0` を持ち、共有 Bedrock 用のロール ARN も環境変数で渡されている。
  - `aws_iam_role_policy.chat_lambda_bedrock` の `bedrock:InvokeModel` 系の許可は `Resource = "*"` で、モデルを限定していない。広めの権限なので、本番では対象モデルに絞る余地がありそうだ。
  - ログイン前の API は、API Gateway が 401 を返した。Lambda は呼ばれていないので、そのリクエストのログは出ない。
  - 1 回目のログには `Init Duration: 345.20 ms` があり（コールドスタート）、2 回目は Duration が 566.07 ms まで短くなった。
  - 疑問：共有 Bedrock への切り替え（`Switching` の行）は、確認した範囲では出ていない。自分のアカウントの Bedrock で回答できたためと考えているが、切り替えが起きる条件までは確かめていない。

### 宿題
- どこまで進んだか：基礎
- やったこと：
  - 演習の STEP 5 までを終え、Terraform で simplechat を自分の AWS アカウント（us-east-1）にデプロイした。
  - 公開範囲（CloudFront・API・S3・Cognito）を、コマンドで確認した。
  - `terraform state list` でリソースを洗い出し、役割ごとに整理した。
  - Lambda のログのトークン数と実行時間から、月額を試算した。
  - 実装・発展1・発展2 は行っていない。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **1. 動作（Lambda のログより）**
  - 時刻は 2026-12-14 07:15〜07:16（UTC）。使ったモデルは `us.amazon.nova-lite-v1:0`。
  - 1 回目（あいさつ）：入力 2・出力 33（計 35）トークン。Duration 2826.58 ms、Init Duration 345.20 ms があり、コールドスタートだった。
  - 2 回目（天気の質問）：入力 48・出力 62（計 110）トークン。Duration 566.07 ms、Billed Duration 567 ms。
  - メモリは 128 MB に対し、最大使用量は 90 MB だった。
  - 2 回目は 1 回目より入力トークンが多い。会話の履歴が入力に含まれたためと考えられる。
  - 共有 Bedrock への切り替え（`Switching` の行）は、確認した範囲では出ていない。自分のアカウントの Bedrock で回答できた。

  **2. 公開範囲**

  | 対象 | 確認方法 | 結果 | 誰が使えるか |
  |---|---|---|---|
  | 画面（CloudFront） | ログインなしで HEAD | HTTP/2 200 | URL を知っていれば誰でも画面を開ける（URL は公開しない） |
  | チャット API | ログインなしで POST | 401（UnauthorizedException） | Cognito でログインした人だけ。API Gateway が拒否するので、Lambda は呼ばれない |
  | S3 バケット | 直接アクセス | 403 Forbidden | 一般公開されていない。CloudFront 経由（OAC）でだけ読める |
  | サインアップ | Cognito の設定 | `AllowAdminCreateUserOnly: true` | 管理者（Terraform）が作ったユーザーだけ。`allowed_emails` のアドレスのみ |

  画面ファイルは見られるが、ログインしないと API は使えず、回答も得られない。

  **3. 構成（`terraform state list` より）**

  | 役割 | 対応するリソース |
  |---|---|
  | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
  | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html` / `config_js` / `frontend[...]` |
  | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、`aws_api_gateway_authorizer.cognito` |
  | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
  | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
  | 回答の生成 | Bedrock のリソースは作らない。`aws_iam_role_policy.chat_lambda_bedrock`（呼び出し権限）と、Lambda の環境変数 `MODEL_ID` で使う |
  | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |

  **4. 月額試算（無料利用枠を引く前）**

  前提：
  - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月
  - Lambda：128 MB（0.125 GB）、1 回あたり 600 ms（ログの Duration 566 ms を切り上げ。コールドスタートは除く）
  - 単価（us-east-1、オンデマンド、2026-12-14 に確認）
    - Bedrock Nova Lite：入力 USD 0.06、出力 USD 0.24（100 万トークンあたり）。Bedrock の Amazon Nova の料金ページ（米国東部、Standard ティア、地理的クロスリージョン推論およびリージョン内）で確認した。
    - Lambda：USD 0.20/100 万リクエスト、USD 0.0000166667/GB 秒（x86）
    - API Gateway（REST）：USD 3.50/100 万リクエスト
  - 計算式：推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）

  結果：

  | ケース | 1 回あたりのトークン（入力/出力） | Bedrock | Lambda | API Gateway | 合計 |
  |---|---|---|---|---|---|
  | A：ログの 2 回目と同じ | 48 / 62 | USD 0.36 | USD 0.03 | USD 0.07 | 約 USD 0.45 |
  | B：会話が続く想定（仮定） | 500 / 300 | USD 2.04 | USD 0.03 | USD 0.07 | 約 USD 2.14 |

  - 費用の大半は Bedrock のトークン課金。会話が続くと履歴が入力に積み上がるので、増えやすい。
  - B のトークン数は、実測ではなく仮定である。
  - `us.` の推論プロファイルは、追加のルーティング料金がなく、呼び出し元リージョンの通常料金が適用される。
  - プロンプトキャッシュは、このアプリでは使っていないので、試算に含めていない。

  無料利用枠の確認（別に確かめた条件）：
  - Lambda：毎月 100 万リクエスト、400,000 GB 秒（期限なし）。この試算（20,000 件、1,500 GB 秒）は枠内で、実質 USD 0。
  - API Gateway：恒久の無料枠は確認できなかった。アカウントの作成日で条件が異なる（2025-07-15 より前は新規アカウントの 12 か月間・月 100 万コール、以降は期限付きのクレジット）。長期の試算では、リクエスト課金を計上する。
  - CloudFront：毎月 1 TB の転送と 1,000 万 HTTP(S) リクエスト（期限なし）。
  - CloudWatch Logs：取り込み・保存とも毎月 5 GB。
  - Cognito：月 10,000 MAU まで無料（期限なし）。
  - S3：単体の恒久枠は確認できなかった。画面ファイルは数 MB 程度で、リクエストも少なく、金額は無視できる。
  - CloudFront・S3・CloudWatch Logs・Cognito は、この規模なら無料枠内に収まる見込みだが、実際の転送量・ログ量は測っていない（未実測）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：演習・宿題の手順の案内、plan・ログの読み方の確認、試算スクリプトと answer.md の下書き、Lambda・API Gateway・CloudFront などの単価と無料枠の調査（外部の AI ツール）。
  - 自分で確かめた範囲：
    - すべてのコマンドを自分で実行し、plan・apply・curl・ログ・公開範囲の結果を自分の環境で得た。
    - Nova Lite の単価は、Bedrock の料金ページで自分で確かめた。
    - 試算の質問数・トークン数・実行時間の前提は、ログの値をもとに自分で決めた。ケース B のトークン数は仮定である。
  - 自分で確かめていない範囲：Lambda・API Gateway・CloudFront・CloudWatch Logs・Cognito の単価と無料枠は、外部の AI ツールが示した公式ページの内容を使った。各ページとの照合は、個別にはしていない。
- 気づき・疑問：
  - 費用を左右するのは、LLM のトークン数だった。会話履歴を毎回送る設計では、1 回あたりの入力が増える。履歴の上限や `maxTokens` の設定が、費用の管理に効きそうだ。
  - 画面の URL は誰でも開けるが、API はログインが必須で、S3 は直接読めない。公開してよいもの（画面ファイル）と、守るもの（API）が分かれていると確認できた。
  - 疑問：API Gateway に恒久の無料枠がない場合、リクエストが増えたとき、API Gateway の費用（USD 3.50/100 万件）は Bedrock と比べてどの程度の割合になるか。

#### 実装 の記録
- 変更したところと理由：（未実施）
- plan の差分（最後の行と、変わるリソース）：（未実施）
- 変更の前後の結果（同じ質問での違い）：（未実施）
- 戻し方と、戻した結果：（未実施）

#### 発展1 の記録
- 接続先と、使ったモデル：（未実施）
- API の仕様（認証・リクエストとレスポンスの形）：（未実施）
- API キーの渡し方：（未実施）
- 観測した失敗と、その原因・修正の根拠：（未実施）
- 動作の結果（Lambda のログなど）：（未実施）
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの Using model:）：（未実施）

#### 発展2 の記録
- 2-1 判断の基準（Green を出す前に決めたもの）：（未実施）
- 2-1 Green の変更：（未実施）
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：（未実施）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：（未実施）
- 2-1 切り替えたか、切り戻したか、その理由：（未実施）
- 2-1 切り戻しにかかった時間：（未実施）
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：（未実施）
- 2-2 使った AI と、指示（貼り付け）：（未実施）
- 2-2 ① デプロイの報告と、自分の判断：（未実施）
- 2-2 ② カナリアの状況の報告と、自分の判断：（未実施）
- 2-2 ③ 切り替えの報告と、自分の判断：（未実施）
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：（未実施）

### 片付け
- 片付けの状況：後で行う（予定の時期：2026-12-14 中）
- terraform destroy の最後の行：（片付け後に記入。`Destroy complete! Resources: 36 destroyed.` と表示される想定）
- state 用のバケットの削除（delete-state-bucket.sh の最後の行。バケット名に含まれるアカウント ID は伏せます）：（片付け後に記入）
