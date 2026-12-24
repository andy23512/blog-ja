---
title: Tangent による CharaChorder One・CharaChorder Two・Master Forge の対応言語に関する解説
description: Tangent が、CharaChorder One、CharaChorder Two、および Master Forge が、一般的なキーボードと同様にあらゆる言語に対応できる理由について解説します。OSのレイアウトや言語設定に応じて、同一のキーボードで複数の言語に対応できる仕組みや、QWERTY（米国配列）以外のキーボードレイアウトを使用するための設定方法について説明します。
date: 2026-11-28T08:23:21.643Z
updated: 2026-12-24T09:46:04.857Z
categories: [記事, 言語]
alias:
  - /2026/11/26/tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説/
  - /2026/11/27/tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説/
  - /2026/11/28/tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説/
  - /2026/11/29/tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説/
  - /2026/11/30/tangent-による-charachorder-one・charachorder-two・master-forge-の対応言語に関する解説/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-explanation-to-the-compatible-languages-of-charachorder-one-charachorder-two-and-master-forge/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-對-charachorder-one、charachorder-two-和-master-forge-的相容語言的說明/
hackMDUrl: https://hackmd.io/@andy23512/BJMYJz_17e
---
## TL;DR

1. 通常のキーボードは、押されたキーの「スキャンコード」を送信し、OS がキーボードレイアウト設定に従ってそれを実際の文字に変換します。これにより、通常のキーボードは OS が対応しているあらゆる入力言語に対応できます。

2. CharaChorder One (CC1)、CharaChorder Two (CC2)、Master Forge (M4G) も、キー入力の送信方法が通常のキーボードと同じであるため、これらの言語に対応できます。

3. CC1、CC2、M4G に `QWERTY - US` 以外の OS レイアウトで記号を出力させたい場合は、`QWERTY - US` レイアウト上の対応する記号（同じ位置にあるもの）を、キーまたは和音の出力に設定する必要があります。

4. 一部の機能は、QWERTY の OS レイアウトまたは英語でのみ動作します。
  - デフォルトの和音ライブラリ
    - 英語専用
    - QWERTY の OS レイアウトでのみ動作します。
  - スタートアップテキスト、Generative Text Menu (GTM)、Impulse Chord Menu
    - QWERTY 以外の OS レイアウトでは、テキストインターフェースが文字化けします。
  - ==[一部対応]== Device Manager（レイアウト表示と和音の出力）
    - レイアウトや和音の出力において、一部のキー（例：シフトレイヤーのキー）は、現在の OS レイアウトではなく、`QWERTY - US` の OS レイアウトでの出力を表示します。
  - 和音修飾子（Chord Modifier）
    - 修飾ルールは主に英語向けです。
    - QWERTY の OS レイアウトでのみ動作します。

5. お使いの言語が [QWERTY - US-intl](https://en.wikipedia.org/wiki/QWERTY#US-International) の OS レイアウトに対応している場合は、`3.` で述べた手動での再マッピングの手間を大幅に省くことができ、`4.` で述べた問題も避けられる、より簡単な解決策になります。

## 1. 通常のキーボードで異なる言語を入力するには？

CC1、CC2、M4G の言語対応について説明する前に、まず通常のキーボードでどのように異なる言語を入力できるのかを知っておく必要があります。

キーボードのキーを押すと、キーボードはそのキーに書かれた記号をコンピュータに送るのではなく、**スキャンコード[^scancode]** と呼ばれるキーの識別子を送ります。そして、コンピュータ上の**オペレーティングシステム**が、OS のキーボードレイアウト設定に従って、そのスキャンコードを実際の記号に変換します。（以下ではこれを **OS レイアウト[^os_layout]** と呼びます。）このおかげで、入力したい言語ごとにキーボードを用意する必要はなく、OS レイアウトを切り替えるだけで別の言語に対応できます。

例として、[QWERTY](https://ja.wikipedia.org/wiki/QWERTY%E9%85%8D%E5%88%97) の OS レイアウトを使った通常のキーボードの 2 列目（数字の `1` を含む列）を取り上げます。次の GIF は、キーボードが送信するスキャンコード、OS レイアウト上で対応する記号、およびその出力を示しています。

{% collapsecard "クリックして GIF を表示" %}  ![螢幕錄影 2024-10-01 01.06.52](/blog-ja/images/HyYci8dCA.gif)
{% endcollapsecard %}

OS レイアウトを [QWERTZ](https://ja.wikipedia.org/wiki/QWERTZ%E9%85%8D%E5%88%97) に切り替えると、次の GIF のように、キーボード上のその列のスキャンコードは変わりませんが、OS レイアウトが変わったため、スキャンコード `1D` の出力文字は `z` ではなく `y` になります。

{% collapsecard "クリックして GIF を表示" %}  ![螢幕錄影 2024-10-01 08.47.58](/blog-ja/images/SkAwv6OA0.gif)
{% endcollapsecard %}

[JCUKEN（ロシア語キー配列）](https://ja.wikipedia.org/wiki/%E3%83%AD%E3%82%B7%E3%82%A2%E8%AA%9E%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97) など、他の OS レイアウトを使った場合も同様のことが起こります。

{% collapsecard "クリックして GIF を表示" %}  ![tmp](/blog-ja/images/B1rWoiYRC.gif)
{% endcollapsecard %}

[標準注音配列](https://ja.wikipedia.org/wiki/%E6%B3%A8%E9%9F%B3%E8%BC%B8%E5%85%A5%E6%B3%95#%E3%83%91%E3%83%BC%E3%82%BD%E3%83%8A%E3%83%AB%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF)のように、IME と組み合わせて使う必要がある OS レイアウトでも同様です。

{% collapsecard "クリックして GIF を表示" %}  ![tmp2](/blog-ja/images/rk2uMnFAR.gif)
{% endcollapsecard %}

## 2. CC1、CC2、M4G で異なる言語を入力するには？

CC1、CC2、M4G（およびその他の CharaChorder (CC) デバイス）では、[Device Manager](https://charachorder.io/) を使って、任意のキーや任意の和音の出力に文字やアクションを割り当てることができます。これによって決まるのは、対応するキーや和音が入力されたときに送信される、対応する**スキャンコード**（`QWERTY - US` の OS レイアウトでのもの）だけです。

たとえば、Device Manager を使って CC1、CC2、M4G のスイッチの 4 方向に文字 `1`、`q`、`a`、`z` を割り当てると、通常のキーボードの QWERTY の例と同様に、対応するスキャンコードは `1E`、`14`、`04`、`1D` になります。これ以降の処理は通常のキーボードと同じです。次の GIF は、通常のキーボードと CC1 / CC2 / M4G の処理を並べて比較したものです。

{% collapsecard "クリックして GIF を表示" %}  ![output](/blog-ja/images/SyFmKv111e.gif)
{% endcollapsecard %}

ご想像のとおり、他の OS レイアウトを使う場合も、スキャンコードは通常のキーボードと同じ方法で出力文字に変換されます。次の GIF は、他の OS レイアウトでの処理を示しています。

{% collapsecard "クリックして GIF を表示（QWERTZ）" %}![output](/blog-ja/images/SJWqJy7yJx.gif)
{% endcollapsecard %}

{% collapsecard "クリックして GIF を表示（JCUKEN）" %}![output](/blog-ja/images/rySHgym1yx.gif)
{% endcollapsecard %}

{% collapsecard "クリックして GIF を表示（標準注音配列）" %}![output](/blog-ja/images/B1dMbyX1ye.gif)
{% endcollapsecard %}

このように、通常のキーボードと同様に、異なる OS レイアウトを使うことで CC1、CC2、M4G でも異なる言語を入力できます。

## 3. 他の OS レイアウト向けに CC1、CC2、M4G を設定するには？

Web ブラウザの制限により、Device Manager のウェブサイトはブラウザから OS のレイアウト全体を取得できません[^keyboard_api]。そのため、Device Manager のレイアウトや和音の出力に表示される一部のキー（例：シフトレイヤーのキー）は、OS レイアウトが `QWERTY - US` のときの期待どおりの出力になっています。

したがって、CC1、CC2、M4G に `QWERTY - US` 以外の OS レイアウトで記号を出力させたい場合は、`QWERTY - US` レイアウト上の対応する記号（同じ位置にあるもの）を、キーまたは和音の出力に設定する必要があります。

たとえば、`QWERTZ - Germany` の OS レイアウトでは、キーに `z` を出力させたい場合、Device Manager ではそのキーに `y` を設定します。`QWERTZ - Germany` の `z` と `QWERTY - US` の `y` は同じ位置にあるためです。

![image](/blog-ja/images/SkrdO7Nk1x.png)

Shift レイヤーの記号でも同様です。`QWERTZ - Germany` の OS レイアウトであるキーに `"` を出力させたい場合は、Device Manager でそのキーに `@` を設定します。

以上が、既存の OS レイアウトで CC1 / CC2 / M4G を設定する方法です。OS レイアウトをさらにカスタマイズしたい場合は、追加のソフトウェアを使う必要があります。選択肢は、[公式 CC ドキュメントの Layout ページ](https://docs.charachorder.com/Layout.html#the-real-solution)や、[Wikipedia の キー配列ページ](https://ja.wikipedia.org/wiki/%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97#%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97%E3%82%92%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88%E3%82%8B%E6%96%B9%E6%B3%95)で確認できます。

### 非 US の追加キー

OS レイアウトによっては、`QWERTY - US` にはない追加のキーがあります。

#### Non-US # and ~

![image](/blog-ja/images/Sk1IcJiskl.png)

このキーに対応する CC デバイス上のアクションコードは `KSC_32 - Keyboard Non-US # and ~` です。

![image](/blog-ja/images/ry8Wp1ijyx.png)

代表的な言語の OS レイアウトにおける、このキーに対応する記号は以下のとおりです[^non_us_number_sign_and_tilde]。

- US: \|
- Belg: µ\`£
- French Canadian: <}>
- Danish: ’*
- Dutch: <>
- French: *µ
- German: # ’
- Italian: ù§
- LatinAmerica: }\`]
- Norwegian: , *
- Spain: }Ç
- Swedish: , *
- Swiss: $£
- UK: #~

#### Non-US \\ and |

![image](/blog-ja/images/r15FOyLGJx.png)

このキーに対応する CC デバイス上のアクションコードは `KSC_64 - Keyboard Non-US \ and |` です。

![image](/blog-ja/images/ryNoc1IGke.png)

代表的な言語の OS レイアウトにおける、このキーに対応する記号は以下のとおりです[^non_us_backslash_and_pipe]。

- Belg: <\\>
- French Canadian: <°>
- Danish: <\\>
- Dutch: ]|[
- French: <>
- German: <|>
- Italian: <>
- Latin America: <>
- Norwegian: <>
- Spain: <>
- Swedish: <|>
- Swiss: <>
- UK: \\|
- Brazil: \\|

## 4. CC1、CC2、M4G のどの機能が QWERTY の OS レイアウトや英語でしか動作しない？

CC1、CC2、M4G では他の OS レイアウトを使って他の言語を入力できますが、CC1、CC2、M4G に付属する一部の追加機能は、QWERTY の OS レイアウトまたは英語でのみ動作します。

### デフォルトの和音ライブラリ

デフォルトの和音ライブラリは、QWERTY レイアウトと英語を前提としています。そのため、QWERTY 以外のレイアウトを使うと、デフォルトの和音ライブラリ内の和音の出力は意味をなさなくなります。

解決策は、それらの言語やレイアウトに対応した独自の和音ライブラリを作ることです。

### スタートアップメッセージ、Generative Text Menu (GTM)、Impulse Chord Menu

スタートアップメッセージや、[Generative Text Menu (GTM)](https://docs.charachorder.com/GenerativeTextMenu.html)、[Impulse Chord Menu](https://docs.charachorder.com/Chords.html#impulse-chording) のテキストインターフェースは、CC または Forge デバイスからのキー入力（つまりスキャンコード）によって生成されます。実際の出力文字は OS レイアウトの影響を受けるため、QWERTY 以外のレイアウトでは、テキストインターフェースの内容は意味をなさないものになります。

解決策は、デバイスを接続したり、GTM や Impulse Chord Menu を開いたりする前に、OS レイアウトを QWERTY に戻しておくことです。

### Device Manager（レイアウト表示と和音の出力）

Device Manager のレイアウトや和音の出力に表示される一部のキー（例：シフトレイヤーのキー）は、デバイスレイアウト上のキー、言い換えると、`QWERTY - US` レイアウトで使用した場合のキーや和音の出力を表示します。他の OS レイアウトでは表示されません。そのため、他の OS レイアウトでの出力を知るには、自分で変換して考える必要があります。

### 和音修飾子（Chord Modifier）

内蔵の[和音修飾子](https://docs.charachorder.com/Glossary.html#term-Chord-Modifiers)は、和音の接尾辞、大文字化、活用を変更します。

これらの変更ルールは英語向けであるため、英語とは異なるルールを持つ他の言語では動作しない可能性があります。また、QWERTY 以外のレイアウトとも互換性がありません。

## 5. 他に解決策はある？

[「QWERTY - US Intl」](https://en.wikipedia.org/wiki/QWERTY#US-International)は、複数の言語に対応した OS レイアウトです。これも QWERTY であるため、[3.](#3-他の-OS-レイアウト向けに-CC1、CC2、M4G-を設定するには？) で述べた手動での再マッピングの手間を大幅に省くことができ、[4.](#4-CC1、CC2、M4G-のどの機能が-QWERTY-の-OS-レイアウトや英語でしか動作しない？) で述べた互換性の問題の一部も回避できるかもしれません。

お使いの言語に対応している場合は、「QWERTY - US Intl」の使用をおすすめします。

## 参考資料

- [キー配列 - Wikipedia](https://ja.wikipedia.org/wiki/%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97)
- [Layout - CharaChorder Docs](https://docs.charachorder.com/Layout.html)
- [HID Usage Tables FOR Universal Serial Bus (USB)](https://usb.org/sites/default/files/hut1_21.pdf) の「10 Keyboard/Keypad Page」セクション（83〜89 ページ）
- [CCOS language support](https://docs.google.com/document/d/1bY4uaSF9fzd1VlMMZvBnDtDs0fZ-OLdaL-Bo4djQgAs/edit?tab=t.0)

[^scancode]: スキャンコードには[多くの種類](https://ja.wikipedia.org/wiki/%E3%82%B9%E3%82%AD%E3%83%A3%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89)があります。本記事では、例として USB HID キーボードのスキャンコードを使用しています。[HID Usage Tables FOR Universal Serial Bus (USB)](https://usb.org/sites/default/files/hut1_21.pdf) の「10 Keyboard/Keypad Page」セクション（83〜89 ページ）で確認できます。
[^os_layout]: OS レイアウトについて、Wikipedia のキー配列のページでは[「論理配列」](https://ja.wikipedia.org/wiki/%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97#%E8%AB%96%E7%90%86%E9%85%8D%E5%88%97)という用語が使われています。場所によっては、キーボードレイアウト、入力方式、入力ソースなど、他にもさまざまな名称で呼ばれています。本記事では、入力デバイスのレイアウトと OS 上のキーボードレイアウト設定を明確に区別するため、それぞれ「デバイスレイアウト」「OS レイアウト」と呼んでいます。
[^keyboard_api]: 最も近いものは、一部のブラウザが対応している [キーボード API](https://developer.mozilla.org/ja/docs/Web/API/Keyboard_API) です。ただし、執筆時点では、キーの修飾なしの出力（つまり `Shift` や `AltGraph` などの修飾キーを伴わない出力）しか取得できません。

[^non_us_number_sign_and_tilde]: この情報は、[HID Usage Tables FOR Universal Serial Bus (USB)](https://usb.org/sites/default/files/hut1_21.pdf) の 89 ページの注記 #5 によるものです。

[^non_us_backslash_and_pipe]: この情報は、[HID Usage Tables FOR Universal Serial Bus (USB)](https://usb.org/sites/default/files/hut1_21.pdf) の 89 ページの注記 #9 によるものです。

