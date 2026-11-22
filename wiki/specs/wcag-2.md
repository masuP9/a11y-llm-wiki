---
title: WCAG 2.x
type: spec
status: REC
updated: 2026-11-22
sources: [raw/2026-09-30, raw/2026-10-04, raw/2026-10-11, raw/2026-10-18, raw/2026-10-25, raw/2026-11-01, raw/2026-11-08, raw/2026-11-15, raw/2026-11-22]
---
# WCAG 2.x

Web Content Accessibility Guidelines 2.0 / 2.1 / 2.2。リポジトリは [w3c/wcag](https://github.com/w3c/wcag)。

## 現状

- backlog task force が WCAG 2 の変更案を出しており、2026-09-29 時点でコメント期間は残り 1 週間。変更案の 1 つは「best practice」という語をやめるもの ([AGWG 2026-09-29 IRC](https://www.w3.org/2026/09/29-ag-irc))。

## 最近の動き

- 2026-11-16〜11-22 (w3c/wcag): WCAG 2.3 向けの normative PR が継続: 2.2.1 Timing Adjustable の "extend" 句の書き換え ([#5448](https://github.com/w3c/wcag/pull/5448)、14 コメント)、音声解説の余地の問題 ([#5432](https://github.com/w3c/wcag/pull/5432))、定義への note 追加 ([#5465](https://github.com/w3c/wcag/pull/5465))、1.4.9 の名称を "(Enhanced)" に変更 ([#5445](https://github.com/w3c/wcag/pull/5445))。いずれも open で決定ではない。2.5.3 Label in Name の placeholder の扱いを明確化する PR が出た ([#5471](https://github.com/w3c/wcag/pull/5471)、[#855](https://github.com/w3c/wcag/issues/855) を close 予定)。Understanding の "Key Terms" の改名は [#5409](https://github.com/w3c/wcag/issues/5409) で議論。editorial の修正 3 件が merge ([#5457](https://github.com/w3c/wcag/pull/5457)、[#5437](https://github.com/w3c/wcag/pull/5437)、[#5436](https://github.com/w3c/wcag/pull/5436))。AGWG は WCAG 2 の backlog のレビューを呼びかけた ([議事録](https://www.w3.org/2026/11/17-ag-minutes.html))。

- 2026-11-10 AGWG: patrickhlauke が、WCAG 2 backlog の taskforce が 3 件の変更案をメールで共有し、あと 1 週間レビューを受け付けると報告 ([議事録](https://www.w3.org/2026/11/10-ag-minutes.html))。
- 2026-11 (11-08〜11-15) [[people/patrickhlauke]] の WCAG 2.3 向け normative 変更案が続いた。4.1.3 Status Messages の normative 文言と "status message" の定義の更新 ([w3c/wcag#4952](https://github.com/w3c/wcag/pull/4952)、24 コメント)、音声解説の挿入余地が無い場合を normative に扱う ([#5432](https://github.com/w3c/wcag/pull/5432))、notes を持つべき定義の修正 ([#5465](https://github.com/w3c/wcag/pull/5465)、新規)。2.2.1 ([#5448](https://github.com/w3c/wcag/pull/5448))、contrast ([#5446](https://github.com/w3c/wcag/pull/5446))、1.4.9 改名 ([#5445](https://github.com/w3c/wcag/pull/5445)) は更新のみ。いずれも決定ではない。
- 2026-11 merge (Understanding): "Key Terms" を "Glossary" に改名し導入文を追加 ([#5413](https://github.com/w3c/wcag/pull/5413)、[#5409](https://github.com/w3c/wcag/issues/5409) を close)、1.4.1 の note の contrast に関する文言 ([#5421](https://github.com/w3c/wcag/pull/5421))、1.4.11 のボタンの境界に関する説明 ([#5411](https://github.com/w3c/wcag/pull/5411)、[#865](https://github.com/w3c/wcag/issues/865) を close)、2.5.5 の typo ([#5459](https://github.com/w3c/wcag/pull/5459))。2.5.7 Dragging Movements の Intent の拡充 PR が open ([#5464](https://github.com/w3c/wcag/pull/5464))。113 コメントの古い PR [#1790](https://github.com/w3c/wcag/pull/1790) (1.2.3 / 1.2.5 の Understanding) が close (理由は未確認)。
- 2026-11 (11-01〜11-08) [[people/patrickhlauke]] が WCAG 2.3 向けの normative 変更案を 3 件出した: 2.2.1 Timing Adjustable の「extend」の文言を、規定値ずつ延長して既定の 10 倍まで、という本来の意図に沿って書き直す PR ([w3c/wcag#5448](https://github.com/w3c/wcag/pull/5448)、11 コメント。関連する古い errata PR [#1040](https://github.com/w3c/wcag/pull/1040)・[#2581](https://github.com/w3c/wcag/pull/2581) は close)、1.4.3 / 1.4.6 の contrast を、他の重要な視覚内容も含む画像の中の text にも適用する PR ([#5446](https://github.com/w3c/wcag/pull/5446)、関連 Issue [#5447](https://github.com/w3c/wcag/issues/5447))、1.4.9 Images of Text (No Exception) を (Enhanced) に改名する PR ([#5445](https://github.com/w3c/wcag/pull/5445)、[#1749](https://github.com/w3c/wcag/issues/1749) 対応)。いずれも議論の初期で、決定ではない。
- 2026-11 merge (Understanding / Techniques): 1.4.13 の新しい Failure technique F114 ([#4934](https://github.com/w3c/wcag/pull/4934)。ARIA `role="tooltip"` の将来 technique への言及を削除)、F13 の拡充と 1.3.3 の failure 追加 ([#5386](https://github.com/w3c/wcag/pull/5386)、[#4784](https://github.com/w3c/wcag/issues/4784) を close)、2.5.8 に 24×24 の根拠の note ([#5402](https://github.com/w3c/wcag/pull/5402)、[#4178](https://github.com/w3c/wcag/issues/4178) を close)、3.3.9 Accessible Authentication (Enhanced) の Intent に、username の作成・アカウント開始は対象外とする段落 ([#5374](https://github.com/w3c/wcag/pull/5374)、[#3264](https://github.com/w3c/wcag/issues/3264) 関連)、4.1.2 の「in brief」の「correct」を「appropriate」に ([#5407](https://github.com/w3c/wcag/pull/5407))、3.3.2 の例 2 件の修正 ([#5408](https://github.com/w3c/wcag/pull/5408)、[#755](https://github.com/w3c/wcag/issues/755)・[#4913](https://github.com/w3c/wcag/issues/4913) が close)、H91 の更新 ([#4975](https://github.com/w3c/wcag/pull/4975))、Error identification に 1.3.1 への言及を追加し ARIA technique へのリンクを削除 ([#5375](https://github.com/w3c/wcag/pull/5375)、[#696](https://github.com/w3c/wcag/issues/696) を close)。
- 2026-11 新規 Issue: pagination のリンク (1, 2, 3...) は named な nav region 内なら 2.4.4 を満たすか ([#5444](https://github.com/w3c/wcag/issues/5444)、mraccess77、4 コメント)。kfranqueiro は 1.4.5 の「images of text の定義」の文を言い換える PR を出した ([#5451](https://github.com/w3c/wcag/pull/5451)、[#5318](https://github.com/w3c/wcag/issues/5318) 対応。backlog TF の 2026-09-04 の議論に基づく)。
- 2026-11 更新の多かった既存 PR: 1.4.11 の logo / UI component に関する Understanding の clarification ([#5113](https://github.com/w3c/wcag/pull/5113)、35 コメント)、3.3.8 / 3.3.9 の「authentication process」の定義 ([#3264](https://github.com/w3c/wcag/issues/3264)、42 コメント)。内容は未確認。

- 2026-11 (10-26〜11-01) [[people/patrickhlauke]] が audio description の「十分な gap がない」問題を normative に解決する WCAG 2.3 向け変更案を PR にした ([w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432)、1.2.3・1.2.5 対象)。PR 本文によれば、先に Understanding の明確化で対処しようとしたが、現行の SC の解釈が 2 通りあり合意できなかったため、1 つの解釈に normative に寄せる。関連する古い PR [#2517](https://github.com/w3c/wcag/pull/2517) も更新。議論は始まったばかり (3 コメント)。
- 2026-11 2.4.11 Focus Not Obscured の Understanding に、フォーカスを受けない status / toast メッセージが UI を覆う場合の扱いが乏しいという Issue ([w3c/wcag#5442](https://github.com/w3c/wcag/issues/5442)、detlevhfischer)。
- 2026-11 G227 (Map Equivalent Purpose Framework) の technique 追加 PR が 20 コメントで更新 ([#5305](https://github.com/w3c/wcag/pull/5305))。3.2.4 の Understanding ([#4651](https://github.com/w3c/wcag/issues/4651))、2.5.8 の inline text ([#3500](https://github.com/w3c/wcag/issues/3500)) の Issue も更新。
- 2026-11 kfranqueiro が Success Criterion の大文字・複数形の誤り ([#5436](https://github.com/w3c/wcag/pull/5436))、"Website" の大文字 ([#5437](https://github.com/w3c/wcag/pull/5437)) を直す editorial PR を出した。
- 2026-10-30 ACT-Rules: TPAC の会合を受けて、WCAG Understanding の「Test Rules」節が「部分的なチェックである」ことを書いていないという Issue ([act-rules/act-rules.github.io#2472](https://github.com/act-rules/act-rules.github.io/issues/2472))。ARIA 1.3 対応の PR・Issue ([#2400](https://github.com/act-rules/act-rules.github.io/issues/2400)、[#2466](https://github.com/act-rules/act-rules.github.io/pull/2466)) も更新。
- 2026-10 (10-18〜10-25) 3.3.2 の Understanding を明確化する PR ([w3c/wcag#4995](https://github.com/w3c/wcag/pull/4995)、[[people/scottaohara]]) が merge され、[#4977](https://github.com/w3c/wcag/issues/4977) が close。ラベル・説明の要否、radio / checkbox と select-only combobox の選択肢ラベルの扱いを段落に分けて書き直す内容 (PR 本文より)。CAV と 2.4.6 / 3.3.2 の Issue [#5373](https://github.com/w3c/wcag/issues/5373) (21 コメント) も close。結論は未確認。
- 2026-10 [[people/patrickhlauke]] が Understanding の「Key Terms」を「Glossary」に改める PR を出した ([w3c/wcag#5413](https://github.com/w3c/wcag/pull/5413)、[#5409](https://github.com/w3c/wcag/issues/5409) 対応)。1.4.1 Use of Color の Understanding の note の contrast に関する表現を直す PR ([#5421](https://github.com/w3c/wcag/pull/5421))。きっかけは、色相が違わなくても明度差だけで例外を使えるかという質問 ([#5418](https://github.com/w3c/wcag/issues/5418))。Conformance 5.5 Statement of Partial Conformance - Language の文言が分かりにくいという Issue ([#5417](https://github.com/w3c/wcag/issues/5417)、ErratumRaised)。関連する PR [#5287](https://github.com/w3c/wcag/pull/5287) は close。
- 2026-10 remibetin が relative-luminance.html の i18n の問題の修正を WCAG 2.1 ブランチに backport する PR ([w3c/wcag#5426](https://github.com/w3c/wcag/pull/5426)) と、古いスタイルシートを更新する Issue / PR ([#5424](https://github.com/w3c/wcag/issues/5424)、[#5425](https://github.com/w3c/wcag/pull/5425)) を出した。WCAG 2.2 の JSON に G101 の重複があるという報告 ([#5420](https://github.com/w3c/wcag/issues/5420)) は、報告者自身が自分のコードの不具合かもしれないとしている。
- 2026-10 更新された議論: iOS の三本指ズームは「assistive technology」か ([#4717](https://github.com/w3c/wcag/issues/4717)、18 コメント)、Screen / Display / Reflow ([#799](https://github.com/w3c/wcag/issues/799)、21 コメント)、地図向け G227 (Map Equivalent Purpose Framework) の技術文書 PR ([#5305](https://github.com/w3c/wcag/pull/5305)、18 コメント)。内容は未確認。
- 2026-10-13 AGWG: adam が WCAG 2 の変更案の新しいバッチを 10-19 までのレビューとして告知 ([議事録](https://www.w3.org/2026/10/13-ag-minutes.html))。
- 2026-10 [[people/patrickhlauke]] が Understanding と定義の編集 PR を連続して出した: 4.1.2 の「in brief」で「correct」を「appropriate」に ([w3c/wcag#5407](https://github.com/w3c/wcag/pull/5407))、`role` の定義の例を更新 ([#5404](https://github.com/w3c/wcag/pull/5404)、[#1476](https://github.com/w3c/wcag/issues/1476) を close する案)、「programmatically determined」の例に accessibility API を明記 ([#5403](https://github.com/w3c/wcag/pull/5403))、2.5.8 に 24×24 の根拠の note ([#5402](https://github.com/w3c/wcag/pull/5402))、3.3.2 の 2 つの例の修正 ([#5408](https://github.com/w3c/wcag/pull/5408))。4.1.2 の対象を利用者が設定できる state / property に限る提案は PR [#5399](https://github.com/w3c/wcag/pull/5399) として更新 ([#5395](https://github.com/w3c/wcag/issues/5395))。
- 2026-10 yatil が Understanding の「Key Terms」見出しを「Relevant Glossary Entries」などに変える提案を起票。規範的な用語定義が補足的・任意に見えるという理由 ([w3c/wcag#5409](https://github.com/w3c/wcag/issues/5409)、6 コメント)。
- 2026-10 1.4.11 Non-text contrast の Understanding にボタンの境界についての説明を足す PR ([w3c/wcag#5411](https://github.com/w3c/wcag/pull/5411)、[#865](https://github.com/w3c/wcag/issues/865) 対応)。CAV と 2.4.6 / 3.3.2 ([#5373](https://github.com/w3c/wcag/issues/5373)、20 コメント) が更新。
- 2026-10 4.1.2 Name, Role, Value の Understanding に、対象は「利用者が設定できる」state / property に限ると明記する提案。`disabled` や `required` は対象外という整理 ([w3c/wcag#5395](https://github.com/w3c/wcag/issues/5395)、[[people/patrickhlauke]]、Substantive ラベル)。
- 2026-10 3.3.8 / 3.3.9 の「authentication process」の定義を問う Issue が更新 (41 コメント、[w3c/wcag#3264](https://github.com/w3c/wcag/issues/3264))。内容は未確認。
- 2026-10 CAV への導線と 2.4.6 / 3.3.2 の関係 ([w3c/wcag#5373](https://github.com/w3c/wcag/issues/5373)、15 コメント) と、3.3.2 でラベル不要な control の例 ([#4977](https://github.com/w3c/wcag/issues/4977)) が更新。1.4.10 Reflow の「functionality」([#5320](https://github.com/w3c/wcag/issues/5320)) は close。結論は未確認。
- 2026-10 2.5.8 Target Size で、文中のリンクが隣接する control と接する場合 ([w3c/wcag#5384](https://github.com/w3c/wcag/issues/5384))、プログラミング言語を人間の言語とみなすか (1.4.3 / 1.4.6、[#5369](https://github.com/w3c/wcag/issues/5369))、Conformance の 5.4 節「Third Party Content」の名称誤り (ErratumRaised、[#5263](https://github.com/w3c/wcag/issues/5263)) も更新。
- 2026-10 「フォーカス可能な要素に role が必須か」([w3c/wcag#3029](https://github.com/w3c/wcag/issues/3029)、61 コメント) が close。Issue 上は「working group response は長いスレッドの終わり近く」とあるが、結論は確認できず未確認。
- 2026-10 SC 2.1.4 の例が薄く判別しにくいという Issue ([w3c/wcag#953](https://github.com/w3c/wcag/issues/953)) が close。focus indicator のスタイルガイドなど新規ガイダンス案 ([#5387](https://github.com/w3c/wcag/issues/5387)、[#5388](https://github.com/w3c/wcag/issues/5388)、[#5389](https://github.com/w3c/wcag/issues/5389)) も close された (理由は未確認)。
- 2026-09-29 AGWG で [[people/patrickhlauke]] が、フォーカス可能な要素に role が必須かという議論 ([w3c/wcag#3029](https://github.com/w3c/wcag/issues/3029)、コメント 60 件) への意見を募った ([IRC](https://www.w3.org/2026/09/29-ag-irc))。
- 2026-09 overlay ツールが conforming alternate version (CAV) になりうるかの Issue ([w3c/wcag#2750](https://github.com/w3c/wcag/issues/2750)、コメント 79 件) が close。論点は新しい Issue [w3c/wcag#5373](https://github.com/w3c/wcag/issues/5373) に要約して移された。
- 2026-09 2.5.8 Target Size (Minimum) の Inline 例外が、文の外にある control と接する場合にも効くかという質問 ([w3c/wcag#5384](https://github.com/w3c/wcag/issues/5384))。

## 未解決の論点

- CAV への導線: overlay の操作部品に「CAV に行ける」ことを示すラベルが無い場合、2.4.6 / 3.3.2 違反になるか。Detlev Fischer は違反とし、Patrick Lauke は規範上の要件は無いとする ([w3c/wcag#5373](https://github.com/w3c/wcag/issues/5373))。
- 3.3.8 / 3.3.9 の「authentication process」の定義 ([w3c/wcag#3264](https://github.com/w3c/wcag/issues/3264))。
- 3.3.1 と 4.1.2 の重なり ([w3c/wcag#696](https://github.com/w3c/wcag/issues/696))。

## 関連

- [[specs/wcag-3]]
- [[specs/wcag2ict]]
