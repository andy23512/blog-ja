---
title: CharaChorder One・CharaChorder Two・Master Forge における Tangent の最新レイアウト
description: 本記事では、Tangent が CharaChorder One、CharaChorder Two、および Master Forge における最新のレイアウトについて解説しています。
date: 2026-11-28T04:58:17.990Z
updated: 2026-11-28T14:22:17.111Z
categories: [記事, レイアウト]
alias:
  - /2026/11/26/charachorder-one・charachorder-two・master-forge-における-tangent-の最新レイアウト/
  - /2026/11/27/charachorder-one・charachorder-two・master-forge-における-tangent-の最新レイアウト/
  - /2026/11/28/charachorder-one・charachorder-two・master-forge-における-tangent-の最新レイアウト/
  - /2026/11/29/charachorder-one・charachorder-two・master-forge-における-tangent-の最新レイアウト/
  - /2026/11/30/charachorder-one・charachorder-two・master-forge-における-tangent-の最新レイアウト/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-latest-layout-on-charachorder-one-charachorder-two-and-master-forge/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-在-charachorder-one、charachorder-two-和-master-forge-上的最新佈局/
hackMDUrl: https://hackmd.io/@andy23512/SkMuJ1OJme
---
## はじめに

これまでに、<a href="{% post_path charachorder-one-で注音入力を行うための-tangent-のレイアウト %}">CC1 で注音入力方式のレイアウトをどのように設計したか</a>と、<a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}">M4G での設計</a>について、2 本の記事を書きました。これらは、どのような問題に直面し、それをどう解決したのかといった、私のレイアウトの進捗メモのようなものです。

しかし、その 2 本の記事では、私のレイアウトで各キーを割り当て直した理由をたどるのが難しいかもしれません。そこで本記事では、私の最新レイアウト（<a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}#V2">TC36.V2</a>）を分解して、なぜそれらのキーを割り当て直したのかを説明します。

## プライマリーレイヤー

### ホームロウへの記号の配置

![alhena-1-primary-symbols-on-home-row](/blog-ja/images/ryrWsnATGx.png)

対応する注音のレイアウト：
![alhena-2-primary-bopomofo](/blog-ja/images/H1zQo306Mg.png)


注音の IME は、文字キー（アルファベット、数字、記号）しか注音符号に割り当てられません。そのため、ホームロウにある一部の非文字キーを記号キーに置き換えています。これらの記号キーは Shift を押さなくても機能するので、和音（CC の和音と注音の和音の両方）に影響しません。

これらの記号キーは、プログラミングの際にも便利です。

### 置き換えた非文字キーの配置

![alhena-3-primary-replaced-non-character-keys](/blog-ja/images/SJOBi2R6zx.png)

次に、記号に置き換えられた非文字キーの配置を見つける必要があります。M4G のデフォルトレイアウトと同様に、薬指の中段のスイッチに配置しています。

`LW` と `RW` は `Left GUI` キーと `Right GUI` キー（Windows では Windows キー、Mac では Command キー）です。私は CC1、CC2、M4G で `Command Control Swap` 設定を使って `Ctrl` キーと `Command` キーを入れ替えているため、Mac では実際には `Ctrl` キーとして動作します。

### 数字レイヤーロック

![alhena-4-primary-numeric-layer-lock](/blog-ja/images/BkILjnRpfe.png)

プライマリーレイヤーのマウス用スイッチが一部の非文字キーで埋まっているため、代わりに数字レイヤーのマウスアクションを使っています。デバイスを数字レイヤーに固定するための、数字レイヤーロックキーを割り当てました。（元々の num-shift キーは、ロック解除に使います。）

## 数字レイヤー

### ファンクションキーを左半分に配置

![alhena-5-numeric-function-keys](/blog-ja/images/r1EwihRTfe.png)

ファンクションキーを使いやすくするため、数字レイヤーの左半分に割り当て直しました。

カスタムホットキーのために F13 も必要なので、これも再割り当てしています。

### マウスアクションの配置

![alhena-6-numeric-mouse-actions](/blog-ja/images/BykKsnAafe.png)

- M(arrow)：マウス移動
- S(arrow)：マウススクロール
- LC、MC、RC：マウスの左、中、右クリック

前述のとおり、数字レイヤーのマウスアクションを使っています。マウスアクションを中段に配置しているため、手を中段まで下ろすことができます（つまり、親指、中指、薬指の先がそれぞれ対応する中段のスイッチの上に来ます）。これを「マウスモード（`mouse mode`）」と呼んでいます。

左右どちらの親指の中段スイッチにも 3 種類のクリックアクションがすべて割り当てられているので、片手ですべてのマウスアクションを使えます。

