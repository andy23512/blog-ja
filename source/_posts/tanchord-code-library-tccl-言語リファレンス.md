---
title: TanChord Code Library (TCCL) 言語リファレンス
description: これは、TanChord Code エディタでコードライブラリを記述するために使用される言語、「TanChord Code Library (TCCL)」の言語リファレンスです。
date: 2026-11-28T07:29:38.643Z
updated: 2026-12-03T03:13:33.545Z
categories: [記事, 制作物]
alias:
  - /2026/11/26/tanchord-code-library-tccl-言語リファレンス/
  - /2026/11/27/tanchord-code-library-tccl-言語リファレンス/
  - /2026/11/28/tanchord-code-library-tccl-言語リファレンス/
  - /2026/11/29/tanchord-code-library-tccl-言語リファレンス/
  - /2026/11/30/tanchord-code-library-tccl-言語リファレンス/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tanchord-code-library-tccl-language-reference/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tanchord-code-library-tccl-語言參考文件/
hackMDUrl: https://hackmd.io/@andy23512/H1jk7b_1Qg
---
## はじめに

TanChord Code Library (TCCL) 言語は、[TanChord Code (TC Code)](https://andy23512.github.io/tccode/) エディタで和音ライブラリを記述するための言語です。このリファレンスでは、その構文について説明します。

この言語リファレンスを読む前に、[CharaChorder 公式ドキュメントの和音のページ](https://docs.charachorder.com/Chords.html)を読み、次の用語について理解しておくことをお勧めします。

- 和音（chord）
- 和音の入力キー（chord input）
- 和音の出力（chord output）
- 和音表記（chord notation）

## キー表記

和音の入力キーと和音の出力は、どちらも基本要素がキーです。このセクションでは、TCCL でキーをどのように記述するかを説明します。

英字（大文字・小文字）、数字、およびいくつかの対応する記号については、その文字そのものを使うことで、QWERTY の OS レイアウト上の対応するキー（または対応する CCOS アクションコード）を指定できます。たとえば、`b` は b キー、`2` は 2 キー、`/` は / キーです。

和音の出力では、スペース文字は右スペースキーを表しますが、和音の入力キーではこの文字は使えません。

その他のキーやアクションについては、山括弧で囲んだ [CCOS アクションコード](https://andy23512.github.io/ccos-meta-viewer/#/?device=two_s3&version=2.1.1&meta=actions.json)の番号を使って、任意のものを指定できます。たとえば、`<558>` は動的ライブラリを有効にするアクション、`<559>` はベースライブラリに戻るアクションです。

以下に、これらのキーの一覧表を参考として示します。

|種類|構文|例|備考|
|-|-|-|-|
|英字キー|`[a-zA-Z]`|`a`, `A` , `b`||
|数字キー|`[0-9]`|`1`, `2`, `3`||
|記号キー|`[`, `]`, `.`, `/`, `-`|`[`, `-`||
|（右）スペースキー|` `|` `|和音の出力でのみ使用できます。|
|アクションコード|`<ACTION_CODE_NUMBER>`|`<558>`, `<559>`||

## 和音表記

次に、和音の記述方法を学びましょう。

まず、簡単な例を見てみます。次は、入力キーが b と c で、出力が「because」である和音です。

```typescript
b + c = because
```

[CharaChorder 公式ドキュメントで定義されている和音表記](https://docs.charachorder.com/Chords.html#chord-notation)と同様に、入力キーの区切りには `+` を、入力と出力の区切りには `=` を使います。`+` と `=` の前後のスペースは、読みやすさと構文解析のしやすさのために**必須**です。和音の出力は、区切り文字のないキーの並びそのものです。

したがって、和音の一般的な構文は次のように表せます。

```typescript
K + K + ... = KK...
```

ここで、K の部分は上で定義した任意のキー表記に置き換えることができます。

## 和音ライブラリ

TCCL ファイルは、和音ライブラリ全体を記述します。空でない各行は、1 つの和音を表す和音表記です。ファイルの末尾には空行が**必須**です。

TC Code エディタのサンプル 1 を例に見てみましょう。

```typescript=
b + c = because
y + o + u = you
b + a + k = back
d + o + w + n = down
i + m + p = important

```

これは 5 つの和音からなる和音ライブラリです。

## 複合和音と動的和音ライブラリ

{% blockquote %}
  :information_source: 動的和音ライブラリの有効化和音は、特殊な種類の複合親和音で、その入力をバックグラウンドで保持するため、有効化した後にその子和音を利用できるようになります。TCCL では、これらを同じ方法で記述します。
{% endblockquote %}

CharaChorder の公式ドキュメントでは、複合和音において連続する和音の入力キーを区切るためにパイプ記号（`|`）が使われています。たとえば、`w + b + s + t | c + h + a + r = www.charachorder.com` は、次の操作を表します。w+b+s+t を和音入力した後に c+h+a+r を和音入力すると、「www.charachorder.com」が出力されます。

複合和音を 1 つだけ記述する場合には、この形式で問題ありません。しかし、和音ライブラリでは、複数の複合和音が同じ祖先和音を共有している場合や、動的和音ライブラリの下に多数の和音がある場合に、多くの冗長な記述が発生します。たとえば、次のようになります。

```typescript=
// 注意！これはTCCLの構文ではありません！
s + m = some
s + m | t + g = something
s + m | b + o = somebody
s + m | o + n = someone
s + v = several

```

そこで TCCL では、Python や YAML などの言語に着想を得て、和音間の親子関係をインデントで指定します。たとえば、上の和音ライブラリを記述する TCCL ファイルは次のようになります。

```typescript=
s + m = some
  t + g = something
  b + o = somebody
  o + n = someone
s + v = several

```

もう 1 つの例として、TC Code のサンプル 3 を見てみましょう。これには、動的和音ライブラリ `lib1`、ベースライブラリに戻るための和音、そして `lib1` の下にある和音 `a + r = arm` があります。

```typescript=
i + l = <559>base
l + r = <558>lib1
  a + r = arm

```

インデントのサイズについては、スペース 2 つを推奨しており、TC Code でもこれがデフォルト設定です。

## まとめ

以上が、TCCL 言語で和音ライブラリをコーディングするために必要な知識のすべてです。TCCL 言語は、和音ライブラリを記述するための便利でわかりやすい方法となることを目指しています。お読みいただきありがとうございました！

