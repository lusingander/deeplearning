# 教材の開発ガイド

[教材の設計と技術選定](DESIGN.md)に、執筆方針、生成環境の比較、章を追加するときの確認事項をまとめています。以下のコマンドはすべてリポジトリのルートで実行します。

## ローカルでプレビューする

[uv](https://docs.astral.sh/uv/getting-started/installation/) をインストールしてから次のコマンドを実行し、表示された URL を開きます。

```sh
uv sync --locked
uv run quarto preview book
```

`uv sync --locked` は Python 3.12 を必要に応じて取得し、`.venv` に Quarto CLI、Jupyter、NumPy、Matplotlib、PyTorch などを `uv.lock` に記録したバージョンでインストールします。仮想環境の有効化は不要です。プレビューは Ctrl+C で終了し、次回からは `uv run quarto preview book` だけで開けます。

## 各章のコードを試す

**第1章の計算だけ試す場合**は Python 3 があれば十分です。「Python で試す」にあるコードを `step.py` にコピーし、`python3 step.py` を実行します。学習率を `0.125` から `0.75` に変えると、損失が 2 から 32 に変わります。

**第2章以降のコードを試す場合**は、各章の最初の「Python コード」をファイルに保存し、`uv run inputs.py` のように実行します。続く実験は、同じファイルの末尾に追加のコードを順に貼って実行できます。第8章からは PyTorch を CPU で使います。

**セルを編集しながら試す場合**は、読みたい章を Notebook に変換して上から順に実行します。次は第3章の例です。ほかの章でも[章の一覧](../book/_outline.md)から原稿のファイル名を確認できます。

```sh
uv run quarto convert book/gradient-descent.qmd
uv run jupyter lab book/gradient-descent.ipynb
```

Notebook は実験用のコピーです。Quarto のタブや折りたたみの記法は一部テキストのまま表示されます。再変換で残したい変更を失わないよう、実験は別名で保存し、教材の修正は `.qmd` に反映します。

## スライダーの表示を確認する

第1章の学習率、第5章のロジットの倍率、第12章の温度は、HTML 上でスライダーを動かして試せます。表示する値はビルド時に Python で計算したものです。「全条件を表で見る」を開くと、数値を並べて比較できます。

## 静的 HTML を生成する

```sh
uv run quarto render book
uv run python -m http.server 8000 --bind 127.0.0.1 --directory book/_book
```

[ローカルの教材](http://127.0.0.1:8000/)を開きます。HTML ファイルを直接開くと、ブラウザによっては目次などの JavaScript が動かないので、上記のように HTTP 経由で確認します。

配信に必要なのは生成された `book/_book/` の中身だけです。HTML ではビルド時に計算した結果をタブで比較できます。Python の実行は手元の PC で行います。

## GitHub Actions と公開範囲

[教材のビルドと公開](../.github/workflows/book.yml)は、`master` への push とプルリクエストでコードの検算を含むビルドを行います。**通常の push では公開しません。**

個人用に非公開で読みたい場合はローカル配信を使います。GitHub Pages は、リポジトリが非公開でもサイトが外部に公開される場合があります。[GitHub の公開範囲に関する注意事項](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

公開する場合は、GitHub のリポジトリで次の操作をします。

1. **Settings → Pages** の公開元で **GitHub Actions** を選びます。[GitHub Pages のワークフロー設定](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
2. **Actions → 教材のビルドと公開 → Run workflow** で **GitHub Pages に公開する** にチェックを入れて実行します。ビルドが成功すると、生成物だけが Pages に配信されます。

### GitHub Actions の依存関係を更新する

[gh-actions-lock](https://github.com/github/gh-actions-lock) を `gh extension install github/gh-actions-lock` で導入します。ワークフローの `uses` を変更したら、リポジトリのルートで `gh actions-lock` を実行し、[actions.lock](../.github/workflows/actions.lock) の差分を確認してワークフローと一緒にコミットします。`gh actions-lock --no-fix` でファイルを変更せずに検証できます。
