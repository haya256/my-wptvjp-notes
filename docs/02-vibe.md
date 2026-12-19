---
title: Vibe(文字起こしアプリ)と、その代わりになる方法
nav_order: 2
summary: 字幕づくりの手順の Vibe の段階で何を入れて何が出てくるか、翻訳はどこでするか、Vibe 以外の方法との比較
keywords: [Vibe, セットアップ, インストール, Mac, Windows, 文字起こし, 書き起こし, transcription, 音声認識, Whisper, whisper.cpp, SRT, MP4, 字幕, Subtitle Edit, YouTube 自動字幕, 代替, 比較, 翻訳, 英語字幕, "--task translate", turbo]
checked: 2026-12-19
verified: 未確認
thirdparty: [Vibe, Whisper, whisper.cpp, Subtitle Edit, YouTube]
source:
  - https://github.com/thewh1teagle/vibe/releases/latest
  - https://github.com/thewh1teagle/vibe/blob/main/docs/DEBUG.md
  - https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/
  - https://github.com/thewh1teagle/vibe
  - https://thewh1teagle.github.io/vibe/
  - https://github.com/SubtitleEdit/subtitleedit
  - https://github.com/openai/whisper
  - https://github.com/ggml-org/whisper.cpp
  - https://support.google.com/youtube/answer/6373554
---

# Vibe(文字起こしアプリ)と、その代わりになる方法

> Vibe・Whisper・whisper.cpp・Subtitle Edit・YouTube は、WordPress.tvの公式機能ではありません。WordPress.tv の字幕の手順ページで紹介されている、またはその代わりに使えそうな外部のツール・サービスです。紹介するだけで、推奨や保証はしません。

## 要点

- **Vibe** は、動画や音声を自分の PC の中で文字起こしする、無料・オープンソースのデスクトップアプリ。WordPress.tv の公式ツールではない
- 字幕づくりの手順([01-subtitle-contribute.md](01-subtitle-contribute.md))では、「**MP4(動画)を入れて、話している言葉の SRT(時間つきの字幕ファイル)を出す**」段階を受け持つ
- この段階は Vibe でなくてもよい。たとえば **Subtitle Edit だけで、文字起こしから見直し・翻訳までまとめてできる**(Subtitle Edit に文字起こしの機能が入っているため)

## Vibe とは

| 項目 | 内容 |
|---|---|
| 作者 | 個人の開発者(GitHub の thewh1teagle) |
| 入手先 | [公式サイト](https://thewh1teagle.github.io/vibe/)・[GitHub](https://github.com/thewh1teagle/vibe) |
| 料金・ライセンス | 無料。MIT ライセンスのオープンソース |
| 動く PC | macOS・Windows・Linux |
| しくみ | OpenAI の音声認識モデル **Whisper** を、[whisper.cpp](https://github.com/ggml-org/whisper.cpp) を通して使う(ほかのモデルも選べる) |
| 知られ方 | GitHub のスター約 8,500(2026-12-19 時点)。誰でも知っているほどではないが、無料の文字起こしアプリとしてはそこそこ知られている |
| 開発の状況 | 最新版は v3.4.0(2026-12-01)。今も更新されている |

README に書かれている主な機能です(2026-12-19 時点)。

- ほとんどの言語を文字起こしできる
- **すべて PC の中で処理し、データは外に出ない**(オフライン)
- 動画・音声のファイルを文字起こしできる。YouTube・Vimeo などのサイトの動画からも文字起こしできる
- 書き出せる形式:`SRT`・`VTT`・`TXT`・`HTML`・`PDF`・`JSON`・`DOCX`
- どの言語からでも**英語に**翻訳できる(英語以外への翻訳はできない)
- 話し手の区別(speaker diarization)
- 字幕向けに、時間の区切りを正確にするモード(Stable timestamps。処理は遅くなる)
- 動画向けに、字幕1つあたりの長さを選べる
- GPU を使って速く処理できる。コマンドラインからも使える

WordPress.tv の手順ページの道具の一覧で、「Vibe (transcription)」のリンク先は Vibe の公式サイト(`https://thewh1teagle.github.io/vibe/`)になっている。手順ページが言う Vibe は、この Vibe で合っている。

## セットアップ(Mac・Windows)

2026-12-19 時点の最新版(v3.4.0)をもとにした手順です。AI(Claude)が配布ファイルとドキュメントを読んでまとめたもので、まだ誰も試していません。

### ダウンロード

[公式サイト](https://thewh1teagle.github.io/vibe/)の「Download」から、または [GitHub のリリースのページ](https://github.com/thewh1teagle/vibe/releases/latest)から、自分の PC に合うファイルを選びます。

| PC | ファイル |
|---|---|
| Mac(Apple シリコン。M1・M2 など) | `vibe_3.4.0_aarch64.dmg` |
| Mac(Intel) | `vibe_3.4.0_x64.dmg` |
| Windows | `vibe_3.4.0_x64-setup.exe` |

Mac がどちらかは、アップルメニュー →「この Mac について」の「チップ」(Apple M1 など)か「プロセッサ」(Intel)で確かめられます。

### Mac

1. ダウンロードした `.dmg` を開く
2. 出てきた画面で、**Vibe のアイコンを「アプリケーション」フォルダにドラッグ**する
3. 「アプリケーション」フォルダから Vibe を開く

### Windows

1. ダウンロードした `vibe_3.4.0_x64-setup.exe` を開く
2. 画面の案内に従ってインストールする
3. スタートメニューから Vibe を開く

### はじめて開いたとき

- **文字起こしのモデルを、自動でダウンロード**する(「Downloading OpenAI Model... This happens only once!」と出る)。1回だけで、次からはいらない
- モデルは大きなファイルなので、時間がかかることがある。どれくらいかかるかは表示されないので、止まって見えても少し待つ
- ダウンロードが終われば、動画や音声のファイルを読みこんで文字起こしできる

### うまく開けないとき

- 「開発元を確認できない」などの警告が出て開けないときは、Mac は「システム設定 →プライバシーとセキュリティ」、Windows は警告の画面の「詳細情報」から開けることがある(一般的な方法で、Vibe で出るかは未確認。Vibe のリポジトリには Mac・Windows のコード署名の手順書があり、署名して配っているようだ)
- それでも動かないときは、Vibe のリポジトリの [DEBUG.md](https://github.com/thewh1teagle/vibe/blob/main/docs/DEBUG.md)(英語)に、原因を調べる方法がある

## 字幕づくりの中での Vibe の役目

全体の流れの**段階2(書き起こし)**で使います。全体の流れと、段階ごとのインプット・アウトプットは、[01-subtitle-contribute.md](01-subtitle-contribute.md) の「手順」にまとめてあります。

### 段階2(Vibe)のくわしい中身

手順ページの段階2は、次の3行だけです。

1. Vibe を開いて MP4 ファイルを読みこむ
2. Vibe が、動画の言語で自動的に文字起こしする
3. 結果を SRT ファイルとしてダウンロード(保存)する

- **インプット**:MP4 ファイル(動画)。Vibe が使うのは、その中の音声だけ
- **アウトプット**:SRT ファイル。話している言葉が、「いつからいつまで、何と言ったか」の単位に区切られて入っている
- **設定**:手順ページには、モデル・言語・ファイル名などの設定は書かれていない

SRT ファイルの中身は、次のような、ふつうのテキストです(例)。

```
1
00:00:01,000 --> 00:00:04,200
こんにちは。今日はブロックテーマについてお話しします。

2
00:00:04,200 --> 00:00:07,800
まず、WordPress 6.0 で何が変わったかを見ていきましょう。
```

番号・表示する時間・字幕の文が、1組ずつ並んでいます。次の段階3では、これを Subtitle Edit で開いて、まちがいを直したり翻訳したりします。

## Vibe の代わりになる方法

段階2の「MP4 を入れて、SRT を出す」ができれば、Vibe でなくてもかまいません。考えられる方法を挙げます。

### A. Subtitle Edit の文字起こし機能を使う

段階3で使う [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit)([03-subtitle-edit.md](03-subtitle-edit.md))には、音声を文字起こしする機能(Speech to text)が入っています。更新履歴には、whisper.cpp・WhisperX・Crisp ASR などの文字起こしのしくみや、日本語向けのモデル(anime-whisper)が出てきます。インターネットの文字起こしサービス(Google Cloud Speech-to-Text、OpenAI など)も選べます。

- よい点:**段階2と3を1つのアプリでできる**。道具が1つ減り、文字起こししたものをそのまま見直せる
- 気になる点:Subtitle Edit は機能が多く、最初は画面がわかりにくい。PC の中で文字起こしをするには、最初に、文字起こしに使うモデル(大きなファイル)のダウンロードがいる

### B. Whisper をコマンドラインで使う

OpenAI の [Whisper](https://github.com/openai/whisper)(Python)や [whisper.cpp](https://github.com/ggml-org/whisper.cpp)(C/C++)を、コマンドで直接動かします。Vibe も、中ではこれらと同じ Whisper を使っています。

- よい点:細かい設定ができる。たくさんの動画を、まとめて自動で処理しやすい
- 気になる点:Python や ffmpeg を入れるなど、準備がいる。コマンドに慣れていないと難しい

### C. YouTube の自動字幕を使う

YouTube には、動画の音声から自動で字幕を作る機能があり、日本語にも対応しています。

- よい点:PC の性能がいらない
- 気になる点:
  - **自分の YouTube チャンネルに動画を上げる必要がある**。WordPress.tv の動画は他の人のもので、上げてよいかは動画のライセンスを確かめる必要がある(未確認)。非公開で上げても、YouTube の規約に従うことになる
  - 自動字幕を SRT で取り出す方法は、読んだ YouTube のヘルプページには書かれていなかった(未確認)
  - 回り道なので、WordPress.tv の字幕のためだけなら向かない

### D. 手で書き起こす

Subtitle Edit などで動画を見ながら、自分で字幕を打ちこみます。

- よい点:いちばん正確にできる。外部のサービスや大きなモデルがいらない
- 気になる点:とても時間がかかる。目安として、動画の長さの何倍もかかる(一般的な目安で、自分では確かめていない)

### E. すでにある字幕をもとにする

動画に、すでにほかの言語の字幕があるなら、それを翻訳すれば、文字起こしの段階を飛ばせます。

- よい点:時間の区切りがすでにできているので、翻訳と見直しだけですむ
- 気になる点:WordPress.tv の動画から、すでにある字幕ファイルを取り出す方法は、まだ確かめていない(未確認)。すでにある字幕を直す手順は「[How to Update Subtitles on WordPress TV](https://make.wordpress.org/tv/handbook/subtitlescaptions/how-to-update-subtitles-on-wordpress-tv/)」にあるらしい(まだ読んでいない)

## 比べてみる

| 方法 | 手軽さ | 準備 | 動画が外に出るか | 段階3とまとめられるか | 向いている人 |
|---|---|---|---|---|---|
| Vibe(手順ページのとおり) | ◎ 読みこんで保存するだけ | アプリを入れる | 出ない | できない(Subtitle Edit が別にいる) | 手順ページのとおりに進めたい人 |
| A. Subtitle Edit だけ | ○ | アプリとモデルを入れる | PC の中で処理するなら出ない | **できる** | 道具を減らしたい人 |
| B. Whisper(コマンド) | △ | Python・ffmpeg など | 出ない | できない | コマンドに慣れていて、たくさん処理したい人 |
| C. YouTube の自動字幕 | △ 回り道 | YouTube のチャンネル | **出る**(YouTube に上げる) | できない | おすすめしにくい |
| D. 手で書き起こす | × 時間がかかる | Subtitle Edit など | 出ない | できる | 短い動画や、正確さを最優先したい人 |
| E. すでにある字幕から | ◎(字幕があれば) | 字幕ファイルの取り出し方(未確認) | 出ない | 翻訳だけになる | 翻訳の字幕を作りたい人 |

### どれを選ぶか(案)

- **はじめての1本**は、手順ページどおり **Vibe → Subtitle Edit** で進めると、手順ページと見比べながらできて迷いにくい
- 慣れてきたら、**A(Subtitle Edit だけ)** にすると道具が1つ減る
- 翻訳の字幕を作りたいなら、まず **E**(すでにある字幕)が使えないか確かめる
- どの方法でも、自動の文字起こしは**まちがいを含む**。とくに「WordPress」「Gutenberg」などの名前や専門の言葉は、見直しで直す前提で考える

## 翻訳はどこでするか

字幕の翻訳は、手順ページのように段階3(Subtitle Edit)でするほかに、段階2の Vibe でもできる場合があります。

### Whisper の翻訳機能

Vibe の中で動いている Whisper は、文字起こしだけでなく、**話している言葉の翻訳**もできるモデルです。[Whisper の README](https://github.com/openai/whisper) には、次のように書かれています。

- Whisper は、いろいろな言語の文字起こし・**翻訳**・何語を話しているかの判定を、1つのモデルでこなせる
- 翻訳できるのは、**英語以外の音声を、英語に**訳すことだけ。英語から日本語には訳せない
- 使い方の例(コマンドで使う場合):

  ```
  whisper japanese.wav --model medium --language Japanese --task translate
  ```

  `--task translate` を付けると、**日本語の音声から、英語の文が直接**出てくる。日本語の文字起こしを作ってから訳すのではない
- **`turbo` モデルは翻訳の訓練をされていない**。`turbo` で翻訳を頼んでも、元の言語のまま出てくる。翻訳には `medium` や `large` などを使う

Vibe の README にある「Translate to English from any language」は、この Whisper の翻訳機能のことだと思われます(未確認)。Vibe でも、選んだモデルによっては英語に訳されず、日本語のまま出てくるかもしれません。Vibe の画面でどのモデルを選べるかは、まだ確かめていません。

### 動画の言語と、作りたい字幕で分けると

| 動画 | 作りたい字幕 | どこで作るか |
|---|---|---|
| 日本語 | 日本語 | Vibe(ふつうの文字起こし)→ Subtitle Edit で見直す |
| 日本語 | 英語 | 次の2つのやり方がある |
| | | ① 手順ページどおり:Vibe で日本語の SRT → Subtitle Edit で英語に翻訳 |
| | | ② Vibe の翻訳:Vibe で**英語の SRT を直接**作る → Subtitle Edit で見直す |
| 英語など | 日本語 | Vibe(英語などで文字起こし)→ Subtitle Edit で日本語に翻訳。**Vibe では日本語に訳せない** |

### ①と②の違い

- **できるファイル**:
  - ①は、日本語と英語の2つの SRT ができる
  - ②は、英語の SRT だけができる。日本語の SRT もほしいときは、Vibe をもう1回、ふつうの文字起こしで動かす
- **訳の質**:②は、日本語で文字起こししてから訳すやり方より、訳の質が落ちることがあると言われる(一般に言われていることで、自分では確かめていない)
- **見直しのしやすさ**:①は、日本語と英語を並べて見比べられるので、訳のまちがいに気づきやすい
- どちらのやり方でも、**英語の字幕は最後に人が見直す**

## 日本語の動画で気をつけること

- Whisper は日本語も文字起こしできる。ただし、**句読点の位置や、1つの字幕の長さ**がばらばらになりやすい(一般に言われていることで、自分では確かめていない)
- 翻訳については、上の「翻訳はどこでするか」の節を参照

## メモ

- この記事は、AI(Claude)が各ツールの GitHub・公式ページ・WordPress.tv の手順ページを読んでまとめたもの。haya256 は、どのツールも自分では試していない
- 実際に試したら、使った設定(モデル・言語)と、かかった時間、文字起こしの正確さを書き足す
