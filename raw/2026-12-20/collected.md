# Collected: 2026-12-13 〜 2026-12-20

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#5362](https://github.com/w3c/wcag/pull/5362) Update 1.4.11 Non-text Contrast with additional boundary examples  
  merged · PR · @Blackbaud-MattGregg · 💬14 · Understanding, 1.4.11 Non-text contrast, Substantive
  > This PR contains a couple of additional image examples of boundary cases that aren't clear from the new explanation text alone. It's intended to help clarify for testers the current understanding guidance is similar for controls (buttons, text inputs) that have text or icons within boundary. Those are currently described as sufficient for identifying the presense of a control. It's meant to be a c…
- [w3c/wcag#5464](https://github.com/w3c/wcag/pull/5464) Expand dragging movement intent bit about on-screen keyboard/entry  
  merged · PR · @patrickhlauke · 💬2 · Understanding, 2.5.7 Dragging Movements
  > Closes https://github.com/w3c/wcag/issues/3999 Preview; https://deploy-preview-5464--wcag2.netlify.app/understanding/dragging-movements Diff: https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FWAI%2FWCAG22%2FUnderstanding%2Fdragging-movements.html&doc2=https%3A%2F%2Fdeploy-preview-5464--wcag2.netlify.app%2Funderstanding%2Fdragging-movements
- [w3c/wcag#5426](https://github.com/w3c/wcag/pull/5426) Fix i18n issues in relative-luminance.html  
  merged · PR · @remibetin · 💬2 · Bug Fixes
  > This backports https://github.com/w3c/wcag/pull/3467 to the `WCAG-2.1` branch. The current lines are flagged by the [Internationalization Checker](https://validator.w3.org/i18n-checker/): See [report](https://validator.w3.org/i18n-checker/check?uri=https%3A%2F%2Fwww.w3.org%2FTR%2FWCAG21%2Frelative-luminance.html#validate-by-uri+). This recently created confusion with a lead translation organizatio…
- [w3c/wcag#5488](https://github.com/w3c/wcag/pull/5488) Fix broken grammar in labels or instructions intro paragraph  
  merged · PR · @patrickhlauke · 💬1 · Understanding, 3.3.2 Labels or instructions, Bug Fixes
- [w3c/wcag#5501](https://github.com/w3c/wcag/pull/5501) Clean up terms formatting/indentation in markup  
  merged · PR · @patrickhlauke · 💬1 · Bug Fixes
  > split out from https://github.com/w3c/wcag/pull/5465 should not affect anything visual/visible ... just an "under the hood" change to the markup/spacing/indentation
- [w3c/wcag#5506](https://github.com/w3c/wcag/pull/5506) Fully replace glob with tinyglobby  
  merged · PR · @kfranqueiro · 💬1 · Tooling
  > This completes a train of thought I started in #5082. My interest in replacing `glob` has increased now that I have seen that its latest 2 major versions seem to have dubiously long-winded changelogs for what otherwise seemed like finished software. Testing performed: - Verified that build and dev output is identical after vs. before - Verified with extra logging that the files matched by the `glo…
- [w3c/wcag#5491](https://github.com/w3c/wcag/pull/5491) Bump ws from 8.21.0 to 8.23.1  
  merged · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [ws](https://github.com/websockets/ws) from 8.21.0 to 8.23.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/websockets/ws/releases">ws's releases</a>.</em></p> <blockquote> <h2>8.23.1</h2> <h1>Bug fixes</h1> <ul> <li>Window bits values that do not conform to the RFC 7692 <code>1*DIGIT</code> ABNF rule are no longer accepted (<a href="https://redir…
- [w3c/wcag#5502](https://github.com/w3c/wcag/pull/5502) Prevent false alarm "term not found" within removed content  
  merged · PR · @kfranqueiro · 💬1 · Tooling, Bug Fixes
  > This prevents false-alarm "Term not found" warnings when building the informative docs for WCAG 2.1, where the "not found" terms are within a `class="wcag22"` element which will end up removed. Terms are processed prior to class="wcagXY" elements, but the latter needs to be done after notes and examples are processed in order to annotate note markers correctly when the class is used on a note. I d…
- [w3c/wcag#5487](https://github.com/w3c/wcag/pull/5487) Update base stylesheet used in relative-luminance.html for 2.1  
  merged · PR · @kfranqueiro · 💬1 · Bug Fixes
  > This backports #5450 to the WCAG-2.1 branch. Refs #5424 @netlify /guidelines/relative-luminance.html
- [w3c/wcag#5505](https://github.com/w3c/wcag/pull/5505) Remove "clearly labeled" from AV criteria, as it's undefined  
  opened · PR · @patrickhlauke · 💬5 · Techniques, Normative, 1.2: Time-based Media, WCAG 2.3, 1.2.3 Audio Description or Media Alternative
  > This is a proposed WCAG 2.3 change: * change normative wording of SCs to remove the "clearly labeled" phrasing - can't have this normative requirement if it's undefined/not explained/subjective * change the normative definition for synchronised media * remove tautological F74 failure that lacks any actual substance/explanation Closes https://github.com/w3c/wcag/issues/3661 Supersedes https://githu…
- [w3c/wcag#5507](https://github.com/w3c/wcag/issues/5507) 2.5.7 and whitespace differences  
  opened · Issue · @patrickhlauke · 💬1 · Understanding, 2.5.7 Dragging Movements
  > https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html currently excuses differences in capitalisation, punctuation, parenthetical text. I'd posit that it should also say something about whitespace differences. i.e. does ``` <button aria-label="Whitespace differences">Whitespace differences</button> ``` fail? I'd argue it doesn't.
- [w3c/wcag#5514](https://github.com/w3c/wcag/pull/5514) disable whitespace normalization for G224  
  opened · PR · @fstrr · 💬0 · Techniques
  > If #5513 is approved and merged, this will need to be merged at the same time as it contains two examples where whitespace formatting is essential.
- [w3c/wcag#5513](https://github.com/w3c/wcag/pull/5513) Normalize whitespace in code blocks before highlighting  
  opened · PR · @fstrr · 💬0
  > Adds a port of [Prism’s Normalize Whitespace plugin](https://github.com/PrismJS/prism/blob/v2/src/plugins/normalize-whitespace/README.md) to normalize whitespace in `<pre><code>` blocks before they’re highlighted. We have many code blocks in Techniques documents and sometimes they slip through the QC process. They're also annoying to code. This will help with that. By default, it: - removes leadin…
- [w3c/wcag#5512](https://github.com/w3c/wcag/pull/5512) update empty h3 elements in techniques  
  opened · PR · @fstrr · 💬0 · Techniques
  > - Failure techniques: none had `h3` elements at the top of an example, so I removed the empty ones. - General and HTML techniques: these have descriptive `h3` elements so I added text into the empty elements
- [w3c/wcag#5508](https://github.com/w3c/wcag/pull/5508) Bump semver from 7.8.5 to 7.8.6  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [semver](https://github.com/npm/node-semver) from 7.8.5 to 7.8.6. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/npm/node-semver/releases">semver's releases</a>.</em></p> <blockquote> <h2>v7.8.6</h2> <h2><a href="https://github.com/npm/node-semver/compare/v7.8.5...v7.8.6">7.8.6</a> (2026-11-02)</h2> <h3>Bug Fixes</h3> <ul> <li><a href="https://gith…
- [w3c/wcag#5511](https://github.com/w3c/wcag/pull/5511) Terms start with lowercase and don't end in punctuation - fix "text alternative" term  
  opened · PR · @patrickhlauke · 💬0 · Editorial, ErratumRaised, Glossary
  > Normalises the "text alternative" definition to follow the same pattern as other terms
- [w3c/wcag#4730](https://github.com/w3c/wcag/issues/4730) Issue with point 1.4.4 - text resizing up to 200%  
  closed · Issue · @makschernetskyi · 💬23 · 1.4.4 Resize text
- [w3c/wcag#1091](https://github.com/w3c/wcag/issues/1091) Clarifying 1.4.11 Understanding: border contrast when labels within input fields  
  closed · Issue · @Blackbaud-MattGregg · 💬11 · WCAG 2.1, Understanding, 1.4.11 Non-text contrast
- [w3c/wcag#3598](https://github.com/w3c/wcag/issues/3598) SC 2.5.8 Target Size (Minimum) measurement applicability to targets not accessed through touch, mouse, pen  
  closed · Issue · @maryjom · 💬8 · WCAG 2.1, wcag2ict, 2.5.8 Target Size (Minimum)
- [w3c/wcag#921](https://github.com/w3c/wcag/issues/921) WCAG 2.1 translations missing WCAG 2.0 errata  
  closed · Issue · @WilcoFiers · 💬3 · WCAG 2.0
- [w3c/wcag#5496](https://github.com/w3c/wcag/pull/5496) Bump minimatch, @11ty/recursive-copy and glob  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/wcag#5510](https://github.com/w3c/wcag/issues/5510) [spam]  
  closed · Issue · @ajmalkhan23769-prog · 💬1
- [w3c/wcag#3999](https://github.com/w3c/wcag/issues/3999) alternative for dragging - on-screen keyboard  
  closed · Issue · @gundulaniemann · 💬0
- [w3c/wcag#5304](https://github.com/w3c/wcag/issues/5304) Clarification on WCAG 1.4.11 Non-Text Contrast – Updated Understanding Document Statement on Boundaries  
  closed · Issue · @Ashritha-98 · 💬0
- [w3c/wcag#5509](https://github.com/w3c/wcag/issues/5509) [spam]  
  closed · Issue · @waqasch2250-ctrl · 💬0
- [w3c/wcag#623](https://github.com/w3c/wcag/issues/623) Do issues with Windows high contrast mode fall under WCAG 2.1?  
  updated · Issue · @mraccess77 · 💬69 · Surveyed - Left Open, WCAG 2.1
- [w3c/wcag#1077](https://github.com/w3c/wcag/issues/1077) Understanding doc contradicts SC2.4.5 Multiple ways  
  updated · Issue · @guyhickling · 💬54 · Understanding, WCAG 2.0
- [w3c/wcag#730](https://github.com/w3c/wcag/issues/730) 1.4.4 - Clarification needed for Success Criterion for mobile browsers  
  updated · Issue · @clshortfuse · 💬44 · Public Comment, Understanding, 1.4.4 Resize text
- [w3c/wcag#2139](https://github.com/w3c/wcag/issues/2139) Can we consider a technique to meet Focus appearance that exposes tooltips?  
  updated · Issue · @mbgower · 💬22 · Techniques, 2.4.11 Focus appearance, WCAG 2.3
- [w3c/wcag#1164](https://github.com/w3c/wcag/pull/1164) Update Link Purpose (in Context) understanding benefits to focus on AT  
  updated · PR · @detlevhfischer · 💬21 · Understanding, 2.4.4 Link Purpose (In Context), Substantive
- [w3c/wcag#915](https://github.com/w3c/wcag/issues/915) SCR39 example (SC 1.4.13 content/hover) needs improving  
  updated · Issue · @JAWS-test · 💬20 · WCAG 2.1, Techniques, 1.4.13 Content on Hover or Focus
- [w3c/wcag#1570](https://github.com/w3c/wcag/pull/1570) Add clarification in 2.4.4 and 2.4.9 understanding that link text is/includes accessible name  
  updated · PR · @patrickhlauke · 💬14 · Discussion, Survey - Ready for, WCAG 2.1, Understanding, WCAG 2.0
- [w3c/wcag#5474](https://github.com/w3c/wcag/issues/5474) 2.2.2 Pause, Stop, Hide - applicability to real-time indicators  
  updated · Issue · @detlevhfischer · 💬14
- [w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432) Normatively address audio description/no sufficient gaps problem  
  updated · PR · @patrickhlauke · 💬13 · Normative, WCAG 2.3, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description, Substantive
- [w3c/wcag#3376](https://github.com/w3c/wcag/issues/3376) Minimum bounding box and line wrapping - unclear definition  
  updated · Issue · @dd8 · 💬12 · Understanding, WCAG 2.2, 2.5.8 Target Size (Minimum), Response-Only
- [w3c/wcag#5465](https://github.com/w3c/wcag/pull/5465) Fix definitions that should have notes  
  updated · PR · @patrickhlauke · 💬11 · Normative, WCAG 2.3
- [w3c/wcag#1586](https://github.com/w3c/wcag/issues/1586) G195 - Test procedure #6 conflicts with test results  
  updated · Issue · @chlane · 💬10 · Techniques, 1.4.11 Non-text contrast
- [w3c/wcag#3100](https://github.com/w3c/wcag/issues/3100) Success Criteria have CSS Class for Guidelines in the 25 January 2023 Candidate Recommendation Draft  
  updated · Issue · @Grunet · 💬8 · Technical (bug)
- [w3c/wcag#3656](https://github.com/w3c/wcag/pull/3656) Update H69 for accurate 'accessibility supported'  
  updated · PR · @mitchellevan · 💬7
- [w3c/wcag#894](https://github.com/w3c/wcag/issues/894) Supplement Understanding 4.1.3  
  updated · Issue · @JAWS-test · 💬7 · WCAG 2.1, Understanding
- [w3c/wcag#984](https://github.com/w3c/wcag/issues/984) Extend "programmatically determined" for markup language via A11Y API  
  updated · Issue · @jake-abma · 💬7 · Understanding, WCAG 2.0
- [w3c/wcag#5384](https://github.com/w3c/wcag/issues/5384) Target Size: Inline link adjacent to control  
  updated · Issue · @aardrian · 💬7 · 2.5.8 Target Size (Minimum)
- [w3c/wcag#1193](https://github.com/w3c/wcag/issues/1193) Tooltip does not close when exiting the triggering item - violation of 1.4.13?  
  updated · Issue · @JAWS-test · 💬6 · WCAG 2.1, 1.4.13 Content on Hover or Focus
- [w3c/wcag#3001](https://github.com/w3c/wcag/issues/3001) Programmatically Determined example describes outdated direct parsing of markup  
  updated · Issue · @mitchellevan · 💬6 · Understanding, WCAG 2.0
- [w3c/wcag#5445](https://github.com/w3c/wcag/pull/5445) Rename 1.4.9 Images of Text (No Exception) to (Enhanced)  
  updated · PR · @patrickhlauke · 💬5 · Normative, WCAG 2.3
- [w3c/wcag#2532](https://github.com/w3c/wcag/pull/2532) Update 3.3.2 Labels or Instructions understanding - add requirement for permanently available labels  
  updated · PR · @detlevhfischer · 💬5 · Understanding, 3.3.2 Labels or instructions, Substantive
- [w3c/wcag#323](https://github.com/w3c/wcag/issues/323) Glossary: definition of "prerecorded"  
  updated · Issue · @jkshapiro · 💬5 · WCAG 2.0, Normative, 1.2: Time-based Media
- [w3c/wcag#2693](https://github.com/w3c/wcag/issues/2693) Images of text definition on "significant content" is vague; also link to text definition should not exist!  
  updated · Issue · @mbgower · 💬5 · ACT-TF, 1.4.5 Images of text, WCAG 2.3
- [w3c/wcag#5489](https://github.com/w3c/wcag/pull/5489) Tweak the definition of "image of text"  
  updated · PR · @patrickhlauke · 💬4 · Normative, 1.4.5 Images of text, WCAG 2.3, Glossary
- [w3c/wcag#3357](https://github.com/w3c/wcag/pull/3357) Update Contrast Minimum understanding for CVD  
  updated · PR · @Myndex · 💬4 · Understanding, 1.4.3 Contrast (Minimum), Substantive
- [w3c/wcag#2875](https://github.com/w3c/wcag/issues/2875) trim page titles  
  updated · Issue · @shawna-slh · 💬3 · Design & Layout, docs redesign
- [w3c/wcag#2217](https://github.com/w3c/wcag/issues/2217) 6. Glossary: EDIT Image of Text Definition  
  updated · Issue · @BridgesHelpdesk · 💬3 · WCAG 2.0, 1.2: Time-based Media, 1.4.5 Images of text
- [w3c/wcag#932](https://github.com/w3c/wcag/issues/932) 1.4.10 Reflow: Is scrolling to reach the content allowed?  
  updated · Issue · @gundulaniemann · 💬3 · WCAG 2.1, Techniques, 1.4.10 Reflow
- [w3c/wcag#1678](https://github.com/w3c/wcag/issues/1678) Benefit 'lists' not applicable 2.4.1: Bypass Blocks  
  updated · Issue · @jake-abma · 💬3 · Understanding, WCAG 2.0, 2.4.1 Bypass blocks
- [w3c/wcag#1480](https://github.com/w3c/wcag/issues/1480) Clarification on the meaning of "disabled" and "turn off"  
  updated · Issue · @carlosapaduarte · 💬2 · WCAG 2.1, Understanding
- [w3c/wcag#2904](https://github.com/w3c/wcag/issues/2904) to the Understanding docs, add the persona quotes  
  updated · Issue · @shawna-slh · 💬2 · Understanding, docs redesign
- [w3c/wcag#3429](https://github.com/w3c/wcag/issues/3429) Understanding docs to be revisisted for more complete Benefits sections  
  updated · Issue · @mbgower · 💬2 · WCAG 2.1, Understanding, WCAG 2.0
- [w3c/wcag#5471](https://github.com/w3c/wcag/pull/5471) update label in name to address issue 855  
  updated · PR · @fstrr · 💬1 · Understanding, 2.5.3 Label in Name, Substantive
- [w3c/wcag#4804](https://github.com/w3c/wcag/pull/4804) clarify text alternatives vs. media alternatives for video-only content  
  updated · PR · @venkatvemuri28 · 💬1 · Understanding, 1.2.1 Audio-only and Video-only
- [w3c/wcag#5504](https://github.com/w3c/wcag/pull/5504) Audio Description / Media Alternative understanding notes  
  updated · PR · @patrickhlauke · 💬1 · Understanding, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description, Substantive, 1.2.8 Media Alternative
- [w3c/wcag#5261](https://github.com/w3c/wcag/issues/5261) The procedure in F24 does not clearly identify the target element  
  updated · Issue · @giacomo-petri · 💬1 · Editorial, Techniques
- [w3c/wcag#5447](https://github.com/w3c/wcag/issues/5447) Need a clarification of color requirements for images *with* text  
  updated · Issue · @patrickhlauke · 💬1
- [w3c/wcag#2215](https://github.com/w3c/wcag/issues/2215) 6. Glossary: ADD Definition for “Intentional Text”  
  updated · Issue · @BridgesHelpdesk · 💬1 · WCAG 2.0, 1.2: Time-based Media
- [w3c/wcag#1566](https://github.com/w3c/wcag/issues/1566) Wording of SC 2.4.4 seems to imply link text must be relied upon rather than alt text or other accessible name calculations even for image only linksDDD  
  updated · Issue · @mraccess77 · 💬1 · Understanding, WCAG 2.0, 2.4.4 Link Purpose (In Context)
- [w3c/wcag#4722](https://github.com/w3c/wcag/issues/4722) reflow and components not modified by the author  
  updated · Issue · @bruce-usab · 💬1 · Normative, 1.4.10 Reflow, WCAG 2.3
- [w3c/wcag#1172](https://github.com/w3c/wcag/issues/1172) Challenges: Triaging Issues  
  updated · Issue · @mgifford · 💬1 · Challenges with Conformance, Conformance Solutions
- [w3c/wcag#3661](https://github.com/w3c/wcag/issues/3661) "Clearly labeled" in 1.2.1 / 1.2.2 / 1.2.3 is not ... clear  
  updated · Issue · @patrickhlauke · 💬0 · 1.2: Time-based Media
- [w3c/wcag#2789](https://github.com/w3c/wcag/issues/2789) Intent in the Understanding for Guideline 2.3 Seizures and Physical Reactions doesn't include physical reactions  
  updated · Issue · @maryjom · 💬0 · Understanding
- [w3c/wcag3#1011](https://github.com/w3c/wcag3/issues/1011) Aim of Orientation requirements  
  opened · Issue · @alastc · 💬8 · Path: User control and prevent harm, P - Orientation supported (minimum)
  > There are a few comments on the [survey for the orientation requirements](https://www.w3.org/wbs/35422/wcag3-provision-survey-06/results/#xq4) which we can draw together into this issue. This is to pull together comments from @jtoles, @GreggVan, @shoobe01, and @andrewhick. Note that @filippo-zorzi is shepherding these requirements, but I thought this issue would help. ### Adjustment from WCAG 2.2 …
- [w3c/wcag3#1012](https://github.com/w3c/wcag3/pull/1012) Suggest another approach for describing the scope of core  
  opened · PR · @mcking65 · 💬2
  > I am glad the lists of characteristics for core and supplemental requirements in section "3.1.1 Types of provisions" are getting some attention. I don't think they do a very good job of helping people understand the boundaries between core and supplemental. The list for core both omits necessary concepts and includes substantial redundancies. Here are problems I see with some of the individual ite…
- [w3c/wcag3#1014](https://github.com/w3c/wcag3/issues/1014) Summaries available - word counts in mixed languages  
  opened · Issue · @alastc · 💬0 · P - Summaries available
  > From the [public comments list:](https://lists.w3.org/Archives/Public/public-agwg-comments/2026Dec/0000.html) <hr> > Dear Accessibility Guidelines Working Group, > > For the draft provision on when summaries should be available, could > you add an example of a page that mixes Chinese and English? A > whitespace-based checker may count a long Chinese passage as a single > token, so a page with subs…
- [w3c/wcag3#1013](https://github.com/w3c/wcag3/pull/1013) Initial commit of Keyboard Focus Visible  
  opened · PR · @fstrr · 💬0 · P - Keyboard focus visible
  > This is WCAG 2's Focus Not Obscured. [Deploy Preview](https://deploy-preview-1013--wcag3.netlify.app/guidelines/#keyboard-focus-visible)
- [w3c/wcag3#1010](https://github.com/w3c/wcag3/issues/1010) Heading structure available and Relationships detectable are Supplemental  
  opened · Issue · @Rajkumarnunna · 💬0
  > In the September 2026 draft, "Heading structure available" and "Relationships detectable" are Supplemental requirements, so they are not required for conformance. The Explainer says core requirements cover a similar, but not identical, set of needs to WCAG 2.2 Level AA. In WCAG 2.2, 1.3.1 Info and Relationships is Level A. So under this draft, a page with no real headings, or with lists and tables…
- [w3c/wcag3#801](https://github.com/w3c/wcag3/pull/801) Provision restyle experiment: Separate informative link  
  closed · PR · @adampage · 💬2
- [w3c/wcag3#449](https://github.com/w3c/wcag3/issues/449) Location within product - Clarify what appropriate means  
  closed · Issue · @giacomo-petri · 💬2 · Path: User orientation⹁ layout and structure, Other: Definitions & Terminology, P - Location within product review
- [w3c/wcag3#939](https://github.com/w3c/wcag3/pull/939) Update reporting tier definitions and structure  
  closed · PR · @alastc · 💬2
- [w3c/wcag3#1009](https://github.com/w3c/wcag3/issues/1009) Should sharing one id value between two form controls be a critical error in WCAG 3?  
  updated · Issue · @kinti · 💬17
- [w3c/wcag3#987](https://github.com/w3c/wcag3/issues/987) default readable text style characteristics  
  updated · Issue · @lbeaze · 💬14 · i18n, Path: Text and wording
- [w3c/wcag3#923](https://github.com/w3c/wcag3/pull/923) Refactors glossary to use headings instead of definition list  
  updated · PR · @adampage · 💬10
- [w3c/wcag3#1003](https://github.com/w3c/wcag3/issues/1003) SOON - need global search to make all provisions "Product" focused rather than some being "Web" focused  
  updated · Issue · @GreggVan · 💬9
- [w3c/wcag3#430](https://github.com/w3c/wcag3/issues/430) Gap in WCAG: Toast Notifications That Dismiss on Scroll or Focus Change  
  updated · Issue · @goodwitch · 💬7 · Path: User control and prevent harm, P - Change of content notified
- [w3c/wcag3#1005](https://github.com/w3c/wcag3/issues/1005) What is the difference between CAPTIONS, TRANSCRIPT and FULL SCRIPT  
  updated · Issue · @GreggVan · 💬4
- [w3c/wcag3#938](https://github.com/w3c/wcag3/pull/938) Place permalinks after headings (fixes #868)  
  updated · PR · @philorien · 💬3
- [w3c/wcag3#967](https://github.com/w3c/wcag3/pull/967) authoring tool badge  
  updated · PR · @rachaelbradley · 💬2
- [w3c/wcag3#876](https://github.com/w3c/wcag3/issues/876) Sign language: make it count in tiers and usable by policy tags  
  updated · Issue · @alastc · 💬1 · Path: Sign language
- [w3c/wcag3#980](https://github.com/w3c/wcag3/pull/980) Adding the criteria for requirements  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#926](https://github.com/w3c/wcag3/pull/926) Update biometrics provisions  
  updated · PR · @fstrr · 💬1
- [w3c/wcag3#925](https://github.com/w3c/wcag3/issues/925) "Media alternatives controllable" is redundant  
  updated · Issue · @mitchellevan · 💬1 · P - Captions controllable, P - Media alternatives controllable, P - Audio descriptions controllable
- [w3c/wcag2ict#1024](https://github.com/w3c/wcag2ict/pull/1024) [Editorial] Small editorials and removal of unwanted AA wording in AAA  
  merged · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#1023](https://github.com/w3c/wcag2ict/pull/1023) [Editorial] Editorial and Chore updates  
  merged · PR · @daniel-montalvo · 💬1
  > See commit messages below for more details on what's changed.
- [w3c/wcag2ict#581](https://github.com/w3c/wcag2ict/issues/581) Project task: Set up and track horizontal review of the draft  
  closed · Issue · @maryjom · 💬1 · Project task, AAA
- [act-rules/act-rules.github.io#2341](https://github.com/act-rules/act-rules.github.io/pull/2341) Update programmatically-determined-link-context.md  
  merged · PR · @sujisreerama · 💬4
  > Updated the glossary section to remove 'aria-decribedby' and changed the description from 'set of all elements' to 'link's accessible description, combined with the set of all elements' << Describe the changes >> Closes issue(s): - closes #1766 Need for Call for Review: This will not require a Call for Review << choose reason(s): editorial changes (including to the applicability, expectation or ex…
- [act-rules/act-rules.github.io#2485](https://github.com/act-rules/act-rules.github.io/pull/2485) Chore: make checkout branch explicit in prettier workflow  
  merged · PR · @daniel-montalvo · 💬3
  > Developed with assistance of an AI tool Tested in https://github.com/daniel-montalvo/act-rules.github.io/pull/4, where the workflow does commit back the prettier format changes. In https://github.com/daniel-montalvo/act-rules.github.io/pull/3 (original workflow) the workflow never commits the changes.
- [act-rules/act-rules.github.io#2474](https://github.com/act-rules/act-rules.github.io/pull/2474) Add AI contribution policy  
  merged · PR · @WilcoFiers · 💬2 · Review call 2 weeks
  > Adds a "Use of AI" policy page for contributors, based on the notes from the October 15 CG call in #2463. - New page `pages/ai-policy.md`: disclose AI use, review what you post, keep it concise, and human verification for AI-written rules, definitions and test cases. - `pages/contribute.md`: links to the policy. - PR template: adds an "AI use" line and a checklist item. How AI-based tools are list…
- [act-rules/act-rules.github.io#2490](https://github.com/act-rules/act-rules.github.io/issues/2490) Role none prohibits global ARIA attributes  
  opened · Issue · @giacomo-petri · 💬0
  > This ARIA requirement is already in place. I just want to highlight that the specifications are now even more consistent and reflect the requirement that role="none" prohibits global ARIA attributes (https://github.com/w3c/aria/pull/2990). Note: this has sparked a broader discussion about where this requirement should always apply. However, I don't think the current PR affects our rules, as it doe…
- [act-rules/act-rules.github.io#2489](https://github.com/act-rules/act-rules.github.io/issues/2489) New ACT implementation: A11yGenius  
  opened · Issue · @efpacc · 💬0
  > Hello, we'd like to submit A11yGenius as an ACT rules implementation. - **Tool name:** A11yGenius - **Vendor:** Blue Beacon Creative, LLC - **Homepage:** https://a11ygenius.com - **Version:** 1.1.0 - **Type:** fully automated (Puppeteer-based engine, rules evaluated against the rendered DOM in a real Chromium session) - **Implementation report (EARL 1.0 / JSON-LD):** `https://raw.githubusercontent…
- [act-rules/act-rules.github.io#1766](https://github.com/act-rules/act-rules.github.io/issues/1766) Should rules about link's name (`b20e66`, `5effbb`, `aizyf1`, `fd3a94`) consider the `title` attribute?  
  closed · Issue · @Jym77 · 💬6 · Blocker
- [act-rules/act-rules.github.io#2463](https://github.com/act-rules/act-rules.github.io/issues/2463) Come up with an AI policy  
  closed · Issue · @WilcoFiers · 💬0
- [act-rules/act-rules.github.io#1919](https://github.com/act-rules/act-rules.github.io/pull/1919) Add target size enhanced rule  
  updated · PR · @WilcoFiers · 💬7 · Rule
- [act-rules/act-rules.github.io#2445](https://github.com/act-rules/act-rules.github.io/pull/2445) Create content-present-reflow-sc9kkf  
  updated · PR · @WilcoFiers · 💬6 · Rule
- [act-rules/act-rules.github.io#2455](https://github.com/act-rules/act-rules.github.io/pull/2455) Update rule ff89c9 (AKA the "context role rule" AKA the "parent role rule") to ARIA 1.3   
  updated · PR · @dan-tripp-siteimprove · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2475](https://github.com/act-rules/act-rules.github.io/pull/2475) Add failing example for aria-label on tooltip role  
  updated · PR · @giacomo-petri · 💬2 · Rule Update, reviewers wanted, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2483](https://github.com/act-rules/act-rules.github.io/issues/2483) [6a7281]Check and update the rule "ARIA state or property has valid value" for ARIA 1.3 compliance  
  updated · Issue · @shunguoy · 💬2
- [act-rules/act-rules.github.io#2476](https://github.com/act-rules/act-rules.github.io/pull/2476) Document the Working Group approval process (AGWG and ARIA WG)  
  updated · PR · @WilcoFiers · 💬1

### COGA TF

- [w3c/coga#395](https://github.com/w3c/coga/pull/395) Fix typo in Simple Tense and Voice guidance  
  opened · PR · @terry-shape · 💬0
  > Changes “passive voice ad does” to “passive voice and does” in the source for the Simple Tense and Voice guidance. This is a typo fix only. Reported in w3c/wai-wcag-supplemental#75. Verified the matching source sentence and the one-line diff; no site build was run. AI helped prepare and check this correction.# COGA- Pull Request Template ## Summary: - File(s) added/changed: ---- - Short descriptio…

### ARIA WG

- [w3c/aria#2990](https://github.com/w3c/aria/pull/2990) clarification: role none prohibits global ARIA attributes  
  merged · PR · @pkra · 💬9 · clarification, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2990--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2990--wai-aria.netlify.app%2Findex.html) - /index.html - clear list of prohibited ARIA attributes (cf. below) - add comment t…
- [w3c/aria#2818](https://github.com/w3c/aria/pull/2818) Add mappings for CSS display property.  
  merged · PR · @jcsteh · 💬4 · spec:css-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [css-aam preview](https://deploy-preview-2818--wai-aria.netlify.app/css-aam/index.html) &mdash; [css-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcss-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2818--wai-aria.netlify.app%2Fcss-aam%2Findex.html)
- [w3c/aria#3000](https://github.com/w3c/aria/pull/3000) editorial: align option parent role terminology  
  merged · PR · @NginxL · 💬2 · editorial, spec:aria
  > ## Summary Use the linked term **accessibility parent** in the `option` role's required parent roles row, matching the other role characteristic tables and the existing prose. Fixes #2997. This is an editorial terminology alignment, not a normative change to the role relationship. ## Checks - Confirmed the stale `with parent` wording was present at `index.html:7286` on the current default branch. …
- [w3c/aria#3007](https://github.com/w3c/aria/pull/3007) Core-AAM: Add AXExpandedChanged notification for aria-expanded changes  
  opened · PR · @cookiecrook · 💬4 · spec:core-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-3007--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-3007--wai-aria.netlify.app%2Fcore-aam%2Findex.html) Closes w3c/core-aam#276. `aria-expanded` maps to `AX…
- [w3c/aria#3002](https://github.com/w3c/aria/pull/3002) WIP: Add mappings for CSS display-visibility property  
  opened · PR · @ZoeBijl · 💬4 · spec:css-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [css-aam preview](https://deploy-preview-3002--wai-aria.netlify.app/css-aam/index.html) &mdash; [css-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcss-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-3002--wai-aria.netlify.app%2Fcss-aam%2Findex.html) --- Closes [#33](https://github.com/w3c/css-aam/issues/33…
- [w3c/aria#3005](https://github.com/w3c/aria/pull/3005) editorial: revise aria attribute applicability text  
  opened · PR · @pkra · 💬2 · editorial, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-3005--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-3005--wai-aria.netlify.app%2Findex.html) Follow up to #2990. Resolves #2992
- [w3c/aria#3003](https://github.com/w3c/aria/issues/3003) should role none allow aria-hidden (and maybe other ARIA attributes)?  
  opened · Issue · @pkra · 💬1
  > Via discussion in https://github.com/w3c/aria/pull/2990. Currently, role `none` prohibits all global ARIA attributes. It seems unproblematic/useful to allow `aria-hidden` (and possibly other attributes) on elements with role `none`. Conflict resolution may be tricky.
- [w3c/aria#3004](https://github.com/w3c/aria/issues/3004) Does the word "global" in "global states and properties" still make sense?  
  opened · Issue · @pkra · 💬1 · editorial, Agenda
  > [Section 6.5](file:///home/peter/code/w3c/aria/index.html#global_states) has been somewhat contradictory: they are allowed everywhere unless prohibited. The deprecation of "global" status for some attributes in ARIA 1.2 obviously hasn't helped either. Given how presentational conflict resolution has effectively prohibited all global attributes on `none` and `presentation`, the idea of "works on an…
- [w3c/aria#3013](https://github.com/w3c/aria/issues/3013) Additions to related concepts  
  opened · Issue · @HadleyLuker · 💬0 · editorial
  > # Describe the change Would it be possible to add "Related concepts" rows for any of the following states/properties? - `aria-checked` - [Checkedness - HTML](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#concept-fe-checked) - [Indeterminateness - HTML](https://html.spec.whatwg.org/multipage/input.html#concept-input-indeterminate) - `aria-disabled` - [`disabled` attribute …
- [w3c/aria#3012](https://github.com/w3c/aria/pull/3012) Editorial: Fix the references in the nested figures example  
  opened · PR · @JinDX · 💬0 · spec:graphics-aria
  > In the HTML example, the comma in each `aria-labelledby` value becomes part of the first ID, so the shared caption is not found. Separate the IDs with a space in the example and its code listing. Also point the links for Figure 1-b and the whole figure to `#fig1B` and `#fig1`, respectively. Both currently point to Figure 1-a.
- [w3c/aria#3011](https://github.com/w3c/aria/pull/3011) Editorial: Fix the SVG namespace in the circuit and house examples  
  opened · PR · @JinDX · 💬0 · spec:graphics-aria
  > The two code samples use `https://www.w3.org/2000/svg`. When parsed as XML, that puts the elements in a different namespace from the SVG files shown alongside them. Use `http://www.w3.org/2000/svg`, matching `circuit-diagram.svg` and `house-graphicsroles.svg`.
- [w3c/aria#3010](https://github.com/w3c/aria/pull/3010) Editorial: Link the Core-AAM popup example to the combobox role  
  opened · PR · @JinDX · 💬0 · spec:core-aam
  > The `aria-haspopup` example links the word `combobox` to the `aria-checked` state. Point the link to the `combobox` role, which defines the implicit `listbox` value used in the example.
- [w3c/aria#3009](https://github.com/w3c/aria/pull/3009) Editorial: Fix five role definition links in DPUB-AAM  
  opened · PR · @JinDX · 💬0 · spec:dpub-aam
  > The `doc-bibliography` and `doc-endnotes` mappings link to the definitions of individual entries. The `doc-credit`, `doc-errata`, and `doc-example` mappings all link to `doc-cover`. Point each link to the DPUB-ARIA definition named in its own table. The platform mappings are unchanged.
- [w3c/aria#3008](https://github.com/w3c/aria/pull/3008) Editorial: Fix four role and property links in SVG-AAM  
  opened · PR · @JinDX · 💬0 · spec:svg-aam
  > The `none` and `aria-controls` links have no fragment, and `aria-owns` links to `aria-labelledby`. Point them to their own WAI-ARIA definitions. The `use` mapping also links `graphics-object` to a fragment containing only spaces. Use the same Graphics-AAM target as the `symbol` mapping. These changes only affect link destinations.
- [w3c/aria#3006](https://github.com/w3c/aria/pull/3006) Editorial: Fix the group and rowheader links in HTML-AAM  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > In the details mapping, the link labelled `group` points to `generic`. The `scope="row"` mapping links `rowheader` to `columnheader`. Use the corresponding Core-AAM targets already used elsewhere in the document. The role names and mappings stay the same.
- [w3c/aria#1288](https://github.com/w3c/aria/issues/1288) Prohibit authors from causing conflict resolutions  
  closed · Issue · @WilcoFiers · 💬11 · clarification
- [w3c/aria#2997](https://github.com/w3c/aria/issues/2997) option: "group with parent listbox" should say "accessibility parent"  
  closed · Issue · @Pryzmastudio · 💬0
- [w3c/aria#2509](https://github.com/w3c/aria/issues/2509) Deprecate presentational children  
  updated · Issue · @WilcoFiers · 💬15 · deep-dive
- [w3c/aria#2976](https://github.com/w3c/aria/pull/2976) Include the minimum in aria-valuenow midpoint fallbacks  
  updated · PR · @JinDX · 💬8 · clarification, needs-automated-test, spec:aria
- [w3c/aria#2956](https://github.com/w3c/aria/issues/2956) Improving mappings for multi-select dropdowns  
  updated · Issue · @josepharhar · 💬7 · Agenda
- [w3c/aria#2860](https://github.com/w3c/aria/pull/2860) CORE-AAM: Require ariaNotify announcements to be translated when the page is auto-translated  
  updated · PR · @cookiecrook · 💬6 · ARIA 1.3, i18n-needs-resolution, 1.3-Blocking, spec:core-aam
- [w3c/aria#2980](https://github.com/w3c/aria/pull/2980) chore: Resolve ARIA and AccName links in Core AAM CRD builds merge when aria 1.3 is CR  
  updated · PR · @JinDX · 💬5 · spec:core-aam
- [w3c/aria#2959](https://github.com/w3c/aria/pull/2959) Editorial: Improve clarity and structure of "Rich Internet Application Accessibility" section  
  updated · PR · @tamsinewing555 · 💬4 · spec:aria
- [w3c/aria#2369](https://github.com/w3c/aria/pull/2369) Update: add mapping tables for customizable select  
  updated · PR · @scottaohara · 💬2 · spec:html-aam
- [w3c/aria#2998](https://github.com/w3c/aria/issues/2998) §5.4: does an ARIA attribute set to its explicit default "undefined" count as a global state or property?  
  updated · Issue · @karlgroves · 💬1
- [w3c/aria#2989](https://github.com/w3c/aria/issues/2989) Consider revising allowed accessibility children of role="menu"  
  updated · Issue · @HadleyLuker · 💬1 · Agenda
- [w3c/aria#2992](https://github.com/w3c/aria/issues/2992) editorial: revise aria attribute text "All elements of the base markup"  
  updated · Issue · @pkra · 💬0 · editorial
- [w3c/aria#2987](https://github.com/w3c/aria/issues/2987) Clarify allowed accessibility children of group within listbox  
  updated · Issue · @giacomo-petri · 💬0 · Agenda
- [w3c/aria-practices#3473](https://github.com/w3c/aria-practices/pull/3473) Accordion Example: Animate expand and collapse unless reduced motion is preferred  
  merged · PR · @jsabutis · 💬5
  > ## Preview [Preview proposed changes to accordion](https://deploy-preview-3473--aria-practices.netlify.app/aria/apg/patterns/accordion/examples/accordion/) ## What Adds an expand and collapse animation to the accordion example, as agreed in the [2023-03-07 APG meeting](https://www.w3.org/2023/03/07-aria-apg-minutes.html#t10): animate, and respect `prefers-reduced-motion`. CSS only, in `accordion.c…
- [w3c/aria-practices#3534](https://github.com/w3c/aria-practices/pull/3534) Preserve Enter activation for treegrid links  
  opened · PR · @karanbaghele · 💬1
  > Fixes #1128. The treegrid cancels Enter even when focus is on an email link. Let the browser handle Enter when the focused element is a link. The other Enter actions still run through the treegrid handler. This also re-enables the existing Selenium regression. Verified in headless Chrome that Tab then Enter activates the mailto link, row Enter opens the message, and Enter in the first cell collaps…
- [w3c/aria-practices#3533](https://github.com/w3c/aria-practices/pull/3533) Infrastructure: Remove coverage report  
  opened · PR · @daniel-montalvo · 💬1
  > Removes this unused workflow because it is based on `pull_request_target` which is insecure.
- [w3c/aria-practices#597](https://github.com/w3c/aria-practices/issues/597) Accordion Example: Add animation on expand/collapse  
  closed · Issue · @arbydev · 💬8 · enhancement, help wanted, Example Page, Feedback, good first issue
- [w3c/aria-practices#3474](https://github.com/w3c/aria-practices/pull/3474) [For preview Only; Do not merge] Accordion Example: Animate expand and collapse unless reduced motion is preferred  
  closed · PR · @daniel-montalvo · 💬2
- [w3c/aria-practices#3532](https://github.com/w3c/aria-practices/issues/3532) Marco  
  closed · Issue · @deplomatmarco-beep · 💬0
- [w3c/aria-practices#2991](https://github.com/w3c/aria-practices/pull/2991) Add Practice Page for Supporting Color Contrast Settings  
  updated · PR · @mcking65 · 💬71
- [w3c/aria-practices#3449](https://github.com/w3c/aria-practices/pull/3449) Three Combobox Examples: Expand on click and improve filter behavior  
  updated · PR · @silviuaavram · 💬10
- [w3c/aria-practices#217](https://github.com/w3c/aria-practices/issues/217) Finish drafting section "Discernable and Predictable Keyboard Focus"  
  updated · Issue · @mcking65 · 💬9 · Practice Page
- [w3c/aria-practices#3436](https://github.com/w3c/aria-practices/pull/3436) Updated information for an aside element to define a complementary landmark  
  updated · PR · @jongund · 💬6
- [w3c/aria-practices#3516](https://github.com/w3c/aria-practices/issues/3516) Modal Dialog Example: aria-modal="true" does not automatically imply underlying content is inert - Mismatch with ARIA spec  
  updated · Issue · @ivnc · 💬1
- [w3c/core-aam#277](https://github.com/w3c/core-aam/issues/277) `<strong>` mapping on AX API -- incorrect?  
  updated · Issue · @spectranaut · 💬4
- [w3c/core-aam#276](https://github.com/w3c/core-aam/issues/276) Guidance/Clarification sought on nsAccessibility events related to aria-expanded changes  
  updated · Issue · @joanmarie · 💬3
- [w3c/html-aam#375](https://github.com/w3c/html-aam/issues/375) Define "scoped" or reuse another existing term?  
  updated · Issue · @scottaohara · 💬16
- [w3c/html-aam#629](https://github.com/w3c/html-aam/issues/629) Only a `<main>` element (not role=main) scopes the role of `<footer>`  
  updated · Issue · @cookiecrook · 💬6
- [w3c/html-aam#626](https://github.com/w3c/html-aam/issues/626) Clarify if 'descendant' refers to accessibility tree descendant or DOM tree descendant.  
  updated · Issue · @mukilan · 💬2
- [w3c/html-aam#627](https://github.com/w3c/html-aam/issues/627) Missing mappings for `command` attribute in `Request Close` state.  
  updated · Issue · @mukilan · 💬2 · good first issue
- [w3c/html-aam#622](https://github.com/w3c/html-aam/issues/622) Clarify whether the `datalist` mapping is for the element or its suggestions popup  
  updated · Issue · @stalgiag · 💬2
- [w3c/svg-aam#58](https://github.com/w3c/svg-aam/issues/58) Should adding a focus event listener to an svg element make it focusable?  
  updated · Issue · @pkra · 💬3 · Agenda +
- [w3c/html-aria#619](https://github.com/w3c/html-aria/issues/619) Select element should not allow any role to be defined  
  opened · Issue · @scottaohara · 💬2
  > right now the select element allows for menu/combobox (these can be problematic) or listbox if the select is rendered as an in-page listbox. the latter might still be 'fine', but the former is probably not actually a good idea. the select element would not be a "menu", as it would be a button or a combobox depending on the platform. the _popup_ is the menu or listbox. allowing 'combobox' is probab…
- [w3c/aria-at#1432](https://github.com/w3c-cg/aria-at/pull/1432) Bump semver from 6.3.1 to 6.3.2  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [semver](https://github.com/npm/node-semver) from 6.3.1 to 6.3.2. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/npm/node-semver/releases">semver's releases</a>.</em></p> <blockquote> <h2>v6.3.2</h2> <h2><a href="https://github.com/npm/node-semver/compare/v6.3.1...v6.3.2">6.3.2</a> (2026-11-02)</h2> <h3>Bug Fixes</h3> <ul> <li><a href="https://gith…

### APA / 水平レビュー

- [w3c/a11y-request#206](https://github.com/w3c/a11y-request/issues/206) Bitstring Status List v1.1 2026-12-14  
  opened · Issue · @KDean-Dolphin · 💬1 · SR, WD, REVIEW REQUESTED, pending, s:vc-bitstring-status-list-1.1
  > We have conducted a self-review of our spec [Bitstring Status List v1.1](https://github.com/w3c/vc-bitstring-status-list), and the results can be found at https://github.com/w3c/vc-bitstring-status-list/issues/230. Please check our findings. - name of spec to be reviewed: Bitstring Status List v1.1 - shortname: vc-bitstring-status-list-1.1 - URL of spec: https://w3c.github.io/vc-bitstring-status-l…
- [w3c/a11y-request#208](https://github.com/w3c/a11y-request/issues/208) CSS-Spatial-1 2026-12-18  
  opened · Issue · @AdaRoseCannon · 💬0 · REVIEW REQUESTED, FPWD, pending, s:CSS
  > - name of spec to be reviewed: CSS-Spatial-1 - shortname: CSS Spatial - URL of spec: https://www.w3.org/TR/css-spatial-1/ - Do you need a reply by a particular date? No - Please point to the results of your own self-review (see https://w3c.github.io/fast/checklist.html) 👉 https://github.com/w3c/csswg-drafts/issues/15076 - Where and how to file issues arising? https://github.com/w3c/csswg-drafts/is…
- [w3c/a11y-request#207](https://github.com/w3c/a11y-request/issues/207) [wg/webapps] Web Applications Working Group Charter  
  opened · Issue · @w3cbot · 💬0 · charter
  > This issue was created because the 'horizontal review requested' label was added to § https://github.com/w3c/strategy/issues/579 This review is requested prior to the [Advisory Committee Review](https://www.w3.org/guide/process/charter.html#ac-review). New charter proposal, reviewers please take note. # Charter Review [Charter](https://w3c.github.io/webappswg/charter/draft-charter-NEXT.html) [diff…
- [w3c/a11y-request#194](https://github.com/w3c/a11y-request/issues/194) SHACL 1.2 Profiling 2026-10-26 > 2026-11-30  
  closed · Issue · @nicholascar · 💬4 · LC, REVIEW REQUESTED, s:shacl12-profiling
- [w3c/a11y-request#196](https://github.com/w3c/a11y-request/issues/196) SHACL 1.2 Core 2026-10-26 > 2026-11-30  
  closed · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:shacl12-core
- [w3c/a11y-request#198](https://github.com/w3c/a11y-request/issues/198) SHACL 1.2 SPARQL-Related Features 2026-10-26 > 2026-11-30  
  closed · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:shacl12-sparql
- [w3c/a11y-request#199](https://github.com/w3c/a11y-request/issues/199) SHACL 1.2 SPARQL Inference Rules 2026-10-26 > 2026-11-30  
  closed · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:shacl12-inference-rules
- [w3c/a11y-request#200](https://github.com/w3c/a11y-request/issues/200) SPARQL 1.2 RL 2026-10-26 > 2026-11-30  
  closed · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:sparql12-rl
- [w3c/a11y-request#195](https://github.com/w3c/a11y-request/issues/195) SHACL 1.2 UI 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:shacl12-ui
- [w3c/csswg-drafts#14477](https://github.com/w3c/csswg-drafts/issues/14477) [css-fonts][mediaqueries-5] Add prefers-bold-text user preference media feature  
  updated · Issue · @gregoryd · 💬16 · mediaqueries-5, a11y-tracker, Needs Testcase (WPT), css-fonts-5
- [w3c/csswg-drafts#5038](https://github.com/w3c/csswg-drafts/issues/5038) [css-color-adjust] Properties to control backplates?  
  updated · Issue · @chrishtr · 💬9 · a11y-tracker, css-color-adjust-1, css-color-adjust-2

### WHATWG

- [whatwg/html#13133](https://github.com/whatwg/html/pull/13133) Fix the event variable in the navigation interception example  
  merged · PR · @JinDX · 💬1 · topic: navigation
  > Use `event` consistently in the navigation interception example Name the listener parameter `event` and use it for every access in the example. This makes `event.destination.url` refer to the argument passed to the listener instead of the legacy global `event` property. [Navigation API introduction](https://html.spec.whatwg.org/multipage/nav-history-apis.html#navigation-api-intro) This change only…
- [whatwg/html#13127](https://github.com/whatwg/html/pull/13127) Compare popover attribute states consistently  
  merged · PR · @JinDX · 💬1 · topic: popover
  > Compare originalType with the current state of the popover attribute. originalType is initialized from the attribute state, but the later guard currently compares it with the attribute value. This keeps the guard meaningful for values such as the empty string that map to the Auto state. Suggested regression coverage: equivalent attribute spellings and state changes caused by beforetoggle handlers …
- [whatwg/html#13126](https://github.com/whatwg/html/pull/13126) Guard a null ancestor when showing a hint popover  
  merged · PR · @JinDX · 💬1 · topic: popover
  > Check that ancestor is not null before reading its opened in popover mode when assigning the hint stack parent. The topmost popover ancestor algorithm can return null, including for a standalone hint popover. Suggested regression coverage: showing a hint popover without an open popover ancestor, and showing one under an auto popover. Spec: https://html.spec.whatwg.org/multipage/popover.html#show-p…
- [whatwg/html#13427](https://github.com/whatwg/html/pull/13427) Use the supplied button for popover light-dismiss form guards  
  merged · PR · @JinDX · 💬0
  > Use node in the three checks for form-associated command buttons. The algorithm has already verified that node is a button element. - [ ] At least two implementers are interested (and none opposed): * … * … - [ ] [Tests](https://github.com/web-platform-tests/wpt) are written and can be reviewed and commented upon at: * … - [ ] [Implementation bugs](https://github.com/whatwg/meta/blob/main/MAINTAIN…
- [whatwg/html#13462](https://github.com/whatwg/html/issues/13462) The initial result for dialog form submissions should be "" instead of null  
  opened · Issue · @skyz1 · 💬1 · topic: forms, topic: dialog
  > ### What is the issue with the HTML Standard? Step 11.3 of the [form submission algorithm](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#concept-form-submit) (method=dialog) sets result to null. That means after form.submit(), where there's no submitter, the dialog's returnValue stays unchanged. However, all popular browser seem to set returnValue to "" in this case. This…
- [whatwg/html#13478](https://github.com/whatwg/html/pull/13478) Editorial: replace undefined variables with explicit references  
  opened · PR · @JinDX · 💬0
  > Describe early hint preloads in terms of the preload entry and link the navigation note to the method tracker's serialized state and info. Refer directly to the `BeforeUnloadEvent` when checking `returnValue`, since firing the event returns a boolean. Identify `string` as the input parsed by `createContextualFragment()`. *** <a href="https://whatpr.org/html/13478/browsing-the-web.html" title="Last…
- [whatwg/html#13476](https://github.com/whatwg/html/pull/13476) Editorial: align variable names with their definitions  
  opened · PR · @JinDX · 💬0
  > Match `setRangeText()` to the Web IDL parameter `selectionMode`, keep `the table` lowercase for variable highlighting, and use `furthestBlock`, `commonAncestor`, and `lastNode` in the adoption agency examples. In the time string syntax, apply the 0–59 range to the integer part of `second` without referring to an undefined `s`. *** <a href="https://whatpr.org/html/13476/common-microsyntaxes.html" t…
- [whatwg/html#13118](https://github.com/whatwg/html/issues/13118) Reset focus when closing a dialog with no previously focused element  
  closed · Issue · @hjanuschka · 💬1 · topic: focus, topic: dialog, implementer shipped
- [whatwg/html#13268](https://github.com/whatwg/html/pull/13268) Resolve the focused area’s document during a focus update  
  updated · PR · @JinDX · 💬11 · topic: focus
- [whatwg/html#12590](https://github.com/whatwg/html/pull/12590) Spell check custom dictionary  
  updated · PR · @bkardell · 💬10 · addition/proposal, i18n-tracker, needs tests, a11y-tracker, stage: 2
- [whatwg/html#13050](https://github.com/whatwg/html/pull/13050) Add the focusreset event  
  updated · PR · @noamr · 💬8 · topic: focus
- [whatwg/html#13119](https://github.com/whatwg/html/pull/13119) Focus the viewport when closing a dialog without previous focus  
  updated · PR · @hjanuschka · 💬7 · topic: focus, topic: dialog
- [whatwg/html#13138](https://github.com/whatwg/html/pull/13138) Recheck document activity after the dialog beforetoggle event  
  updated · PR · @JinDX · 💬4 · topic: dialog
- [whatwg/html#13276](https://github.com/whatwg/html/issues/13276) Sequential focus navigation order for manually assigned slottables  
  updated · Issue · @frehner · 💬4 · normative change, topic: shadow, accessibility, interop, topic: focus
- [whatwg/html#13197](https://github.com/whatwg/html/pull/13197) Update show the picker algorithm for WebDriver BiDi file dialog behavior  
  updated · PR · @sweetFish8 · 💬4 · topic: forms
- [whatwg/html#13360](https://github.com/whatwg/html/issues/13360) Calls to "hide popovers until" need to consider DOM mutation in the beforetoggle event  
  updated · Issue · @foolip · 💬4 · topic: popover
- [whatwg/html#12596](https://github.com/whatwg/html/issues/12596) Scrolling to a fragment should have consistent focus handling  
  updated · Issue · @Th3S4mur41 · 💬2 · topic: navigation, accessibility, topic: focus

### ブラウザ / AT

- [web-platform-tests/interop-accessibility#268](https://github.com/web-platform-tests/interop-accessibility/issues/268) `aamtest` for `display-visibility`  
  opened · Issue · @ZoeBijl · 💬0
  > TL;DR `display-visibility` controls box generation. a value of `none` should map to `display: none` and by extension `aria-hidden="true"`. a value of `normal` should map to whatever the `display` property is set to. ## Related - [proposal issue](https://github.com/w3c/csswg-drafts/issues/12046) - [the display-visibility property in the spec](https://drafts.csswg.org/css-display-4/#display-visibili…
- [web-platform-tests/interop-accessibility#251](https://github.com/web-platform-tests/interop-accessibility/issues/251) `aamtest`: Write tests for Core-AAM - UIA  
  updated · Issue · @spectranaut · 💬1 · aamtest
- [web-platform-tests/interop#1387](https://github.com/web-platform-tests/interop/issues/1387) ariaNotify() method  
  updated · Issue · @dsenneff · 💬4 · focus-area-proposal

## 2. 議事録

- 2026-12-14 COGA TF: https://www.w3.org/2026/12/14-coga-minutes.html
- 2026-12-15 AGWG: https://www.w3.org/2026/12/15-ag-minutes.html
- 2026-12-16 APA WG: https://www.w3.org/2026/12/16-apa-minutes.html
- 2026-12-17 ARIA WG: https://www.w3.org/2026/12/17-aria-minutes.html

## 3. フィード

(なし)

## 4. リリース

- [nvaccess/nvda release-2026.3.3](https://github.com/nvaccess/nvda/releases/tag/release-2026.3.3) (2026-12-20)  
  * Highlights can be found in the [release blog post](https://www.nvaccess.org/post/nvda-2026-3-3/). * [VirusTotal scan results](https://www.virustotal.com/gui/file-analysis/OWU3M2Y5ZmNkOTgxN2Y2NjllMzBkMjI3Y2ZhMzM3MGQ6MTc5NzgwOTg0Ng==/detection) * SHA256 sum: `30825468ff67afa161c7be0ba28560faa5a93a16
- [nvaccess/nvda release-2026.3.3rc1](https://github.com/nvaccess/nvda/releases/tag/release-2026.3.3rc1) (pre) (2026-12-15)  
  * Highlights can be found in the [release blog post](https://www.nvaccess.org/post/nvda-2026-3-3rc1/). * [VirusTotal scan results](https://www.virustotal.com/gui/file-analysis/NjA1NmJiZWU1YzAzMzk3OGM4NGYyMjI3ZmVlNTM1MGI6MTc5NzMwNDg1MA==/detection) * SHA256 sum: `b738817d4e7010f8785f688a56792756fe1cb
- [GoogleChrome/lighthouse v13.9.1](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.1) (2026-12-19)  
  # 13.9.1 (2026-12-18) [Full Changelog](https://github.com/GoogleChrome/lighthouse/compare/v13.9.0...v13.9.1) We expect this release to ship in the DevTools of [Chrome 162](https://chromiumdash.appspot.com/schedule), and to PageSpeed Insights within 2 weeks. ## New contributors Thanks to our new cont
- [GoogleChrome/lighthouse v13.9.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.9.0) (2026-12-17)  
  # 13.9.0 (2026-12-17) [Full Changelog](https://github.com/GoogleChrome/lighthouse/compare/v13.8.0...v13.9.0) We expect this release to ship in the DevTools of [Chrome 162](https://chromiumdash.appspot.com/schedule), and to PageSpeed Insights within 2 weeks. ## New contributors Thanks to our new cont
- [mui/base-ui v1.10.0](https://github.com/mui/base-ui/releases/tag/v1.10.0) (2026-12-18)  
  ### General changes - Batch animation lookups for elements closing together (#5987) by @flaviendelangle - Keep a lazy render element's key when unwrapping it (#6439) by @XeTrinity - Share the event wrapper for single and chained handlers (#6543) by @l1219377438-sys - Skip hidden return-focus targets
- [oxc-project/oxc oxlint_v1.98.0](https://github.com/oxc-project/oxc/releases/tag/oxlint_v1.98.0) (2026-12-14)  
  - e460329 linter/jsx-a11y/no-redundant-roles: Suggest removing redundant roles instead of autofixing (#29788) (oxc-captain[bot]) - 0733e82 linter/jsx-a11y: Flag falsy alt expressions and bare string-valued ARIA attributes (#29829) (oxc-captain[bot]) - d22632c linter/jsx-a11y/scope: Offer scope attri
- [GoogleChrome/modern-web-guidance v1.0.5](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.5) (2026-12-14)  
  * Introduced a new guide for **[rating](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.5/skills/modern-web-guidance/guides/forms/rating.md)** covering best practices for building accessible, keyboard-friendly rating inputs and visual review score displays using semantic form controls 

## 5. 新規リポジトリ

- [SvetlanaZheng3950/foundry-colorway-2](https://github.com/SvetlanaZheng3950/foundry-colorway-2) ★395 Rust — For designers building color systems, Foundry Colorway 2 is the app that generates accessible palettes and exports them to CSS, JSON, and design tokens.  
  topics: beginner-colorway-2, dapp, data-integration, foundry, foundry-colorway-2, foundry-colorway-2-basics, foundry-colorway-2-course, foundry-colorway-2-demo
- [AryaBandhu/jiwa](https://github.com/AryaBandhu/jiwa) ★358 JavaScript — Just say “Hey Jiwa.” An open-source ChatGPT Skydive alternative for Windows and Mac. Open apps, click buttons and arrange windows by voice in Hindi, English or Hinglish.  
  topics: accessibility, ai-agent, computer-use, desktop-automation, electron, gemini-live, hands-free, hindi
- [JLSteenwyk/iris](https://github.com/JLSteenwyk/iris) ★191 Python — Iris · The art of scientific visualization. 17 open-source agent skills for Claude Code and Codex to plot data, illustrate scientific figures, design graphical abstracts and infographics, and check co…  
  topics: accessibility, agent-skills, claude-code, codex, colorblind-friendly, data-visualization, ggplot2, graphical-abstract
- [sophiapro20/plogue-aria-engine](https://github.com/sophiapro20/plogue-aria-engine) ★191 Rust — Plogue's Aria Engine powers the company's software synthesizers and sample players on Windows, built around a modular synthesis core and sample playback with SFZ support.  
  topics: aax, aria, audio-plugin, engine, music-production, plogue-aria-engine, plogue-aria-engine-demo, plogue-aria-engine-pc
- [ozgurdesign/irogasane](https://github.com/ozgurdesign/irogasane) ★175  — A native Mac app for building colour palettes from one colour.  
  topics: apca, color-palette, contrast-checker, design-tools, macos, macos-app, oklch, swift
- [kendrekaran/glide](https://github.com/kendrekaran/glide) ★172 Swift — Open-source real-time Mac control by voice or text. Works with Claude Code, DeepSeek, Kimi, OpenRouter, OpenAI, Gemini, Groq, MiniMax, Ollama and more.  
  topics: accessibility, ai-agent, computer-use, llm, macos, swift
- [howtomakeaname/dsh-cua-turbo](https://github.com/howtomakeaname/dsh-cua-turbo) ★169 JavaScript — (WIP, still under construction, DO NOT use in prod env!) DSH plugin for faster computer use in DeepSeek Harness. Stream commands and batch actions in an authorized window.  
  topics: accessibility, computer-use, deepseek, deepseek-harness, deepseek-harness-plugin, desktop-automation, dsh, dsh-plugin
- [notef-neighbor/musedive-android](https://github.com/notef-neighbor/musedive-android) ★141 Kotlin — MuseDive for Android — Talk to Muse and let it operate your Android phone through accessibility. No ESP32 required.  
  topics: 
- [OskarGroth/ZeroKit](https://github.com/OskarGroth/ZeroKit) ★121 Swift — An exploration of direct-to-Metal UI for Apple platforms in the agentic era.  
  topics: accessibility, ai, appkit, ios, macos, metal, native, swift
- [OpenSkyDrive/openskydrive](https://github.com/OpenSkyDrive/openskydrive) ★106 Rust — The fastest, lightest open-source version of SkyDive: a Rust assistant that shares your Mac / Any model and All OSs, taking action in under a second from listening.  
  topics: accessibility, ai-agent, automation, computer-use, macos, openai, realtime-api, rust
- [erick-bergamini/Shopify-Theme-Audit-Skill](https://github.com/erick-bergamini/Shopify-Theme-Audit-Skill) ★84  — Claude Code skill that audits any Shopify theme for performance, SEO, AEO, and GEO in 90 seconds. 80+ checks, scored report, paste-in Liquid fixes  
  topics: accessibility, audit, claude, claude-code, liquid, open-source, performance, seo
- [UllrAI/OpenSkydive](https://github.com/UllrAI/OpenSkydive) ★64 Swift — 🔥 An open-source alternative to OpenAI Skydive for macOS, built with SwiftUI and AppKit. Use on-device speech or text for screen guidance and interruptible actions with OpenRouter.  
  topics: accessibility, ai-agent, computer-use, computer-use-agent, desktop-agent, desktop-automation, local-llm, macos
- [shreyvaughn/osmodive](https://github.com/shreyvaughn/osmodive) ★52 C# — Free, open source alternative to OpenAI Skydive for Mac. Talk and AI clicks, types and scrolls for you: a voice-controlled computer-use agent for macOS on your Claude plan, ChatGPT plan, local model (…  
  topics: accessibility, ai-agent, chatgpt, claude, claude-code, codex, computer-use, computer-use-agent
- [yang-yizhe/OpenDive](https://github.com/yang-yizhe/OpenDive) ★41 Swift — OpenDive: 100% native Swift 6 voice-first desktop AI operator for macOS. Local voice cascade, Smart Turn endpointing, guardrailed CUA, BYOK. No Python/Electron.  
  topics: accessibility, ai-agent, computer-use, coreml, deepseek, fluid-audio, macos, smart-turn
- [huangserva/mj-serva-mcp](https://github.com/huangserva/mj-serva-mcp) ★21 Python — Safe macOS Accessibility MCP server for a single private Midjourney folder in Chromium browsers  
  topics: 
- [DollarAkshay/Windows-Skydive](https://github.com/DollarAkshay/Windows-Skydive) ★21 Rust — A lightweight Windows MCP server built on Windows HCU, that lets AI agents control desktop apps through accessibility controls, screenshots, mouse, and keyboard over Tailscale. Built with Rust and Tau…  
  topics: 
- [Piyusinha/open-skydive-alternative](https://github.com/Piyusinha/open-skydive-alternative) ★20 Python — Open-source Skydive alternative for Mac: a voice computer-use agent that acts while you speak. Works with ChatGPT, Claude, OpenRouter or any model. Freefall-style overlay, on-device speech, MIT.  
  topics: accessibility, ai-agent, automation, chatgpt, claude, computer-use, computer-use-agent, freefall
- [byte271/BlinkDive](https://github.com/byte271/BlinkDive) ★17 Swift — A native macOS menu bar agent for typed and spoken commands. Preview clicks, run sequences and verify results in the front window.  
  topics: accessibility, ai-agents, automation, computer-use, desktop-agent, ios, macos, mcp
- [kingcharleslzy-ai/deepfall](https://github.com/kingcharleslzy-ai/deepfall) ★17 Swift — Open-Source macOS Skydive Built & Tuned for DeepSeek · 专为 DeepSeek 专门优化的开源版 macOS Skydive：按 ⌥ 空格说句话，DeepSeek Flash 看着屏幕，跨应用替你操作 Mac。  
  topics: accessibility, ai-agent, computer-use, cua, deepseek, deepseek-flash, desktop-automation, dsh
- [dafaaifiando/skydive-fold](https://github.com/dafaaifiando/skydive-fold) ★15 Kotlin — Non-root real-time autonomous Android OS agent for Samsung Galaxy Z Fold 7 — 5-color Multi-Cursor, 2-finger Pinch-Zoom, Split-Screen, Sherpa-ONNX wake word & Gemini Live  
  topics: accessibility, ai-agent, android, galaxy-z-fold, gemini-live, jetpack-compose, kotlin
- [platret/tabbit](https://github.com/platret/tabbit) ★14 Swift — Autocomplete for your whole Mac. Local AI ghost text at your cursor in every app. Free and open source.  
  topics: accessibility, apple-silicon, autocomplete, gemma, llama-cpp, local-ai, macos, menu-bar-app
- [terencela/spacedive](https://github.com/terencela/spacedive) ★13 Python — Open-source Skydive. Say the task, your Mac does it, in any app, with any model. Nothing risky without your OK.  
  topics: accessibility, ai-agent, automation, computer-use, macos, open-source, skydive, skydive-alternative
- [eccstartup/desktop-ai](https://github.com/eccstartup/desktop-ai) ★12 TypeScript — 知了 · 一只停在屏幕顶端、能看懂屏幕也会动手的 macOS AI 助手；支持划词、框选、语音、自动操作与桌面多智能体协作。  
  topics: accessibility, ai-assistant, automation, deepseek, desktop-pet, electron, macos, multi-agent
- [the-ternellius/OpenPeeP](https://github.com/the-ternellius/OpenPeeP) ★11 Python — Open-source voice computer use for macOS: talk, and Peep drives your Mac. Claude/Qwen brain, Dexter-1 hands, Skydive-style captions.  
  topics: accessibility, ai-agent, apple-silicon, claude, computer-use, llm, macos, swiftui
- [AdithyanI/mudra](https://github.com/AdithyanI/mudra) ★10 Swift — Hand gestures that run things on your Mac. A menu bar app: your camera sees a gesture, Mudra opens a link, runs a command or presses a key. Everything stays on your Mac.  
  topics: accessibility, hand-gestures, macos, menu-bar-app, swift, swiftui, vision-framework
- [StarLight1212/open-skydive-mobile](https://github.com/StarLight1212/open-skydive-mobile) ★8 JavaScript — OpenSkyDive Mobile · Open-source Android voice assistant for blind and low-vision users. Mandarin voice control, Chrome and Edge booking readback, and multi-agent outing search.  
  topics: accessibility, accessibility-service, android, android-accessibility, android-agent, assistive-technology, chrome-extension, computer-use
- [broimnothim/CaretVoice](https://github.com/broimnothim/CaretVoice) ★8 C# — Offline voice typing for Windows 11. Dictate into the focused text field with a shortcut or floating mic. Powered by Parakeet on your CPU.  
  topics: accessibility, csharp, dictation, offline, parakeet, parakeet-tdt-0-6b-v3, speech-to-text, voice-typing
- [ahmed-sysy/viral-carousel-director](https://github.com/ahmed-sysy/viral-carousel-director) ★8 Python — AI Agent Skill & Playwright CLI for Instagram 4:5, LinkedIn native PDF & X carousels — 3D/SVG visuals, native Arabic RTL/LTR & strict WCAG 2.2 AA QA.  
  topics: agent-skill, arabic, carousel, claude-code, codex, linkedin-pdf, playwright, rtl
- [Rakanrkk/LeonidaSub](https://github.com/Rakanrkk/LeonidaSub) ★7 Rust — GTA VI overhead pedestrian subtitles, radio, lyrics and police dispatch · 路人头顶中文字幕、车台、歌词与警频战术板。Windows x64 · ViceHook  
  topics: accessibility, asi-plugin, chinese, directcomposition, directwrite, game-localization, grand-theft-auto-vi, gta-6
- [joshknnd1982/keynote-gold-c89](https://github.com/joshknnd1982/keynote-gold-c89) ★7 C — Keynote GOLD Multimedia speech synthesizer reimplemented in portable C89, with an NVDA add-on  
  topics: accessibility, android, c89, nvda, nvda-addon, sapi5, screen-reader, speech-synthesizer
- [Riyasharma-17/dhoopcast](https://github.com/Riyasharma-17/dhoopcast) ★7 HTML — Building-level sun & shadow navigation map for winter walks—sunniest-route planning, accessibility mode, and automated sun-window email alerts. Serverless AWS (Amplify, S3, API Gateway, Lambda, Dynamo…  
  topics: 
- [Wangnov/skydive-cli](https://github.com/Wangnov/skydive-cli) ★6 C# — Let any AI agent use OpenAI Skydive. Cross-platform CLI and Agent Skill for macOS and Windows x64. One-prompt installation for Codex, Claude Code, Antigravity and more.  
  topics: accessibility, agent-skill, agent-skills, ai-agents, antigravity, claude-code, cli, codex
- [ixchen0123/glyvox](https://github.com/ixchen0123/glyvox) ★6 Swift — Free, open-source Mac dictation and transcription. Run speech-to-text locally, choose a writing profile per app, and let scripts or AI agents use it from the command line.  
  topics: accessibility, ai-agents, cli, command-line, dictation, llm, macos, mlx
- [harshasuraweera/playwright-harness](https://github.com/harshasuraweera/playwright-harness) ★6 TypeScript — AI QE Harness: a drop-in Playwright quality engineering workspace driven by Claude - import or discover tests, generate Playwright/Gherkin, run functional, API, a11y, performance, visual and security …  
  topics: accessibility, automation-harness, bdd, claude, claude-code, claude-harness, harness, k6
- [ToxicShot09/Skyfall](https://github.com/ToxicShot09/Skyfall) ★6 Python — The open source AI that uses your computer and keeps your screen on it. Say or type a task and it clicks and types for you, with a model that runs on your own Mac, Windows or Linux machine.  
  topics: accessibility, ai-agent, computer-use, linux, llama-cpp, local-first, macos, mlx
- [isonlycoolie/starfall](https://github.com/isonlycoolie/starfall) ★6 Rust — The open source alternative to OpenAI's Skydive. Your AI operates the apps on Windows and Mac by voice or text, with the Claude or ChatGPT plan you already have.  
  topics: accessibility, ai-agent, automation, chatgpt, claude, computer-use, desktop-app, desktop-automation
- [abhinv98/blink](https://github.com/abhinv98/blink) ★6 HTML — Open-source computer-use agent for macOS and an alternative to OpenAI Skydive. Control your Mac by voice, run everyday commands without an LLM or API key, or connect Claude Desktop via MCP.  
  topics: accessibility, ai-agent, claude-desktop, computer-use, computer-use-agent, desktop-agent, desktop-automation, macos
- [harsha7123/DeskPilot](https://github.com/harsha7123/DeskPilot) ★6 Python — Open-source desktop agent for Windows, powered by Claude. Type or talk, it clicks. Accessibility-tree clicks, starts before you finish asking, Auto model switching (Haiku / Sonnet / Opus).  
  topics: accessibility, ai-agent, anthropic, automation, claude, computer-use, desktop-agent, llm
- [reyes-md/wear-os-whatsapp-battery-fix](https://github.com/reyes-md/wear-os-whatsapp-battery-fix) ★6 Java — Stops WhatsApp from draining your Wear OS watch battery: auto force-stops it as soon as you leave the app. Tiny accessibility-based app, no root. Tested on Galaxy Watch Ultra.  
  topics: accessibility-service, android, battery, battery-saver, galaxy-watch, galaxy-watch-4, galaxy-watch-5, galaxy-watch-6
- [As-anonymus/JobiFy](https://github.com/As-anonymus/JobiFy) ★6 Python — JobiFy — Your AI-Powered Job Search, on Autopilot. Find matching jobs, automate applications, approve opportunities, and track everything — all from your Mac, accessible anywhere through a mobile-frie…  
  topics: 
- [carlosphyll/gods-eye-in-design](https://github.com/carlosphyll/gods-eye-in-design) ★5 JavaScript — Agent skill that reviews, scores (0 to 40) and improves existing UI screens in three passes: revenue, rhythm and rigor. Ships a read-only page audit script.  
  topics: accessibility, agent-skills, claude-code, claude-skills, conversion-optimization, design-audit, ui-design, ux-review
- [ginhoor/gemini-worker-mcp](https://github.com/ginhoor/gemini-worker-mcp) ★5 Swift — macOS-only stdio MCP server & menu-bar queue worker for the official Gemini macOS desktop app — put your Gemini desktop / Antigravity quota to work via Accessibility automation.  
  topics: accessibility, antigravity, claude-code, codex, gemini, macos, mcp, swift
- [pvasylets/DiveSky](https://github.com/pvasylets/DiveSky) ★5 Swift — Local-first voice control for macOS. Swift, on-device speech, Accessibility and optional Apple Intelligence, Ollama, OpenAI or Anthropic planning.  
  topics: accessibility, computer-use, macos, ollama, screencapturekit, speech-recognition, swift, swiftui
- [serrebidev/SerrebiOS](https://github.com/serrebidev/SerrebiOS) ★5 Python — Accessible live and installable Linux system for screen reader users, based on Fedora 45 with MATE  
  topics: 
- [mishramritunjai8-max/my-agent-skills](https://github.com/mishramritunjai8-max/my-agent-skills) ★5  — A research-driven frontend design skill for Codex and Antigravity that helps AI agents build distinctive, accessible and professional websites instead of generic templates.  
  topics: 
- [manassiradao368-tech/coregold-usdt-vcc-digitalocean-vultr-hourly-gpu-cloud-beginner-guide](https://github.com/manassiradao368-tech/coregold-usdt-vcc-digitalocean-vultr-hourly-gpu-cloud-beginner-guide) ★5  — Affordable hourly GPU instances from DigitalOcean and Vultr make AI testing accessible to everyone—here is the step-by-step beginner guide to preventing "forgotten server" bills using CoreGold.  
  topics: ai, beginner, coregold, hourly, hourly-rate-calculator, usd, vcc
- [sidhanshumonga/uxe-skills](https://github.com/sidhanshumonga/uxe-skills) ★5 JavaScript — CSS micro-interactions and motion skills for AI coding agents: a Claude Code plugin and Agent Skill with 100+ accessible, GPU-friendly UI animations, motion rules, an animation linter and a motion per…  
  topics: accessibility, agent-skills, ai-coding-agent, animation, claude-code, claude-code-plugin, claude-skills, css-animations
- [JadeViewDocs/JadeMarkdown](https://github.com/JadeViewDocs/JadeMarkdown) ★4 Rust — Cross-platform native Markdown rendering library in Rust, powered by Skia, with native accessibility.  
  topics: 
- [digicodes/digicodes](https://github.com/digicodes/digicodes) ★4  — Independent software development, open-source projects and accessible technology.  
  topics: 
- [ahmed-sysy/interactive-presentation-director](https://github.com/ahmed-sysy/interactive-presentation-director) ★3 Python — AI Agent Skill & Playwright CLI for single-file interactive 16:9 HTML presentations — Click-to-Reveal, animated Bar/Line/Donut charts, Presenter Mode, PDF/PPTX export, Brand Onboarding & Arabic RTL.  
  topics: agent-skill, arabic, claude-code, codex, html-slides, keynote, playwright, pptx
- [joshknnd1982/sbtalker-c89](https://github.com/joshknnd1982/sbtalker-c89) ★3 Batchfile — SmoothTalker 3.5 (SBTalker, Dr. Sbaitso) reimplemented in portable C89, with an NVDA add-on and an Android voice  
  topics: accessibility, android, c89, dr-sbaitso, nvda, nvda-addon, screen-reader, smoothtalker
- [zersiax/GreyHaccess](https://github.com/zersiax/GreyHaccess) ★3 C# — Screen reader accessibility mod for Grey Hack: speech, braille and keyboard controls for the desktop, terminal, browser, mail and more  
  topics: accessibility, blind, grey-hack, melonloader, mod, screen-reader
- [samqbit/typex](https://github.com/samqbit/typex) ★3 TypeScript — TypeX desktop typing benchmark and verified macOS Accessibility automation suite  
  topics: 
- [guus6457/roblox-game-feel](https://github.com/guus6457/roblox-game-feel) ★3  — Roblox Game Feel is an AI agent skill for reviewing Luau in Roblox Studio. Improve hit feedback, camera shake, UI animation, sound cues, and accessibility.  
  topics: agent-skills, ai-agents, camera-shake, game-accessibility, game-design, game-development, game-feel, luau
- [OnjLouis/orbit-rooms](https://github.com/OnjLouis/orbit-rooms) ★3 C++ — Accessible stereo motion, placement and room effects for DAWs and Ableton Move  
  topics: 
- [0xTres/diagram-architect](https://github.com/0xTres/diagram-architect) ★3 Python — High-precision AI Agent Skill for standards-compliant technical diagrams (C4, UML 2.5.1, DFD, ERD, ISO 5807, BPMN) with ELK auto-layout, WCAG/Okabe-Ito accessibility, static linting, and closed-loop v…  
  topics: agent-skill, ai-agent, c4-model, d2, diagrams-as-code, drawio, elk, mermaid
- [Shroud15/NoraAI-TextCam](https://github.com/Shroud15/NoraAI-TextCam) ★3 Kotlin — Open-source no-root Android app (APK) for Nuance Labs (Emma & Nora AI / Nuplex, app.nuancelabs.ai) — privacy & accessibility AI video call client. Talk without showing your face or speaking via WebVie…  
  topics: accessibility, android, android-app, apk, conversational-ai, emma-ai, foss, jetpack-compose

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) ★40811 — Chakra UI is a component system for building SaaS products with speed ⚡️
- [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) ★29341 — Computer use CLI for AI agents
- [darkreader/darkreader](https://github.com/darkreader/darkreader) ★22702 — Dark Reader Chrome and Firefox extension
- [wangzan101/Mika](https://github.com/wangzan101/Mika) ★11863 — An on-device AI agent for Android that operates apps and the web to get things done for you.
- [mui/base-ui](https://github.com/mui/base-ui) ★11692 — Unstyled UI components for building accessible web apps and design systems. From the creators of Radix, Floating UI, and Material UI.
- [webstudio-is/webstudio](https://github.com/webstudio-is/webstudio) ★9254 — Open source website builder and Webflow alternative. Webstudio is an advanced visual builder that connects to any headless CMS, supports all CSS properties, and can be hosted anywhere, including with …
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8694 — Toolkit with accessible components, styles, and examples for your next web app
- [grommet/grommet](https://github.com/grommet/grommet) ★8353 — a react-based framework that provides accessibility, modularity, responsiveness, and theming in a tidy package
- [dequelabs/axe-core](https://github.com/dequelabs/axe-core) ★8049 — Accessibility engine for automated Web UI testing
- [skeletonlabs/skeleton](https://github.com/skeletonlabs/skeleton) ★6101 — Skeleton is an adaptive design system powered by Tailwind CSS.
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5326 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5258 — A minimal, accessible and SEO-friendly Astro blog theme.
- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) ★4719 — Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- [britecharts/britecharts](https://github.com/britecharts/britecharts) ★3725 — Finished, accessible charts that any page, and any agent, can add with one script tag or one validated JSON config.
- [amontlabs/lcu](https://github.com/amontlabs/lcu) ★2653 — Codex computer use, decoupled from the app, for usage inside any harness.
- [mathjax/MathJax-src](https://github.com/mathjax/MathJax-src) ★2421 — MathJax source code for version 3 and beyond
- [sadmann7/diceui](https://github.com/sadmann7/diceui) ★2146 — Accessible shadcn/ui components built with React, TypeScript, and Tailwind CSS. Copy-paste ready, and customizable.
- [incluud/accessible-astro-starter](https://github.com/incluud/accessible-astro-starter) ★1201 — An Accessible, WCAG compliant Starter Theme for Astro 7+ including several accessibility features such as, better focus-outline, landmarks, semantics, interactive components and skip-link navigation. …
- [agent-sh/computer-use-linux](https://github.com/agent-sh/computer-use-linux) ★1113 — Native Linux desktop control for AI agents (MCP, Pi, CLI): semantic AT-SPI trees, screenshots, window targeting, and input across GNOME, KDE, Hyprland, niri, COSMIC, i3, Sway, labwc and other wlroots …
- [petoncle/mousemaster](https://github.com/petoncle/mousemaster) ★936 — Mouseless mouse control and advanced keyboard customization for Windows and macOS.
- [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame) ★797 — QuietFrame — open-source AI glasses that stay quiet until they're sure.
- [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod) ★628 — Give your AI agent a real phone. Turn a spare Android into a remote MCP server — one APK, no PC, no root.
- [guidepup/guidepup](https://github.com/guidepup/guidepup) ★615 — Screen reader automation library for testing.
- [McShelby/hugo-theme-relearn](https://github.com/McShelby/hugo-theme-relearn) ★614 — Relearn the joy of building websites with Hugo
- [incluud/accessible-astro-components](https://github.com/incluud/accessible-astro-components) ★583 — A collection of accessible components for Astro projects with built-in ARIA attributes, keyboard navigation and interactive elements. Easy to implement and customize to your needs.
- [ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android) ★574 — Android AI assistant in a floating bubble: Claude Code, Codex, OpenCode, Gemini (Antigravity CLI) or Grok use your phone for you — read the screen, tap, type. Runs on your own plan, open source, no ro…
- [qpst4/XGesture](https://github.com/qpst4/XGesture) ★460 — The ultimate open-source Android gesture & one-hand navigation suite. An all-in-one OHO+ (One Hand Operation+), FooView & Quick Cursor alternative with offline OCR and Shizuku.
- [vmware-clarity/ng-clarity](https://github.com/vmware-clarity/ng-clarity) ★437 — Clarity Angular is a scalable, accessible, customizable, open-source design system built for Angular.
- [toyota-connected/ivi-homescreen](https://github.com/toyota-connected/ivi-homescreen) ★409 — Flutter Linux C++ embedder for desktop and embedded/automotive displays — Wayland, DRM/KMS, EGL, Vulkan (incl. zero-copy dma-buf), and software backends
- [janosh/svelte-widgets](https://github.com/janosh/svelte-widgets) ★389 — Accessible Svelte components, attachments, and Markdown tools for interactive apps and documentation.
- [CMSgov/design-system](https://github.com/CMSgov/design-system) ★376 — Open source design and front-end development resources for creating Section 508 compliant, responsive, and consistent websites.
- [AryaBandhu/jiwa](https://github.com/AryaBandhu/jiwa) ★358 — Just say “Hey Jiwa.” An open-source ChatGPT Skydive alternative for Windows and Mac. Open apps, click buttons and arrange windows by voice in Hindi, English or Hinglish.
- [realchendahuang/tonenote](https://github.com/realchendahuang/tonenote) ★346 — AI-native design system for humans and coding agents.
- [qeude/Defi](https://github.com/qeude/Defi) ★330 — A fast, native scrollable-tiling window manager for macOS, inspired by Niri.
- [public-ui/kolibri](https://github.com/public-ui/kolibri) ★293 — The accessible HTML-Standard
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★262 — Free, open-source macOS dictation and bot-free meeting notes on Apple Silicon, with sub-second local transcription and no subscription.
- [midzer/tobii](https://github.com/midzer/tobii) ★244 — An accessible, open-source lightbox with no dependencies
- [ouestlabs/audio-ui](https://github.com/ouestlabs/audio-ui) ★234 — Audio controls for React: knobs, faders, meters, waveforms, timelines, sequencers and piano rolls, as headless primitives on npm or shadcn/ui components.
- [felix-berlin/astro-breadcrumbs](https://github.com/felix-berlin/astro-breadcrumbs) ★231 — Well configurable breadcrumb component for Astro.js. Create breadcrumbs completely dynamically or specify exactly how they should look.
- [incluud/accessible-astro-dashboard](https://github.com/incluud/accessible-astro-dashboard) ★223 — An Accessible Admin Dashboard Theme for Astro with a login page and a dashboard overview. Includes accessibility features such as landmarks, better focus-outline and skip-links navigation.

## 6. Awesome 系リストへの追加

(なし)

## 取得失敗

(なし)
