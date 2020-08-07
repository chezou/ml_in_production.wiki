# ようこそ Machine Learning for productionization Wiki へ

このページは、機械学習基盤のproductionization(本番環境への適用)に関する情報を集めるためのWikiです。

機械学習を実際にプロダクションで回していくためには、様々な課題がある一方でそれを解決するためのシステム・アーキテクチャのパターンは明確になっていません。MLOpsといった言葉も話題になりつつありますが、その定義も人によって様々であり、またエンジニアリング主体の取り組みが多く、体系化された情報もまだまだ少ないです。

そこで、いわゆる "awesome ML in production" というような情報をリンク集のようなものを、このWikiで書いていければと思います。

対象となる課題・トピックは、例えば

- 機械学習基盤のアーキテクチャ
- data analysis, training, deploymentといったend to endの機械学習のパイプラインの作り方、管理方法
- モデルのライフサイクル管理・デプロイ、ガバナンス、サービング
- feature storeやデータ・モデル・パイプラインのバージョン管理、ガバナンス

などを想定していますが、これらに限らず収集できればと思います。リンク先は論文やarXivのpre printだけでなく、ブログ記事などもOKです。

こちらのWikiでまとめた情報を元に、サーベイ論文のような形で体系化をしていければと考えています。

本Wikiは[機械学習工学研究会 MLSE](https://sites.google.com/view/sig-mlse/)の「[本番適用のためのインフラと運用WG](https://sites.google.com/view/sig-mlse/wg#h.p_Of4vDn0AZIz-)」の活動の一貫として行っていますが、どなたでも書き込みしていただけます。

# Awesome ML in production list

## Overview/Rules/Philosophy
- [Why is DevOps for Machine Learning so Different? - By Ryan Dawson](https://hackernoon.com/why-is-devops-for-machine-learning-so-different-384z32f1)
  - MLの開発ライフサイクルを伝統的なサイクルと比較し、 Training, Live Predictions and Model Serving, Rollout, Governanceの4つの観点で整理
- ["Requirements to achieve MLOps"](https://docs.google.com/presentation/d/17RWqPH8nIpwG-jID_UeZBCaQKoz4LVk1MLULrZdyNCs/edit#slide=id.g6ad50e93e5_0_59)
  - MLOpsが成功するための4つの要素として、"Reproducible", "Accountable", "Collaborative", "Continuous"を掲げている

## ML pipeline/lifecycle
- [Best Practices for MLOps](https://clouddamcdnprodep.azureedge.net/gdc/gdcBjSfBN/original)
  - MLOpsに関する5つのベストプラクティスをインフォグラフィックにまとめている
- [Continuous Delivery for Machine Learning](https://martinfowler.com/articles/cd4ml.html)
  - Data Engineer/Data Scientist/Machine Learning Engineerと組織が3分割されており、DSのモデルが実験環境でしか動かない事を最大の障壁として、それをどう乗り越え後段のML Engが再利用可能としCDするかの戦いだというのが明確に。各課題のOSSでのアプローチも随所に紹介がある
- [Kubeflow Pipelinesで日本語テキスト分類の実験管理 - やむやむもやむなし](https://ymym3412.hatenablog.com/entry/2020/01/07/051653)
  - Kubeflow PipelineとAllenNLPを使った日本語テキスト分類のパイプラインの構築例

## Reproducibility/Notebook
- [[1810.08055] Ten Simple Rules for Reproducible Research in Jupyter Notebooks](https://arxiv.org/abs/1810.08055)
  - Jupyter Notebookの再現性に関する10のルール。途中でモデリング担当からみた分析のサイクル図があるが分析の観点が強く興味深い
- [KubeflowとJupyter Enterprise GatewayでJupyter Notebook環境をさらに便利に | CyberAgent Developers Blog](https://developers.cyberagent.co.jp/blog/archives/24537/)
  - KubeflowベースでJupyter Labの管理をする事例

## Model deployment

- [When is a neural net too big for production?](http://nlathia.github.io/2019/09/29/Large-NLP-in-prod/)
  - ML modelのデプロイパターンをRESTFul, Consumer, Cron Jobsの3つに整理。BERTを題材にSanicを使ったcookiecutterを紹介
  
## Model development automation

- [Efficient and Robust Automated Machine Learning](https://papers.nips.cc/paper/5872-efficient-and-robust-automated-machine-learning)
  - NIPS 2015。いわゆるAutoMLの類。特徴量加工、アルゴリズム選択、ハイパーパラメータチューニングを機械化。論文中で強調されていたのはメタ学習による効率化とアンサンブル構成。scikit-learnベースであり、[auto-sklearn](https://automl.github.io/auto-sklearn/master/)としてGitHubに実装が公開されている。

## Monitoring / Observability
- [[1909.05372] Overton: A Data System for Monitoring and Improving Machine-Learned Products](https://arxiv.org/abs/1909.05372)
  - AppleのML基盤Overtonの紹介。データのschema, data file, model tuningの情報を与えるとTF/PyTorch/CoreMLのコードを生成しデプロイまで行う。weak supervised learning, Zero-code deep learningも重要と主張
- [Analyzing anomalies with ThirdEye](https://engineering.linkedin.com/blog/2020/analyzing-anomalies-with-thirdeye)
  - 必ずしもML向けではないが、LinkedInにおける監視の仕組み。データキューブ化されたメトリクスを利用。複数のディメンションにまたがった分析を行う。

## General architectures/Surveys
- [THE DEFINITIVE GUIDE TO Machine Learning Platforms](https://s3-us-west-2.amazonaws.com/com.cloudpulsestrat/public/TWIML_ML_Platforms.pdf)
  - ML系Podcast TWIML AI Podcastの主催者によるML Platformの事例集。
- [MLOpsの歩き方](https://www.lambdanote.com/products/nmonthly-vol-1-no-1-2019)
  - 有賀によるMLOpsを中心としたML基盤の解説記事。雑誌n月刊ラムダノートは有料だが、[ドラフト版は無料](https://www.notion.so/Guide-book-for-MLOps-aab7579e4fe4496aa69f5675d989e64f)で読める
- [継続的改善をし続けるための機械学習基盤の課題](https://docs.google.com/presentation/d/e/2PACX-1vTbIOwmdWnnQWVkoMm0a5z6dg0UGCmuvDHGztsl_6krNn2gh-IOFl7Lo4-D_fFqzlyL-RtqemHolupn/pub?start=false&loop=false&delayms=3000)
  - 有賀によるIBIS 2019での発表。4つのMLOpsのManifestをベースに9つのML in productionの課題を整理している
- [Data Platform for Machine Learning](https://dl.acm.org/citation.cfm?doid=3299869.3314050)
  - AppleのML基盤MLdpのSIGMOD'19での論文。HDFS,Blob,local等様々なストレージレイヤーを抽象化しSQLで扱える、streamデータも統合、annotatinonは別テーブルに分けデータもcopy-on-writeでバージョニングする等工夫が多い。８つのML data platformの要件は重要な示唆を示している。
- [On the FaaS Track: Building Stateful Distributed Applications with Serverless Architectures](https://dl.acm.org/doi/10.1145/3361525.3361535)
  - パブリッククラウドの普及もあり、FaaS（Function as a Service）がデータ処理基盤として使われるケースも生まれてきた。本論文では、コンテナ同士が互いにデータをやり取りするような処理を、FaaS上に乗せるための技術を提案。特に機械学習をスコープに入れている。コンテナ間で共有するオブジェクトそのものを、オブジェクト更新用のメソッドとセットでストアするオブジェクトストアを提案したところが特徴的である。

# Good resources

- Knowledge Bases
  - [Awesome production machine learning](https://github.com/ethicalml/awesome-production-machine-learning)
    - MLOpsの情報を中心にproductionでのML基盤に使える技術のリストを作成している。彼らの[メールマガジン](https://ethical.institute/mle)も新しいトピックが毎週配信されて参考になる
- News
  - [The Batch - deeplearning.ai](https://www.deeplearning.ai/thebatch/)
    - Andrew Ngが主催するdeeplearning.aiの提供するメールマガジン。幅広い内容が提供されており、ethicの話やproject structureの話も含まれており、opinionatedなメールマガジン。
- Conferences
  - [MLOps Conference NYC](https://www.mlopsnyc.com/)
    - iguazio社が主催するMLの管理とオートメーションに関するカンファレンス
  - [USENIX OpML'19](https://www.usenix.org/conference/opml19), [USENIX OpML'20](https://www.usenix.org/conference/opml20)
    - MLのプロダクション・ライフサイクルに関するカンファレンス。研究と産業の横断的な取り組み。
  - [SysML Conference](https://www.sysml.cc/)
    - 学習システムのベストプラクティスとデザイン原則から、実用的な機械学習ワークフローに合わせた新しい学習方法と理論の開発など、横断的な研究を対象とする

## 国内で発表されたproductionizationに関する事例
- [What we need for?MLOps](https://speakerdeck.com/keigohtr/what-we-need-for-mlops) / Keigo Hattori(ABEJA), July 13, 2019
- [JapanTaxiにおけるML Ops 〜機械学習の開発運用プロセス〜](https://www.slideshare.net/tetsutarowatanabe/japantaximl-ops) / Tetsutaro Watanabe(JapanTaxi), Jul 13, 2019
- [メルカリの写真検索を支えるバックエンド CCSE 2019 version](https://speakerdeck.com/hnakagawa/merukarifalsexie-zhen-jian-suo-wozhi-erubatukuendo-ccse-2019-version) / 
Hirofumi Nakagawa(メルカリ), July 13, 2019
- [つらくないAirflowにむけて](https://speakerdeck.com/line_developers/toward-airflow-without-pain) / Kenji Yamauchi(LINE), May 30, 2019
- [機械学習関連の開発を効率化した話](https://speakerdeck.com/nishiba/ji-jie-xue-xi-guan-lian-falsekai-fa-wo-xiao-lu-hua-sitahua) / 西場正浩(エムスリー), May 30, 2019
- [MLOps Yearning ~ 実運用システムを構築する前にデータサイエンティストが考えておきたいこと](https://www.slideshare.net/rakutentech/mlops-yearning) / 三浦航(楽天), May 16, 2019
- [機械学習モデル精度の比較・管理について(How to evaluate & manage machine learning model)](https://www.slideshare.net/shunyaueta/how-to-evaluate-manage-machine-learning-model-daft) / Shunya Ueta(メルカリ), May 3, 2019
- [データサイエンティストが力を発揮できるアジャイルデータ活用基盤](https://www.slideshare.net/RecruitLifestyle/ss-141912626) / 田村真一(リクルートライフスタイル), Apr 24, 2019
- [AI/MLシステム開発の難しさ](https://speakerdeck.com/azaazato/mlsisutemukai-fa-falsenan-sisa) / 鈴木翔太(DeNA), April 17, 2019