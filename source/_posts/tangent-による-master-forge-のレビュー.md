---
title: Tangent による Master Forge のレビュー
description: 本記事では、TangentがMaster Forgeに関するレビューを共有している。
date: 2026-11-28T02:36:38.290Z
updated: 2026-11-28T13:53:51.404Z
categories: [記事, 体験]
alias:
  - /2026/11/26/tangent-による-master-forge-のレビュー/
  - /2026/11/27/tangent-による-master-forge-のレビュー/
  - /2026/11/28/tangent-による-master-forge-のレビュー/
  - /2026/11/29/tangent-による-master-forge-のレビュー/
  - /2026/11/30/tangent-による-master-forge-のレビュー/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-review-to-master-forge/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-對-master-forge-的評價/
hackMDUrl: https://hackmd.io/@andy23512/HkAE0hDyXe
---
## はじめに

Master Forge（M4G）は 2025 年 3 月 5 日に届きました。今では M4G の使い方を習得しました（本記事の執筆を M4G で始めたのは 2025 年 7 月 13 日です）。

これまでに、<a href="{% post_path tangent-による-charachorder-one-のレビュー %}">CharaChorder One（CC1）</a>と <a href="{% post_path tangent-による-charachorder-two-のレビュー %}">CharaChorder Two（CC2）</a>のレビュー記事を書きました。M4G はそれらの一部を引き継いでいるため、本記事では M4G とそれらとの違いに焦点を当てます。

### CC1 と CC2 のレビューから引き継がれている点

- <a href="{% post_path tangent-による-charachorder-one-のレビュー %}#設定の柔軟性">設定の柔軟性</a>
- <a href="{% post_path tangent-による-charachorder-one-のレビュー %}#和音入力">和音入力</a>
- <a href="{% post_path tangent-による-charachorder-one-のレビュー %}#学習曲線">学習曲線</a>
- <a href="{% post_path tangent-による-charachorder-one-のレビュー %}#マウスの代替">マウスの代替</a>
- <a href="{% post_path tangent-による-charachorder-two-のレビュー %}#キーキャップ">CC2 のキーキャップ</a>

## 開封体験

{% blockquote %}
  :information_source: 以前、[M4G のセットアップの進捗を記録した記事](https://hackmd.io/@andy23512/SJx4L-TwkQl)を書きました。
{% endblockquote %}

開封体験は素晴らしかったです。パーツの梱包、マジックテープ式のケーブルバンド、そして高品質なケースから、この製品がどれほど丁寧に作られているかが伝わってきました。ケースを開けたときの M4G は、本当に見事でした。

CC2 のバックアップファイルから M4G へ、設定、レイアウト、和音をインポートする作業もスムーズでした。

## 音

M4G は CC1 よりもやや音が大きいですが、私には許容範囲です。それに、私は自宅でリモートワークをしているので、同僚に迷惑をかけることもありません。

その音は、私にはストレス解消のおもちゃのように感じられます。

## スイッチの向き

![upload_a45280e7fdf4afcba42c893752ed8bda](/blog-ja/images/r1XjXCIIZg.jpg)

CC1 と CC2 では、スイッチの向き（上の写真の赤線）が、それぞれのスイッチに乗せた指の向きとほぼ一致しています。そのため、とても直感的に使えます。

![image (1)](/blog-ja/images/r1T6-Uhb-x.png)

しかし M4G では、M4G の基板を紹介しているいくつかの動画（[こちら](https://youtu.be/gu8rpQNdFg4?feature=shared)など）によると、親指以外のスイッチの向きは、上の写真の赤線で示したようにデジタイザー（本体の左右それぞれの半分）の向きに沿っています。

親指以外の指の向きとスイッチの向きの間には約 45 度の角度があるため、正しくキーを押すには指を斜めに動かす必要があります。たとえば、左手の人差し指を北東に動かして `r` キー、南東に動かして `e` キーを押す、といった具合です。これは私にはあまり直感的ではありません。さらに、矢印キーやマウス移動を使うときにどれほど直感的でないかは、想像していただけるでしょう。加えて、CC1 や CC2 で身についた筋肉の記憶を M4G にそのまま当てはめると、多くのミスをしてしまいます。たとえば、左手の人差し指で南のキーを押すつもりが、誤って西のキーを押してしまうことがあります。

そのため、私は日常的に使うデバイスとして、今も CC2 を選んでいます。この点については、M4G にはまだ改善の余地があります。

### 補足

![image (2)](/blog-ja/images/ByKBz83bZl.png)

上のレイアウトプレビューは、私が開発した[レイアウトビューア](https://andy23512.github.io/alnitak/layout-viewer)によるものです。回転角度を調整して、レイアウトプレビューを指の動きの方向に合わせることができます。左側のメニュー > `設定` ページ > `その他` > `親指以外のスイッチの回転角度` から設定できます。

## 3 つ目の親指スイッチの廃止

{% blockquote %}
  :information_source: <a href="{% post_path master-forge-で注音入力の解決策を探る-tangent-の取り組み %}">Master Forge で注音入力の解決策を探った経過をまとめた記事</a>も書いています。
{% endblockquote %}

CC1 や CC2 と異なり、M4G には 3 つ目の親指スイッチがありません。そこで、すべてに対応できるようにレイアウトを修正しました。幸いなことに、注音入力方式に必要なキーの数を減らしても、3 つ目の親指スイッチなしで問題なく動作させることができました。

実際に使ってみると、使うキーの数が少ないことには、効率面でのメリットがあることが分かりました。さらに、CC1 や CC2 では、3 つ目の親指スイッチは他のスイッチよりも使いにくいものでした。M4G でこれが廃止されたことは、最終的により良いレイアウトを作る助けになりました。

## スナップアクションスイッチ

スナップアクションスイッチは、素晴らしいタイピング体験をもたらしてくれます。CC1 や CC2 のスイッチよりも、触覚や音によるフィードバックが優れており、オンとオフの状態もよりはっきりしています。また、より素早く反応させることもできます。

## まとめ

CharaChorder は、CC1 と CC2 を基に、M4G でいくつかの変更と改善を試みました。開封体験、スナップアクションスイッチ、3 つ目の親指スイッチの廃止など、私にとって素晴らしいものもあります。しかし、スイッチの向きの問題は、私のタイピング体験に影響を与えています。M4G が私の日常使いのデバイスになることはありませんが、それでも試してみる価値のある興味深いデバイスです。

