# 予測から学ぶ深層学習

「2ページ読むのに何分かかる？」から始めて、「『猫が』の次にどんな文字が来る？」までを Python で試す、日本語の自習用ノートです。

**本編16章、発展編23章、付録8編**を収録しています。学習と生成は CPU で試せます。外部のデータセットや学習済みモデルは使いません。

- [学習の道筋と各章の実験](book/_outline.md)
- [教材の設計・生成環境の比較・章の追加方法](dev-docs/DESIGN.md)

| 部 | 問い | 手を動かして確かめること |
| --- | --- | --- |
| 1 | 予測が外れたら、何を変える？ | 読書時間の予測で損失を測り、重みを更新する |
| 2 | ニューロンを重ねると何が変わる？ | 直線では分けられない点を分類し、手計算と自動微分を比べる |
| 3 | 文章の続きはどう予測する？ | 文字をクラスと考え、次の文字を選ぶ操作を繰り返す |
| 4 | Transformer は文脈をどう使う？ | Attention を組み立て、小さな言語モデルで文章を生成する |

## 各章を試す

各章のコードは単独で動くので、途中の章からでも実験できます。全章に図を使った比較実験と、解答を個別に開ける演習を2問ずつ用意しています。

第1章の学習率、第5章のロジットの倍率、第12章の温度は、HTML 上でスライダーを動かして試せます。表示する値はビルド時に Python で計算したものです。「全条件を表で見る」を開くと、数値を並べて比較できます。

| 原稿 | 試すこと |
| --- | --- |
| [第1章　重みを一度更新する](book/one-step.qmd) | 学習率を変え、予測が正解を通り過ぎる様子を見る |
| [第2章　入力が増えると、重みはどう増えるか](book/inputs.qmd) | 図の重みとバイアスを別々にゼロにして4冊の予測を比べる |
| [第3章　いくつもの記録に合う直線を探す](book/gradient-descent.qmd) | 数値微分と勾配を照合し、予測の直線と損失の曲線を描く |
| [第4章　初めて読む本にも当たるか](book/evaluation.qmd) | 未知の本で線形モデルと訓練用の平均を返す方法を比べる |
| [第5章　数値をクラスの確率に変える](book/softmax.qmd) | 正解の確率が半分になると損失はどう変わるか調べる |
| [第6章　直線では分けられない点を分ける](book/relu.qmd) | XOR の境界と各ニューロンの反応を描く |
| [第7章　手前の層までどうやって直すか](book/backprop.qmd) | 逆伝播と数値微分で同じ重みの勾配を求める |
| [第8章　PyTorch で同じモデルを学習する](book/autograd.qmd) | 勾配を照合し、隠れ層の幅を変えて過学習を観察する |
| [第9章　文章から入力と正解を作る](book/tokens.qmd) | 文字を ID に変換して正解を1文字ずらす |
| [第10章　直前の1文字だけで予測する](book/bigram.qmd) | 隣り合う文字を数え、検証文の損失を測る |
| [第11章　複数の文字をベクトルで扱う](book/embedding.qmd) | 2文字の埋め込みをつなげて次の文字を予測する |
| [第12章　予測を繰り返して文を作る](book/generation.qmd) | 同じ重みで貪欲法と温度を変えた抽選を試す |
| [第13章　Self-Attention を1ヘッドだけ作る](book/attention.qmd) | 3文字を混ぜる割合を手計算と PyTorch で照合する |
| [第14章　未来の文字を見せない仕組み](book/causal-mask.qmd) | 後ろの文字を変えて因果マスクの効果を調べる |
| [第15章　小さな Transformer を組む](book/transformer.qmd) | 2ヘッドのモデルを組み、途中で切った文の出力を照合する |
| [第16章　小さな言語モデルを学習して比べる](book/comparison.qmd) | 同じ短文で3方式の損失、生成例、学習時間を比べる |

**第1章の計算だけ試す場合**は Python 3 があれば十分です。「Python で試す」にあるコードを `step.py` にコピーし、`python3 step.py` を実行します。学習率を `0.125` から `0.75` に変えると、損失が 2 から 32 に変わります。

**本として読む場合**はリポジトリのルートで次を実行し、表示された URL を開きます。事前に [uv](https://docs.astral.sh/uv/getting-started/installation/) をインストールしてください。

```sh
uv sync --locked
uv run quarto preview book
```

`uv sync --locked` は Python 3.12 を必要に応じて取得し、`.venv` に Quarto CLI、Jupyter、NumPy、Matplotlib、PyTorch などを `uv.lock` に記録したバージョンでインストールします。仮想環境の有効化は不要です。プレビューは Ctrl+C で終了し、次回からは `uv run quarto preview book` だけで開けます。

**第2章以降のコードを試す場合**は、各章の最初の「Python コード」をファイルに保存し、リポジトリのルートで `uv run inputs.py` のように実行します。続く実験は、同じファイルの末尾に追加のコードを順に貼って実行できます。第8章からは PyTorch を CPU で使います。

**セルを編集しながら試す場合**は、読みたい章を Notebook に変換して上から順に実行します。次は第3章の例です。ほかの章でも上の表の原稿と同じファイル名を使えます。

```sh
uv run quarto convert book/gradient-descent.qmd
uv run jupyter lab book/gradient-descent.ipynb
```

Notebook は実験用のコピーです。Quarto のタブや折りたたみの記法は一部テキストのまま表示されます。再変換で残したい変更を失わないよう、実験は別名で保存し、教材の修正は `.qmd` に反映します。

## 発展編を選ぶ

[発展編の全23章と実験一覧](book/_outline.md#その先の選択肢)から途中の章にも進めます。各章の「本編で復習」から、実験で使う考え方を説明した節に戻れます。「Python コード」などの折りたたみを上から順に開き、同じファイルに貼って実行してください。

| 入口 | 中心となる実験 |
| --- | --- |
| [発展編A　現代の LLM はどう作られるか](book/pretraining.qmd)（5章） | [全文と回答だけの勾配を比べる](book/instruction.qmd) |
| [発展編B　大きなモデルを効率よく動かす](book/parallel.qmd)（6章） | [第16章のモデルに KV キャッシュを実装する](book/kv-cache.qmd) |
| [発展編C　言語モデルを活用する](book/retrieval.qmd)（6章） | [図書館の案内を使って検索と回答を別々に評価する](book/grounding.qmd) |
| [発展編D　言語以外への応用](book/pixels.qmd)（6章） | [縦線と横線の画像と説明文を対応付ける](book/multimodal.qmd) |

GPU の転送量は配列の大きさから見積もります。図書館の例では回答や関数の呼び出し案を固定し、外部 API なしで処理を検査します。画像はすべてコードで作ります。

## 付録を引く

本編の各章の末尾から、関連する計算と用語に移れます。HTML 版の用語集では、日本語、読み、英語、説明文で絞り込めます。例えば「こうばい」で勾配消失や勾配爆発も見つかります。

| 原稿 | 調べられること |
| --- | --- |
| [付録A　数式の記号と読み方](book/symbols.qmd) | 添字、総和、更新の矢印、章によって意味の変わる文字 |
| [付録B　線形代数](book/linear-algebra.qmd) | 内積、行列の積、Attention の転置、逆伝播での積 |
| [付録C　微分と勾配](book/calculus.qmd) | 微分係数、連鎖律、偏微分、数値微分による検算 |
| [付録D　確率と統計](book/probability.qmd) | 平均と分散、期待値、条件付き確率、独立 |
| [付録E　指数と対数](book/exponents.qmd) | 確率の積と対数の和、大きなロジットを扱う方法 |
| [付録F　情報理論](book/information.qmd) | エントロピー、交差エントロピー、KL ダイバージェンス、パープレキシティ |
| [付録G　NumPy と PyTorch の操作早見表](book/array-guide.qmd) | 軸や型の指定、ブロードキャスト、分類の損失、学習と評価の切り替え |
| [付録H　用語集](book/glossary.qmd) | 話題別の見出し語と、本文や数学付録の該当箇所へのリンク |

## 静的 HTML を生成する

```sh
uv run quarto render book
uv run python -m http.server 8000 --bind 127.0.0.1 --directory book/_book
```

[ローカルの教材](http://127.0.0.1:8000/)を開きます。HTML ファイルを直接開くと、ブラウザによっては目次などの JavaScript が動かないので、上記のように HTTP 経由で確認します。

配信に必要なのは生成された `book/_book/` の中身だけです。HTML ではビルド時に計算した結果をタブで比較できます。Python の実行は手元の PC で行います。

## GitHub Actions と公開範囲

[教材のビルドと公開](.github/workflows/book.yml)は、`master` への push とプルリクエストでコードの検算を含むビルドを行います。**通常の push では公開しません。**

個人用に非公開で読みたい場合はローカル配信を使います。GitHub Pages は、リポジトリが非公開でもサイトが外部に公開される場合があります。[GitHub の公開範囲に関する注意事項](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

公開する場合は、GitHub のリポジトリで次の操作をします。

1. **Settings → Pages** の公開元で **GitHub Actions** を選びます。[GitHub Pages のワークフロー設定](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
2. **Actions → 教材のビルドと公開 → Run workflow** で **GitHub Pages に公開する** にチェックを入れて実行します。ビルドが成功すると、生成物だけが Pages に配信されます。

### GitHub Actions の依存関係を更新する

[gh-actions-lock](https://github.com/github/gh-actions-lock) を `gh extension install github/gh-actions-lock` で導入します。ワークフローの `uses` を変更したら、リポジトリのルートで `gh actions-lock` を実行し、[actions.lock](.github/workflows/actions.lock) の差分を確認してワークフローと一緒にコミットします。`gh actions-lock --no-fix` でファイルを変更せずに検証できます。
