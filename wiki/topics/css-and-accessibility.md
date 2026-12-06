---
title: CSS とアクセシビリティ
type: topic
updated: 2026-12-06
sources: [raw/2026-09-30, raw/2026-10-04, raw/2026-10-11, raw/2026-10-18, raw/2026-10-25, raw/2026-11-01, raw/2026-11-29, raw/2026-12-06]
---
# CSS とアクセシビリティ

CSSWG の提案のうち、アクセシビリティに関わるもの (`a11y-tracker` ラベルや APA の水平レビュー対象)。

## 現状

- **prefers-bold-text**: iOS / Android の「文字を太くする」設定を反映するメディア特性の提案。open で、CSSWG の決議は未確認 ([w3c/csswg-drafts#14477](https://github.com/w3c/csswg-drafts/issues/14477))。APA では、author 側の負担とレイアウト崩れ、fingerprinting、UA が自分で太字にすべきか (Janina) author にメディアクエリを渡すべきか (PaulG) が議論された ([APA 2026-09-23](https://www.w3.org/2026/09/23-apa-minutes.html)、[w3c/a11y-tracking#351](https://github.com/w3c/a11y-tracking/issues/351))。
- **疑似要素への ARIA**: 疑似要素にだけ効く `aria-*` プロパティ (と `role` 用の `aria-role`) を CSS に足す提案 ([w3c/csswg-drafts#14534](https://github.com/w3c/csswg-drafts/issues/14534))。提案者は TPAC で ARIA WG に説明する予定 ([w3c/aria#2921](https://github.com/w3c/aria/issues/2921))。
- **css-forms-1**: `::picker-icon` と `::checkmark` の代替テキストを空にする案 ([#14316](https://github.com/w3c/csswg-drafts/issues/14316))、prefers-contrast と forced-colors を既定で扱う案 ([#14318](https://github.com/w3c/csswg-drafts/issues/14318))。
- **css-overflow-5 の scroll marker**: APA の PaulG は、ARIA が必要な本格的な作り方と並んで CSS だけの簡易な道ができることを懸念している。アクセシビリティ上の注意の節を後で見直す ([APA 2026-09-23](https://www.w3.org/2026/09/23-apa-minutes.html)、[w3c/a11y-tracking#353](https://github.com/w3c/a11y-tracking/issues/353)、[#354](https://github.com/w3c/a11y-tracking/issues/354))。

## 最近の動き

- 2026-12-02 APA WG ([議事録](https://www.w3.org/2026/12/02-apa-minutes.html)): RESOLUTION なし。水平レビュー依頼は SHACL (一般) が懸念なし、SHACL UI は data 駆動のフォーム UI で semantics とグループ化に影響があるため matatk が提案者に質問、CSS Color 4 は追跡 Issue が無く過去のレビューを確認する。a11y-request では CSS Color 4 ([w3c/a11y-request#190](https://github.com/w3c/a11y-request/issues/190)、期限 12-09) と css-color-5 ([#193](https://github.com/w3c/a11y-request/issues/193)、期限 12-20) が更新、Semantic Sensor Network Ontology の新規依頼 ([#203](https://github.com/w3c/a11y-request/issues/203))。Pronunciation の作業は Web Speech や spell check と合流しうる (bkardell が確認)。
- 2026-11-30〜12-06 (CSSWG): `<meta text-scale>` が端末のフォントサイズを site ごとに変える必要を生むという懸念 ([w3c/csswg-drafts#14727](https://github.com/w3c/csswg-drafts/issues/14727)、cookiecrook)、switch input に state indicator が必要か ([#11873](https://github.com/w3c/csswg-drafts/issues/11873)) が更新。WHATWG: spell check の custom dictionary ([whatwg/html#12590](https://github.com/whatwg/html/pull/12590))、`focusreset` event ([#13050](https://github.com/whatwg/html/pull/13050))、focus() で scroll しない PR ([#13281](https://github.com/whatwg/html/pull/13281)) が更新。

- 2026-11-25 APA WG ([議事録](https://www.w3.org/2026/11/25-apa-minutes.html)): CSS color-adjust の backplate について、author がヒントを出し user agent が上書きできる形でよいかを議論。matatk と PaulG が担当で、forced colors mode での既定値に関する Sarah Higley らのコメントの確認が残る。RESOLUTION なし。

- 2026-10-26 Safari 27.2 の Customizable Select: `::field-content` 疑似要素の追加と `appearance: base-select` の既定スタイルの調整 ([WebKit Blog](https://webkit.org/blog/18515/webkit-features-for-safari-27-2/))。
- 2026-11 CSSWG の a11y-tracker 付き Issue: `prefers-bold-text` が 14 コメントで更新 ([w3c/csswg-drafts#14477](https://github.com/w3c/csswg-drafts/issues/14477))、`content` の alt と画像の読み込み失敗 ([#218](https://github.com/w3c/csswg-drafts/issues/218))、css-image-animation の role / state の AAPI への伝達 ([#13784](https://github.com/w3c/csswg-drafts/issues/13784))、broken image の表示 ([#2832](https://github.com/w3c/csswg-drafts/issues/2832) は close)。
- 2026-11 WHATWG のフォーカス関連: [[people/josepharhar]] が「disabled になった要素はフォーカスを失うべきか」を起票 ([whatwg/html#13159](https://github.com/whatwg/html/issues/13159))、keithamus が disabled 設定時もフォーカスを保持する PR ([#13170](https://github.com/whatwg/html/pull/13170))、domenic が `blur()` と has focus steps の PR を 2 件 ([#13157](https://github.com/whatwg/html/pull/13157)、[#13163](https://github.com/whatwg/html/pull/13163))。
- 2026-10-26〜10-30 APA WG: 会合は 5 回あったが ([議事録一覧](https://www.w3.org/2026/10/26-apa-minutes.html))、今回は内容を確認していない。水平レビューの新規依頼: SHACL 1.2 / SPARQL 1.2 の各文書 ([w3c/a11y-request#194](https://github.com/w3c/a11y-request/issues/194) 〜 [#200](https://github.com/w3c/a11y-request/issues/200)、期間 2026-10-26 〜 11-30) と Agentic Web Group の charter ([#201](https://github.com/w3c/a11y-request/issues/201))。
- 2026-10-21 APA WG: 決議なし。TPAC の割り当てと会合の重複調整が中心。Digital Credentials のコメントは追跡 Issue ([w3c/a11y-tracking#325](https://github.com/w3c/a11y-tracking/issues/325)) に集める。Extended Image Descriptions は PR #19 が懸念に対応していると matatk らが確認し、spec 側が求める 2 つの role のうち 1 つで足りる可能性を指摘 ([w3c/a11y-tracking#311](https://github.com/w3c/a11y-tracking/issues/311))。次回の APA は 11-11 ([議事録](https://www.w3.org/2026/10/21-apa-minutes.html))。
- 2026-10 水平レビュー: CSS Color Module Level 5 の依頼が新規 (LC、2026-10-20 〜 2026-12-20、svgeesus。次は 2026 年 12 月または 2027 年 1 月の CR Snapshot の予定。[w3c/a11y-request#193](https://github.com/w3c/a11y-request/issues/193))。Security IG charter の依頼は close ([#188](https://github.com/w3c/a11y-request/issues/188))。
- 2026-10 `prefers-bold-text` ([w3c/csswg-drafts#14477](https://github.com/w3c/csswg-drafts/issues/14477)) は 13 コメントで更新 (Agenda+ TPAC)。HDR の明るさを制限する preference の提案 ([#14616](https://github.com/w3c/csswg-drafts/issues/14616)) が a11y-tracker 付きで更新。
- 2026-10 WHATWG HTML: dialog を閉じたとき、直前のフォーカス要素が無い場合にビューポートへフォーカスを移す提案 ([whatwg/html#13118](https://github.com/whatwg/html/issues/13118)、[#13119](https://github.com/whatwg/html/pull/13119))、`document.advanceFocus()` / `beforefocus` の統合提案 ([#13104](https://github.com/whatwg/html/issues/13104))、focus-without-user-activation と cross-origin autofocus ([#13105](https://github.com/whatwg/html/issues/13105))、フォーカス可能な要素が `:active` に一致するか ([#13116](https://github.com/whatwg/html/issues/13116))。`focusreset` の PR ([#13050](https://github.com/whatwg/html/pull/13050)) は 7 コメントで更新。いずれも内容は PR / Issue 本文のみ確認。
- 2026-10-14 APA WG: CSS Color 4 の水平レビュー (期限 2026-12-09) は内部の追跡がまだ無い。css-content で画像の読み込み失敗時・無効時に alt を描画する案に賛成が多く、PaulG が Issue を追う。`content: url(broken)` で壊れた画像アイコンを出すかは matatk がコメントを書く。RESOLUTION 行なし ([議事録](https://www.w3.org/2026/10/14-apa-minutes.html))。
- 2026-10 css-forms-1 の `::picker-icon` / `::checkmark` の空 alt ([w3c/csswg-drafts#14316](https://github.com/w3c/csswg-drafts/issues/14316)) は 16 コメントに。ARIA WG は `::checkmark` などの mapping は行うべきとし、TPAC で議論する ([議事録](https://www.w3.org/2026/10/15-aria-minutes.html))。overflow marker / button に意味的 property を付ける仕組み ([#12269](https://github.com/w3c/csswg-drafts/issues/12269)) が更新。ARIA WG では overflow:clip / line-clamp での AT と晴眼者の体験差が時間切れで先送り。
- 2026-10 WHATWG: focusgroup 属性の PR ([whatwg/html#11723](https://github.com/whatwg/html/pull/11723)、14 コメント)、`focusreset` イベントの PR ([#13050](https://github.com/whatwg/html/pull/13050))、sequential focus navigation の公開案 ([#13051](https://github.com/whatwg/html/issues/13051)) が更新。video の `poster` 要素の提案 ([whatwg/html#12585](https://github.com/whatwg/html/pull/12585)、本文は未確認) に対し、HTML-AAM / ARIA in HTML に追加する Issue が出た (scottjehl、[w3c/html-aam#618](https://github.com/w3c/html-aam/issues/618))。
- 2026-10 CSS Color 4 (CR) の水平レビュー依頼 ([w3c/a11y-request#190](https://github.com/w3c/a11y-request/issues/190)、期限 2026-12-09、次の遷移は 12 月の CR Snapshot の予定)。
- 2026-10 css-overflow の line-clamp とスクリーンリーダー ([w3c/csswg-drafts#12859](https://github.com/w3c/csswg-drafts/issues/12859)) が close (「Closed Accepted by CSSWG Resolution」ラベル)。css-content の counter の alt text ([#10387](https://github.com/w3c/csswg-drafts/issues/10387)) も同ラベルで close。内容は未確認。
- 2026-10 css-forms-1 の `::picker-icon` / `::checkmark` の空 alt ([#14316](https://github.com/w3c/csswg-drafts/issues/14316))、prefers-contrast / forced-colors の既定の扱い ([#14318](https://github.com/w3c/csswg-drafts/issues/14318)、「Closed Accepted by CSSWG Resolution」ラベル) が更新。css-content の画像読み込み失敗時の alt ([#218](https://github.com/w3c/csswg-drafts/issues/218)、[#2832](https://github.com/w3c/csswg-drafts/issues/2832)) は TPAC の Agenda+。
- 2026-10 WHATWG: 逐次フォーカスナビゲーションのプリミティブの公開提案 ([whatwg/html#13051](https://github.com/whatwg/html/issues/13051)、vmpstr、実装者の関心待ち)。video の poster に alt とレスポンシブ画像を足す提案 ([whatwg/html#10378](https://github.com/whatwg/html/issues/10378)、92 コメント)。
- 2026-10-01 ARIA WG で `::picker-icon` / `::checkmark` をアクセシビリティツリーから除くかを議論。合意なし ([議事録](https://www.w3.org/2026/10/01-aria-minutes.html)、[w3c/csswg-drafts#14316](https://github.com/w3c/csswg-drafts/issues/14316))。
- 2026-10 `prefers-bold-text` ([#14477](https://github.com/w3c/csswg-drafts/issues/14477)) は `Agenda+ TPAC` ラベル付き。css-image-animation の role / state の AAPI への伝え方 ([#13784](https://github.com/w3c/csswg-drafts/issues/13784)) も同ラベル。carousel / scroll container への `focus()` ([#12240](https://github.com/w3c/csswg-drafts/issues/12240)) が更新された。

## 関連

- [[specs/wai-aria]]
