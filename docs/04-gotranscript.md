---
title: GoTranscript(字幕の形式を変換するサイト)
nav_order: 4
summary: 字幕づくりの手順の GoTranscript の段階で何を入れて何が出てくるかと、GoTranscript という会社、その代わりになる方法
keywords: [GoTranscript, Subtitle Converter, インストール不要, ウェブサイト, 字幕変換, 形式の変換, SRT, TTML, TimedText 1.0, DFXP, XML, strict mode, Subtitle Edit, 文字起こしサービス]
checked: 2026-12-19
verified: 未確認
thirdparty: [GoTranscript, Subtitle Edit]
source:
  - https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/
  - https://gotranscript.com/subtitle-converter
  - https://gotranscript.com/
  - https://gotranscript.com/about
  - https://gotranscript.com/privacy
  - https://make.wordpress.org/tv/handbook/subtitlescaptions/how-to-approve-subtitles-on-wordpress-tv/
---

# GoTranscript(字幕の形式を変換するサイト)

> GoTranscript・Subtitle Edit は、WordPress.tvの公式機能ではありません。WordPress.tv の字幕の手順ページで紹介されている、またはその代わりに使えそうな外部のツール・サービスです。紹介するだけで、推奨や保証はしません。

## 要点

- **GoTranscript** は、人の手による文字起こし・字幕・翻訳を有料で請け負う会社。そのサイトに、**無料で字幕の形式を変換するページ**(Subtitle Converter)がある
- 字幕づくりの手順([01-subtitle-contribute.md](01-subtitle-contribute.md))では、「**SRT を入れて、TTML を出す**」段階を受け持つ。WordPress.tv に投稿する字幕は TTML の形式なので、この変換がいる
- ウェブサイトなので、**インストールはいらない**。そのかわり、ファイルを外部のサイトに上げることになる
- この段階は、Subtitle Edit で「**Timed Text 1.0**」として保存すれば、**おそらくいらない**。GoTranscript の「TimedText 1.0」と同じ規格の TTML ができるため(WordPress.tv が受け付けるかは未確認)

## GoTranscript とは

| 項目 | 内容 |
|---|---|
| 会社 | GoTranscript Inc.(アメリカ・デラウェア州)、GoTranscript Limited(イギリス・ハロウ) |
| 使い方 | ブラウザで開くウェブサイト。**インストールはいらない** |
| 始まり | 2005 年 |
| 本業 | **人の手による文字起こし**・字幕・翻訳(有料)。AI の文字起こしや API もある |
| 料金の例 | 文字起こしは、録音の長さ1分ごとの料金。サイトの例では「1分 1.20 ドルなら、1時間のインタビューで 72 ドル」。言語・急ぎかどうかなどで変わる |
| 無料のもの | 字幕の形式の変換(Subtitle Converter)などの道具。有料サービスを試す「Free Pilot」もある |

サイトには「Transcribed by people. Checked by editors.」(人が文字起こしし、編集者が確かめる)とあり、人の手による仕事が中心の会社です。字幕の変換ページは、その会社が無料で出している道具のひとつです。

WordPress.tv や WordPress とは関係のない会社です。WordPress.tv の手順ページが、変換に使える道具として紹介しているだけです。

## 字幕づくりの中での GoTranscript の役目

| 段階 | 使う道具 | 入れるもの(インプット) | 出てくるもの(アウトプット) |
|---|---|---|---|
| 3. 翻訳・見直し | Subtitle Edit | SRT | 見直した SRT |
| **4. 形式の変換** | **GoTranscript** | **3 の SRT** | **TTML ファイル**(`*.ttml`) |
| 5. 投稿 | WordPress.tv | 4 の TTML と言語の選択 | 確認(モデレーション)待ちの投稿 |

### なぜ変換がいるのか

- Vibe や Subtitle Edit で作った字幕は **SRT**(番号・時間・文が並んだ、シンプルなテキスト)
- WordPress.tv が保存している字幕は **TTML**(Timed Text Markup Language。XML で書いた字幕の形式)。WordPress.tv の確認する側の手順ページで、字幕ファイルが `application/ttml+xml` の種類として扱われていることからわかる
- なので、投稿の前に SRT を TTML にする

SRT と TTML は、中身(いつ、何を表示するか)は同じで、書き方がちがうだけです。TTML は、たとえば次のような XML になります(形の例。GoTranscript が出すファイルそのものではない)。

```xml
<tt xmlns="http://www.w3.org/ns/ttml">
  <body>
    <div>
      <p begin="00:00:01.000" end="00:00:04.200">こんにちは。今日はブロックテーマについてお話しします。</p>
    </div>
  </body>
</tt>
```

### 段階4のくわしい中身

WordPress.tv の手順ページには、「[GoTranscript の変換ページ](https://gotranscript.com/subtitle-converter)で、出力の形式に TTML を選ぶ」とだけ書かれています。変換ページの作りは、次のとおりです(2026-12-19 時点)。

1. **Upload Files**:「Upload」から SRT ファイルを選ぶ
2. **Select format**:出力の形式を選ぶ。TTML は「**TimedText 1.0 (.xml/.ttml)**」
3. **Get Files**:「Convert」を押すと、変換したファイルを受け取れる

- 「strict mode」というチェックボックスがあるが、何をするものかはページに書かれていない
- 出力の形式は、ほかに WebVTT(`.vtt`)・Netflix Timed Text(`.dfxp`)・YouTube(`.sbv`)・Word(`.docx`)など、全部で19種類ある
- 似た名前の「Netflix Timed Text (.dfxp)」もあるが、手順ページが言う TTML は「TimedText 1.0」の方だと思われる(未確認)
- 無料。ページを読んだかぎりでは、会員登録やログインがいるとは書かれていない
- ファイルの大きさや数の上限は書かれていない
- 変換できないときは、ページに書かれたメールアドレスに知らせるように、とある

## 気をつけること:ファイルを外部のサイトに上げる

- 変換ページには、**上げたファイルがどう扱われるか**(保存されるか、いつ消されるか、ブラウザの中だけで処理されるか)は書かれていない
- GoTranscript のプライバシーポリシーには、集めた情報を売ったり貸したりしない、必要な間だけ持っておく、イギリスや EU の外に移すことがある、とある。ただし、これは主に個人の情報についての決まりで、**変換ページに上げたファイルについての決まりは見つからなかった**
- WordPress.tv の動画の字幕は、もともと公開される前提の内容なので、大きな問題にはなりにくい。ただ、気になるなら、次の「代わりになる方法」のように、自分の PC の中で変換できる方法を使う

## GoTranscript の代わりになる方法

段階4の「SRT を入れて、TTML を出す」ができれば、GoTranscript でなくてもかまいません。

### A. Subtitle Edit で TTML として保存する

段階3で使う Subtitle Edit([03-subtitle-edit.md](03-subtitle-edit.md))は、TTML でも保存できます。「File → Save as...」で、形式に「**Timed Text 1.0**」を選びます。

GoTranscript で TTML を選ぶときの名前も「TimedText 1.0」で、**同じ規格**です。Subtitle Edit のソースコードを見ても、今の TTML の正式な書き方(`http://www.w3.org/ns/ttml`)で書き出しています。なので、**これができれば、GoTranscript の段階はおそらくいりません**。

- よい点:**段階3の続きでそのままできる**。ファイルを外部のサイトに上げなくてすむ
- 気になる点:同じ規格でも、細かい書き方(スタイルの指定や、言語の指定 `xml:lang` の初期値が「en」になっていることなど)は、GoTranscript とちがうかもしれない。WordPress.tv が受け付けるかは、確かめていない(くわしくは [03-subtitle-edit.md](03-subtitle-edit.md) の「それでも確かめたいこと」)

### B. Subtitle Edit のコマンドライン版(SeConv)を使う

Subtitle Edit のリリースのページには、画面を使わずにコマンドで形式を変換する「SeConv」も置かれています。

- よい点:たくさんのファイルを、まとめて変換できる
- 気になる点:コマンドに慣れていないと難しい。使い方は確かめていない

### 比べてみる

| 方法 | 手軽さ | ファイルが外に出るか | WordPress.tv が受け付けるか |
|---|---|---|---|
| GoTranscript(手順ページのとおり) | ◎ 上げて選ぶだけ | **出る** | 手順ページで紹介されているので、受け付けるはず |
| A. Subtitle Edit で「Timed Text 1.0」として保存 | ◎ 段階3の続き | 出ない | 同じ規格なので、おそらく受け付ける(未確認) |
| B. SeConv(コマンド) | △ | 出ない | 未確認 |

### どれを選ぶか(案)

- **ふつうは A(Subtitle Edit で「Timed Text 1.0」として保存)で十分**と思われる。道具が1つ減り、ファイルも外に出ない
- 心配なら、はじめての1本だけ、**同じ SRT を GoTranscript でも TTML にして、中身を見比べる**。大きなちがいがなければ、次からは Subtitle Edit だけでよい
- 投稿して字幕がうまく出ないときや、見比べてもわからないときは、Slack の **#wptv** で聞く

## メモ

- この記事は、AI(Claude)が GoTranscript のサイトと WordPress.tv の手順ページを読んでまとめたもの。haya256 は、GoTranscript の変換を自分では試していない
- 実際に試したら、出てきた TTML の中身と、WordPress.tv に受け付けられたかを書き足す
