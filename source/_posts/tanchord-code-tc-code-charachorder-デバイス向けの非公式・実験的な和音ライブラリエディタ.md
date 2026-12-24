---
title: TanChord Code (TC Code) - CharaChorder デバイス向けの非公式・実験的な和音ライブラリエディタ
description: 本記事で Tangent は、「TanChord Code（TC Code）」を紹介しています。これは、CharaChorder デバイスの和音ライブラリを、まるでコードエディタでソースコードを編集するかのように編集できる、非公式かつ実験的なエディタです。
date: 2026-11-28T07:20:46.148Z
updated: 2026-12-24T09:00:40.960Z
categories: [記事, 制作物]
alias:
  - /2026/11/26/tanchord-code-tc-code-charachorder-デバイス向けの非公式・実験的な和音ライブラリエディタ/
  - /2026/11/27/tanchord-code-tc-code-charachorder-デバイス向けの非公式・実験的な和音ライブラリエディタ/
  - /2026/11/28/tanchord-code-tc-code-charachorder-デバイス向けの非公式・実験的な和音ライブラリエディタ/
  - /2026/11/29/tanchord-code-tc-code-charachorder-デバイス向けの非公式・実験的な和音ライブラリエディタ/
  - /2026/11/30/tanchord-code-tc-code-charachorder-デバイス向けの非公式・実験的な和音ライブラリエディタ/
otherLanguages:
  - text: English
    lang: en
    path: https://andy23512.github.io/blog/tanchord-code-tc-code-an-unofficial-experimental-code-editor-for-the-chord-library-of-charachorder-device/
  - text: 繁體中文
    lang: zh-TW
    path: https://andy23512.github.io/blog-zh-tw/tanchord-code-tc-code-非官方的、實驗性的-charachorder-和弦庫代碼編輯器/
hackMDUrl: https://hackmd.io/@andy23512/SyIAe-OkQx
---
{% blockquote %}
:information_source: 免責事項：本エディタは CharaChorder とは提携・関連・公認・推奨の関係になく、いかなる形でも公式な関係はありません。
{% endblockquote %}

![localhost_4300_](/blog-ja/images/SkO7J4xbZl.png)

## リンク

- [TanChord Code](https://andy23512.github.io/tccode/)
- [GitHub](https://github.com/andy23512/tccode)
- <a href="{% post_path tanchord-code-library-tccl-言語リファレンス %}">TanChord Code Library (TCCL) 言語リファレンス</a>

## TCCL 言語

本エディタでは、CharaChorder の公式ドキュメントで説明されている[和音表記](https://docs.charachorder.com/Chords.html#chord-notation)に似た形式で、和音ライブラリを記述できます。私はこの言語を TanChord Code Library 言語、略して TCCL と呼んでいます。

## 機能

- さまざまなソースからの和音の読み込み
  - CharaChorder デバイス
  - 公式デバイスマネージャーの JSON バックアップファイル
  - TCCL 形式の TCCL ファイルまたは TXT ファイル
- コードエディタでの和音の編集
  - 構文エラーおよび和音の重複のチェック
  - 一般的なキーバインド（classic / emacs / vim）に対応
- CharaChorder デバイスまたはファイルへの和音の保存

## 余談

### このエディタを作った理由

<a href="{% post_path tangent-の和音入力活用法 %}">和音入力の使い方についての私の記事</a>でも触れたとおり、CharaChorder の和音と注音和音は、入力が同じになると競合します。impulse chords やデバイスマネージャーで新しい和音を追加するたびに事前にこれを確認するのは大変な手間で、確認し忘れてしまうこともあります。和音の重複を調べること自体も面倒な作業です。

ソフトウェアエンジニアとして、私はあることを思いつきました。プログラムを書くときのように、必要なチェックをすべて行ってくれるコードエディタで和音ライブラリを編集できればよいのではないか、ということです。これが、このエディタが生まれたきっかけです。

### 名前の由来

このエディタの名前としては、当初「Chord Studio Code」（人気のコードエディタ Visual Studio Code をもじったもの）や「Chord Editor」を考えていました。しかし、これらの名前は一般的すぎるため、自分の名前である Tangent を組み込むことにしました。それが「TanChord Code」という名前の由来です。

### ロゴのデザイン

![andy23512.github.io_tccode_](/blog-ja/images/r1DYsVgbbx.png)

線に注目すると、このロゴは 2 つの円と 1 本の線で構成されています。この線は、内側の円の接線（tangent）であると同時に、外側の円の弦（chord）でもあります。これは名前の「TanChord」の部分と呼応しています。

また、色付けされた部分に注目すると、このロゴはティールの「C」、黒の「O」、赤の「D」でできています。発音しない「e」を無視すれば「code」を意味しているとも、あるいは、起こりうる 1 つの和音「c+o+d = code」を表しているとも読み取れます。

## 技術スタック

- ビルドシステム: [Nx](https://nx.dev/)
- フロントエンドフレームワーク: [Angular](https://angular.jp/)
- コンポーネントライブラリ: [Angular Material](https://material.angular.io/)
- 状態管理システム: [@ngrx/signal](https://ngrx.io/guide/signals/)
- コードエディタライブラリ: [Monaco Editor](https://microsoft.github.io/monaco-editor/)
  - Vim キーバインド: [monaco-vim](https://www.npmjs.com/package/monaco-vim)
  - Emacs キーバインド: [monaco-emacs](https://www.npmjs.com/package/monaco-emacs)
- CSS フレームワーク: [Tailwind CSS](https://tailwindcss.com/)
- パーサジェネレータ: [ANTLR](https://www.antlr.org/)
  - TypeScript ランタイム: [antlr4ng](https://www.npmjs.com/package/antlr4ng)
  - CLI ツール: [antlr-ng](https://www.npmjs.com/package/antlr-ng)
  - コード補完コア: [antlr4-c3](https://www.npmjs.com/package/antlr4-c3)
- インデント検出: [detect-indent](https://www.npmjs.com/package/detect-indent)
- ツリー差分: [tree-object-diff](https://www.npmjs.com/package/tree-object-diff)

