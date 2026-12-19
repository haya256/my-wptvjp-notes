---
title: Subtitle Edit(字幕の編集アプリ)
nav_order: 3
summary: 字幕づくりの手順の Subtitle Edit の段階で何をするかと、文字起こし・翻訳・TTML での保存まで1つでできること
keywords: [Subtitle Edit, セットアップ, インストール, Mac, Windows, 字幕編集, SRT, TTML, Timed Text, Timed Text 1.0, 翻訳, Auto-translate, 自動翻訳, Google Translate, DeepL, 文字起こし, Speech to text, Whisper, Crisp ASR, 翻訳モード, Open original, Save as, GoTranscript]
checked: 2026-12-19
verified: 未確認
thirdparty: [Subtitle Edit, Vibe, GoTranscript, Google Translate, DeepL]
source:
  - https://github.com/SubtitleEdit/subtitleedit/releases/latest
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/faq.md
  - https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/
  - https://github.com/SubtitleEdit/subtitleedit
  - https://subtitleedit.github.io/subtitleedit/
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/overview.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/auto-translate.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/speech-to-text.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/file.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/reference/supported-formats.md
---

# Subtitle Edit(字幕の編集アプリ)

> Subtitle Edit・Vibe・GoTranscript・Google Translate・DeepL は、WordPress.tvの公式機能ではありません。WordPress.tv の字幕の手順ページで紹介されている、または Subtitle Edit の中から使える外部のツール・サービスです。紹介するだけで、推奨や保証はしません。

## 要点

- **Subtitle Edit** は、字幕ファイルを作る・直す・翻訳する・形式を変えるための、無料・オープンソースのデスクトップアプリ。WordPress.tv の公式ツールではない
- 字幕づくりの手順([01-subtitle-contribute.md](01-subtitle-contribute.md))では、「**Vibe が作った SRT を開いて、見直し・翻訳する**」段階を受け持つ
- 実は Subtitle Edit だけで、**文字起こし(Vibe の段階)から、TTML での保存(GoTranscript の段階)まで**できそう。とくに GoTranscript の段階は、Subtitle Edit で「**Timed Text 1.0**」として保存すれば、**おそらくいらない**(WordPress.tv が受け付けるかは未確認)

## Subtitle Edit とは

| 項目 | 内容 |
|---|---|
| 作者 | Nikolaj Olsson さんが中心の、オープンソースのプロジェクト(GitHub の SubtitleEdit) |
| 入手先 | [GitHub のリリースのページ](https://github.com/SubtitleEdit/subtitleedit/releases)(WordPress.tv の手順ページのリンク先もここ)・[ドキュメント](https://subtitleedit.github.io/subtitleedit/) |
| 料金・ライセンス | 無料。MIT ライセンスのオープンソース |
| 動く PC | Windows 10(22H2)以降・macOS 13 以降(Intel は 12 以降)・Linux |
| 歴史 | GitHub のリポジトリは 2014 年から。最新の **Subtitle Edit 5** で、Windows 以外でも動くように作り直された |
| 知られ方 | GitHub のスター約 15,000(2026-12-19 時点)。字幕を作る人のあいだではよく知られた定番のアプリ |
| 開発の状況 | 最新版は v5.4.0(2026-11-06)。今も活発に更新されている |
| プライバシー | 字幕や動画の中身を集めたり送ったりしない、と README に書かれている。ただし、インターネットの翻訳・文字起こしのサービスを選んだときは、そのサービスにデータが送られる |

ドキュメントにある主な機能です(2026-12-19 時点)。

- 380 以上の形式の字幕を、作る・直す・変換する
- 音声の波形を見ながら、表示する時間を合わせる
- **文字起こし**(Speech to text):Whisper など、いろいろなしくみで音声から字幕を作る
- **自動翻訳**(Auto-translate):Google Translate・DeepL・AI などで字幕を訳す
- よくあるまちがいの自動修正、スペルチェック
- 字幕を動画に焼きこむ、まとめて形式を変換する、など

## セットアップ(Mac・Windows)

2026-12-19 時点の最新版(v5.4.0)をもとにした手順です。AI(Claude)が配布ファイルとドキュメントを読んでまとめたもので、まだ誰も試していません。

### ダウンロード

[GitHub のリリースのページ](https://github.com/SubtitleEdit/subtitleedit/releases/latest)の「Assets」から、自分の PC に合うファイルを選びます。

| PC | ファイル |
|---|---|
| Mac(Apple シリコン。M1・M2 など) | `SubtitleEdit-macOS-ARM64.dmg` |
| Mac(Intel) | `SubtitleEdit-macOS-x64.dmg` |
| Windows(ふつうの PC) | `SubtitleEdit-Windows-x64-Setup.exe`(インストーラー) |
| Windows(インストールせずに使いたい) | `SubtitleEdit-Windows-x64.zip`(展開して使う) |

- `SeConv-...` で始まるファイルは、コマンドで形式を変換する別の道具。ふつうはいらない
- 動く PC:macOS 13 以降(Intel は 12 以降。14 以降がおすすめ)、Windows 10 の 22H2 以降

### Mac

1. ダウンロードした `.dmg` を開く
2. 出てきた画面で、**「Subtitle Edit.app」を「Applications」(アプリケーション)フォルダにドラッグ**する
3. 「アプリケーション」フォルダ(または Launchpad)から Subtitle Edit を開く

- v5.2.0 から、Apple の確認(公証)を受けたファイルになったので、そのまま開ける(README より)
- 動画の再生や音声の処理に使う道具(libmpv・FFmpeg)は、アプリの中に入っている。**別に入れるものはない**

### Windows

1. ダウンロードした `SubtitleEdit-Windows-x64-Setup.exe` を開く
2. 画面の案内に従ってインストールする
3. スタートメニューから Subtitle Edit を開く

- Windows では、動画の再生や音声の処理に使う道具(libmpv・FFmpeg)は入っていない。**はじめて動画を開いたときなどに、ダウンロードするか聞かれる**ので、ダウンロードする。「Options → Settings」からもダウンロードできる

### はじめて使うとき

- **画面を日本語にする**:日本語の画面の言葉のファイルがある(Japanese)。設定から画面の言語を選べるはず(どこで選ぶかは未確認)
- **文字起こし**(Video → Speech to text...):はじめて使うときに、文字起こしのしくみ(エンジン)とモデルが自動でダウンロードされる。大きなファイルなので、時間がかかることがある
- **自動翻訳**(Translate → Auto-translate...):Google Translate V1 なら、登録も API キーもいらない

## 字幕づくりの中での Subtitle Edit の役目

全体の流れの**段階3(見直し・翻訳)**で使います。全体の流れと、段階ごとのインプット・アウトプットは、[01-subtitle-contribute.md](01-subtitle-contribute.md) の「手順」にまとめてあります。

### 段階3のくわしい中身

手順ページに書かれている操作です。

1. 「File → Open」で、Vibe が作った SRT を開く
2. 翻訳するときは「Auto translate → Auto translate…」を開き、次のように選ぶ
   - Engine(翻訳のしくみ):「Google Translate V1 (free, no API key needed)」
   - Source(元の言語):動画の言語
   - Target(訳す先):英語、またはほかの言語
3. 元の言語と翻訳が、横に並んで表示される。**両方を見直して直す**(自動の文字起こしも機械翻訳も、まちがいを含む)
4. 2つの字幕を、別々のファイルに保存する。ファイル名に言語を入れる(例:`video_pl.srt`・`video_en.srt`)
5. すでに2つのファイルがあるときは、「File → Open」で翻訳の方を、「File → Open Original」で元の言語の方を開くと、並べて見直せる

メニューの名前は、手順ページと今の Subtitle Edit で少しちがう。今のドキュメントでは、自動翻訳は「**Translate → Auto-translate...**」、元の言語のファイルを並べて開くのは「**File → Open original subtitle**」になっている(手順ページが古いためと思われる)。

## Subtitle Edit だけで、どこまでできるか

Subtitle Edit のドキュメントを読むと、手順ページで別の道具を使っている段階も、Subtitle Edit でできそうです。

| 段階 | 手順ページの道具 | Subtitle Edit でやるなら | メニュー |
|---|---|---|---|
| 2. 文字起こし | Vibe | 文字起こし(Speech to text) | Video → Speech to text... |
| 3. 翻訳・見直し | Subtitle Edit | (そのまま) | Translate → Auto-translate... |
| 4. 形式の変換 | GoTranscript | TTML の形式で保存する | File → Save as... で形式に「**Timed Text 1.0**」を選ぶ |

こうすると、**道具が Subtitle Edit 1つになり、動画や字幕を外部のサイトに上げなくてすみます**(GoTranscript は、ファイルをウェブサイトに上げて変換するサービス)。

### TTML で保存するときに選ぶ形式

Subtitle Edit には、Timed Text(TTML)の形式がいくつかあります(Netflix 向け、iTunes 向け、古い下書きの版など)。選ぶのは「**Timed Text 1.0**」です。

- GoTranscript の変換ページで TTML を選ぶときの名前は「TimedText 1.0 (.xml/.ttml)」。Subtitle Edit の「Timed Text 1.0」は、**同じ規格の名前**
- Subtitle Edit のソースコードを見ると、「Timed Text 1.0」で保存したファイルは、今の TTML の正式な書き方(`http://www.w3.org/ns/ttml`)になっている
- なので、**GoTranscript で変換したのと同じ規格の TTML ができるはず**。GoTranscript の段階は、おそらくいらない

### それでも確かめたいこと

- 同じ規格でも、細かい書き方(文字のスタイルの指定など)はアプリごとにちがうことがある。WordPress.tv がそこまで気にするかは未確認
- Subtitle Edit の書き出しでは、言語の指定(`xml:lang`)の初期値が「en」(英語)になっているようだ(ソースコードを読んだかぎり)。日本語の字幕でこれが問題になるかは未確認。投稿するときに言語を選ぶので、たぶん問題にはならない
- 手順ページがなぜ GoTranscript を使っているのかは、書かれていない。手順を書いた人が Subtitle Edit で保存できることを知らなかっただけかもしれないし、何か問題があったのかもしれない

確かめる方法の案:短い動画で、Subtitle Edit の「Timed Text 1.0」で保存した TTML を投稿してみる。字幕がきちんと出れば、GoTranscript はいらないと言える。または、Slack の **#wptv** で「Subtitle Edit の Timed Text 1.0 で保存したファイルでもよいか」と聞く。

GoTranscript のくわしいことは [04-gotranscript.md](04-gotranscript.md)。

## 文字起こし(Speech to text)

- メニュー:Video → Speech to text...
- 文字起こしのしくみ(エンジン)を、たくさんの中から選べる。PC の中で動くもの(Whisper CPP、WhisperX、Crisp ASR など)と、インターネットのサービス(Google Cloud Speech-to-Text、OpenRouter など)がある
- エンジンやモデルは、**はじめて使うときに自動でダウンロード**される
- ドキュメントでは、**日本語なら「Crisp ASR」の「Cohere」(`cohere-transcribe-2-q8_0`)から始める**のがおすすめとされている。読み上げた日本語の試験では、文字のまちがいの割合は 2.0%
- ただしこれは、はっきり読み上げた音声での結果。音楽や雑音があったり、何人も同時に話したりすると、まちがいは増える。ドキュメントにも「長い作業の前に、自分の素材の数分で2つのモデルを試すとよい」とある

Vibe との違いは [02-vibe.md](02-vibe.md) の「Vibe の代わりになる方法」も参照。

## 自動翻訳(Auto-translate)

ドキュメントにある使い方です。

1. 「Translate → Auto-translate...」を開く
2. 上の並びで、翻訳のしくみ(エンジン)を選ぶ。設定は右はしの歯車
3. 同じ並びで、元の言語と訳す先の言語を選ぶ(間のボタンで入れかえられる)
4. 「Translate」を押す
5. 一覧で訳を見直す
6. 「OK」で反映する

選べる翻訳のしくみの例です。

| エンジン | 料金・準備 |
|---|---|
| Google Translate V1 | 無料、API キーはいらない(手順ページで使っているもの) |
| MyMemory | 無料 |
| Google Translate V2・DeepL・Microsoft Translator | API キーがいる |
| ChatGPT・Anthropic Claude・Gemini など AI | API キーがいる |
| Ollama・LM Studio など | 自分の PC で動かす AI。準備がいる |

- Google Translate V1 は、Google に「ふつうでない量のアクセス」と判断されると止められることがある。ドキュメントには、たいてい数分から数時間で元に戻る、とある
- 一部の行だけ訳す、訳した字幕の中で検索・置換する、決まった訳し直しの辞書を作る、といった機能もある

翻訳を Vibe(Whisper)と Subtitle Edit のどちらでするかは、[02-vibe.md](02-vibe.md) の「翻訳はどこでするか」を参照。

## 日本語の字幕で気をつけること

- 英語の動画に日本語の字幕を付けるときは、**Subtitle Edit の自動翻訳で日本語にする**(Vibe は英語にしか訳せない)
- 機械翻訳の日本語は、「です・ます」と「だ・である」がまざったり、WordPress の用語(「ブロック」「テーマ」など)の訳がそろわなかったりしやすい(一般に言われていることで、自分では確かめていない)。見直しのときに気をつける
- 日本語の字幕の1行の文字数など、WordPress.tv の決まりは見つかっていない([01-subtitle-contribute.md](01-subtitle-contribute.md) の「調べてわかった注意点」)

## メモ

- この記事は、AI(Claude)が Subtitle Edit の GitHub・ドキュメントと WordPress.tv の手順ページを読んでまとめたもの。haya256 は、Subtitle Edit を自分では試していない
- いちばん確かめたいのは、**Subtitle Edit の「Timed Text 1.0」で保存した TTML を WordPress.tv が受け付けるか**。受け付けるなら、手順がずっと簡単になる
