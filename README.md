# 予測から学ぶ深層学習

「2ページ読むのに何分かかる？」から始めて、「『猫が』の次にどんな文字が来る？」までを Python で試す、日本語の自習用ノートです。

**現在は全4部・16章の構成案と、実行できる第1章の試作があります。** 第2章以降は執筆予定です。

- [学習の道筋と各章の実験](book/_outline.md)
- [教材の設計・生成環境の比較・章の追加方法](DESIGN.md)
- [第1章「重みを一度更新する」の原稿](book/one-step.qmd)

| 部 | 問い | 手を動かして確かめること |
| --- | --- | --- |
| 1 | 予測が外れたら、何を変える？ | 読書時間の予測で損失を測り、重みを更新する |
| 2 | ニューロンを重ねると何が変わる？ | 直線では分けられない点を分類し、手計算と自動微分を比べる |
| 3 | 文章の続きはどう予測する？ | 文字を分類先と考え、次の文字を選ぶ操作を繰り返す |
| 4 | Transformer は文脈をどう使う？ | Attention を組み立て、小さな言語モデルで文章を生成する |

## 第1章を試す

**計算だけ試す場合**は Python 3 があれば十分です。第1章の「Python で試す」にあるコードを `step.py` にコピーし、`python3 step.py` を実行します。学習率を `0.125` から `0.75` に変えると、損失が 2 から 32 に変わります。

**本として読む場合**はリポジトリのルートで次を実行し、表示された URL を開きます。事前に [uv](https://docs.astral.sh/uv/getting-started/installation/) をインストールしてください。

```sh
uv sync --locked
uv run quarto preview book
```

`uv sync --locked` は Python 3.12 を必要に応じて取得し、`.venv` に Quarto CLI や Jupyter などを `uv.lock` に記録したバージョンでインストールします。仮想環境の有効化は不要です。プレビューは Ctrl+C で終了し、次回からは `uv run quarto preview book` だけで開けます。

**セルを編集しながら試す場合**は次を実行します。上から順にセルを実行し、最初のセルの `one_step(0.125)` を変えてみてください。

```sh
uv run quarto convert book/one-step.qmd
uv run jupyter lab book/one-step.ipynb
```

Notebook は実験用のコピーです。Quarto のタブや折りたたみの記法は一部テキストのまま表示されます。再変換で残したい変更を失わないよう、実験は別名で保存し、教材の修正は `.qmd` に反映します。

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
