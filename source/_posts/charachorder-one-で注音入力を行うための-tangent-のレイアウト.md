---
title: CharaChorder One で注音入力を行うための Tangent のレイアウト
description: 本記事では、Tangent が「CharaChorder One」上で台湾国語の注音入力方式を使用するために設計したレイアウトを紹介しています。
date: 2026-11-28T03:32:01.727Z
updated: 2026-11-28T14:01:38.698Z
categories: [記事, レイアウト]
alias:
  - /2026/11/26/charachorder-one-で注音入力を行うための-tangent-のレイアウト/
  - /2026/11/27/charachorder-one-で注音入力を行うための-tangent-のレイアウト/
  - /2026/11/28/charachorder-one-で注音入力を行うための-tangent-のレイアウト/
  - /2026/11/29/charachorder-one-で注音入力を行うための-tangent-のレイアウト/
  - /2026/11/30/charachorder-one-で注音入力を行うための-tangent-のレイアウト/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-layout-for-using-bopomofo-chinese-input-method-with-charachorder-one/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-在-charachorder-one-上的注音輸入鍵盤佈局/
hackMDUrl: https://hackmd.io/@andy23512/ryqVsTPJmx
---
{% blockquote %}
:information_source: 注音とは何かを知りたい方は、[こちらの記事](https://taiwan.md/ja/culture/zhuyin-phonetic-symbols/)に詳しい解説があります。
{% endblockquote %}

## CharaChorder One (CC1) における注音レイアウト

このセクションでは、まず既存の注音レイアウトと、それらを CC1 で使う際の問題点を説明し、続いて私の注音レイアウトの設計、実装、アップデートについて説明します。

### 既存の注音レイアウトの問題点

#### 標準注音（大千注音）

標準注音は、私が台湾国語のタイピングを学び始めたときから使っているレイアウトです。

一般的なキーボードでは、記号が注音表と同じ並びで配置されているため、注音に慣れていれば、各記号の位置を簡単に見つけることができます。また、漢字の声母、韻母、介音を同時に入力することができます（私はこれを「注音和音」と呼んでいます）。さらに、よく使う記号（`ㄐㄑㄒㄓㄔㄕ一ㄨㄩ`）がキーボードの中央付近（人差し指の位置）に配置されています。

しかし、CC1 のレイアウトは一般的なキーボードとはまったく異なるため、注音符号を見つけて覚えるのは簡単ではありません。また、一般的なキーボードでは一部の注音符号が数字キーや記号キー（`1` が `ㄅ`、`/` が `ㄥ` など）に配置されているため、CC1 で入力する際、それらの注音符号を出すにはレイヤーを切り替える必要があります。そのため、CC1 でこのレイアウトを使うと、すべての注音の組み合わせで「注音和音」を行うことは不可能です。

#### 倚天注音

倚天は、英語のタイピングに慣れているユーザー向けに設計された、もう一つのレイアウトです。記号の割り当てルールは主に音や形の類似性によるものなので、（CC1 を含む）どのキーボードでも、英語のタイピングに慣れている人にとっては覚えやすいレイアウトです。はい、これはソフトウェアの改造を一切必要としない、実用的で簡単な解決策です。しかし、標準注音と同じ理由で、やはり「注音和音」を行うことはできません。

### 新しい注音レイアウトを作る - TanChord 41 Bopomofo (TC41)

#### 設計 (V1)

前述のとおり、既存の注音レイアウトを CC1 で使用すると、いくつかの問題があります。覚えやすく（キーを見つけやすく）、かつ効率的（「注音和音」ができる）であるために、CC1 専用の注音レイアウトを設計する必要があると考え、以下のレイアウトを考案しました。

![](/blog-ja/images/HJ4V6CjNh.png)

このレイアウトの設計ルールは次のとおりです。

1. 注音符号は、できる限り注音表の順序に従って配置する。
2. 声母（画像の赤いキー）、介音（画像の緑のキー）、韻母（画像の青いキー）の位置は、すべての注音和音が可能になるように配置する。（左手 -> 声母、右手の人差し指・中指 -> 介音、右手の親指・薬指 -> 韻母）
3. `Dup` キーの位置は維持する。IME 上で注音符号に割り当てることができず、また CC1 で既に身につけた英語のタイピングに影響を与えたくないため。
4. 1. よく使うキーの位置は、できる限り維持する。たとえば、`Ctrl`（CC デバイスの `Command Control Swap` 設定で `Command` と入れ替えたもの）、`backspace`、`enter`、`(right) Space` など。
5. よく使う記号（`ㄐㄑㄒㄓㄔㄕ一ㄨㄩ`）は、人差し指と中指のスイッチに配置する。

#### 実装 (V1)

このレイアウトを実装するには、2 つが必要です。1 つは CC1 上のキーの再割り当て、もう 1 つは注音 IME の割り当てルールの変更です。

##### CC1 上のキーの再割り当て

注音 IME は文字キー（アルファベット、数字、記号）にしか注音符号を割り当てられないため、IME 上で注音符号に割り当てたいキーが文字キーでない場合は、文字キーに置き換える必要があります。また、プログラミングでの使用も考慮し、コードの中でよく使う記号に置き換えています。以下は、再割り当て後の最終的な CC1 のレイアウトです。

![](/blog-ja/images/HJWzu13Nn.png)

また、私のレイアウトの CSV ファイルはこちらに置いてあります。https://raw.githubusercontent.com/andy23512/setting-files/master/CharaChorder/cc1-layout.csv

##### 注音 IME の変更

最後のステップは、IME の注音レイアウトを変更することです。OS 標準の IME を改造するのは非常に難しいため、オープンソースの Mac 用注音 IME をフォークし、CC1 のレイアウトと私が設計した注音レイアウトに合わせてそのレイアウトを変更しました（https://github.com/andy23512/McBopomofo/commit/7446337c8cc54a0700f467d26b3c4289cd55a9?diff=split）。

（Windows や Unix 系システムでは libchewing を使い、[この行](https://github.com/chewing/libchewing/blob/e58b36332b06e472c47126ea28652655552346f1/src/common/key2pho.c#L77)を `"/[(-wzg#kcmre|io.{\u,atl$])?bqxfdhpsy;nj};",` に変更すれば可能なようです。）

こうして、ようやく台湾国語入力のためのより良い注音レイアウトを手に入れることができました。

#### アップデート

##### V2

このレイアウトをしばらく使ってみて、いくつか問題が見つかったため、レイアウトに少し調整を加えました。

![](/blog-ja/images/rywIbxeg6.png)
![](/blog-ja/images/Hk1ktlxxT.png)


調整内容は次のとおりです。

1. すべての韻母（ㄦ[^err]を除く）を、注音表のグループに合わせて右親指のスイッチに移動しました。（dup キーは左マウススイッチの北のキーに移動）この変更により、よく使う韻母 `ㄢ、ㄣ、ㄤ、ㄥ` がすべて親指 1 のスイッチに配置されることにもなりました。効率の面でも良い変更です。
2. すべての声調（第 1 声（スペース）を除く）を右中指のスイッチに移動しました。
3. ㄩ を右薬指のスイッチに移動しました。

新しい CC1 のレイアウトファイル: https://raw.githubusercontent.com/andy23512/setting-files/master/CharaChorder/cc1-layout-v2.csv
McBopomofo へのアップデート: https://github.com/andy23512/McBopomofo/commit/14899a112d1032330825fe16f8718d6ecab7021c

##### V3

OS のレイアウトのシフトレイヤーにあるいくつかのキー（`{` など）が注音和音を妨げることがわかったため、CC1 のレイアウトを修正してこの問題を解決しました。

新しい CC1 のレイアウトファイル: https://raw.githubusercontent.com/andy23512/setting-files/master/CharaChorder/cc1-layout-v3.csv
McBopomofo へのアップデート: https://github.com/andy23512/McBopomofo/commit/e33883e3f7d189bf18d339c7a02d0072899848fc

![localhost_4200_layouts (1)](/blog-ja/images/Hk80ZYEEa.png)

##### V4

しばらく練習してみて、第 2 声〜第 5 声を右中指のスイッチに置くと、右中指の負担が大きすぎることがわかりました。（台湾国語を入力するときは、1 文字につき必ず 1 つの声調が必要です。）そこで、これらを 2 つのスイッチに分けて、改善するかどうか試してみることにしました。

（CC1 のレイアウトに変更はありません）
McBopomofo へのアップデート: https://github.com/andy23512/McBopomofo/commit/35b7eccbe94c184d9edee9d11471076702660ec2

![image](/blog-ja/images/r1sZj6tSp.png)

##### V5 (最新版)

ㄌ（`/`）を入力すると ClickUp でスラッシュコマンドが起動してしまうことがわかったため、そのキーを `=` に変更し、`/` を左マウススイッチに移動しました。

新しい CC1 のレイアウトファイル: https://raw.githubusercontent.com/andy23512/setting-files/master/CharaChorder/cc1-layout-v5.csv
McBopomofo へのアップデート: https://github.com/andy23512/McBopomofo/commit/fe53eda098250384d600af04d44e2139dc492fef

![localhost_4200_layouts](/blog-ja/images/S1seckdIp.png)

##### V5.1 (マウス操作の調整)

プライマリレイヤーのマウススイッチが他のキーに再割り当てされたため、マウス操作は数字レイヤーで行うことにし、プライマリレイヤーの右手薬指第二西キーに Num Lock キーを追加しました。

`<` と `>` は `shift+,` と `shift+.` で入力できるため、削除できます。

###### プライマリレイヤー

![localhost_4200_layouts](/blog-ja/images/By-7Cw_j6.png)

###### 数字レイヤー

![localhost_4200_layouts (1)](/blog-ja/images/HkzXE__ia.png)

- ②: 数字レイヤーキー
- M(arrow): マウス移動
- S(arrow): マウススクロール
- LC, MC, RC: マウスの左・中・右クリック

Device Manager のバックアップファイル https://github.com/andy23512/setting-files/blob/master/CharaChorder/backup-ONE-v5.1.json

##### V5.2 (数字レイヤーのファンクションキー)

ファンクションキーを（自分にとって）より使いやすくするため、数字レイヤーの左側のいくつかのキーをファンクションキーに再割り当てしました。

###### 数字レイヤー

![localhost_4200_layouts](/blog-ja/images/rkWnAPlyA.png)

Device Manager のバックアップファイル https://github.com/andy23512/setting-files/blob/master/CharaChorder/backup-ONE-v5.2.json

#### 名前 - TanChord 41 Bopomofo (TC41)

Master Forge 向けの<a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}#2-回目のイテレーション---TanChord-36-Bopomofo-TC36-V1">もう一つの注音レイアウト</a>を考案したので、両者を簡単に区別できるよう、ここで紹介したレイアウトを `TanChord 41` と名付けました。`Tan` は私の名前 `Tangent` の略称です。`Chord` は、主に CharaChorder One で注音入力方式と注音和音を使うために設計されたものです。`41` は、41 個のキーを使用するためです[^41_keys]。

## 余談

このセクションでは、台湾国語入力、注音、和音入力、あるいは CC1 のその他の設定に関連する余談をいくつか紹介します。

### 台湾国語の句読点

このレイアウトでは、`[`、`]` など一部の句読点キーを注音符号に割り当てて使用しています。そのため、これらのキーで対応する台湾国語の句読点を入力できなくなります。（`[` キーで `「`、`]` キーで `」`）

McBopomofo 入力方式では、ユーザー辞書の機能を使って、これらの句読点に新しいキーの組み合わせを追加することで解決できます。 私が使っている辞書ファイルはこちらです。https://raw.githubusercontent.com/andy23512/setting-files/master/McBopomofo/data.txt

これにより、句読点には次のキーの組み合わせを使えるようになります。

|キー|出力|
|-|-|
|`ctrl+,`|`，`|
|`ctrl+.`|`。`|
|`ctrl+'`|`、`|
|`shift+,`(`<`)|`「`|
|`shift+.`(`>`)|`」`|

### 和音入力

（<a href="{% post_path tangent-の和音入力活用法 %}">こちらの記事</a>に移動しました）

### 注音パスワード

注音パスワードとは、いくつかの漢字から作ることができるパスワードの一種です。標準レイアウトと QWERTY レイアウトの対応関係を利用したものです。（興味のある方は、詳細について[こちらのリンク](https://gigazine.net/news/20190305-why-ji32k7au4a83-common-password/)をご覧ください。）つまり、漢字を入力するときと、それに対応する注音パスワードを入力するときで、同じキー入力を使いながら、入力ソース（標準注音か QWERTY か）だけを変えるのです。

これは QWERTY レイアウトに依存しているため、私の注音レイアウトでは直接入力できません。そこで、[Ukelele](https://software.sil.org/ukelele/) を使って、CC1 の出力と注音パスワードを対応づける注音パスワード用の OS レイアウトを新しく作成ました。

TC41.V5 における注音パスワード用の OS レイアウトは以下のとおりです。
![image](/blog-ja/images/HyVN_pdpp.png)

まるで誰かがキーボードのすべてのキーの位置をシャッフルしたように見えますが、実際には TC41.V5 と標準注音レイアウトを組み合わせたものです。

たとえば、TC41.V5 で `ㄅㄆㄇㄈ...` と入力するとき、CC1 は実際には `7890...` というシーケンスを送信しています。

![bpmf-tc41-v5-mapping](/blog-ja/images/H1JFBCvk7g.png)


しかし標準注音では、キーボードは実際には `1qaz...` というシーケンスを送信します。（これが ㄅㄆㄇㄈ... の注音パスワードです。）

![bpmf-standard-layout](/blog-ja/images/rkfxIADkmx.png)


したがって、CC1 からの出力 `7890...` を対応する出力 `1qaz...` に対応づける注音パスワード用レイアウトがあればよいことになり、このレイアウトでは `7890` の各キーがそれぞれ `1qaz` を出力します。

![bpmf-reversed-standard-layout](/blog-ja/images/SkHvvADkXe.png)


つまり、OS レイアウト上で `7890` の各キーの出力はそれぞれ `1qaz` になります。これは、TC41.V5 の割り当てと、逆の標準注音の割り当てを行った結果です。

![upload_b72eeab34a7f164d74dcf73a19b18b3c](/blog-ja/images/ByoFE7l0p.png)

### カスタムキーボードショートカット

（<a href="{% post_path tangent-が入力デバイスと併用しているアクセサリーとソフトウェア %}#Hammerspoon">こちらの記事</a>に移動しました）

### Master Forge (M4G) における注音入力の可能なアプローチ

（<a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}">こちらの記事</a>に移動しました）

### アルペジエイト問題

アルペジエイト（arpeggiate）機能とは、CC の和音の直後に行う単一のキー入力で、和音を修飾するために使えるものです。たとえば、時制の変更や、接尾辞・接頭辞・句読点の追加などを行います。

CC の句読点アルペジエイト機能が、注音和音と競合する可能性があることがわかりました。

たとえば、私の <a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}#V2">TC36.V2</a> レイアウトで `問（ㄨㄣ、）` を入力するとき、`ㄨ+ㄣ`（対応するキーは `t+d`）を和音で入力し、和音の直後に第 4 声 `、`（対応するキーは `;`）を打ちます。この `;` のキー入力が句読点アルペジエイト機能を起動してしまい、CC デバイスは `Space`、`;`、`Arrow Left`、`Backspace`、`Arrow Right` の各キーを出力したようです。

![](/blog-ja/images/S1zHh4VVC.gif)

（`ㄨㄣ` + `Space`（第 1 声）は `溫` という字の注音です。そして `Backspace` のキー入力がその字を削除します。）

現時点での回避策は、アルペジエイト機能をオフにすることです。

[^err]: ㄦ は特殊な韻母で、他の声母や介音との組み合わせがないため、他の韻母のキーとは分けておくことができます。
[^41_keys]: レイアウト上には 42 個のキーがありますが、スペースキー（第 1 声）は、Eten 41 など他の注音入力方式では通常数えられません。

