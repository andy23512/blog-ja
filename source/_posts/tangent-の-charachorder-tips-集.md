---
title: Tangent の CharaChorder Tips 集
description: Tangent は、自身で得たヒントや、CharaChorder の Discord サーバー、その他の関連ウェブサイトから集めた情報を、このノートにまとめている。
date: 2026-11-28T11:25:54.915Z
updated: 2026-12-24T09:40:28.661Z
categories: [ノート, リソース]
alias:
  - /2026/11/26/tangent-の-charachorder-tips-集/
  - /2026/11/27/tangent-の-charachorder-tips-集/
  - /2026/11/28/tangent-の-charachorder-tips-集/
  - /2026/11/29/tangent-の-charachorder-tips-集/
  - /2026/11/30/tangent-の-charachorder-tips-集/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-collection-of-charachorder-tips/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-的-charachorder-秘訣收集/
hackMDUrl: https://hackmd.io/@andy23512/HJsBq4ukXe
---
## はじめに

このノートは、CharaChorder に関する多くのコツ（Tips）をまとめたものです。その大半は CharaChorder の Discord サーバーで得られたものです。

## 準備

### デバイスの到着を待っている間にできること

<a href="{% post_path tangent-による-charachorder-3d-入力デバイスでの英語の文字入力の学習に関するおすすめ %}#デバイスなしでデバイスレイアウトを記憶する">文字入力の学習に関する私の提案記事</a>の「デバイスなしでデバイスのレイアウトを覚える」セクションをご覧ください。

### CharaChorder One/Two (CC1/2) での手の置き方

CC1 と CC2 における推奨の手の置き方については、[こちらの動画](https://www.youtube.com/watch?v=GXvsBoK55B8&feature=youtu.be)をご参照ください。

## キー

### キーの位置を調べる

私が開発した [Alnitak のレイアウトビューア](https://andy23512.github.io/alnitak/layout-viewer)を使うと、キーを検索できます。右上の虫眼鏡アイコンをクリックし、キー名または文字を入力して、検索結果を選択してください。レイアウトビューアが、レイアウト図の中で該当するキーをハイライト表示します。

デフォルトでは、レイアウトビューアには CC1/CC2 のデフォルトレイアウトが表示されます。お使いのデバイスが Master Forge の場合は、設定ページで切り替えることができます。

### 記号キー

記号によっては、Num-Shift と Shift の両方を押し続ける必要があり、入力が面倒なことがあります。そうしたキーは、手が届きやすい位置に配置し直すことができます。たとえば、数字レイヤーの片側にある数字キーを、対応する記号キーと入れ替える方法があります。

{% collapsecard "レイアウトの例" %}  ![image](/blog-ja/images/B11CXHd--e.png)
{% endcollapsecard %}

### レイヤーシフト、レイヤーロック、レイヤーローテーター

各レイヤーにはレイヤーアクションが用意されており、任意のキーに割り当ててレイヤーを切り替えることができます。レイヤーアクションは通常、①、②、③ のような丸付き数字で表されます。

各レイヤーの同じ位置にどのアクションを置くかによって、キーの挙動は変わります。

#### レイヤーシフト

![layer-shift](/blog-ja/images/SkbpsVdJ7e.png)


1 つ目はレイヤーシフトです。たとえば、A1 レイヤーと A2 レイヤーの両方に、A2 レイヤーアクションの ② が置かれているキーがこれにあたります。

デフォルトレイアウトにあるものは、このタイプです。一般的なキーボードの Shift キーと同じように動作します。キーを押すとデバイスが対象のレイヤーに切り替わり、キーを離すとプライマリレイヤーに戻ります。

#### 一方向レイヤーロック

![one-way-layer-lock](/blog-ja/images/S1ODnN_JQl.png)


2 つ目は、一方向レイヤーロックのキーです。たとえば、A1 には ② が置かれていますが、A2 にはレイヤーアクション以外のアクションが置かれています。

このタイプのキーは、一般的なキーボードの Caps Lock キーのように動作しますが、一方向のみです。キーを押すとデバイスが対象のレイヤーに切り替わりますが、キーを離したときや、もう一度押したときにはレイヤーは切り替わりません。

#### 双方向レイヤーロック

![two-way-layer-lock](/blog-ja/images/Syf4pEOkme.png)

3 つ目は、双方向レイヤーロックです。たとえば、A1 には ② が、A2 には ① が置かれているキーです。

このタイプのキーは、一般的なキーボードの Caps Lock キーと同じように動作します。キーを押すとデバイスが対象のレイヤーに切り替わり、もう一度押すとプライマリレイヤーに戻ります。

#### レイヤーローテーター

![layer-rotator](/blog-ja/images/rkIo64Okme.png)

4 つ目はレイヤーローテーターで、デバイスを次のレイヤー、または前のレイヤーに移動させるキーです。たとえば、A1 に ②、A2 に ③、A3 に ① が置かれたキーがあるとします。この設定にすると、1 つのキーだけですべてのレイヤーを順番に切り替えることができます。

### 便利なホットキー

タイピングに役立つホットキーをいくつか紹介します。

||Windows|Mac|
|-|-|-|
|カーソルを前の単語へ移動|ctrl + :arrow_left:|option + :arrow_left:|
|カーソルを次の単語へ移動|ctrl + :arrow_right:|option + :arrow_right:|
|カーソルを行頭へ移動|home|cmd + :arrow_left:|
|カーソルを行末へ移動|end|cmd + :arrow_right:|
|カーソルの左側の単語を削除|ctrl + backspace|option + backspace|
|カーソルの現在位置から行頭までのテキストを削除||cmd + backspace|

## 文字入力

### 学習

<a href="{% post_path tangent-による-charachorder-3d-入力デバイスでの英語の文字入力の学習に関するおすすめ %}">文字入力の学習に関する私の提案記事</a>をご覧ください。

### 交互スペース

CharaChorder (CC) の 3D 入力デバイスのデフォルトレイアウトには、スペースキーが 2 つあります。タイピング速度を上げるために、これらを交互に使うユーザーもいます。詳しくは、[この古い Wiki ページの「Tech: Using both space keys」セクション](https://charachorder.notion.site/Typing-Exercises-a5adbdac10024675820be9f6c74a4994#:~:text=Tech%3A%20Using%20both%20space%20keys)を参照してください。

### 文字の二重入力を防ぐ

意図しない文字の二重入力が起こる場合は、キーを長く押し続けないよう、素早く軽く弾くように押してみてください。それでも改善しない場合は、[デバウンスの押下・解放の設定](https://docs.charachorder.com/Device%20Manager.html#character-entry)を大きくすることを検討してください。

## 和音入力

### KSC_00

和音の出力に「KSC_00 - No key pressed」アクションが含まれている場合、CC デバイスは和音の発動時に末尾へ自動でスペースを追加しません。IME を使用しているときなど、状況によっては自動スペースが問題になることがありますが、このアクションを和音の出力に加えることで、そうした問題を避けられます。

### 2 文字の和音

2 文字の和音は、特に 2 文字が一般的なバイグラム（2 文字の組み合わせ）である場合、文字入力の最中に誤って発動しやすくなります。ほとんどのユーザーは、2 文字の和音を避けることを推奨しています。

### 機能和音

利用可能な機能和音がいくつかあります。これらは組み込みではありませんが、[Device Manager のライブラリタブから読み込む](https://docs.charachorder.com/Device%20Manager.html#library)ことができます。

機能和音には次のようなものがあります。

- X アクション：キー（delete、backspace、任意の矢印キーなど）を複数回押す
- カーソルラップ：括弧などの記号のペアを入力し、その間にカーソルを移動する
- Caps Lock
- Backspace を 1 回押してから、`!` または `:` に続けてスペースを入力する

### 和音入力が難しいときに試せること

自分にとって難しいと感じる和音があるときは、次のことを試してみてください。

1. [和音タイミング診断ツール](https://typing-tech.github.io/CharaChorder-utilities/#/chord-tools?tab=3)を使って、どのキーでタイミングを外しているかを確認し、安定して和音を発動できるようになるまで動きを調整する。
2. [スパーリング](https://docs.charachorder.com/Device%20Manager.html#spurring)モードを使う。
3. 和音のキーの組み合わせが自分の手には複雑すぎると感じる場合は、同じ出力に対して[より簡単な和音を作る](https://docs.charachorder.com/Chords.html#how-do-i-make-chords)。たとえば、和音の入力キーのうち 1 つを、ミラー位置にあるキーと入れ替えることができます（c キーを d キーに入れ替えるなど）。
4. 多くの和音で苦労している場合は、[押下・解放のトレランス](https://docs.charachorder.com/Device%20Manager.html#chording)を広げてみる。

### 和音発動時に直前の文字が消えてしまうのを避ける

直前の文字入力と和音の間隔が短すぎると、意図しない文字が削除されることがあります。CC デバイスが、先に入力された文字を和音の失敗した試行と誤って判断し、想定より多くのバックスペースを実行してしまうのです。

特に、Vim で挿入モードに入った直後に和音を使うと起こりやすくなります。

この問題を避ける方法がいくつかあります。

- ~~和音の前に Ctrl を押す。~~（注：この回避策は 3.0.0-gamma.4 前後から機能しなくなりました）
- [オートコレクト設定](https://docs.charachorder.com/Device%20Manager.html#autocorrect)の最大試行回数を 0 に変更する。

### 斜め押し（同じスティック上に複数の入力キーがある和音）

[斜め押しのやり方を解説した動画](https://youtu.be/H5aES55JRUs?si=QWr5mEJtPYtVp1KC)があります。試してもまだ難しいと感じる場合は、和音の入力キーを変更することもできます。たとえば、キーをミラー位置にあるキーと入れ替えます（c キーを d キーに入れ替えるなど）。

### 和音の競合を防ぐ

同じ和音の入力キーを持つ 2 つの和音を同時に存在させることはできません。`art`、`tar`、`rat` のように、同じ文字の組み合わせからなる単語の場合は、`Alt`、`''`、`Dup` などの追加のキーを加えて、和音の入力キーが異なるようにすることができます。

## マウス

### マウス速度の変更

CC デバイスには 4 段階のマウス速度があります。

1. 高速マウス：同じ方向の左右両方のマウスキーを押し続ける。
2. やや遅い高速マウス：Num-shift と、同じ方向の両方のマウスキーを押し続ける
3. 低速マウス：任意の方向のマウスキーを 1 つ押し続ける
4. 最低速マウス：Num-shift と、任意の方向のマウスキーを 1 つ押し続ける

マウス速度の設定は、[Device Manager](https://docs.charachorder.com/Device%20Manager.html#mouse) または [GTM](https://docs.charachorder.com/GenerativeTextMenu.html#mouse) から変更できます。

## その他

### Mac のキーボード識別ダイアログ

CC デバイスを初めて Mac に接続すると、Mac がキーボードの種類を識別しようとします。スペースバーの左にある Shift キーを押すよう求める画面が表示されますが、この画面は閉じて構いません。デバイスは問題なく動作するはずです。

### 他の言語とレイアウト

CC の 3D 入力デバイスを、QWERTY-US 以外の OS キーボードレイアウトや、英語以外の言語で使いたい場合は、<a href="{% post_path tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説 %}">それについての私の記事</a>をご覧ください。

また、異なる OS レイアウト間での最終的な出力を確認できる[レイアウトビューア](https://andy23512.github.io/alnitak/layout-viewer)も作成しました。デフォルトでは CC1/CC2 のデフォルトレイアウトが表示されますが、設定ページで Master Forge（M4G）のデフォルトレイアウトに切り替えることができます。

### 片手操作

#### Ambidextrous throwover

一時的に片手だけで操作したい場合（たとえば片方の手が別の作業をしているときなど）は、[Ambidextrous Throwover キー](https://docs.charachorder.com/Glossary.html#term-Ambidextrous-Throwover-aka-Mirror-Mode)を使うと、反対側のキーにアクセスできます。具体的には、デフォルトレイアウトでは `left Ambi key + c` で `d` が出力されます。

#### 片手用レイアウト

ただし、先ほどの方法では、一部のキーの組み合わせが使いにくくなります。長期的に片手で操作する場合は、代わりにデバイスのレイアウトを設定することをおすすめします。CharaChorder 公式の Discord サーバーには、[CharaChorder チームがかつてあるユーザーのために作成した片手用レイアウト](https://discord.com/channels/861730583092658206/897269135145328650/897270846094188566)があります。このレイアウトをもとに、[左手のみ](https://raw.githubusercontent.com/andy23512/setting-files/920c4f1bdf7c7d8a9a28b30e6767728c3c6bb426/CharaChorder/cc1-cc2-left-hand-only.json)と[右手のみ](https://raw.githubusercontent.com/andy23512/setting-files/920c4f1bdf7c7d8a9a28b30e6767728c3c6bb426/CharaChorder/cc1-cc2-right-hand-only.json)のレイアウトファイルをそれぞれ作成しました。[Alnitak のレイアウトビューア](https://andy23512.github.io/alnitak/layout-viewer)で確認することもできます。

（元のレイアウトにはマイナスキーがなかったため、人差し指の 3D 押しアクションにそのキーを割り当てました。）

## 他のサイトにある Tips 一覧

### 動画

- [ChorderClub Essentials - YouTube](https://www.youtube.com/playlist?list=PL5UG1PKtBJF7JQxwee2AwmUA2137eMHXL)
- [CharaChorder Beginner Tips - YouTube](https://www.youtube.com/watch?v=ZJAXwuhwROI)

### ドキュメント

- [CharaChorder One Wiki](https://charachorder.notion.site/CharaChorder-One-Wiki-f6f24cdfa4f94df7988d48e9b69fbacc)
  - 「Learn to Type」と「Learn to Chord」のセクションが役立ちます。
- [CharaChorder Builder](https://docs.google.com/spreadsheets/d/1ZiVmLQewM9AFnHXMyyWmq5UpMn3w8RCFe9kPOmYsC4Y/edit?gid=582376771#gid=582376771)
- [Device Manager 内のヒント](https://github.com/CharaChorder/DeviceManager/blob/master/src/lib/assets/random-tips/en.json)
- [CharaChorder ドキュメントの「Design the layout」セクション](https://docs.charachorder.com/Layout.html#design-of-the-layout)

