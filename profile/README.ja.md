<div align="center">

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/kuritomo-hero.png" width="100%" alt="ソウルの路地の先、クリニックの前で手を振るクリともマスコット">

# クリとも

**写真1枚で韓国のクリニックと処方薬を確認できる、日本人旅行者向けLINEボット**

DigiMan Hackathon 2026「ソウルにいる日本人を喜ばせてください」出品作

<sub>現在ハッカソンで開発中のため、企画とアーキテクチャは実装の過程で一部変更される場合があります。</sub>

[한국어](https://github.com/DigiMan-Hackathon-2026/.github/blob/main/profile/README.md) · **日本語**

</div>

## LINEで使ってみる

<div align="center">

<a href="https://lin.ee/ZTiO4l3"><img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/line-qr.png" width="180" alt="クリとも LINE友だち追加QRコード"></a>

LINEアプリでQRコードを読み取るか、スマートフォンで[友だち追加リンク](https://lin.ee/ZTiO4l3)をタップして、クリともを友だちに追加してください。

</div>

## 技術スタック

LINEアプリはLINE Messaging API、Node.js、TypeScript、Next.jsで作り、AWSソウルリージョン（ECS、SQS、RDS PostgreSQL）で運用しています。バックエンドとAIパイプラインはPython、FastAPI、VLM/OCR、LightGBM、CatBoost、Qdrant、Gemini、Claudeを中心に構成しています。

![LINE](https://img.shields.io/badge/LINE_Messaging_API-06C755?logo=line&logoColor=white&style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white&style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white&style=flat-square) ![AWS](https://img.shields.io/badge/AWS_ECS_%2F_SQS_%2F_RDS-232F3E?&style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=flat-square) ![VLM / OCR](https://img.shields.io/badge/VLM_%2F_OCR-555555?&style=flat-square) ![Apple Vision / Tesseract](https://img.shields.io/badge/Apple_Vision_%2F_Tesseract-555555?&style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-EB5E28?&style=flat-square) ![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?&style=flat-square) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?logo=huggingface&logoColor=black&style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?logo=qdrant&logoColor=white&style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white&style=flat-square) ![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white&style=flat-square)

## プロジェクトの背景

短い日程でソウルを訪れて肌・美容の施術を受ける日本人旅行者は、来院の前と後の2回、情報の空白に直面します。施術前には、SNS広告や予約ページで知ったクリニックが正式に開設届を出した医療機関なのか、保健福祉部に登録された外国人患者誘致機関なのかを、日本語で直接確かめる方法がほとんどありません。施術を終えた後も同じです。薬局で受け取る薬の袋や箱には韓国語しか書かれておらず、自分が飲む薬がどんな成分で、何に気をつけるべきかを把握するのは困難です。

クリともは、専用アプリのインストールや複雑なメニュー操作を必要とせず、いつものLINEトークに広告のスクリーンショットや薬の写真を送るだけで、この問題の解決を目指します。送られた画像から要点を読み取り、韓国の公共データと照合したうえで、旅行者がすぐに理解できる日本語の結果カードにまとめて返します。

## 私たちが守るデータ原則

医療と医薬品の情報は、誤った案内がそのまま健康上のリスクにつながるため、モデルの推測や拡大解釈を排除する方向でシステムを設計しました。

クリともは特定の病院や医薬品をおすすめ・評価せず、医学的な診断や違法性の判定も行いません。健康保険審査評価院、韓国保健産業振興院、食品医薬品安全処などの公的機関の公共データに掲載された事実をお伝えします。その際、公式データで確認できた事実と確認できない領域をはっきり分けて表示します。たとえば、外国人患者誘致機関の登録有無は公式データで確認しますが、現場の日本語通訳の常駐、施術の品質、最終的な支払額は未確認の項目として線を引きます。

案内カードには、データの出典機関と基準日を明示することを原則とします。同じ名前の病院や含有量だけが違う同一製品群のように照合結果が曖昧な場合は、勝手に1件に決めつけず、候補を示してユーザー自身に選んでもらいます。読み取れない写真や名簿にない項目は「確認不可」と明確に案内します。服用と施術の最終判断は現場の医師と薬剤師に委ねることを、すべての応答の前提とします。

## 利用の流れと仕組み

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/flow-ja.png" width="100%" alt="利用の流れ">

利用の流れは大きく、施術前のクリニック確認と施術後の医薬品確認に分かれます。クリニックの広告や予約確認画面をトークに送ると、医療機関名、所在地、診療科目、開設日、外国人患者誘致機関の登録有無をまとめた安心情報カードを受け取れます。確認できたクリニックに来院について問い合わせたいときは、AI電話の受信に同意した病院に限り、AI通訳電話で代わりに尋ねることができます。施術後に薬局で受け取った薬の袋や箱を撮影して送ると、それぞれの薬の主成分、効能・効果、服用時の注意事項が日本語で届きます。案内の後に「妊娠中でも服用できますか？」のように気になることを質問すると、その医薬品の公式な許可文書を検索し、根拠に基づいて回答します。

この過程でシステムは、認識の正確さに応じて応答を4つの状態に分けます。公式データの1件と正確に一致すればすぐに結果カードを送り、似た名前や含有量の違いで複数の候補がある場合は選択肢を表示して確認を求めます。公式名簿に見つからない、または信頼度の基準に満たない場合は推測せず未確認カードを送り、光の反射や低解像度で文字が読めない場合は撮り直しをお願いします。

## 役割分担とリポジトリ

サービス全体は、ユーザー接点、エンティティマッチング、ドメインデータ処理という3つのレイヤーに分かれ、レイヤーとモジュールごとに担当者がいます。3つのサービスモジュールは、[kuritomo](https://github.com/DigiMan-Hackathon-2026/kuritomo)リポジトリにコミット履歴ごと1つにまとめています。

| 領域 | 担当 | リポジトリ | 状況 |
|---|---|---|---|
| ユーザーフロー・UI/UX | 유예은 | — | 対話の流れと画面の設計 |
| Layer 1・対話インターフェースと運用 | 이상무 | [line-agent](https://github.com/DigiMan-Hackathon-2026/line-agent) | AWSソウルリージョンで分散運用中 |
| Layer 2・認識とエンティティマッチング | 허민영 | [chikumyeon-matching](https://huggingface.co/chikumyeon-team/chikumyeon-matching) | マッチングモデルv1.2.1連携 |
| Layer 3・クリニック情報 | 한시온 | [kurinikku](https://github.com/DigiMan-Hackathon-2026/kurinikku)（非公開） | API実装済み、マッチングモデル連携 |
| Layer 3・医薬品情報 | 최도일 | [kusuri](https://github.com/DigiMan-Hackathon-2026/kusuri)（非公開） | API実装済み、LINE連携 |
| 統合リポジトリ | 한시온 | [kuritomo](https://github.com/DigiMan-Hackathon-2026/kuritomo)（非公開） | 3モジュール統合 |
| 開発ツール | 임종훈 | [line-stack](https://github.com/DigiMan-Hackathon-2026/line-stack)（非公開） | チームで試験運用中 |

### ユーザーフロー・UI/UX（유예은）

旅行者がLINEトークの中で迷わないよう、写真を送り、結果カードを読み、候補を選び、追加で質問するまでのユーザーフローと画面（UI/UX）を設計します。

### Layer 1・対話インターフェースと運用（이상무）

ユーザーが直接触れるLINEアプリです。Webhookで画像とテキストメッセージを受け取って各モジュールに渡し、処理結果を日本語の案内メッセージとボタンで表示します。写真の文字はクリニック・医薬品モジュールのVLMで読み取り、失敗した場合はApple VisionまたはTesseractで直接読み取ります。

本番環境はAWSソウルリージョンで、Webhook（web）、写真処理（worker）、通話・管理画面（call）の3つのECSサービスに分かれ、それぞれ個別にスケールします。webがLINEイベントをSQS FIFOキューに入れると、2つのアベイラビリティゾーンに分かれたworkerが取り出して処理し、データベースにはMulti-AZのRDSを使います。確認できたクリニックにKATでAI通訳電話をかける機能と、電話番号簿・通話記録・LINE送信量を管理する管理ダッシュボードもこのリポジトリにあります。

### Layer 2・認識とエンティティマッチング（허민영）

画像内の日本語・英語の病院名や韓国語の医薬品名を、韓国の公式名簿の標準名称に結び付ける中核パイプラインです。写真から抽出したテキストを受け取り、病院はLightGBM、薬はCatBoostベースのモデルで候補を絞り込み、一致する確率を計算します。この確率に応じて、1件に確定、候補を提示、未確認のいずれかを決めます。Hugging Faceにあるモデルはすべて허민영さんが作成したもので、各モジュールは公開リポジトリのバージョンを固定し、同じ結果が出るようにして使っています。

### Layer 3・クリニック情報（한시온）

`kurinikku`リポジトリは、広告写真や読み取った文字を受け取り、マッチングモデルでクリニックを特定して安心情報カードを返します。広告には日本語・英語の名前しかなく、公式名簿には韓国語の名前しかないため、その間をつなぎ、カードの名称と住所を日本語に翻訳します。マッチングモデルに障害が起きた場合は、公共データから作ったSQLiteの名簿で直接探します。健康保険審査評価院の医療機関情報と、韓国保健産業振興院の外国人患者誘致機関の状況をもとにしています。

한시온さんは、3つのモジュール（line-agent、kurinikku、kusuri）をコミット履歴ごとまとめた統合リポジトリ`kuritomo`も担当しています。

### Layer 3・医薬品情報（최도일）

`kusuri`リポジトリは、Python（FastAPI）のAPIサーバーと、LINEボット連携用のTypeScriptクライアント（`clients/line-bot`）で構成されています。食品医薬品安全処の医薬品許可情報をもとに、医薬品名の一覧を標準成分と品目コードに対応付け（`/v1/drug/prescription`）、薬の効能と注意事項を日本語に翻訳して提供します（`/v1/drug/info`）。薬のパッケージ写真を受け取り、Geminiで名前を読み取る経路（`/v1/drug/photo`）もあります。追加の質問（`/v1/drug/ask`）には、QdrantベクトルDB（`embeddinggemma`）とGeminiを組み合わせたRAGパイプラインで、許可文書の原文を根拠に回答します。

### 開発ツール（임종훈）

`line-stack`リポジトリには、Claude Codeエージェントが実際のAndroid端末のLINE画面でボットの返信を確認してから作業を完了するようにする開発プラグインと、テスト用ボット（`hello-bot`）が含まれています。

2026年11月22日の初回企画会議でアイデアを検証するために作ったプロトタイプは、[idea](https://github.com/DigiMan-Hackathon-2026/idea)リポジトリに保管しています。

## ドキュメント

企画・会議・調査ドキュメントの原文は[チームのNotion](https://app.notion.com/p/digiman-hackerthon-420ac708f27580199ef4f2b8eeb36591)で管理し、要約版のPDFは[docs](https://github.com/DigiMan-Hackathon-2026/docs)リポジトリにまとめています。リンク先はすべて日本語版です。一覧はdocsリポジトリのREADMEにあります。

| 区分 | ドキュメント |
|---|---|
| プロダクト | [PRD](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.1_クリとも_PRD.pdf)・[TRD](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.2_クリとも_TRD.pdf)・[最終アイデアの導出過程](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.3_最終アイデアの導出過程と工夫点.pdf)・[UX企画案](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.7_UX企画案（ユ・イェウン）.pdf) |
| モジュール・モデル | [kusuriモジュール企画案](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.4_クスリ_モジュール企画案（チェ・ドイル）.pdf)・[マッチングモデル開発案](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.5_マッチングモデル_第1次開発案（ホ・ミニョン）.pdf)・[マッチングモデル最終報告書](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.6_病院・薬マッチングモデル_最終報告書_v1.2.2（ホ・ミニョン）.pdf)・[マッチングモデル入力仕様](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.9_マッチングモデル_入力仕様・特徴量説明書.pdf)・[薬袋マスキング（LIFF）](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/企画案/Doc2.8_薬袋マスキング（LIFF）の工夫点.pdf) |
| ビジネス | [クリともビューティー事業企画案](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/事業企画案/クリともビューティー%20パーソナルカラー予約事業案（最終）.pdf) |
| ユーザー調査 | [ソウル体験アンケート・インタビューまとめ（5名）](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/インタビュー/ソウル経験アンケート・インタビュー統合整理（ヒアリング5名）.pdf) |
| 議事録 | 企画 [第1回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第1回会議議事録（2026-11-20）.pdf)・[第2回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第2回会議議事録（2026-11-21）.pdf)・[第3回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第3回会議議事録（2026-11-22）.pdf)・[第4回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第4回会議議事録（2026-11-24）.pdf)・[第5回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第5回会議議事録（2026-11-25）.pdf)・[第6回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/企画第6回会議議事録（2026-11-26）.pdf)、開発 [第1回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/開発第1回会議議事録（2026-11-27）.pdf)・[第2回](https://github.com/DigiMan-Hackathon-2026/docs/blob/main/日本語/議事録/開発第2回会議（最終）議事録（2026-11-28）.pdf) |

## チーム

<img src="https://raw.githubusercontent.com/DigiMan-Hackathon-2026/.github/main/profile/images/kuritomo-mascot.png" width="140" align="right" alt="クリともマスコット">

このプロジェクトは、チームリーダーの최도일を含む6人のメンバーで制作しています。

| 名前 | GitHub | 役割 |
|---|---|---|
| 최도일（チェ・ドイル）・リーダー | [@novvvv](https://github.com/novvvv) | チーム統括、医薬品モジュール（kusuri）、組織紹介ドキュメント |
| 한시온（ハン・シオン） | [@zionhann](https://github.com/zionhann) | クリニックモジュール（kurinikku）、統合リポジトリ（kuritomo） |
| 이상무（イ・サンム） | [@sangmu1126](https://github.com/sangmu1126) | LINEアプリ（line-agent）、AWS運用 |
| 임종훈（イム・ジョンフン） | [@ImJongHoon](https://github.com/ImJongHoon) | 開発ツール（line-stack） |
| 허민영（ホ・ミニョン） | [@Moomooti](https://github.com/Moomooti)| マッチングモデル（Hugging Face） |
| 유예은（ユ・イェウン） | | ユーザーフロー、UI/UX |
