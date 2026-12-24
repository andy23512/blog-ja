---
title: Tangent による CharaChorder デバイスのスリープ復帰問題に関する情報まとめ
description: 本稿では、CharaChorder デバイスにおけるスリープ復帰に関する問題についての情報をまとめています。
date: 2026-11-28T11:56:25.255Z
updated: 2026-12-24T09:32:45.328Z
categories: [ノート, リソース]
alias:
  - /2026/11/26/tangent-による-charachorder-デバイスのスリープ復帰問題に関する情報まとめ/
  - /2026/11/27/tangent-による-charachorder-デバイスのスリープ復帰問題に関する情報まとめ/
  - /2026/11/28/tangent-による-charachorder-デバイスのスリープ復帰問題に関する情報まとめ/
  - /2026/11/29/tangent-による-charachorder-デバイスのスリープ復帰問題に関する情報まとめ/
  - /2026/11/30/tangent-による-charachorder-デバイスのスリープ復帰問題に関する情報まとめ/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tangent-s-collection-for-the-information-about-the-waking-problem-of-charachorder-devices/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tangent-的-charachorder-裝置喚醒問題相關資訊收集/
hackMDUrl: https://hackmd.io/@andy23512/By-u-BuJXx
---
## TL;DR

OS のバージョンと CCOS のバージョンの組み合わせによっては、この問題が発生しない場合もあります。ただ、OS や CCOS のバージョンをいじりたくなく、かつ情報セキュリティ上の規則でスリープ設定が必須とされていないのであれば、現時点での最善の回避策は**コンピュータのスリープ設定をオフにすること**だと考えています。

このスリープ復帰の問題に関する情報を、現在もインターネット上で積極的に収集しています。有用な情報、特に Windows や Linux 環境で動作した／しなかった環境の情報をお持ちの方は、Discord（Tangent Chang、@andy23512）までご連絡ください。

## トラブルシューティングのために試せるその他のこと

### コンピュータのスリープ復帰・電源関連の設定が正しく構成されているか確認する

#### Windows

##### OS の設定 - このデバイスで、コンピューターのスタンバイ状態を解除できるようにする

- **デバイスマネージャーを開く**：スタートボタン（Windows アイコン）を右クリックし、「デバイス マネージャー」を選択します。
- **デバイスを探す**：「キーボード」カテゴリを展開します。
- **デバイスのプロパティを開く**：該当のデバイスをダブルクリックします。
- **電源の管理を確認する**：「電源の管理」タブを開きます。
- **復帰機能を有効にする**：「このデバイスで、コンピューターのスタンバイ状態を解除できるようにする」にチェックを入れます。
- **確定する**：OK をクリックして変更を保存します。 

##### BIOS の設定 - 「Wake on USB」「USB Power Delivery」「PCIe Devices Power On」

### OS のバージョンを上げる

### CCOS のバージョンを上げる（ベータ版も試す）

### 別の USB ポートまたはハブを試す

### （Mac）SMC をリセットする

## 私が試したこと

### Windows

* Windows PC（Windows 10 22H2）と私の CharaChorder Two (CC2)（CCOS 3.0.0-gamma.4）
  * PC がスリープ中は、CC2 のどのキー入力でも PC を復帰させることができません。
  * PC が復帰した後も CC2 が復帰せず、いったん抜き差しすると再び動作します

### Mac

* 最新の macOS（26 Tahoe）を搭載した私の Mac Mini では、コンピュータがスリープ中でも、CC2（CCOS 2.1.0）のキー入力で問題なく復帰させられます。
* 以前、旧バージョンの macOS（25 以前）を搭載していた私の Mac Pro では、CharaChorder One (CC1) や CC2 のどちらのキー入力でもコンピュータを復帰させることができませんでした。
* macOS 26 を搭載した私の MacBook Pro は、CCOS の安定版（CCOS 2.1.0）の CC2 では復帰させられませんが、CCOS の gamma 版（CCOS 3.0.0-gamma.4）では復帰させられます。
* macOS や CCOS をアップグレードするだけでこの問題が解決できると証明するには、まだ十分なサンプルがありません。

|コンピュータ|MacOS|入力デバイス|CCOS|ハブ／アダプター|入力デバイスのキー入力でコンピュータを復帰させられるか|
|-|-|-|-|-|-|
|Mac Mini|26|CC2|2.1.0|USB-C オス - USB-A メス変換アダプター|<div class="check"></div>|
|Mac Pro|25|CC2|2.1.0|なし|:x:|
|Mac Pro|25|CC1|2.1.0|なし|:x:|
|MacBook Pro|26|CC2|2.1.0|USB-C ハブ|:x:|
|MacBook Pro|26|CC2|3.0.0-gamma.4|USB-C ハブ|<div class="check"></div>|

## 関連情報

### Windows

* [Enable or Disable Device to Wake Computer in Windows 11](https://www.elevenforum.com/t/enable-or-disable-device-to-wake-computer-in-windows-11.6964/)

### Mac

* [Power on USB ports after sleeping mode](https://discussions.apple.com/thread/251131637?sortBy=rank)
* [Fixing USB disconnects on sleep on macOS](https://tosbourn.com/usb-disconnects-macos/)
* [M1 doesn’t power on USB keyboard on wake](https://www.reddit.com/r/macmini/comments/11dyp3x/m1_doesnt_power_on_usb_keyboard_on_wake/)

