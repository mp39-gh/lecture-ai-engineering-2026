# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-14T07:40:33.139000+00:00 ... Using model: us.amazon.nova-lite-v1:0
2026-12-14T07:40:36.067000+00:00 ... Bedrock response: （usage: inputTokens=6, outputTokens=512, totalTokens=518）
2026-12-14T07:40:36.080000+00:00 ... REPORT RequestId: [省略] Duration: 4866.92 ms Billed Duration: 5224 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 356.44 ms

```text

```

- 気づき・疑問：
TerraformでAWSのリソースをまとめて構築できることを確認した。
Cognitoによる認証が設定されており、ログイン前のAPIアクセスはHTTP 401で拒否された。
ログから、LambdaがAmazon BedrockのNova Liteを呼び出していることと、トークン使用量・実行時間を確認できた。
Lambdaの実行時間やトークン使用量を記録することで、利用料金の試算に必要な情報を取得できると分かった。
## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
1. 動作確認

TerraformでAWS環境にアプリケーションをデプロイし、CloudFront経由で画面にアクセスできることを確認した。

Cognitoから届いた仮パスワードでログインできた。

初回ログイン後、新しいパスワードに変更できた。

チャット画面から質問を送信し、Amazon Bedrockによる回答が返ることを確認した。

ログインせずにAPIを呼び出した場合、HTTP 401（認証エラー）が返ることを確認した。

CloudWatch Logsで確認した内容：

実行日時：2026-12-14 07:40:33 UTC

使用モデル：us.amazon.nova-lite-v1:0

入力トークン数：6

出力トークン数：512

Lambda実行時間：4,866.92 ms

課金対象実行時間：5,224 ms

最大メモリ使用量：90 MB

2. 公開範囲・認証

画面はCloudFront経由で公開されており、URL自体にはアクセスできる。

チャット機能の利用にはCognitoによるログインが必要。

API GatewayにはCognito Authorizerが設定されており、ログイン情報を付けずにAPIを呼び出すと401が返る。

画面にはCreate Accountのタブがなく、Terraformで許可されたメールアドレス以外はサインアップ・ログインできない。

そのため、画面のURLを知っているだけではチャット機能を利用できない。

3. AWSリソースの構成

Terraformのstate listで作成されたリソースを確認した。

・役割
AWSサービス

・主なTerraformリソース

●画面の配信
Amazon CloudFront
aws_cloudfront_distribution.website

●画面ファイルの保存
Amazon S3
aws_s3_bucket.website、aws_s3_object.frontend、aws_s3_object.index_html

●利用者の認証
Amazon Cognito
aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed

●APIの入口
Amazon API Gateway
aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito、aws_api_gateway_stage.prod など

●アプリの処理
AWS Lambda
aws_lambda_function.chat

●回答の生成
Amazon Bedrock
LambdaからAmazon Nova Liteを呼び出す。IAMポリシーで呼び出し権限を設定

●ログ
Amazon CloudWatch Logs
aws_cloudwatch_log_group.chat_lambda

●実行権限
AWS IAM
aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock など

CloudFrontが画面を配信し、画面ファイルはS3に保存されている。利用者の認証はCognitoが担当し、認証済みのリクエストをAPI Gatewayが受け付ける。API GatewayからLambdaが呼び出され、LambdaがAmazon Bedrockに問い合わせて回答を生成する。Lambdaの実行ログはCloudWatch Logsに保存される。

4. 月額試算

教材の例に従い、以下の利用量を仮定した。

利用者数：100人
1人あたりの利用回数：1日10回
月間利用日数：20日
月間質問数：100 × 10 × 20 = 20,000回

STEP 5で取得したログのusageをもとに、1回あたりのトークン数を以下とした。

入力：6トークン
出力：512トークン

使用モデルはus.amazon.nova-lite-v1:0。料金ページで確認した単価を入力$0.06／100万トークン、出力$0.24／100万トークンとして計算した。

月額料金(推論)：
20,000 × ((6 × 0.06 ÷ 1,000,000) + (512 × 0.24 ÷ 1,000,000))
= 約$2.46／月

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを利用してコマンドの実行方法やAWSリソースの役割の整理、月額試算を行った。一方で、Terraformの実行結果、ログイン・質問への回答、401応答、CloudWatch Logsの内容は自分で確認した。

- 気づき・疑問：
Terraformのplanで作成予定のリソースを確認し、apply後に実際のAWSリソースが作成されたことを確認できた。

また、画面が表示されるだけではなく、ログイン認証、APIの認可、Bedrockによる回答生成、CloudWatch Logsへの記録まで一連の動作を確認できた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
