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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：E280I1FA36Z4EP
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:07:13 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！「最新の」という言葉に関連するさまざまなトピックについて話すことができますね。具体的には、どの分野やトピックに関する最新情報が知りたいですか？例えば、テクノロジー、科学、エンターテイメント、スポーツなど、具体的な分野を教えていただければ、最新の情報をお伝えできます。また、特定の製品やサービスの最新バージョンについて知りたい場合も、その製品名やサービス名を教えてください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 105, "totalTokens": 108, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:07:19 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:07:23 Bedrock response: {"output": {"message": {"content": [{"text": "AI（人工知能）の分野では、常に新しい技術やモデルが開発されています。以下に、2023年最新のAIに関するいくつかのトピックとトレンドを紹介します。\n\n### 1. **最新の言語モデル**\n- **Open Assistant**: オープンソースで共同開発されている言語モデル。オープンなコミュニティによって改良が続けられています。\n- **Meta AIのモデル**: Meta（旧Facebook）は新しいAIモデルを発表し続けており、特に自然言語処理とコンピュータービジョンの分野で注目されています。\n\n### 2. **強化学習**\n- **AlphaGo Zeroの後継者**: DeepMindはAlphaGo Zeroの技術をさらに発展させ、新しい強化学習アルゴリズムを開発しています。\n- **Atariのゲームプレイ向上**: 強化学習アルゴリズムを用いて、Atariゲームのスコアを向上させる研究が進行中です。\n\n### 3. **コンピュータービジョン**\n- **Stable Diffusion**: テキストから画像を生成するモデルが進化し、より高品質な画像生成が可能になっています。\n- **RoboFlow**: コンピュータービジョンのデータセットとモデルの開発を支援するプラットフォームが最新版をリリースしています。\n\n### 4. **自然言語処理**\n- **GoogleのLaMDA**: Googleは対話型AI「LaMDA」をさらに発展させ、より自然な会話を実現するための研究が進行中です。\n- **BERTの進化**: BERT（Bidirectional Encoder Representations from Transformers）の改良版が発表され、より高度な言語理解が可能になっています。\n\n### 5. **AI倫理とガバナンス**\n- **AIの倫理に関する国際的な取り組み**: さまざまな国や組織がAIの倫理とガバナンスに関する新しいガイドラインを発表しています。\n- **透明性と説明可能性**: モデルの透明性と説明可能性を向上させるための研究が進行中です。\n\n### 6. **AIの応用**\n- **医療分野**: AIを用いた診断ツールや治療法が開発され、医療現場でも実用化が進んでいます。\n- **自動運転**: 自動運転技術の進化により、より安全で高度な自動"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 116, "outputTokens": 512, "totalTokens": 628, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:07:30 Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:07:34 Bedrock response: {"output": {"message": {"content": [{"text": "2023年最新のニュースをいくつかご紹介します。ただし、リアルタイムのニュースをリアルタイムで提供することはできませんが、最新のトピックやトレンドについてお伝えします。\n\n### 1. **世界的な政治状況**\n- **ウクライナとロシアの紛争**: ウクライナとロシアの紛争は継続中であり、国際的な関心事です。2023年も交渉や軍事行動が続いています。\n- **中東の情勢**: 中東地域では、サウジアラビアとイランなどによる外交的な緊張が高まっています。\n\n### 2. **気候変動と環境**\n- **気候サミット**: 2023年はCOP28（第28回国連気候変動会議）が開催され、世界のリーダーたちが気候変動対策について議論しました。\n- **極端な気象現象**: 世界各地で極端な気象現象が報告されています。特に、ヨーロッパや北アメリカでは熱波や洪水が問題となっています。\n\n### 3. **テクノロジーとイノベーション**\n- **メタバース**: メタバース（仮想現実）の開発が進み、新たなビジネスモデルや体験が提案されています。\n- **AIの進化**: AI技術の進化により、医療、金融、教育など多くの分野で応用が広がっています。\n\n### 4. **経済**\n- **インフレーション**: 世界的なインフレーションが続いており、特に食品やエネルギー価格の上昇が問題となっています。\n- **株式市場**: 世界的な株式市場は変動が激しく、さまざまな要因が株価に影響を与えています。\n\n### 5. **公衆衛生**\n- **COVID-19の状況**: COVID-19のパンデミックは収束に向かっていますが、新たな変異株の出現により注意が必要です。\n- **新たな疾病**: 世界各地で新たな感染症や疾病の発生が報告されています。\n\n### 6. **文化とエンターテイメント**\n- **映画とテレビ**: 2023年は多くの話題の映画やテレビシリーズが公開されました。特に、「オッペンハイマー」"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 638, "outputTokens": 512, "totalTokens": 1150, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：フォークの同期ができていなかったため、当初は devcontainer が古いままで terraform と aws コマンドが入らなかった。開始タグ lec07-start からブランチを作り直し、Rebuild Container を実行して解決した。plan で作られるリソースを全部読んでから apply する流れだと、36個のリソースでも何が作られ何が公開されるかを事前に確認できて安心だった。未ログインの API が 401 で拒否されることと、画面の S3 バケットが直接公開されていないことを自分の目で確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：基礎として、simplechat を自分の AWS アカウントへ Terraform でデプロイし、ログイン・会話・ログ・未認証アクセスの拒否を確認した。実装として、terraform.tfvars の model_id を Nova Micro に変更し、plan の差分確認、再デプロイ、同じ質問での応答比較を行い、最後に Nova Lite へ戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：招待メールの仮パスワードでログインし、新しいパスワードを設定した。チャットで3往復の会話ができ、応答が返ってくることを確認した。Lambda のログで `Using model: us.amazon.nova-lite-v1:0` と usage（inputTokens / outputTokens）を確認した。トークンなしで /chat へ POST すると HTTP/2 401 で拒否された。
  - 公開範囲：CloudFront の URL を知っている人はサインイン画面まで開けるが、Cognito は管理者作成のみ（allow_admin_create_user_only）で、ログインできるのは allowed_emails に登録した自分のアドレスだけである。API は Cognito オーソライザーが必須で、未認証のリクエストは 401 になる。画面配信用の S3 バケットはパブリックアクセスをすべてブロックし、CloudFront の OAC 経由でのみ読み取れる。
  - 構成：画面配信は CloudFront ＋ S3、認証は Cognito、API は API Gateway（REST API・prod ステージ）、処理は Lambda（関数名 simplechat-chat、python3.14、メモリ 128MB、タイムアウト 30 秒）が Bedrock の Amazon Nova Lite を呼び出し、ログは CloudWatch Logs（保持 7 日）に出る。Terraform の state は専用の S3 バケットに保存し、バージョニング・暗号化・ロックファイルが有効になっている。
  - 月額試算：単価は Bedrock の料金ページで確認した（Amazon Nova Lite：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン）。STEP 5 の実測 3 往復の平均は入力 約252 トークン・出力 約376 トークンで、1往復あたり 252 × 0.06 / 100万 ＋ 376 × 0.24 / 100万 ≒ $0.00011。利用量の前提として 1日100往復 × 30日 ＝ 3,000往復と置くと、Bedrock 分は月 約 $0.32 になる。Lambda・API Gateway・CloudFront・S3・Cognito もこの規模では合計で月 $0.1 程度に収まる見込みで、全体でも月 $1 未満（数十円）の目安である。固定費はほぼなく、ほぼ従量課金のみの構成である。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認、実行するコマンドの組み立て、料金単価の確認と月額試算の計算には AI アシスタントを使った。コマンドの実行、plan の差分の確認、ブラウザでのログインと会話、ログの確認は自分で行った。
- 気づき・疑問：会話履歴が毎回まとめて送られるため、往復が進むほど入力トークンが増える（3 → 116 → 638）ことがログから分かった。モデルを変える変更でも、plan を見れば影響がどのリソースに出るかを事前に確認できるのが便利だった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 から us.amazon.nova-micro-v1:0 に変更した。モデルを差し替えたときに plan の差分がどこに出るかと、同じ質問への応答がどう変わるかを確かめるため。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. 変わるのは aws_lambda_function.chat の environment の MODEL_ID のみで、Outputs の model_id も連動して変わることが表示された。
- 変更の前後の結果（同じ質問での違い）：同じ質問「Terraformとは何ですか？2〜3文で説明してください」に対し、Nova Lite は 3 文・出力 93 トークンで簡潔な説明、Nova Micro は 3 文・出力 116 トークンで、開発元（HashiCorp）や対応クラウド（AWS・Azure・Google Cloud）に触れるやや詳しい説明だった。正確さはどちらも問題なかった。切り替わったことは、apply 後の Outputs と、ログの `Using model: us.amazon.nova-micro-v1:0` で確認した（apply の最後の行は Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。
- 戻し方と、戻した結果：terraform.tfvars の model_id を us.amazon.nova-lite-v1:0 に戻し、plan と apply を実行した。Outputs の model_id が us.amazon.nova-lite-v1:0 に戻り、最終的に plan で差分がないこと（No changes）を確認した。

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

- 片付けの状況：後で行う（予定の時期：2026年12月中）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
