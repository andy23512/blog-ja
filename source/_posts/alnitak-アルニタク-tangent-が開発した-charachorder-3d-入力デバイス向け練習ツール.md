---
title: Alnitak アルニタク - Tangent が開発した CharaChorder 3D 入力デバイス向け練習ツール
description: 本記事では、Tangent が開発した CharaChorder 3D 入力デバイス向けの非公式練習ツール Alnitak が紹介されています。
date: 2026-11-28T06:11:58.259Z
updated: 2026-11-28T06:35:59.227Z
categories: [記事, 制作物]
alias:
  - /2026/11/26/alnitak-アルニタク-tangent-が開発した-charachorder-3d-入力デバイス向け練習ツール/
  - /2026/11/27/alnitak-アルニタク-tangent-が開発した-charachorder-3d-入力デバイス向け練習ツール/
  - /2026/11/28/alnitak-アルニタク-tangent-が開発した-charachorder-3d-入力デバイス向け練習ツール/
  - /2026/11/29/alnitak-アルニタク-tangent-が開発した-charachorder-3d-入力デバイス向け練習ツール/
  - /2026/11/30/alnitak-アルニタク-tangent-が開発した-charachorder-3d-入力デバイス向け練習ツール/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/alnitak-a-practice-tool-of-charachorder-3d-input-devices-developed-by-tangent/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/alnitak-參宿一-tangent-所開發的-charachorder-3d-輸入裝置練習工具/
hackMDUrl: https://hackmd.io/@andy23512/ryU2xl_k7l
---
{% blockquote %}
:information_source: 免責事項：本ツールは CharaChorder 社とは提携・関連・認可・承認関係になく、また公式な関係もありません。
{% endblockquote %}

![截圖 2025-02-19 23.15.27](/blog-ja/images/HJR3BOX51l.png)

## リンク

- [Alnitak](https://andy23512.github.io/alnitak/)
- [Github](https://github.com/andy23512/alnitak)

### Alnilam アルニラム - CharaChorder Lite 向けの関連プロジェクト

- [Alnilam](https://andy23512.github.io/alnilam/)
- [Github](https://github.com/andy23512/alnilam)

## 機能

- レイアウトレッスン
  - 1 回の小さなレッスンで 3〜4 キーを練習
  - 数字、文字、記号のレッスンを用意
- デバイスレイアウト表示
  - 現在のレッスンに含まれるキーのラベルだけを表示
  - 文字を入力するために必要なキーを強調表示
  - カスタムレイアウトのファイル（デバイスマネージャーのウェブサイトのバックアップファイル）から、または入力デバイスから直接読み込み可能
- ウィジェット
  - 連続して正しく打鍵した回数を数えるコンボカウンター
  - 現在のタイピング速度を表示するスピードメーター
- 和音練習
  - デバイスマネージャーのウェブサイトのバックアップ JSON ファイルから和音一覧を読み込み可能
  - 和音一覧から練習したい和音を選択可能
  - 選択した和音の入力に使うキーのラベルだけを表示
  - 現在の和音のキーを強調表示
- レイアウトビューア
  - 最終的なレイアウト（選択した OS のキーボードレイアウトでの実際の出力）を、レイヤーと修飾キー（Shift と Alt Graph）ごとに表示可能
  - レイアウト内のキーを検索可能
  - レイアウトを印刷（または PDF ファイルとして生成）可能
- レイアウトソング
  - デフォルトレイアウトの文字キーを覚えるのに役立つ、AI 生成の曲

## 余談

### 名前とテーマカラー

ユーザーが一度に 3 つ前後のことを練習できるようにすることが、このツールに持たせたい最初の主要機能でした。（そう、三の法則（rule of three）に従っています。）そこで名前については「three（3）」から出発し、台湾国語の「參」という字を見つけました。これは 3 の[大字（金融用数字）](https://ja.wikipedia.org/wiki/%E5%A4%A7%E5%AD%97_(%E6%95%B0%E5%AD%97))であり、文脈によっては別の発音で「学ぶ」という意味にもなります。

その結果、このプロジェクトの最初の名前は `typing-san` になりました。`san` の音は、台湾国語（三/參）でも日本語（{三|さん}/{参|さん}）でも 3 に聞こえるので、「3 つ以上のものをタイピングする」という意味になりえます。（台湾国語の「三」は、文脈によっては「多い」という意味にもなります。）

しかし、この名前は台湾国語も日本語も知らない人にとっては抽象的すぎますし、これほど抽象的な名前からテーマをデザインするのも困難でした。

その後、[參宿（Three Stars）](https://ja.wikipedia.org/wiki/%E5%8F%82%E5%AE%BF)という[星宿](https://ja.wikipedia.org/wiki/%E6%9C%88%E5%AE%BF)があることを知り、そのうち最初の星である[參宿一（Alnitak、アルニタク）](https://ja.wikipedia.org/wiki/%E3%82%AA%E3%83%AA%E3%82%AA%E3%83%B3%E5%BA%A7%E3%82%BC%E3%83%BC%E3%82%BF%E6%98%9F)にちなんで、このプロジェクトを命名することにしました。參は「学ぶ」、宿は「場所」、一は「1」を意味するので、參宿一は私の意訳で「CharaChorder **One** のための**学習**の**場**」と読むことができます。また、Alnitak の主星は青色超巨星なので、これをこのプロジェクトのテーマカラーに使えると考え、このツールのテーマカラーを決定しました。

### デザインコンセプト

#### コンボカウンター

コンボカウンターは、これまでに連続して正しく打鍵した回数を記録します。より高いカウントを目指すことは、タイピング速度や正確さとはまた違った挑戦になりえます。

コンボ数が増えるにつれて、カウンターの色が[色温度](https://ja.wikipedia.org/wiki/%E8%89%B2%E6%B8%A9%E5%BA%A6)や[恒星の色](https://ja.wikipedia.org/wiki/%E3%82%B9%E3%83%9A%E3%82%AF%E3%83%88%E3%83%AB%E5%88%86%E9%A1%9E)と同じように変化します。これは、星の名前であるこのプロジェクト名「Alnitak」にもよく合っています。

#### スピードメーター

スピードメーターは、現在の速度を視覚化するのに最適な手段です。現在のスピードメーターのデザインは、王道のレーシングカーアニメ『[新世紀GPXサイバーフォーミュラ](https://ja.wikipedia.org/wiki/%E6%96%B0%E4%B8%96%E7%B4%80GPX%E3%82%B5%E3%82%A4%E3%83%90%E3%83%BC%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9F%E3%83%A5%E3%83%A9)』に関連するダッシュボードやスピードメーターのデザインをいくつか集め、気が散らないよう簡素化した結果です。また、ドーナツ状の扇形は CC1 のレイアウト上のキーの形ともよく合っています。

メーターのバーと速度の数字の色も、前述の色温度や恒星の色と同じように変化します。

### レイアウトソング

4 日前（2025 年 12 月 02 日）、ある動画を見ました。台湾語（台湾閩南語）で歌われた、AI 生成のアニメネタソングでした。今の AI がこれほど上手に音楽を生成できることに驚かされました。その後、ふと思いつきました。AI を使って、ユーザーがデフォルトレイアウトを覚えるのに役立つ歌を作ったらどうだろう、と。子どもの頃に「ABC の歌」や「ドレミの歌」など、多くのことを歌で学んだように、学習がきっと楽しくなるはずです。

まず、歌詞から始めました。文字キーだけのレイアウト画像を作成し、その画像を添付して「この 3D 入力デバイスのレイアウトを覚えるのに役立つ歌を作って」というプロンプトを複数の LLM に送りました。その中から Kimi K2 Thinking の結果を選びました。デフォルトレイアウトの右上にある「A-T-L-N-J-Y-S」キーを「A Tall Ninja Jumps, Yes Sir!」とするなど、言葉を使ってキー同士を結びつけていたのは、これだけだったからです。

次に、上の歌詞を Suno に入力して、歌詞に合わせた 1 曲分の歌を生成しました。Suno は一度に複数の曲を生成してくれたので、その中で最もエネルギッシュなものを選びました。

最後に、その曲と歌詞を Alnitak のレイアウトソングのページに追加しました。さらに、そのページには、曲の中でキーに触れられたときに、対応するキーを表示して強調するレイアウト表示も用意しています。

### 技術スタック

- ビルドシステム：[Nx](https://nx.dev/)
- フロントエンドフレームワーク：[Angular](https://angular.jp/)
  - [Signal](https://angular.jp/guide/signals) - input、output、computed
  - [Template Syntax - Control Flow](https://angular.jp/guide/templates/control-flow) 
  - [Standalone Components](https://angular.jp/guide/components/importing#standalone-components)
  - [withComponentInputBinding](https://angular.jp/guide/routing/routing-with-urlmatcher#configure-your-routes-for-your-application)
- コンポーネントライブラリ：[Angular Material](https://material.angular.io/)
- 状態管理システム：[@ngrx/signal](https://ngrx.io/guide/signals/)
  - SignalStore + Entity Management
  - [@angular-architects/ngrx-toolkit](https://github.com/angular-architects/ngrx-toolkit) の `withDevtools`
- ホットキーライブラリ：[@ngneat/hotkeys](https://www.npmjs.com/package/@ngneat/hotkeys)
- CSS フレームワーク：[Tailwind CSS](https://tailwindcss.com/)
- チャートライブラリ：[Highcharts Angular](https://github.com/highcharts/highcharts-angular)
- IndexedDB ラッパー：[Dexie.js](https://dexie.org/)
- 印刷ディレクティブ：[ngx-print](https://github.com/selemxmn/ngx-print)
- ユーザーエージェントパーサー：[UAParser.js](https://uaparser.dev/)
- オペレーティングシステムのロゴアイコン：[font-logos](https://github.com/lukas-w/font-logos)
- ツールチップライブラリ：[@webed/angular-tooltip](https://www.npmjs.com/package/@webed/angular-tooltip)
- 国際化（i18n）ライブラリ：[ngx-translate](https://ngx-translate.org/)
- ローディングバー：[ngx-loading-bar](https://aitboudad.github.io/ngx-loading-bar/)

#### レイアウトソング

- LLM（歌詞の生成に使用）：[Kimi K2 Thinking](https://www.kimi.com/)
- AI 音楽作成：[Suno](https://suno.com/ja)
- 歌詞のタイムスタンプデータ生成：[Stabilizing Timestamps for Whisper](https://github.com/jianfch/stable-ts)

## その他の参考資料

- [Blue Giant Color Palette](https://www.color-hex.com/color-palette/28907)
- [色温度（K）を RGB に変換するアルゴリズム](https://tannerhelland.com/2012/09/18/convert-temperature-rgb-algorithm-code.html)
- [FS Sevegment Font](https://fontstruct.com/fontstructions/show/2390233/fs-sevegment)
- [スピードメーターのデザイン参考](https://www.youtube.com/watch?v=kyjPWP7NGuk)
- [OS キーボードレイアウトの参考](https://kbdlayout.info/)

