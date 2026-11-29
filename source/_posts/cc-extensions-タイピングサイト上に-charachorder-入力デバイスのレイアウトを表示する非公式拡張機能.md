---
title: CC Extensions - タイピングサイト上に CharaChorder 入力デバイスのレイアウトを表示する非公式拡張機能
description: Tangentは、自身が開発した非公式のブラウザ拡張機能群「CC Extensions」を公開しました。これらを使用すると、Keybr、Monkeytype、10FastFingersといったサイト上で、CharaChorder 入力デバイスのレイアウトを表示できるようになります。
date: 2026-11-28T07:02:49.197Z
updated: 2026-11-28T09:05:00.601Z
categories: [記事, 制作物]
alias:
  - /2026/11/26/cc-extensions-タイピングサイト上に-charachorder-入力デバイスのレイアウトを表示する非公式拡張機能/
  - /2026/11/27/cc-extensions-タイピングサイト上に-charachorder-入力デバイスのレイアウトを表示する非公式拡張機能/
  - /2026/11/28/cc-extensions-タイピングサイト上に-charachorder-入力デバイスのレイアウトを表示する非公式拡張機能/
  - /2026/11/29/cc-extensions-タイピングサイト上に-charachorder-入力デバイスのレイアウトを表示する非公式拡張機能/
  - /2026/11/30/cc-extensions-タイピングサイト上に-charachorder-入力デバイスのレイアウトを表示する非公式拡張機能/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/cc-extensions-unofficial-extensions-that-display-the-layout-of-charachorder-input-devices-on-typing-websites/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/cc-extensions-能使打字網站顯示-charachorder-輸入裝置的鍵盤佈局的非官方瀏覽器擴充套件們/
hackMDUrl: https://hackmd.io/@andy23512/rkWj3l_y7l
---
{% blockquote %}
:information_source: 免責事項：これらの拡張機能は、CharaChorder、Keybr、Monkeytype、10FastFingers とは提携・関連・認可・承認関係になく、また公式な関係もありません。
{% endblockquote %}

## リンク

### Keybr CC Extension

- [Chrome ウェブストア](https://chromewebstore.google.com/detail/keybr-cc-extension/fdofhfbipdhkkhhdjlfjnjfnkibpbdpg)
- [Firefox アドオン](https://addons.mozilla.org/en-US/firefox/addon/keybr-cc-extension/)
- [GitHub](https://github.com/andy23512/keybr-cc-extension)
- [デモ動画](https://youtu.be/IQWf4IuekFQ)

### Monkeytype CC Extension

- [Chrome ウェブストア](https://chromewebstore.google.com/detail/monkeytype-cc-extension/mhfjhmegecimjbohhdbflkhdfnaadple)
- [Firefox アドオン](https://addons.mozilla.org/en-US/firefox/addon/monkeytype-cc-extension/)
- [GitHub](https://github.com/andy23512/monkeytype-cc-extension)
- [デモ動画](https://youtu.be/nwbKUjUmwD4)

### 10FastFingers CC Extension

- [Chrome ウェブストア](https://chromewebstore.google.com/detail/10fastfingers-cc-extensio/ijoddmekpnccpinjpfhgedbdplgdggli)
- [Firefox アドオン](https://addons.mozilla.org/en-US/firefox/addon/10fastfingers-cc-extension/)
- [GitHub](https://github.com/andy23512/10fastfingers-cc-extension)
- [デモ動画](https://youtu.be/C4Pv2ujm76A)

## 機能

- [Keybr](https://www.keybr.com/ja)、[Monkeytype](https://monkeytype.com/)、[10FastFingers](https://10fastfingers.com/ja) 上に CharaChorder 入力デバイスのデバイスレイアウトを表示
- カスタムデバイスレイアウトのアップロードに対応
- デバイスレイアウトの位置、サイズ、透明度の変更に対応
- さまざまな OS のキーボードレイアウトの設定に対応

## 余談

### これらの拡張機能を作った理由

CharaChorder 入力デバイスのビジュアルガイドを表示する練習ツールは、すでに [dot i/o](https://www.iq-eq.io/#/) や [Alnitak](https://andy23512.github.io/alnitak/) などいくつかあります。これらのツールは、デバイスのレイアウトを学ぶためのそれぞれ異なる方法を提供しています。しかし、Keybr 独自の学習方式は際立っており、多くの CharaChorder ユーザーが Keybr を好んでいます。一方で、Keybr よりも Monkeytype や 10FastFingers を好むユーザーもいます。

CharaChorder ユーザーのニーズにより良く応えるため、Keybr、Monkeytype、10FastFingers で CharaChorder 入力デバイスのレイアウトを表示できるようにしました。


### ブラウザ拡張機能にした理由

Keybr、Monkeytype、10FastFingers のような既存のオープンソースのウェブサイトを改変する方法はいくつもあります。たとえば次のとおりです。

1. リポジトリに直接コントリビュートする
2. フォークして、改変したウェブサイトを自分たちでホストする
3. [Tampermonkey](https://www.tampermonkey.net/) のような拡張機能を使って、JavaScript を注入する
4. ブラウザ拡張機能を作って、その機能を改変・拡張する

1 つ目の方法については、Keybr のソースコードを調べてみました。そのキーボードジオメトリのロジックは 1D キーボード向けのもので、[レイアウトのページ](https://www.keybr.com/layouts)を見ればわかります。CharaChorder の 3D キーボードに直接対応させるには、多くの作業とレビューの手間がかかります。さらに、カスタムデバイスレイアウトの JSON ファイルに対応するための、CharaChorder のアクションコードの処理は言うまでもありません。Monkeytype と 10FastFingers に至っては、キーボードレイアウトを表示するための基本的なサポートすらありません。

2 つ目の方法については、ソースコードの改変の手間に加えて、ウェブサイトのホストと更新は終わりのない作業です。特にサーバーにユーザー情報を保存するウェブサイトではなおさらです。また、似たようなウェブサイトが 2 つあってデータが別々になるのは、ユーザーにとっても良くありません。

3 つ目の方法については、動的なデバイスレイアウトを表示するためのコード量は少なくありません。また、Tampermonkey のインストールからスクリプトの実行までをユーザーに教える方法も必要です。開発者側にもユーザー側にも良い選択肢ではありません。

最後のブラウザ拡張機能を作る方法を選びました。開発者側としては、Keybr、Monkeytype、10FastFingers の膨大なソースコードを調べずに済みます。現在の文字を取得し、元のレイアウトを非表示にして、自分のコンポーネントをそれらのウェブサイト上に表示する方法さえ分かればよく、それ以外のことは拡張機能の中で自由に書けます。また、技術スタックも自由に決められ、1 人で作業できます。ユーザー側としては、ウェブストアのページに行き、これらの拡張機能をブラウザに追加するだけで、すべてが完了します。双方にとってメリットのある解決策です。

### ロゴとアイコンのデザイン

ウェブサイトとは異なり、ブラウザ拡張機能には、ブラウザの拡張機能欄に表示するアイコンや、拡張機能マーケット用のロゴなど、追加の画像が必要です。

Keybr CC Extension は Keybr 向けのものなので、傾いたキーボードレイアウトの一部を描いた Keybr 自身のロゴのシンプルなデザインに着想を得ました。この拡張機能のために最初に作ったロゴは、この拡張機能が表示する傾いたデバイスレイアウトのスクリーンショットそのものでした。

![image](/blog-ja/images/S1J5rvnkbe.png)

しかし、ブラウザのツールバーに表示すると、このロゴはかなり小さくなり、特にブラウザのダークテーマでは識別しにくくなります。

そこで、2 つ目の（そして現在の）ロゴをデザインしました。この新しいロゴは、スイッチ 1 つだけで、北・西・南のキーを強調表示したものです。このデザインは CharaChorder を表す「C」の形になっており、小さなサイズでも識別できます。

![icon-128](/blog-ja/images/r1QCPP31Zx.png)

Monkeytype と 10FastFingers 向けには、それぞれのテーマに合わせた同様のものを制作しました。

![icon-128](/blog-ja/images/SJyL5eRy-e.png)

![icon-128](/blog-ja/images/rJEo9dyiGx.png)

### レイアウトのデザイン

レイアウトコンポーネントを開発する際、最初のアプローチは、CC の 3D 入力デバイス向けに私が作った練習ツール [Alnitak](https://andy23512.github.io/alnitak/) のレイアウトから SVG をコピーして、プルーフオブコンセプト版を作ることでした。以下はその段階のスクリーンショットです。この時点で、拡張機能は Keybr 上の現在の文字を検出し、レイアウト上の対応するキーをハイライトできていました。

![image](/blog-ja/images/S11QFOhkZl.png)

ご覧のとおり、レイアウトのスタイルは Keybr の美観に合っていませんでした。Keybr のテーマとスタイリングを調べたところ、このウェブサイトはテーマカラーとフォントに CSS 変数を使っていることが分かりました。そこで、これらの CSS 変数を採用してレイアウトコンポーネントに適用することにしました。この方法なら、レイアウトが Keybr のテーマ設定に適応し、Keybr の他の要素との視覚的な一貫性も保てます。

![screenshot-dark-cc1](/blog-ja/images/H1p6TO2yZx.png)

![screenshot-m4g-light](/blog-ja/images/Bkj0a_2JZe.png)

Monkeytype も、テーマカラーとフォントに CSS 変数を使っているので、Monkeytype CC Extension でも同じアプローチを取りました。

![screenshot-dark-cc1](/blog-ja/images/By-ZogCybx.png)

![screenshot-light-m4g](/blog-ja/images/HyLbix0yWx.png)

10FastFingers は CSS 変数を使っていないため、ウェブサイトのいくつかの要素から色を取得し、拡張機能が動作するように対応する CSS 変数を設定しました。

![screenshot-dark-cc1](/blog-ja/images/r197o_yjGl.png)

![screenshot-light-m4g](/blog-ja/images/H1X4sdJiMl.png)


### React を選んだ理由

私の他のプロジェクトの技術スタックを見ていただくと、フロントエンドフレームワークとして主に [Angular](https://angular.jp/) を使っていることが分かると思います。Angular は私が最も使い慣れたフレームワークで、フルスタックエンジニアとしての仕事でも使っています。とはいえ、[React](https://ja.react.dev/) や [Vue](https://ja.vuejs.org/) といった他の選択肢も扱えます。

これらの拡張機能では、代わりに React を使い、Alnitak のレイアウトコンポーネントを書き直すことにしました。理由は主に 2 つあります。

1 つ目は、Keybr と 10FastFingers が React で作られているため、同じライブラリを使うことで、別のフロントエンドフレームワークや UI ライブラリを持ち込むことで起こりうる予期しない問題を避けられるからです。（Monkeytype は、フロントエンドフレームワークや UI ライブラリを使わずに作られています。）

2 つ目の理由はパフォーマンスです。Angular は Alnitak のような複雑なウェブサイトを作るのには適していますが、デバイスレイアウトのコンポーネントを表示するだけには重すぎます。そのため、これらの拡張機能には React のような軽量な選択肢が適していると考えています。

### 技術スタック

- Chrome 拡張機能のスタータープロジェクト：[chrome-extension-typescript-starter](https://github.com/chibat/chrome-extension-typescript-starter)
- プログラミング言語：[TypeScript](https://www.typescriptlang.org/)
- モジュールバンドラー：[webpack](https://webpack.js.org/)
- アイコン：[Material Icon](https://fonts.google.com/icons)
- ウェブ UI ライブラリ：[React](https://ja.react.dev/)
- コンポーネントライブラリ：[MUI](https://mui.com/)
- CSS フレームワーク：[Tailwind CSS](https://tailwindcss.com/)
- ウェブ拡張機能 API ポリフィル：[webextension-polyfill](https://github.com/mozilla/webextension-polyfill)
- ドラッグ、リサイズ、スナップ対応ライブラリ：[react-moveable](https://www.npmjs.com/package/react-moveable)
- クラス名ユーティリティ：[classnames](https://www.npmjs.com/package/classnames)
- 状態管理：[Zustand](https://zustand-demo.pmnd.rs/)
- ウェブ拡張機能開発用 CLI ツール：[web-ext](https://www.npmjs.com/package/web-ext)

