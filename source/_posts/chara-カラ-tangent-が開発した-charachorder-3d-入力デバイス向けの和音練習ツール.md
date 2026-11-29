---
title: Chara カラ - Tangent が開発した CharaChorder 3D 入力デバイス向けの和音練習ツール
description: 本記事では、Tangent が開発した CharaChorder 3D 入力デバイス向けの非公式な和音練習ツール「Chara カラ」が紹介されています。
date: 2026-11-28T07:38:19.533Z
updated: 2026-11-28T14:36:03.817Z
categories: [記事, 制作物]
alias:
  - /2026/11/26/chara-カラ-tangent-が開発した-charachorder-3d-入力デバイス向けの和音練習ツール/
  - /2026/11/27/chara-カラ-tangent-が開発した-charachorder-3d-入力デバイス向けの和音練習ツール/
  - /2026/11/28/chara-カラ-tangent-が開発した-charachorder-3d-入力デバイス向けの和音練習ツール/
  - /2026/11/29/chara-カラ-tangent-が開発した-charachorder-3d-入力デバイス向けの和音練習ツール/
  - /2026/11/30/chara-カラ-tangent-が開発した-charachorder-3d-入力デバイス向けの和音練習ツール/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/chara-a-chord-practice-tool-of-charachorder-3d-input-devices-developed-by-tangent/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/chara-常陳四-tangent-所開發的-charachorder-3d-輸入裝置和弦練習工具/
hackMDUrl: https://hackmd.io/@andy23512/rJ4lBWdkmx
---
{% blockquote %}
:information_source: 免責事項：本ツールは CharaChorder とは提携・関連・公認・推奨の関係になく、いかなる形でも公式に関係するものではありません。
{% endblockquote %}

![截圖 2026-06-22 08.53.36](/blog-ja/images/Bkq6v-Lfzl.png)

## リンク

- [Chara](https://andy23512.github.io/chara/)
- [GitHub](https://github.com/andy23512/chara)
- <a href="{% post_path tangent-による-charachorder-デバイスでの英語和音入力学習に関するおすすめ %}#CHARA-サイクルとは？">CHARA サイクル</a>

### Chara Lite カラ・ライト - CharaChorder Lite 向けのコンパニオンプロジェクト

- [Chara Lite](https://andy23512.github.io/chara-lite/)
- [Github](https://github.com/andy23512/chara-lite)

## 機能

- 和音ページ
  - 和音ライブラリ内のすべての和音と、各フェーズでの練習統計を表示します。
  - 入力デバイスから和音ライブラリとデバイスのレイアウトを読み込むことができます。
  - 和音をブックマークでき、ブックマークした和音はサイクルに入る優先度が高くなります。
  - 和音をブロックでき、ブロックした和音はどのフェーズにも表示されません。
  - 複数の和音を選択して、それらを使ったカスタム練習セッションを開始できます。
  - さまざまな基準で和音を検索、フィルタリング、並べ替えることができます。
- 適応、実現、蓄積ページ
  - CHARA サイクルに沿った練習フェーズです。
  - 和音ライブラリから練習サイクルに入れる和音を自動的に選択します。
  - 練習セットのサイズや合格基準は、設定ページで設定できます。

## 余談

### 名前とテーマカラー

この和音練習ツールの名前を考えるにあたり、以前に作った練習ツール [Alnitak](https://andy23512.github.io/alnitak/) と揃えたいと思い、和音入力や CharaChorder に関連する星の名前を集め始めました。そうして、最終的に見つけたうってつけの名前が Chara です。これは星の名前（りょうけん座β星）であり、CharaChorder という名前の一部でもあります。CHARA サイクルの名前もここから思いついたので、すべてをつなげることができました。
Alnitak と同様に、Chara は G 型主系列星であるため、このアプリケーションではテーマカラーに黄色を使用しています。

### デザインコンセプト

#### ビジュアルガイド

Alnitak とは異なり、Chara のビジュアルガイドにはテキストラベルがありません。これは、ユーザーがキーそのものではなく、行うべき指の動きに集中できるようにするためです。

### 技術スタック

- ビルドシステム: [Nx](https://nx.dev/)
- フロントエンドフレームワーク: [Angular](https://angular.jp/)
- フロントエンドフレームワーク: [Angular](https://angular.dev/)
- コンポーネントライブラリ
- 状態管理システム: [@ngrx/signal](https://ngrx.io/guide/signals/)
  - SignalStore + エンティティ管理
  - [@angular-architects/ngrx-toolkit](https://github.com/angular-architects/ngrx-toolkit) の `withDevtools`
- ホットキーライブラリ: [@ngneat/hotkeys](https://github.com/ngneat/hotkeys)
- CSS フレームワーク: [Tailwind CSS](https://tailwindcss.com/)
- ユーザーエージェントパーサー: [UAParser.js](https://uaparser.dev/)
- オペレーティングシステムのロゴアイコン: [font-logos](https://github.com/lukas-w/font-logos)
- 国際化 (i18n) ライブラリ: [ngx-translate](https://ngx-translate.org/)
- ローディングバー: [ngx-loading-bar](https://aitboudad.github.io/ngx-loading-bar/)
- テーブルモジュール: [AG Grid](https://www.ag-grid.com/)
- スピードメーターのカラーマップ: [colormap](https://www.npmjs.com/package/colormap)

