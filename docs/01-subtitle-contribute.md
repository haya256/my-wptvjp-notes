---
title: WordPress.tv に字幕でコントリビュートする
nav_order: 1
summary: WordPress.tv の動画に字幕を付けて投稿する手順と、調べてわかったこと・わからなかったこと
keywords: [字幕, キャプション, subtitle, caption, 翻訳, コントリビュート, 貢献, ボランティア, Subtitle this video, SRT, TTML, Vibe, Subtitle Edit, GoTranscript, モデレーション, 承認, "#wptv", Slack]
checked: 2026-12-19
verified: 未確認
thirdparty: [Vibe, Subtitle Edit, GoTranscript, Slack]
source:
  - https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/
  - https://make.wordpress.org/tv/handbook/
  - https://make.wordpress.org/tv/handbook/subtitlescaptions/how-to-approve-subtitles-on-wordpress-tv/
---

# WordPress.tv に字幕でコントリビュートする

> この記事で使う Vibe・Subtitle Edit・GoTranscript・Slack は、WordPress.tvの公式機能ではありません。WordPress.tv の手順ページで紹介されている外部のツール・サービスです。使うときは、それぞれの規約などを確かめてください。

## 要点

- WordPress.tv では、公開済みのどの動画にも、ボランティアが字幕(キャプション)や翻訳した字幕を付けて投稿できる
- 字幕を作ったら、動画ページの「Subtitle this video」からファイルをアップロードし、言語を選んで送る。WordPress.tv チームの確認(モデレーション)が済むと動画に付く
- 公式の手順ページは古い部分があり、開けないページもあった。実際にやる前に、最新の手順を確かめ、わからないことは Slack の **#wptv** で聞くのが確実

## 全体の流れ

WordPress.tv のハンドブックには、次のように書かれています。

> you can help us extend the reach of of WordPress.tv by adding captions or subtitles to any published video. Just find your favorite video, and follow the steps here to create a caption/translation file and submit for review.
> ([Handbook](https://make.wordpress.org/tv/handbook/))

つまり、次の3段階です。

1. 字幕を付けたい動画を選ぶ
2. 字幕ファイル(元の言語の書き起こし、または翻訳)を作る
3. 投稿して、確認(review)を受ける

## 手順(WordPress.tv の手順ページより)

WordPress.tv の手順ページ「[How to add captions or subtitles to a WordPress.tv video](https://wordpress.tv/using-amara-org-to-caption-or-subtitle-a-wordpress-tv-video/)」に載っている手順です。

使う道具は3つです。Vibe と Subtitle Edit は PC にインストールするアプリ、GoTranscript はブラウザで開くウェブサイト(インストールはいらない)です。

1. **動画ファイルの URL を控える**
   動画ページのサイドバーの「Download」欄にある「Med」か「Low」のリンクを右クリックして、リンクをコピーする
2. **書き起こして SRT ファイルにする(Vibe)**
   Vibe に MP4 を読みこむと、動画の言語で自動的に書き起こしてくれる。結果を SRT ファイル(`*.srt`)で保存する。Vibe とは何か、Vibe の代わりになる方法は [02-vibe.md](02-vibe.md)
3. **見直す・翻訳する(Subtitle Edit)**
   Subtitle Edit で SRT を開く。翻訳するときは「Auto translate → Auto translate…」を使う(手順ページでは、エンジンに「Google Translate V1 (free, no API key needed)」を選ぶ例)。
   自動の書き起こしや機械翻訳はまちがいがあるので、**元の言語・翻訳の両方を必ず見直す**。保存するときは、ファイル名に言語を入れる(例:`video_ja.srt`、`video_en.srt`)。Subtitle Edit のくわしいことは [03-subtitle-edit.md](03-subtitle-edit.md)
4. **SRT を TTML に変換する(GoTranscript)**
   [GoTranscript の変換ページ](https://gotranscript.com/subtitle-converter)で、出力形式に TTML を選んで変換する。なお、この段階は、手順 3 の Subtitle Edit で「Timed Text 1.0」として保存すれば、おそらくいらない(未確認)。くわしくは [04-gotranscript.md](04-gotranscript.md)
5. **WordPress.tv に投稿する**
   動画ページのサイドバーの下にある「Subtitle this video」をクリックする。次のページで、ファイルを選び、言語をドロップダウンから選んで「Submit」を押す
6. **確認を待つ**
   「Success! Your subtitles will go through a short moderation process」と出たら投稿完了。確認が済むと動画に字幕が付く

### 段階ごとのインプット・アウトプット

上の手順を、段階ごとに「何を入れて、何が出てくるか」で整理しました。

| 段階 | 使う道具 | 入れるもの(インプット) | 出てくるもの(アウトプット) |
|---|---|---|---|
| 1. 動画の URL を控える | ブラウザ | WordPress.tv の動画ページ | 動画ファイル(MP4)の URL。サイドバーの「Download」欄の「Med」か「Low」のリンク |
| (1と2の間) 動画を保存する | ブラウザ | 1 の URL | MP4 ファイル。手順ページには、はっきり書かれていない |
| 2. 書き起こし | Vibe | MP4 ファイル | 動画の言語の SRT ファイル(`*.srt`) |
| 3. 見直し・翻訳 | Subtitle Edit | 2 の SRT | 見直した SRT(翻訳したときは、元の言語と翻訳の2つ。例:`video_ja.srt`・`video_en.srt`) |
| 4. 形式の変換 | GoTranscript | 3 の SRT | TTML ファイル(`*.ttml`) |
| 5. 投稿 | WordPress.tv | 4 の TTML と言語の選択 | 確認(モデレーション)待ちの投稿 |
| 6. 確認を待つ | (WordPress.tv チーム) | 5 の投稿 | 動画に付いた字幕 |

それぞれの道具のくわしいことは、[02-vibe.md](02-vibe.md)・[03-subtitle-edit.md](03-subtitle-edit.md)・[04-gotranscript.md](04-gotranscript.md) にあります。

## 投稿したあと(確認する側の手順)

確認する側(WordPress.tv チーム)の手順は「[How to Approve Subtitles on WordPress TV](https://make.wordpress.org/tv/handbook/subtitlescaptions/how-to-approve-subtitles-on-wordpress-tv/)」にあります。投稿する側が知っておくとよい点は次のとおりです。

- 確認する人は、**字幕が動画と合っているか**を見る
- スパムではないかを、ファイルの中身や投稿者のメールアドレスで確かめる
- 承認されると、WordPress.tv の動画ページで字幕が使えるようになる
- 字幕ファイルは TTML(`application/ttml+xml`)として保存されている

字幕がきちんと動画に合っていること、中身が字幕だけであることが大事だとわかります。

## 日本語の字幕を付けるとき

- 日本語の動画に日本語の字幕を付ける場合は、手順 3 の翻訳は不要。書き起こしの見直しが中心になる
- 英語などの動画に日本語訳を付ける場合は、手順 3 で翻訳先を日本語にして、訳を見直す
- 日本語の字幕について特別な決まり(1行の文字数、話し手の名前の書き方など)は、読んだページには書かれていなかった(未確認)

## 困ったときの相談先

ハンドブックには、質問は Slack の **#wptv** チャンネルで、とあります。

> just say “hi” in our #wptv slack channel
> ([Handbook](https://make.wordpress.org/tv/handbook/))

Slack に参加する方法は [Chat — Make WordPress](https://make.wordpress.org/chat/) にあります。

## 調べてわかった注意点(2026-12-19 時点)

AI(Claude)が公式のページを読んで調べました。haya256 は自分では確かめていません。

- 手順ページには日付が書かれておらず、画像は 2013 年のもの。「Step-by-step video」は「Need to be created」(まだ作られていない)のままで、古い部分がありそう
- 手順ページの URL には「amara-org」(字幕作成サービスの Amara)と入っているが、本文には Amara が出てこない。以前は Amara を使っていて、あとから手順が書きかわったと思われる(未確認)
- `https://wordpress.tv/subtitle/` は、調べたときにはサーバーのエラー(500)で開けなかった
- 字幕の書き方のガイドがありそうな `https://make.wordpress.org/tv/handbook/subtitlecaption-guide/` は、ページが見つからなかった(404)
- ハンドブックの最終更新は 2025-05-23、確認する側の手順ページは 2025-06-20
- 次のことは、読んだページには書かれていなかった
  - 投稿に WordPress.org のアカウントやログインが必要か
  - 確認にかかる日数
  - 1行の文字数や表示時間など、字幕の書き方の決まり
- すでにある字幕を直す手順は「[How to Update Subtitles on WordPress TV](https://make.wordpress.org/tv/handbook/subtitlescaptions/how-to-update-subtitles-on-wordpress-tv/)」にあるらしい(まだ読んでいない)

## メモ

- 実際にやってみたら、わかったことをこの記事に書き足し、自分で確かめた部分は `verified` を上げる
