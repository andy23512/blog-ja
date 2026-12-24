---
title: Tangent が入力デバイスと併用しているアクセサリーとソフトウェア
description: Tangent は、キーボードや CharaChorder デバイスと併用しているアクセサリーやソフトウェアアプリケーションを紹介しています。
date: 2026-11-28T09:12:49.252Z
updated: 2026-12-24T09:05:11.364Z
categories: [記事, その他]
alias:
  - /2026/11/26/tangent-が入力デバイスと併用しているアクセサリーとソフトウェア/
  - /2026/11/27/tangent-が入力デバイスと併用しているアクセサリーとソフトウェア/
  - /2026/11/28/tangent-が入力デバイスと併用しているアクセサリーとソフトウェア/
  - /2026/11/29/tangent-が入力デバイスと併用しているアクセサリーとソフトウェア/
  - /2026/11/30/tangent-が入力デバイスと併用しているアクセサリーとソフトウェア/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-accessories-and-software-applications-used-with-input-devices/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-的輸入裝置周邊配件和軟體應用程式/
hackMDUrl: https://hackmd.io/@andy23512/SyYfjG_yXx
---
## アクセサリー

### 手の保護具

<a href="{% post_path tangent-の-charachorder-one・charachorder-two・master-forge-体験記 %}#1-CharaChorder-One-CC1-との出会い">CharaChorder One (CC1) と CharaChorder Two (CC2) の体験記</a>でも触れたとおり、私は主に長年のタイピングの癖が原因で、人差し指と手首に痛みがありました。この問題を和らげるため、[Copper Compression](https://www.coppercompression.com/) でハーフフィンガーグローブ、リストバンド、指用スプリントを購入しました。これらは痛みの軽減にしっかり役立っています。今でも、これらのグローブを着けたまま CC2 を使うことがあり、手の楽さが倍になったように感じます。

### キーボードトレイ

私がコンピュータを使っている机にはキーボードトレイが備わっておらず、その上に置いたキーボードは私の手には高すぎました。これも手の問題のもう一つの原因かもしれないと考え、机の下に取り付けられるキーボードトレイを購入しました。

[こちらのキーボードトレイ](https://www.ergomap.com.tw/product/kt_mcb33/)は、私の購入したものです。ただし、配送先は台湾本島および離島に限ります。他のメーカーから、お住まいの国に発送してくれる似た製品がきっと見つかるはずです。

### スタンディングデスク

私はコレステロール値が高く、その原因はおそらく一日の大半をコンピュータの前で座って過ごしていることだと思います。健康面を考慮し、CC2 ではスタンディングデスクを使い、コンピュータを使うときは座った状態と立った状態を切り替えるようにしています。

[こちらのスタンディングデスク](https://store.raymii.com.tw/products/raymii-vn3-sit-stand-desk)を購入し、2 つのストッパーを、前述のキーボードトレイのアームレストに交換しました。

ただし、こちらも配送先は台湾国内に限られます。他のメーカーから、お住まいの国に発送してくれる似た製品がきっと見つかるはずです。


## ソフトウェアアプリケーション（macOS 上）

### ==(現在は使用していません)== Karabiner

[Karabiner](https://karabiner-elements.pqrs.org/) は、ソフトウェア側でキーを再割り当てするために使っていたアプリケーションです。

これを使って、CC2 では command キーと ctrl キーを入れ替え、通常のキーボードでは右 option キーを ctrl キーに割り当て直していました。

しかし、Karabiner は CCOS 3.0.0 と相性の問題があり、大文字化の和音修飾子が正しく動作しなくなります。この問題のため、Karabiner の使用をやめ、代わりに CC2 の `Command Control Swap` 設定を使っています。

### Hammerspoon

[Hammerspoon](https://www.hammerspoon.org/) は、macOS を強力に自動化するためのツールです。私はこれを使って、ウィンドウをグリッドに自動でスナップさせたり、いくつかのホットキーを追加したりしています。

#### 入力ソース

私の Mac には 4 つの入力ソースがあります。ABC（英語）、注音（Mac 標準）、McBopomofo（CC1、CC2、Master Forge (M4G) 向けの自作注音レイアウト入り）、そして日本語です。

特定の入力方式にすばやく切り替えるため、次のショートカットを設定しています。（https://github.com/andy23512/setting-files/blob/7360eae2f7980aa295c99575b98ee1874a448c2b/Shell/init.lua#L224-L263）

|ショートカット|切り替え|
|-|-|
|`cmd+alt+a`|「その他 -> ABC」または「ABC -> McBopomofo」|
|`cmd+alt+b`|「その他 -> 注音」または「注音 -> ABC」|
|`cmd+alt+m` または `cmd+m`|「その他 -> McBopomofo」または「McBopomofo -> ABC」|
|`cmd+alt+j`|「その他 -> 日本語」または「日本語 -> ABC」|

（`cmd+alt+m` を押したいときに誤って `cmd+m` を押してしまうことがよくあったので、[デフォルトの `cmd+m` ホットキーを無効にし](https://apple.stackexchange.com/questions/115562/how-do-i-disable-the-minimize-command-m-shortcut)、`cmd+alt+m` と同じ動作をするようにしました。）

#### ウィンドウの整理

マウスで何度もドラッグしなくてもウィンドウの位置やサイズを簡単に整えられるよう、いくつかのショートカットと自動グリッドスナップを設定しています。（https://github.com/andy23512/setting-files/blob/0d5379447f26dadbe3ac90cbf2415e783ea766c6/Shell/init.lua#L17-L197）

ショートカットは次のとおりです。

|ショートカット|動作|
|-|-|
|`cmd+alt+[2-8]`|グリッドを [2-8] x 2 に設定します。|
|`cmd+alt+g`|ウィンドウのサイズ変更・位置変更を対話的に行う処理を開始します。複数のウィンドウを一度に調整するのに便利です。|
|`cmd+alt+s`|すべてのウィンドウをグリッドにスナップします。|
|`cmd+alt+[`|フォーカス中のウィンドウを画面の左半分に配置します。|
|`cmd+alt+]`|フォーカス中のウィンドウを画面の右半分に配置します。|
|`cmd+alt+\`, `cmd+alt+`:arrow_down: |フォーカス中のウィンドウのサイズを画面の半分にして、中央に配置します。|
|`cmd+alt+r`|フォーカス中のウィンドウをグリッドの 1 行分にリサイズします。|
|`cmd+alt+;`|フォーカス中のウィンドウを右上隅のセルに配置します。|

#### マウステレポート

横長のデュアルワイド画面でマウスカーソルをより速く動かすため、マウスを水平方向にテレポートさせるショートカットをいくつか設定しています。（https://github.com/andy23512/setting-files/blob/0d5379447f26dadbe3ac90cbf2415e783ea766c6/Shell/init.lua#L231-L252）

`alt+shift+[1-5]` を押すと、マウスカーソルが対応する線の位置に移動します。

![image](/blog-ja/images/ryfRjCb06.png)

#### アプリケーションの切り替え

アプリケーション間をより速く切り替えるため、いくつかのショートカットを設定しています。（https://github.com/andy23512/setting-files/blob/0d5379447f26dadbe3ac90cbf2415e783ea766c6/Shell/init.lua#L254-L266）

|ショートカット|アプリケーション|
|-|-|
|`cmd+alt+v`|Visual Studio Code - Insider|
|`cmd+alt+c`|Google Chrome|
|`cmd+alt+i`|iTerm|

#### 音量調整

音量をより速く調整するため、音量を 10% ずつ上げる・下げるショートカットを 2 つ設定しています。（https://github.com/andy23512/setting-files/blob/0d5379447f26dadbe3ac90cbf2415e783ea766c6/Shell/init.lua#L268-L282）

|ショートカット|動作|
|-|-|
|`cmd+alt+`:arrow_right:|音量を 10% 上げる|
|`cmd+alt+`:arrow_left:|音量を 10% 下げる|

### Raycast

[Raycast](https://www.raycast.com/) は、拡張可能なランチャーの中に強力な生産性ツールが集まったものです。アプリケーション、ウェブページ、VSCode のプロジェクトなどを開くのに使っています。

