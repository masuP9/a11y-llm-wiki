---
title: WCAG2ICT
type: spec
status: Note
updated: 2026-12-13
sources: [raw/2026-09-30, raw/2026-10-04, raw/2026-10-11, raw/2026-10-18, raw/2026-10-25, raw/2026-11-08, raw/2026-11-15, raw/2026-11-22, raw/2026-12-06, raw/2026-12-13]
---
# WCAG2ICT

WCAG 2 を Web 以外の ICT (文書・ソフトウェア) に当てはめるためのガイダンス (Group Note)。リポジトリは [w3c/wcag2ict](https://github.com/w3c/wcag2ict)。

## 現状

- Level AAA の各 SC について、AG WG レビュー用の Issue が並行して進んでいる (例: [1.4.6 Contrast (Enhanced)](https://github.com/w3c/wcag2ict/issues/892)、[2.5.5 Target Size (Enhanced)](https://github.com/w3c/wcag2ict/issues/951))。
- AAA を別の節に分ける文書構成の変更も AG WG レビュー中 ([w3c/wcag2ict#900](https://github.com/w3c/wcag2ict/issues/900))。

## 最近の動き

- 2026-12-06〜12-13: editorial PR が merge ([w3c/wcag2ict#1022](https://github.com/w3c/wcag2ict/pull/1022)、[#1018](https://github.com/w3c/wcag2ict/pull/1018) で Level AAA コメントの editor's note を削除 (Project task [#577](https://github.com/w3c/wcag2ict/issues/577) も close)、[#1015](https://github.com/w3c/wcag2ict/pull/1015) で dark mode 対応)。3.3.8 Accessible Authentication の文言を「法的要件より優先されうる」から「衝突しうる」に改める PR が merge ([#1017](https://github.com/w3c/wcag2ict/pull/1017)、Issue [#918](https://github.com/w3c/wcag2ict/issues/918) を close)。「second publication の準備」のタスク ([#588](https://github.com/w3c/wcag2ict/issues/588)) が close。changelog 用に PR タイトルへ [Editorial] / [Chore] を付ける運用の Issue を起票 ([#1016](https://github.com/w3c/wcag2ict/issues/1016))。

- 2026-11-30〜12-06: AG WG レビューへの対応として、AAA を別節にした構成に合わせる editorial PR 2 件が merge ([w3c/wcag2ict#1012](https://github.com/w3c/wcag2ict/pull/1012)、[#1013](https://github.com/w3c/wcag2ict/pull/1013))、[#900](https://github.com/w3c/wcag2ict/issues/900) が close。pday1 が AG WG に送る変更点一覧の作成タスクを起票 ([#1014](https://github.com/w3c/wcag2ict/issues/1014))。accessible authentication と他の法的要件の記述 ([#918](https://github.com/w3c/wcag2ict/issues/918)) は議論が継続。

- 2026-11-16〜11-22: AAA 達成基準の WCAG2ICT ガイダンスに関する AG WG Review Issue (約 40 件、例 [#892](https://github.com/w3c/wcag2ict/issues/892)、[#909](https://github.com/w3c/wcag2ict/issues/909)) と、コメント対応の Issue ([#988](https://github.com/w3c/wcag2ict/issues/988)、[#989](https://github.com/w3c/wcag2ict/issues/989)、[#993](https://github.com/w3c/wcag2ict/issues/993)) が一括で close された。editorial 修正 [#1011](https://github.com/w3c/wcag2ict/pull/1011) が merge。close の理由は収集結果からは未確認（推測: AAA 追加版のレビュー完了に伴う整理）。

- 2026-11-12 TF 会合 ([議事録](https://www.w3.org/2026/11/12-wcag2ict-minutes.html)。本文は未確認、PR 本文の記述による): 2.4.10 の note 2 と SC problematic の関連コメントを削除、2.2.6 に note 3 を追加、3.3.5 の note 1・2 を編集することが合意され、[w3c/wcag2ict#1010](https://github.com/w3c/wcag2ict/pull/1010) が merge。[#1009](https://github.com/w3c/wcag2ict/pull/1009) (1.2.6 / 2.4.10) も merge。FPWD 準備の古い Project task Issue 群 (#568〜#587) が close。
- 2026-11 pday1 の PR [w3c/wcag2ict#1007](https://github.com/w3c/wcag2ict/pull/1007) が merge。ここ数週間の TF 会合で合意した AAA の AG WG レビューの反映 (1.3.6 の Note 2・3、1.4.6、2.1.3 Keyboard、2.4.13 Focus Appearance、3.1.6 など)。続いて 1.2.6 と 2.4.10 の変更 PR ([#1009](https://github.com/w3c/wcag2ict/pull/1009)、[TF 2026-11-05 の議事録](https://www.w3.org/2026/11/05-wcag2ict-minutes.html#9f25) の合意に基づく) と、残りの整理 Issue ([#1006](https://github.com/w3c/wcag2ict/issues/1006)) が開いた。レビュー Issue (`Please Review`) 約 10 件が引き続き更新。

- 2026-10 AAA の AG WG レビューを受けた編集 PR [w3c/wcag2ict#1004](https://github.com/w3c/wcag2ict/pull/1004) が merge。GreggVan は「non-web documents and/or non-web software」の and / or が文書内で不統一だと指摘する Issue を起票 ([#1005](https://github.com/w3c/wcag2ict/issues/1005)。本文によれば Claude で出現箇所を数えた)。
- 2026-10 pday1 の PR [w3c/wcag2ict#997](https://github.com/w3c/wcag2ict/pull/997) が merge。Level AAA の注の editor's note を通常の note にし、導入文を足した ([#989](https://github.com/w3c/wcag2ict/issues/989)、[TF 2026-09-17](https://www.w3.org/2026/09/17-wcag2ict-minutes.html#e098) に基づく)。AAA の AG WG レビューを受けた編集 PR [#1004](https://github.com/w3c/wcag2ict/pull/1004) と、2.4.13 Focus Appearance のレビュー Issue ([#978](https://github.com/w3c/wcag2ict/issues/978)) が更新。
- 2026-10 Level AAA の SC の AG WG レビュー Issue 約 15 件が更新 (例: [#995](https://github.com/w3c/wcag2ict/issues/995)、[#1000](https://github.com/w3c/wcag2ict/issues/1000)、[#894](https://github.com/w3c/wcag2ict/issues/894))。maryjom が Key Terms ([#1002](https://github.com/w3c/wcag2ict/issues/1002)) と全般 ([#1001](https://github.com/w3c/wcag2ict/issues/1001)) の編集コメントを更新。
- 2026-10 1.2.6 Sign Language (Prerecorded) の注記は通訳者を重視しすぎで、ろう者の手話提供者にも触れるべきという提案 ([w3c/wcag2ict#1003](https://github.com/w3c/wcag2ict/issues/1003)、mitchellevan)。ドイツの BITV が公共機関に手話コンテンツを求める例を挙げている。
- 2026-10 Level AAA の SC の AG WG レビュー Issue (`Please Review`) が引き続き更新された。例: [#892](https://github.com/w3c/wcag2ict/issues/892) (1.4.6)、[#903](https://github.com/w3c/wcag2ict/issues/903) (1.3.6)、[#896](https://github.com/w3c/wcag2ict/issues/896) (2.1.3)。
- 2026-09 AAA の SC 約 20 件の AG WG レビュー Issue が更新された (`Please Review` ラベル)。
- 2026-09 Key Terms 節の変更に対する編集上のコメント ([w3c/wcag2ict#1002](https://github.com/w3c/wcag2ict/issues/1002))。

## 未解決の論点

- closed functionality で問題になる SC の扱いと、AAA 向けの新しい記述 ([w3c/wcag2ict#995](https://github.com/w3c/wcag2ict/issues/995))。

## 関連

- [[specs/wcag-2]]
