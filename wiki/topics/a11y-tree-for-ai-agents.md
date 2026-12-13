---
title: AI エージェントとアクセシビリティツリー
type: topic
updated: 2026-12-13
sources: [raw/2026-09-30, raw/2026-10-04, raw/2026-10-11, raw/2026-10-18, raw/2026-10-25, raw/2026-11-01, raw/2026-11-15, raw/2026-11-22, raw/2026-11-29, raw/2026-12-06, raw/2026-12-13]
---
# AI エージェントとアクセシビリティツリー

AI エージェント (computer use、ブラウザ操作) が画面を読む手段として、アクセシビリティツリーや OS の UI Automation を使う動き。GitHub の新規リポジトリから追う。

## 現状

同じ週に、アクセシビリティツリーをエージェント向けに使うリポジトリが複数見つかった。いずれも小規模 (★10 未満が中心)。

- ブラウザの DOM / アクセシビリティツリーから操作できない要素を落とし、エージェント向けに圧縮する: [Alpha-Park/genpark-browser-dom-accessibility-tree-pruner-skill](https://github.com/Alpha-Park/genpark-browser-dom-accessibility-tree-pruner-skill)、[Alpha-Park/genpark-html-dom-semantic-tree-pruner-skill](https://github.com/Alpha-Park/genpark-html-dom-semantic-tree-pruner-skill) (alphaparkinc にも同名のリポジトリがある)
- Windows の UI Automation ツリーを使う MCP サーバー: [Zichen-6688/Windows-MCP-Highspeed-Rust](https://github.com/Zichen-6688/Windows-MCP-Highspeed-Rust)
- Android の画面を読み取りに使う: [Nisaka520/JevGuide](https://github.com/Nisaka520/JevGuide)
- AI 向けに WCAG に沿ったルールを渡す: [fecarrico/A11Y.md](https://github.com/fecarrico/A11Y.md) (★415、既存リポジトリ)

## 最近の動き

- 2026-12-06〜12-13 新規リポジトリ: Accessibility tree を持つ Android 用 Remote MCP サーバー [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod) (★156、[[repos/HyunSeob__droidpod]])、iOS Simulator と実機を VoiceOver / TalkBack 込みで AI agent に操作させる [ailtonvivaz/trail](https://github.com/ailtonvivaz/trail) (★23)、Mac の notch に常駐し AX tree で任意のアプリを操作する [DefensiveSniper/Waisland](https://github.com/DefensiveSniper/Waisland) (★6)、Android の accessibility companion app と暗号化 relay の [rootremon/RekanBridge](https://github.com/rootremon/RekanBridge) (★6)、画面上で point / box / drag を行う小型 VLM の [EschatiaLabs/Deixis](https://github.com/EschatiaLabs/Deixis) (★3)。[[repos/pierridotite__mobile-agent-testers]] の作者による web 版 [pierridotite/web-agent-testers](https://github.com/pierridotite/web-agent-testers) (★36) も登場。ACT Rules 側では「AI ベースのツールへの ACT 実装の適応」の Issue ([act-rules/act-rules.github.io#2473](https://github.com/act-rules/act-rules.github.io/issues/2473)) と AI contribution policy の PR ([#2474](https://github.com/act-rules/act-rules.github.io/pull/2474)) が更新された。

- 2026-11-30〜12-06 新規リポジトリ: Accessibility API で macOS のアプリを agent に使わせる MCP サーバー [aha-duoduoduo/UCU](https://github.com/aha-duoduoduo/UCU) (★20)、Windows / Linux の window を text として読み label でクリックさせる [Shpik-code/ai-screen](https://github.com/Shpik-code/ai-screen) (★7)、STALE_REF の hard-stop などを持つ agent 用 kit [wasabihu/zero-focus-kit](https://github.com/wasabihu/zero-focus-kit) (★4)。既存の活発なリポジトリでは [amontlabs/lcu](https://github.com/amontlabs/lcu) (★2615)、[lycorp-jp/sim-use](https://github.com/lycorp-jp/sim-use) (★1571)。逆方向 (agent 向けの a11y 品質ガイド) では、ACT 実装を AI ツール向けに適応する議論 ([act-rules#2473](https://github.com/act-rules/act-rules.github.io/issues/2473)) と AI contribution policy の PR ([#2474](https://github.com/act-rules/act-rules.github.io/pull/2474))、WCAG を確認する色 archetype と MCP サーバーを持つ agent 向け web design engine の [[repos/mocasus__unprompted]] がある。

- 2026-11-23〜11-29: ACT-Rules で ACT 実装を AI ベースのツールに適応させる議論が継続 ([act-rules#2473](https://github.com/act-rules/act-rules.github.io/issues/2473)、3 コメント)。APA は TPAC の議事録の下書きに AI を使い、members がレビューして投稿していると記録した ([APA 議事録](https://www.w3.org/2026/11/25-apa-minutes.html))。新規リポジトリでは macOS の Accessibility API を使う agent 向けツールが複数 ([[repos/discovered]])。

- 2026-11-18 APA WG ([議事録](https://www.w3.org/2026/11/18-apa-minutes.html)): WebMCP グループは safeguards について良好に連携しており、Agentic AI も順調とのこと。提案中の Agentic Web Group Charter (WebMCP を agent identity と delegation に拡張) を APA が review した。RESOLUTION 行なし。
- 2026-11-17 (w3c/adapt): agentic AI の explainer と Note の整理 PR が merge ([#338](https://github.com/w3c/adapt/pull/338))、agent に必要になりうる Discoverable Destinations として account-settings / accessibility-preferences の Issue が起票 ([#340](https://github.com/w3c/adapt/issues/340)、[#341](https://github.com/w3c/adapt/issues/341))。WAI-Adapt TF の議事録 11-17 は未確認。
- 新規リポジトリ: AT-SPI 経由の Linux 用 computer-use MCP の既存リポジトリ [agent-sh/computer-use-linux](https://github.com/agent-sh/computer-use-linux) (★920) が期間内に push、[layer8labs8/EYRA](https://github.com/layer8labs8/EYRA) (★3、UI Automation + OCR の Windows 用 MCP サーバー) が登場。

- 2026-11-11 APA WG ([議事録](https://www.w3.org/2026/11/11-apa-minutes.html)): RESOLUTION なし。TPAC 後の報告で、APA が WebMCP グループと調整し、Matthew が立場を書いて call for consensus にかける。PaulG は、agent を起こす MCP の「events」に追加の保護が要るが未対応だと指摘した。
- 2026-11 act-rules: WilcoFiers が ACT の実装を AI ベースのツールに適応させる議題 ([act-rules/act-rules.github.io#2473](https://github.com/act-rules/act-rules.github.io/issues/2473)。AI 生成を WilcoFiers が確認と Issue 本文にある)、AI の貢献ポリシー ([#2474](https://github.com/act-rules/act-rules.github.io/pull/2474))、WG 承認プロセスの文書化 ([#2476](https://github.com/act-rules/act-rules.github.io/pull/2476)) を提案。w3c/adapt では agentic AI の explainer と統合パターンの Note 案の更新 PR ([w3c/adapt#338](https://github.com/w3c/adapt/pull/338))。いずれも提案段階。
- 2026-10-29 COGA TF の TPAC セッション「Integrating AI into W3C Work」: レビュー・文書作成・アクセシビリティ支援での AI 利用と、出力の誤り・入力の一部欠落・依存のリスクが共有された。RESOLUTION なし ([議事録](https://www.w3.org/2026/10/29-coga-minutes.html))。ARIA WG も 10-27 に貢献者向けの AI ツールを扱った ([[specs/wai-aria]])。
- 2026-11 新規リポジトリ: 端末内で動く Android 用 AI agent の [[repos/wangzan101__Mika]] (★3803)、GPUI アプリを CLI / MCP から操作する [wsp-labs/gpui-agent](https://github.com/wsp-labs/gpui-agent)、Android を AI agent に操作させる [Rudrasamadhiya/android-agent-bridge](https://github.com/Rudrasamadhiya/android-agent-bridge)。既存では [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) (★6789、OS の accessibility tree で操作) が期間内に push。
- 2026-10-25 の収集: [luckeyfaraday/phone-use](https://github.com/luckeyfaraday/phone-use) (★6、Android / iPhone の画面を読み操作する MCP サーバー + CLI)、[lahfir/agent-desktop](https://github.com/lahfir/agent-desktop) (★1821、OS のアクセシビリティツリーで操作。既存・期間内に push)、[AgentiLoop/Agent](https://github.com/AgentiLoop/Agent) (★649、macOS の Accessibility でアプリを操作)、[niki914/zafiro](https://github.com/niki914/zafiro) (★299、Android の BYOK エージェント) が目立つ。標準側では、cookiecrook が WPT のラベル付けに Claude を使った経緯から AI の skill / tool の置き場を問う Issue を起票 ([web-platform-tests/interop-accessibility#256](https://github.com/web-platform-tests/interop-accessibility/issues/256))。
- 2026-10-18 の収集: accessibility API を使うエージェント向けの新規リポジトリが続いた。[Ar5en1c/youxpc](https://github.com/Ar5en1c/youxpc) (★3、Mac のウィンドウを番号付きテキストとして読む MCP サーバー)、[yales66/wispstage](https://github.com/yales66/wispstage) (★3、SwiftUI Mac アプリの E2E テスト)、[alphaparkinc/genpark-accessibility-tree-and-dom-action-selector-synthesizer-skill](https://github.com/alphaparkinc/genpark-accessibility-tree-and-dom-action-selector-synthesizer-skill) (★7、ARIA ノードから CSS/ARIA セレクタを生成。Alpha-Park 側にも同名あり)。既存では [openclaw/AXorcist](https://github.com/openclaw/AXorcist) (★327)、[iFurySt/open-computer-use](https://github.com/iFurySt/open-computer-use) (★2499) が期間内に push。詳細は [[repos/discovered]]。
- 2026-10 ACT-Rules CG が AI の利用方針の策定を始めた ([act-rules/act-rules.github.io#2463](https://github.com/act-rules/act-rules.github.io/issues/2463))。W3C の標準化作業での AI 利用としては、COGA TF が TPAC で「W3C の作業で AI を使った教訓」を発表する予定 ([COGA 2026-10-12](https://www.w3.org/2026/10/12-coga-minutes.html))。
- 2026-10-11 の収集でも、accessibility API / ツリーを使って coding agent に端末を操作させる新規リポジトリが続いた: [TheRogue76/macos-harness](https://github.com/TheRogue76/macos-harness) (★4、macOS)、[ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android) (★10、Android)、SwiftUI を accessibility tree として描画する [abacusai/simless](https://github.com/abacusai/simless) (★15)、a11y tree の snapshot を取る [alphaparkinc/genpark-agentic-browser-dom-snapshot-and-console-monitor-skill](https://github.com/alphaparkinc/genpark-agentic-browser-dom-snapshot-and-console-monitor-skill) (★7、Alpha-Park 側にも同名あり)。詳細は [[repos/discovered]]。
- 2026-10-01 WebMCP (Web Machine Learning CG) が APA に水平レビューを依頼。自己レビューは [webmachinelearning/webmcp#272](https://github.com/webmachinelearning/webmcp/issues/272)。TPAC (2026-10-27) の F2F への参加も呼びかけている ([w3c/a11y-request#189](https://github.com/w3c/a11y-request/issues/189))。
- 2026-10-04 Android / デスクトップの accessibility API でエージェントに端末を操作させるリポジトリが新規・既存とも目立つ: [oroplex/pony](https://github.com/oroplex/pony) (★8、MCP)、[boxshell-org/BoxAgent](https://github.com/boxshell-org/BoxAgent) (★3)、既存の [lahfir/agent-desktop](https://github.com/lahfir/agent-desktop) (★1761、OS のアクセシビリティツリー)、[Core-Mate/OpenGUI](https://github.com/Core-Mate/OpenGUI) (★1813)。
- 2026-09-30 上記の新規リポジトリを発見 ([[repos/discovered]])。

## 関連

- [[repos/discovered]]
