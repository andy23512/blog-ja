---
title: Tangent による非公式 CharaChorder・Forge 習得状況統計
description: 本稿は、Tangent が CharaChorder の Discord サーバー内にある「進捗共有（share-your-progress）」チャンネルから収集している、学習の進捗状況（時間の経過に伴うタイピング速度の変化）に関する統計について解説するものです。
date: 2026-11-28T12:33:22.063Z
updated: 2026-11-28T13:19:07.052Z
categories: [ノート, 統計]
alias:
  - /2026/11/26/tangent-による非公式-charachorder・forge-習得状況統計/
  - /2026/11/27/tangent-による非公式-charachorder・forge-習得状況統計/
  - /2026/11/28/tangent-による非公式-charachorder・forge-習得状況統計/
  - /2026/11/29/tangent-による非公式-charachorder・forge-習得状況統計/
  - /2026/11/30/tangent-による非公式-charachorder・forge-習得状況統計/
otherLanguages:
  - text: English Version
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-unofficial-charachorder-and-forge-learning-progress-statistic/
  - text: 繁體中文版
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-的非官方-charachorder-和-forge-學習進度統計/
hackMDUrl: https://hackmd.io/@andy23512/H1qf5B_1Qx
---
{% blockquote %}
   :information_source: [公式の CharaChorder Speed Tracker はこちらです。](https://docs.google.com/spreadsheets/d/1LYi3Y6Ombi1V5bWt-75SnHn9ONvl1KOFugYUBTVNgjM/edit?gid=0#gid=0)
{% endblockquote %}

## はじめに

CharaChorder デバイスの実際の学習曲線が気になり、CharaChorder の Discord サーバーの share-your-progress チャンネルからデータを収集し、以下のグラフと表にまとめました。

## 経過日数別

### 学習曲線グラフ

{% collapsecard "詳細を表示" %}  各デバイスにおけるタイピング速度と経過日数の散布図と、べき級数による近似曲線です。べき級数の近似曲線は、各デバイスの平均的な学習曲線を表しています。
{% endcollapsecard %}

[新しいタブで開く](https://docs.google.com/spreadsheets/d/e/2PACX-1vQ-GIGZcyrT2rhcVUUot14X00CK7XrqMDSI4gqKdE_8jQtrFqId4hD9-UvE6TS9RZjpaHkmyjfgEBZ6/pubhtml?gid=1786802044&single=true)

<iframe width="100%" height="550" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ-GIGZcyrT2rhcVUUot14X00CK7XrqMDSI4gqKdE_8jQtrFqId4hD9-UvE6TS9RZjpaHkmyjfgEBZ6/pubhtml?gid=1786802044&single=true" frameborder="0"></iframe>

### 速度達成統計

{% collapsecard "詳細を表示" %}  ユーザーが特定の注目すべきタイピング速度に到達するまでに要した時間に関する統計です。統計指標、箱ひげ図、ヒストグラムが表示されます。
  
注目すべきタイピング速度：

- 40 WPM：平均的なタイピストの速度
- 60 WPM：プロのタイピストの速度
- 100 WPM：上位 1% のタイピストの速度
- 150 WPM：音速、つまり人間の平均的な会話の速度
- （150+ WPM：超音速）
- 250 WPM：思考の速度、つまり人間の平均的な読書の速度
- （250+ WPM：ハイパーセレブラル速度） 
{% endcollapsecard %}

[新しいタブで開く](https://docs.google.com/spreadsheets/d/e/2PACX-1vQ-GIGZcyrT2rhcVUUot14X00CK7XrqMDSI4gqKdE_8jQtrFqId4hD9-UvE6TS9RZjpaHkmyjfgEBZ6/pubhtml?gid=771307601&single=true)

<iframe width="100%" height="550" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ-GIGZcyrT2rhcVUUot14X00CK7XrqMDSI4gqKdE_8jQtrFqId4hD9-UvE6TS9RZjpaHkmyjfgEBZ6/pubhtml?gid=771307601&single=true" frameborder="0"></iframe>

### データ収集ルール

1. ユーザーの開始日が不明な場合、そのユーザーのデータは収集していません。
2. 1 ユーザーにつき 1 日あたり、代表的なタイピング速度を最大 1 つ選びます。日付は、グラフのスクリーンショットに表示されている日付、または Discord アプリに表示されているメッセージの日付に基づいているため、タイムゾーンの違いにより多少のずれが生じる場合があります。（補足：私のタイムゾーンは UTC+8 です。）
3. 1 日の代表的なタイピング速度の例：
   a. その日のメッセージで直接言及されている「平均タイピング速度の値」（例：`My average speed is XXX WPM.`）
   b. [Launchpad](https://launchpad.charachorder.com/#/) のグラフにおける、その日の「平均速度」の最大値
   c. [MonkeyType](https://monkeytype.com/) または [CCType](https://cctype.app/) における、その日の**カスタムではなく**、かつ**繰り返しではない**テスト結果のうちの最大のタイピング速度
   d. [Dot I/O](https://www.iq-eq.io/#/) における、その日の `lWPM` の最大値
   e. [keybr.com](https://www.keybr.com/ja) における、その日の「平均タイピング速度」の最大値
4. すべての速度の数値は、小数点以下を四捨五入して整数にしています。[^speed_rounded]
5. 中国語や台湾国語のタイピング統計は、その特性が特殊であるため除外しており、収集していません。中国語や台湾国語の CPM を英語の WPM にどう換算するかを決めるのが難しいためです。
6. CC2.1 の記録は CC2 に含めています。

## 練習時間別

### 学習曲線グラフ

{% collapsecard "詳細を表示" %}  各デバイスにおけるタイピング速度と練習時間（時間単位）の関係を、散布図とべき級数の近似曲線で示しています。これらのべき級数の近似曲線は、各デバイスの平均的な学習曲線を表しています。
{% endcollapsecard %}

[新しいタブで開く](https://docs.google.com/spreadsheets/d/e/2PACX-1vTTqOB5RQPwZrzacRKAhlL9_BQs6r96KV68tnOot-8DCFae2OwiXv02UmqQu1r7nYlDJkpTukP1AhPS/pubhtml?gid=1022288579&single=true)

<iframe width="100%" height="550" src="https://docs.google.com/spreadsheets/d/e/2PACX-1vTTqOB5RQPwZrzacRKAhlL9_BQs6r96KV68tnOot-8DCFae2OwiXv02UmqQu1r7nYlDJkpTukP1AhPS/pubhtml?gid=1022288579&single=true" frameborder="0"></iframe>

### データ収集ルール

1. ユーザーのタイピング速度と総練習時間が、メッセージや CharaChorder Tracker のエントリーで直接言及されているか、そこから推測できる場合に、データポイントとして記録しています。
2. すべての速度の値は、小数点以下を四捨五入して整数にしています。[^speed_rounded]
3. 中国語や台湾国語のタイピング統計は、前述のとおり除外しています。
4. CC2.1 の記録は CC2 に含めています。

[^speed_rounded]: Monkeytype（および CCType）には「always show decimal places」という設定があります。これをオフにすると、四捨五入して整数にした速度の値が表示されます。その結果、スクリーンショットによって速度に小数点以下があるものとないものが混在しています。そのため、この統計では、すべての速度の数値を整数に四捨五入してから収集しています。

