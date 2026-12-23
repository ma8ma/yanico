# yanico

[![PyPI version](https://img.shields.io/pypi/v/yanico.svg)](https://pypi.python.org/pypi/yanico/)
[![Python versions](https://img.shields.io/pypi/pyversions/yanico.svg)](https://pypi.python.org/pypi/yanico/)
[![CI](https://github.com/ma8ma/yanico/workflows/CI/badge.svg)](https://github.com/ma8ma/yanico)

Yet Another Niconico-douga Command-line Interface

## Description

**yanico** は [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0) ライセンスで公開されている
[ニコニコ動画](http://www.nicovideo.jp/) にアクセスするためのCUIコマンドです。
メインコマンド **yan** (*yanico* の先頭3文字)に続けて
サブコマンドを指定することで機能を実行します。
**機能を集めることができる** CUIコマンドを目標にゆっくり開発していきます。
パッケージに含むREADME等のドキュメントは日本語で先に書いていきます。

## Feature

* **yan** コマンドの体系は git や mercurial のようなサブコマンドの集合です。
* ログインのセッション情報などはブラウザから取得します。

  * Firefoxのセッション情報を取得します。
  * 他のブラウザへの対応は未定です。
  * コマンドからログインする機能は今のところ未定です。

* Python と setuptools の知識が必要ですが、
  ユーザーが **独自にコマンドを追加** することができます。

## Requirement

* [Python](https://www.python.org/) (バージョン3.11以降)
* [pip](https://pip.pypa.io/)
* [setuptools](https://setuptools.pypa.io/) (バージョン 80 以降)
* [setuptools_scm](https://pypi.org/project/setuptools-scm/) (バージョン 8 以降)
* サードパーティ製のHTTPライブラリ(予定)

## Install

PyPI のリリース版をインストールする:

```sh
pip install yanico
```

[リポジトリ](https://github.com/ma8ma/yanico) の最新版をインストールする:

```sh
pip install git+https://github.com/ma8ma/yanico
```

## Usage

* ホームディレクトリに設定ファイル `.yanico.conf` を置きます。
  `[session]` セクションに実行時に使用するセッション情報を読み込む
  **ブラウザのタイプ** `type` と **プロファイルのパス** `profile`
  を設定してください。

設定例:

```sh
cat <<EOF >~/.yanico.conf
[session]
type = firefox
profile = /home/user/path/to/firefox/profile
EOF
```

コマンド例:

```sh
yan subcommand arg1 arg2
```

## Development

開発に使う追加のツールをインストールする:

```sh
pip install 'yanico[dev]'
```

## Testing

テストを行うには [pytest](https://docs.pytest.org/) を実行する:

```sh
pytest
```

コードカバレッジ ([coverage](https://coverage.readthedocs.io/))を計測して結果を表示する:

```sh
coverage run -m pytest
coverage report
```

## Code check

コードをチェックするには [pylint](https://pypi.org/project/pylint/) を実行する:

```sh
pylint setup.py tests/ yanico/
```

## Type check

型をチェックするには [mypy](http://mypy-lang.org/) を実行する:

```sh
mypy yanico/
```

## Code formatting

ソースコードを整形するには [black](https://github.com/psf/black) を実行する:

```sh
black .
```

## What's New

**v0.4.1 (2026-12-23)**

* README を reStructuredText (.rst) から Markdown (.md) に変換しました。
  pypi.org の厳格なHTMLレンダリングを回避します。

**v0.4.0 (2026-12-23)**

* Python 3.10のサポートを終了しました。

**v0.3.0 (2025-12-23)**

* Python 3.9のサポートを終了しました。

以前のバージョンでの変更は [CHANGES.ja.md](https://github.com/ma8ma/yanico/blob/master/CHANGES.ja.md) を見てください。

## TODO

* コマンドを追加する方法のドキュメントを書く (v1.0.0までには書く)

Copyright (C) 2015-2026 Masayuki Yamamoto
