# 基本情報

| 項目     | 内容                                                                       |
| -------- | -------------------------------------------------------------------------- |
| 居住地   | 東京都                                                                     |
| 最終学歴 | 早稲田大学大学院基幹理工学研究科 河原大輔研究室 (自然言語処理専攻; 修士卒) |
| 資格     | TOEIC Listening & Reading Test 810 / 個人情報保護士 / 普通自動車運転免許 |
| 現所属   | Sansan株式会社                                                             |
| 職種     | ML Platform Engineer                                                       |
| リンク   | [GitHub](https://github.com/schnell3526) / [Hugging Face](https://huggingface.co/schnell) |

## Summary

GPU 基盤や CDE（Cloud Development Environment）/ Job 基盤など、ML 特有の基盤づくりを得意とする ML Platform Engineer です。学生時代の NLP 研究で約 120 ノード・960 GPU の分散学習を経験し、基盤の重要性を実感してこの道に進みました。研究者や ML エンジニアからの依頼は、背景にある課題まで確認し、必要になりそうなことを先回りして提案するよう心がけています。

現在は研究開発部門向けの 2 つの EKS クラスタ（推論基盤 Circuit、CDE / Job 基盤）のオーナーです。方針の策定、タスクの分配、レビューによるメンバー支援のほか、採用やメンタリングも担っています。課題解決では、コードを書くことを前提にせず、運用ルールや文化の醸成、OSS の活用で解決できないかを検討しています。内製を選ぶのは、保守コストに見合う理由があるときです。

主な成果：

- 開発環境へのアクセスをブラウザに限定して DLP をかける方式を提案し、全社のセキュリティ基準として採用された
- 研究開発クラスタの刷新で月額 $10,000 弱のコストを削減し、環境構築の依頼を月 10 件以上から 1〜2 件に削減
- 社内の機密データを扱える Langfuse 基盤を立ち上げ、4 プロダクトで使われる事実上の全社 LLM 評価基盤に発展

---

# 職務経歴詳細

## Sansan 株式会社（2024/04〜現在）

### セキュリティと利便性を両立する研究開発クラスタ（CDE / Job 基盤）の構築 (2026/03〜2026/10; その後改善運用)

機密データを扱う 3 部門・70 名以上（将来は約 100 名を想定）向けのクラウド開発環境と、実験を投入する Job 基盤を、発案から設計・構築・移行支援まで一貫して担当しました。

**課題**

- 1 人ごとの EC2 を Terraform で管理しており、追加・変更の依頼（月 10 件以上）がトイルになっていた
- SSH は L7 で制御できずセキュリティに不安があり、SSM は設定が煩雑だった。AI 利用の制限により、従来の構成では AI エージェントを活用した開発も難しかった
- 同時に流せる実験数がマシンの台数に縛られ、夜間は実験終了後も GPU が稼働し続けていた

**取り組み**

- CDE：Coder に移行し、インスタンスや GPU の種類、ストレージサイズなどを完全セルフサービス化。自動停止を有効にし、「常時稼働 + Savings Plans」の運用をやめた
- セキュリティ：経路を 443 番ポートに統一して認証を外部 IdP に寄せ、アクセスをブラウザに限定してエンタープライズブラウザで DLP をかける方式を提案・導入
- Job：厳格な GitOps ではなく、CLI で気軽に投入できることを最優先に設計。Karpenter で必要なときだけノードを確保し、長時間処理のオフロード先にもした
- 将来の GPU 共有（RI、Capacity Blocks for ML の H100）を見据え、Kueue を初期から導入
- クラスタ全体：ネットワーク設計、安全かつコスト効率良く CDE をノードに乗せるための NodePool 設計、New Relic へのメトリクス連携、Tetragon (eBPF) による監査ログ取得&連携、データ共有設計
- 障害対応：CDE のノードで kubelet が停止すると、PV がデタッチできず CDE を再起動できなくなる問題に対応
  - Karpenter の Node Auto Repair でも自動復旧できるが、30 分かかり利用者の体験が悪かった
  - 復旧の処理は自作せず、Auto Repair の仕組みに乗せる薄い Controller を内製して対応

**成果**

- 3 部門・70 名以上が移行
- 提案した「ブラウザ限定 + DLP」の方式が全社のセキュリティ基準になり、AI 利用制限の下でも AI エージェントを活用した開発を継続できる環境を実現
- 主に自動停止で月額 $10,000 弱を削減し、環境構築の依頼は月 1〜2 件に減少
- 月 1,000 本以上の Job が実行され（マルチノード分散学習に対応）、実験スループットが向上

**技術スタック：** EKS, Karpenter, GPU Operator, Kueue, Coder, Tetragon, New Relic, Terraform

---

### EKS アプリケーションプラットフォーム（推論基盤 Circuit）の設計・構築・運用 (2025/10〜現在)

研究開発部門向け ML 基盤「Circuit」の Platform チームで、本番 80〜250 ノード (負荷により増減) の EKS クラスタのオーナーとして設計から運用まで担当しています。

- 設計・運用体制：Platform の責務境界、IRSA の運用方針と責務移譲、マルチテナントの NodePool を設計。バージョン更新戦略や各 Controller の運用方針も策定
- アドオン更新：年 1 回の一括更新から、週 2 回程度の継続的な更新に移行
  - 約 20 種類（Karpenter, GPU Operator, Istio など）を Renovate で管理し、3 名で分担。影響を理解して更新する運用にして、知識のキャッチアップの場にした
  - こまめな Addon 更新でセキュリティを強化し、Blue/Green 方式のクラスタ更新の際のビッグバン化を解消
- AMI 更新：クラスタの更新と一体だった運用を、リリースごと（1〜2 週間に 1 回程度）に移行
  - 長寿命のワークロードで、`expireAfter` による入れ替えが Node Disruption Budget を無視して日中に起きることが課題だった
  - 入れ替えを Drift に切り替え、Budget で夜間に限定した
  - 研究開発クラスタへの先行導入で、ノードがクラスタに参加できなくなる AMI の不具合を本番展開前に発見。upstream に報告し、修正された（[awslabs/amazon-eks-ami#2855](https://github.com/awslabs/amazon-eks-ami/issues/2855)）
- prefix delegation に伴う IP prefix の fragmentation の対応
  - prefix delegation を有効にしていたため、fragmentation により連続した /28 の prefix を確保できず、Node は起動しても Pod を起動できない障害が発生
  - aws-node のログから fragmentation を疑って早期に応急対応し、その後、ダウンタイムなしでのサブネット設計の変更をリード

**技術スタック：** EKS, Karpenter, GPU Operator, Argo CD, Argo Workflows, Argo Rollouts, KEDA, Istio, Terraform, New Relic (Datadog から移行)

---

### GENIAC プロジェクト: GPU クラスタの構築 (2025/07〜2026/02、2026/07〜現在; 2027/02 終了予定)

経済産業省 GENIAC プロジェクトで、Cycle3（テーマ「視覚接地した文書特化型視覚言語基盤モデルの構築」）から現在の Cycle4（テーマ「文書に特化した指示追従能力の高い視覚言語モデルの開発」）まで、GPU クラスタの構築管理をリードしています。チームは MLOps エンジニア 1 名（自分）、ML エンジニア 3 名、プロジェクトリード 1 名です。

**技術選定**

- Cycle3：Slurm（AWS ParallelCluster）を採用。ML エンジニアの学習コストが低く、長時間の事前学習で Kubernetes に必要な Eviction 対策などを避けられ、期間限定なので標準外でも長期の負債にならないと判断
- Cycle4：マルチテナントやセキュリティを OS の設定で頑張るより、部門に知見のある Kubernetes が合理的と判断して EKS に移行。研究開発クラスタの spoke として使える設計にした

**主な取り組み**

- H100 の学習環境（p5.48xlarge（H100 × 8）、EFA、Placement Group）を Terraform で構築し、インフラ担当 1 名で 3 週間でマルチユーザー運用・監視・セキュリティ対応まで提供開始（Cycle3）
  - ODCR で確保した GPU を遊ばせないよう、非同期の Job 投入を前提にした。ノード内の GPU 共有は、cgroups の検証を経て Slurm の gres と CPU / メモリ配分のルールで実現
- GCS→S3 のキャッシュプロキシ（Google Cloud SDK・AWS SDK 互換、Go）を設計し、実装の一部はインターン生に委譲
  - 約 20TB を 100 エポック以上直接読むと転送コストは試算で約 $240,000。prefix の構造上、事前にコピーすると不要なデータも含まれるため、この方法は取れなかった
  - ML 側の変更をエンドポイント設定のみに抑え、転送料金を 1/100 以下に削減（遅延は 10〜20% 程度）。大規模な事前学習が可能になった
  - Cycle3 は各ノードに systemd で、Cycle4 は Pod 単位の認可のためサイドカーでデプロイ
- GPU 監視を構築。Cycle3 は短い準備期間に少人数で提供するため、セキュリティチェックが必要な外部 SaaS（W&B）ではなく、CloudWatch と Slack の低利用アラートを自作。Cycle4 は DaemonSet と New Relic で、SM・帯域・NVLink 使用率や Xid エラーまで収集
- CTO・情報セキュリティ部門長と折衝し、IAM Identity Center が使えない組織外アカウントで、Private Subnet とクロスアカウント IAM ロール + SSM Session Manager のアクセス経路を設計。監査ログは SIEM に、メトリクスは OAM で既存ダッシュボードに統合

**技術スタック：** AWS ParallelCluster (Slurm, CloudFormation), Amazon EKS, Terraform, Amazon CloudWatch, New Relic, Okta

**関連記事**

- [GENIAC における ParallelCluster GPU クラスタの構築記録 (Sansan Tech Blog)](https://buildersbox.corp-sansan.com/entry/2026/03/27/170000)
- [GCS→S3キャッシュプロキシで大規模ML学習のデータ転送コストを削減した話 (Sansan Tech Blog)](https://buildersbox.corp-sansan.com/entry/2026/01/07/140000)（メンタリング担当のインターン生による執筆）

---

### LLMOps 基盤の構築 (2025/05〜2026/03)

プロダクト開発チームと連携し、Langfuse (V3) の社内基盤を構築しました。チームは MLOps エンジニア 2 名、プロダクトサイドエンジニア 2 名で、導入の判断から初期構築までを担当し、運用は後任に引き継ぎました。[[外部登壇資料](https://speakerdeck.com/sansan_randd/shibuya-ai-4)]

- 判断：機密データの都合で SaaS 版は使えず、現実的な選択肢はセルフホストのみ。構成は重いものの、最も機密性の高いデータまで扱えれば利用者が見込め、提供価値が運用負担を上回ると考えて導入を決定
- 構築：EKS + ECS（ClickHouse）+ RDS / ElastiCache の構成と Okta SSO による時限式アクセス制御を実装。既存の Blue/Green デプロイに追加運用を発生させない構成にした
- 成果：4 プロダクトで利用され、LLM-as-a-Judge などのプロンプト改善にも使われる事実上の全社 LLM 評価基盤に発展

**技術スタック：** EKS, ECS, ClickHouse, RDS, ElastiCache Valkey, Okta, Terraform

---

### 採用・組織開発 (2025/04〜現在)

- MLOps エンジニアの技術面接を担当（30 名以上を面接し、テクニカルリード相当の複数名が入社）
- 求められるスキルの言語化、JD の執筆
- インターン生 2 名のメンタリング
- コミュニティイベント登壇：[渋谷 Biz × AI: ビジネスにおける AI 利活用 事例勉強会 第4回](https://sansan.connpass.com/event/380668)

---

## OSS 貢献

**Issue**

- awslabs/amazon-eks-ami：NVIDIA AMI の `pause.tar` 破損を影響範囲の調査とあわせて報告し、[修正 PR](https://github.com/awslabs/amazon-eks-ami/pull/2858) がマージされ解決（[#2855](https://github.com/awslabs/amazon-eks-ami/issues/2855)）
- argoproj/argo-rollouts：1 つの Rollout で複数の workload を参照する機能を提案（[#4565](https://github.com/argoproj/argo-rollouts/issues/4565)）
- kedacore/keda：AWS SQS scaler に、メッセージの動きに基づくスケーリングを提案（[#7327](https://github.com/kedacore/keda/issues/7327)）

**マージされた PR**

- coder/registry：vscode-web の healthcheck 先を修正（[#923](https://github.com/coder/registry/pull/923)）
- hashicorp/terraform-provider-kubernetes：exec 認証の API version を `v1` に更新（[#2823](https://github.com/hashicorp/terraform-provider-kubernetes/pull/2823)）
- pytorch/tutorials：出力層の不要な ReLU を削除（[#1644](https://github.com/pytorch/tutorials/pull/1644)）
- EducationalTestingService/factor_analyzer：`random_state` を指定して警告を解消（[#95](https://github.com/EducationalTestingService/factor_analyzer/pull/95)）

**フォークのメンテナンス**

- [schnell3526/terraform-provider-helm](https://github.com/schnell3526/terraform-provider-helm)：重要なバグ修正を取り込むコミュニティフォーク。upstream への還元も相談（[#1750](https://github.com/hashicorp/terraform-provider-helm/issues/1750)）
