---
title: Subtitle Edit 1つで字幕を作れるのではないか説
nav_order: 5
summary: Vibe・GoTranscript を使わず、Subtitle Edit だけで字幕を作れるのではないかという仮説と、その根拠・確かめ方
keywords: [Subtitle Edit, 仮説, 1つで作る, Vibe 不要, GoTranscript 不要, Speech to text, 文字起こし, Auto-translate, Timed Text 1.0, TTML, 確かめ方]
checked: 2026-12-19
verified: 未確認
thirdparty: [Subtitle Edit, Vibe, GoTranscript]
source:
  - https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/overview.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/speech-to-text.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/auto-translate.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/docs/features/file.md
  - https://github.com/SubtitleEdit/subtitleedit/blob/main/src/libse/SubtitleFormats/TimedText10.cs
  - https://gotranscript.com/subtitle-converter
---

# Subtitle Edit 1つで字幕を作れるのではないか説

> Subtitle Edit・Vibe・GoTranscript は、WordPress.tvの公式機能ではありません。WordPress.tv の字幕の手順ページで紹介されている外部のツール・サービスです。紹介するだけで、推奨や保証はしません。

## 要点

- **仮説**:WordPress.tv の手順ページでは、Vibe・Subtitle Edit・GoTranscript の3つを使う。でも、**Subtitle Edit 1つだけで、投稿する字幕ファイルまで作れるのではないか**
- 根拠:Subtitle Edit には、Vibe の役目(書き起こし)と GoTranscript の役目(TTML への変換)にあたる機能が、どちらも入っている
- まだ**仮説**。いちばんの確かめどころは、Subtitle Edit で保存した TTML を WordPress.tv が受け付けるか

## 仮説

手順ページの流れ([01-subtitle-contribute.md](01-subtitle-contribute.md) の「手順」)のうち、段階2〜4は、それぞれ別の道具を使います。

- 段階2(書き起こし):Vibe
- 段階3(見直し・翻訳):Subtitle Edit
- 段階4(形式の変換):GoTranscript

この段階2〜4を、**全部 Subtitle Edit でできるのではないか**、というのがこの記事の仮説です。

## 根拠

Subtitle Edit のドキュメントとソースコードを読んで、わかったことです。

| 段階 | 手順ページの道具 | Subtitle Edit の機能 | 根拠 |
|---|---|---|---|
| 2. 書き起こし | Vibe | 文字起こし(Video → Speech to text...) | ドキュメントに、Whisper などで音声を文字起こしできるとある。Vibe も中では同じ Whisper を使っている |
| 3. 見直し・翻訳 | Subtitle Edit | (もともと Subtitle Edit) | 手順ページでも Subtitle Edit を使っている |
| 4. 形式の変換 | GoTranscript | 「Timed Text 1.0」の形式で保存(File → Save as...) | GoTranscript で TTML を選ぶときの名前も「TimedText 1.0」で、同じ規格。ソースコードを見ると、今の TTML の正式な書き方(`http://www.w3.org/ns/ttml`)で書き出している |

くわしくは、[02-vibe.md](02-vibe.md) の「A. Subtitle Edit の文字起こし機能を使う」、[03-subtitle-edit.md](03-subtitle-edit.md) の「Subtitle Edit だけで、どこまでできるか」、[04-gotranscript.md](04-gotranscript.md) の「A. Subtitle Edit で TTML として保存する」。

## 説が正しければ、こうなる

### 手順

段階1・5・6は、手順ページのとおり。段階2〜4が、Subtitle Edit の中だけで済みます。

1. 動画ファイル(MP4)を保存する(手順ページの段階1)
2. Subtitle Edit で MP4 を開き、「Video → Speech to text...」で文字起こしする(はじめて使うときは、文字起こしのモデルが自動でダウンロードされる)
3. 出てきた字幕を見直す。翻訳するときは「Translate → Auto-translate...」で訳して、訳も見直す
4. 「File → Save as...」で、形式に「**Timed Text 1.0**」を選んで保存する
5. WordPress.tv の動画ページの「Subtitle this video」から投稿する(手順ページの段階5)

### よくなること

- **道具が1つになる**。Vibe のインストールも、GoTranscript のサイトを開くこともいらない
- **ファイルが PC の外に出ない**(文字起こし・翻訳で、PC の中で動くしくみを選んだとき)。GoTranscript のサイトにファイルを上げなくてすむ
- 途中の SRT を、保存したり開き直したりする手間がへる
- 日本語の文字起こしでは、Subtitle Edit のドキュメントがすすめるモデル(「Crisp ASR」の「Cohere」)を使える([03-subtitle-edit.md](03-subtitle-edit.md) の「文字起こし」)

## まだわからないこと

| 確かめたいこと | なぜ気になるか |
|---|---|
| **Subtitle Edit の「Timed Text 1.0」の TTML を、WordPress.tv が受け付けるか** | いちばん大事。受け付けなければ、段階4だけは GoTranscript がいる |
| Subtitle Edit の TTML と、GoTranscript の TTML の細かいちがい | 同じ規格でも、スタイルの指定などの書き方はアプリごとにちがうことがある |
| 言語の指定(`xml:lang`)の初期値が「en」になっていること | Subtitle Edit のソースコードを読んだかぎり、そうなっている。日本語の字幕で問題になるか。投稿するときに言語を選ぶので、たぶん問題にはならない |
| 手順ページが、なぜ3つの道具を使っているのか | 手順を書いた人が Subtitle Edit の機能を知らなかっただけか、何か問題があったのか、書かれていない |
| Subtitle Edit の文字起こしの使いやすさ・速さ | Vibe は読みこんで保存するだけで、とても手軽。Subtitle Edit は機能が多く、最初は迷うかもしれない |

## 確かめ方の案

1. **短い動画を1本選ぶ**(1〜2分くらいのもの)
2. **Subtitle Edit だけで字幕を作る**(上の「手順」のとおり)
3. 心配なら、**同じ字幕を SRT でも保存して、GoTranscript でも TTML にする**。2つの TTML の中身を見比べる
4. **Subtitle Edit の TTML を、WordPress.tv に投稿する**
5. 承認されて、**動画で字幕がきちんと出るか**を見る

字幕が出れば、この説は正しいと言えます。うまくいかないときや、投稿してよいか迷うときは、Slack の **#wptv** で「Subtitle Edit の Timed Text 1.0 で保存したファイルでもよいか」と聞きます。

## メモ

- この記事は、AI(Claude)が Subtitle Edit のドキュメント・ソースコード、WordPress.tv の手順ページ、GoTranscript のサイトを読んで立てた仮説。haya256 も AI も、まだ試していない
- 試したら、結果(受け付けられたか、字幕がきちんと出たか、かかった時間)を書き足し、説が正しかったかを要点に書く
