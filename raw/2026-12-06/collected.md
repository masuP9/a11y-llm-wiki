# Collected: 2026-11-29 〜 2026-12-06

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#5451](https://github.com/w3c/wcag/pull/5451) Understanding 1.4.5: Rephrase "definition of images of text" sentence  
  merged · PR · @kfranqueiro · 💬1 · Editorial, Understanding, 1.4.5 Images of text
  > This is an alternative approach to #5337 for #5318, based on discussions in a [WCAG 2.x Backlog TF meeting](https://github.com/w3c/wcag/wiki/2026%E2%80%9309%E2%80%9304) and with @iadawn. The current wording doesn't have the most natural flow, and can be seen as ambiguous as to where exactly the note ends. #5337 initially experimented with making a separate dedicated note box, but this appeared hea…
- [w3c/wcag#5479](https://github.com/w3c/wcag/pull/5479) Bump glob from 13.0.6 to 14.0.6  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [glob](https://github.com/isaacs/node-glob) from 13.0.6 to 14.0.6. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/isaacs/node-glob/releases">glob's releases</a>.</em></p> <blockquote> <h2>v14.0.6</h2> <ul> <li><code>ignore</code> patterns lack the braceExpandMax limit applied to <code>pattern</code></li> </ul> <p>Fixes GHSA-qxr8-q827-836c: <a href=…
- [w3c/wcag#5486](https://github.com/w3c/wcag/pull/5486) F72, F99, F49: small fixes to the test procedures  
  opened · PR · @zaccesss · 💬0
  > Three small wording fixes to failure test procedures, each raised by @giacomo-petri. One commit per issue, so any of them can be dropped. - **F72** (closes #5273): removes the first step, "Access a page with ASCII art". It tells the tester how to find a sample, not what to check. The expected result now refers to check #1. - **F99** (closes #5280): the first step said "input" where the success cri…
- [w3c/wcag#5485](https://github.com/w3c/wcag/pull/5485) H2: fix the contradictory test procedure  
  opened · PR · @zaccesss · 💬0
  > Closes #1694. The two steps of the test procedure in [H2](https://www.w3.org/WAI/WCAG22/Techniques/html/H2) contradict each other. Step 1 requires every `img` in the link to have a null `alt`. Step 2 allows a null `alt` or one that supplements the link text. The technique's own second example has a non-empty `alt`, so it fails step 1. This uses the wording @awkawk proposed in the issue, which nobo…
- [w3c/wcag#5484](https://github.com/w3c/wcag/pull/5484) Spell "path-dependent" consistently in F54 and Understanding 2.1.1  
  opened · PR · @zaccesss · 💬0
  > The Keyboard success criterion writes "path-dependent" ([2.1.1](https://www.w3.org/TR/WCAG22/#keyboard): "the input technique (handwriting) requires path-dependent input"). Two informative documents spell it differently. - [`techniques/failures/F54.html`](https://github.com/w3c/wcag/blob/main/techniques/failures/F54.html): "path-dependant pointer movement" becomes "path-dependent pointer movement"…
- [w3c/wcag#5483](https://github.com/w3c/wcag/pull/5483) ARIA27: remove aria-describedby that references a missing id  
  opened · PR · @zaccesss · 💬0
  > The example in [ARIA27](https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA27) has an `aria-describedby` that points at an element which does not exist. ARIA27 shares its progress bar markup with [ARIA25](https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA25). In ARIA25 the progress bar has `aria-describedby="progress-text"` and the example includes the live region `<div id="progress-text">`. ARIA27…
- [w3c/wcag#4717](https://github.com/w3c/wcag/issues/4717) Is iOS's three finger zoom defined as "assistive technology" on native mobile apps?  
  closed · Issue · @kylenowcrylater · 💬20 · Public Comment, Response-Only
- [w3c/wcag#5482](https://github.com/w3c/wcag/issues/5482) [spam]  
  closed · Issue · @RxHealthcare71351 · 💬0
- [w3c/wcag#5480](https://github.com/w3c/wcag/issues/5480) [spam]  
  closed · Issue · @jlghmgh677-netizen · 💬0
- [w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432) Normatively address audio description/no sufficient gaps problem  
  updated · PR · @patrickhlauke · 💬11 · WCAG.next, Normative, WCAG 2.3, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description
- [w3c/wcag#5362](https://github.com/w3c/wcag/pull/5362) Update 1.4.11 Non-text Contrast with additional boundary examples  
  updated · PR · @Blackbaud-MattGregg · 💬10 · Understanding, 1.4.11 Non-text contrast
- [w3c/wcag#5465](https://github.com/w3c/wcag/pull/5465) Fix definitions that should have notes  
  updated · PR · @patrickhlauke · 💬7 · ErratumRaised, Normative, WCAG 2.3
- [w3c/wcag#4658](https://github.com/w3c/wcag/issues/4658) Note on internationalization needed for non-visible text?  
  updated · Issue · @mbgower · 💬6
- [w3c/wcag#5384](https://github.com/w3c/wcag/issues/5384) Target Size: Inline link adjacent to control  
  updated · Issue · @aardrian · 💬6 · 2.5.8 Target Size (Minimum)
- [w3c/wcag#5474](https://github.com/w3c/wcag/issues/5474) 2.2.2 Pause, Stop, Hide - applicability to real-time indicators  
  updated · Issue · @detlevhfischer · 💬5
- [w3c/wcag#4149](https://github.com/w3c/wcag/issues/4149) Definition formating  
  updated · Issue · @alastc · 💬4 · Editorial, ErratumRaised, Normative, Glossary
- [w3c/wcag#5442](https://github.com/w3c/wcag/issues/5442) 2.4.11 Focus not obscured: assessing status messages appearing as a result of user actions  
  updated · Issue · @detlevhfischer · 💬3
- [w3c/wcag#4501](https://github.com/w3c/wcag/issues/4501) Can we get a redirect from WAI pages to the relevant WCAG homepage?  
  updated · Issue · @fstrr · 💬3
- [w3c/wcag#5086](https://github.com/w3c/wcag/issues/5086) Request for <link rel="canonical"> on Understanding docs  
  updated · Issue · @HadleyLuker · 💬3
- [w3c/wcag#2217](https://github.com/w3c/wcag/issues/2217) 6. Glossary: EDIT Image of Text Definition  
  updated · Issue · @BridgesHelpdesk · 💬3 · WCAG 2.0, 1.2: Time-based Media, 1.4.5 Images of text
- [w3c/wcag#5446](https://github.com/w3c/wcag/pull/5446) Expand normative wording for contrast SCs to include text *in* images  
  updated · PR · @patrickhlauke · 💬3 · Normative, 1.4.3 Contrast (Minimum), WCAG 2.3, 1.4.6 Contrast (Enhanced), Substantive
- [w3c/wcag#5470](https://github.com/w3c/wcag/issues/5470) Requesting standardize accessible QR code patterns in WCAG: Require programmatic/non-camera alternatives (e.g., send link via email/SMS, direct URL) for desktop QR flows  
  updated · Issue · @AmruthRaj-David · 💬2
- [w3c/wcag#5471](https://github.com/w3c/wcag/pull/5471) update label in name to address issue 855  
  updated · PR · @fstrr · 💬1 · Understanding, 2.5.3 Label in Name, Substantive
- [w3c/wcag#5447](https://github.com/w3c/wcag/issues/5447) Need a clarification of color requirements for images *with* text  
  updated · Issue · @patrickhlauke · 💬1
- [w3c/wcag#2215](https://github.com/w3c/wcag/issues/2215) 6. Glossary: ADD Definition for “Intentional Text”  
  updated · Issue · @BridgesHelpdesk · 💬1 · WCAG 2.0, 1.2: Time-based Media
- [w3c/wcag#5472](https://github.com/w3c/wcag/issues/5472) [sparez]  
  updated · Issue · @carloscervantes56795-dot · 💬0
- [w3c/wcag3#991](https://github.com/w3c/wcag3/pull/991) Update change-of-focus-notified.md  
  opened · PR · @HelenBurge · 💬3
  > To address issue #897
- [w3c/wcag3#993](https://github.com/w3c/wcag3/pull/993) Experiment with RFC 2119 key words  
  opened · PR · @iadawn · 💬1
  > @netlify /guidelines/#image-alternatives-equivalent
- [w3c/wcag3#995](https://github.com/w3c/wcag3/pull/995) Introduce supplemental requirement for Current location in hierarchical navigation  
  opened · PR · @giacomo-petri · 💬1 · Path: User orientation⹁ layout and structure, P - Location within product review
  > ### Summary This PR introduces a new supplemental requirement "Current location in hierarchical navigation" and refines the existing "Location within product review" assertion. The changes aim to distinguish between objectively testable cases, where content has a defined position within a hierarchical structure, and the broader evaluation of whether and how the user's current location should be co…
- [w3c/wcag3#994](https://github.com/w3c/wcag3/issues/994) Do we need a provision to consider content on second screens  
  opened · Issue · @mraccess77 · 💬1
  > Some experiences may require multiple screens - including a mobile device for the experience. Being able to see multiple screens is a challenge for low vision users and likely and issue for screen reader users as well. As W3C has a second screen group - it might be worth us considering whether we need to consider any 2nd second screen provisions in WCAG 3. Example - which I don't know if they are …
- [w3c/wcag3#996](https://github.com/w3c/wcag3/issues/996) Review the entire WCAG 3 glossary for consistency with the W3C Internationalization Glossary  
  opened · Issue · @murata2makoto · 💬0 · i18n-tracker
  > [The entire WCAG 3 glossary](https://w3c.github.io/wcag3/guidelines/#glossary) should be systematically reviewed for consistency with the [W3C Internationalization Glossary](https://www.w3.org/TR/i18n-glossary/). Where relevant definitions already exist in the Internationalization Glossary, WCAG 3 should reuse or align with them, following the guidance in [Appendix A: How to use this glossary](htt…
- [w3c/wcag3#992](https://github.com/w3c/wcag3/issues/992) Requesting standardize accessible QR code patterns in WCAG: Require programmatic/non-camera alternatives (e.g., send link via email/SMS, direct URL) for desktop QR flows  
  opened · Issue · @AmruthRaj-David · 💬0
  > **Summary** I understand that WCAG is technology-agnostic and has no formal spec dictating how QR codes themselves must work or be designed. However, because desktop-to-mobile QR scan flows are not explicitly specified as a standard pattern in WCAG, websites routinely omit accessible alternatives such as a "Send me the link to my mobile/email" option, a clickable link, or a copyable URL. Because o…
- [w3c/wcag3#990](https://github.com/w3c/wcag3/issues/990) Changing time limits conveyed from supplemental to assertion  
  opened · Issue · @joshuaboele · 💬0 · Path: Errors⹁ task completion and help, P - Time limits conveyed
  > Hi all, Been working on the assertions and supplemental requirements under 2.9.2 and the more I'm working on the issues such as 'no unnecessary time limits' the more I feel like changing 'time limits conveyed' to assertion would be a good step. The other assertions / supplemental requirements require the technologies to have no (unnecessary) time limits and to be adjustable. Wouldn't it make sense…
- [w3c/wcag3#446](https://github.com/w3c/wcag3/issues/446) Multi-step navigation - Clarifications  
  closed · Issue · @giacomo-petri · 💬3 · Path: User orientation⹁ layout and structure, P - All steps listed
- [w3c/wcag3#445](https://github.com/w3c/wcag3/issues/445) Location in multi-step process - Reconsider type/level  
  closed · Issue · @giacomo-petri · 💬2 · Path: User orientation⹁ layout and structure, P - Current step indicated
- [w3c/wcag3#892](https://github.com/w3c/wcag3/issues/892) Provision "All steps listed" should not include redundant programmatic availability requirements  
  closed · Issue · @mcking65 · 💬2 · P - All steps listed
- [w3c/wcag3#987](https://github.com/w3c/wcag3/issues/987) default readable text style characteristics  
  updated · Issue · @lbeaze · 💬7 · i18n, Path: Text and wording
- [w3c/wcag3#430](https://github.com/w3c/wcag3/issues/430) Gap in WCAG: Toast Notifications That Dismiss on Scroll or Focus Change  
  updated · Issue · @goodwitch · 💬6 · Path: User control and prevent harm, P - Change of content notified
- [w3c/wcag3#421](https://github.com/w3c/wcag3/issues/421) Status messages  
  updated · Issue · @md84419 · 💬5 · Path: User control and prevent harm, P - Change of content notified
- [w3c/wcag3#985](https://github.com/w3c/wcag3/issues/985) Focus relevant: Rationale for excluding static/read-only content from the focus order  
  updated · Issue · @ryan-moukhaiber · 💬4
- [w3c/wcag3#984](https://github.com/w3c/wcag3/issues/984) Keyboard focus appearance: removing the focus indicator without a replacement meets every core requirement. Is that intended?  
  updated · Issue · @kinti · 💬3
- [w3c/wcag3#701](https://github.com/w3c/wcag3/pull/701) Multi-step process provisions  
  updated · PR · @giacomo-petri · 💬2 · Management: Approved for Merge
- [w3c/wcag3#896](https://github.com/w3c/wcag3/pull/896) Revise provision "Change of content notified" to reference term "programmatically detectable" instead of the term "programmatically"  
  updated · PR · @mcking65 · 💬2 · P - Change of content notified
- [w3c/wcag3#928](https://github.com/w3c/wcag3/issues/928) COGA support for non-verbal cues identified in captions  
  updated · Issue · @lseeman · 💬1 · coga, P - Non-verbal cues identified in captions
- [w3c/wcag3#980](https://github.com/w3c/wcag3/pull/980) Adding the criteria for requirements  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#808](https://github.com/w3c/wcag3/issues/808) Target size and target spacing not mentioned in WCAG 3  
  updated · Issue · @julierawe · 💬1 · coga, Path: Input and focus⹁ interactive components, P - Target Size
- [w3c/wcag3#969](https://github.com/w3c/wcag3/pull/969) Removing provision - Virtual cursor supported  
  updated · PR · @alastc · 💬1 · Management: Approved for Merge
- [w3c/wcag3#897](https://github.com/w3c/wcag3/issues/897) The intent of using term "programmatically" in provision "Change of focus notified" is not clear  
  updated · Issue · @mcking65 · 💬1 · P - Change of focus notified
- [w3c/wcag2ict#1012](https://github.com/w3c/wcag2ict/pull/1012) [Editorial] SC numbers in front of names for commentary on closed  
  merged · PR · @daniel-montalvo · 💬2
  > Closes #900
- [w3c/wcag2ict#1013](https://github.com/w3c/wcag2ict/pull/1013) Editorial - move SC problematic 1.3.6 from Level A into Level AAA section  
  merged · PR · @pday1 · 💬1
  > SC problematic for closed had 1.3.6 in the wrong section.
- [w3c/wcag2ict#1014](https://github.com/w3c/wcag2ict/issues/1014) Project task - list of changes for AG WG publication  
  opened · Issue · @pday1 · 💬2
  > Put together a list of changes as a result of the AG WG review one sentence per each change, point to original issue, Then use this in email to AG WG
- [w3c/wcag2ict#900](https://github.com/w3c/wcag2ict/issues/900) AG WG Review: Document structure change with level AAA in separate section - WCAG2ICT guidance  
  closed · Issue · @pday1 · 💬4 · Editorial, Please Review
- [w3c/wcag2ict#918](https://github.com/w3c/wcag2ict/issues/918) Amend wording in accessible authentication about other legal requirements being judged as taking precedence over accessibility requirements  
  updated · Issue · @daniel-montalvo · 💬6
- [w3c/wcag2ict#577](https://github.com/w3c/wcag2ict/issues/577) Project task: Remove editor's notes before finalizing WCAG2ICT Note  
  updated · Issue · @maryjom · 💬0 · Project task
- [act-rules/act-rules.github.io#2413](https://github.com/act-rules/act-rules.github.io/pull/2413) [kb1m8s] Failed example 5 does not fail the rule  
  merged · PR · @giacomo-petri · 💬2 · Rule Update, Review Call 1 week
  > In [ARIA global properties not used where prohibited](https://www.w3.org/WAI/standards-guidelines/act/rules/kb1m8s/proposed/), [Failed example 5](https://www.w3.org/WAI/content-assets/wcag-act-rules/testcases/kb1m8s/c4a2fe12d5a48f7ace66475d3791e051ddefa807.html) does not violate the rule. [aria-brailleroledescription](https://w3c.github.io/aria/#aria-brailleroledescription) is not prohibited for e…
- [act-rules/act-rules.github.io#2480](https://github.com/act-rules/act-rules.github.io/pull/2480) Bump cross-spawn from 7.0.6 to 7.1.2  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [cross-spawn](https://github.com/moxystudio/node-cross-spawn) from 7.0.6 to 7.1.2. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/moxystudio/node-cross-spawn/releases">cross-spawn's releases</a>.</em></p> <blockquote> <h2>v7.1.2</h2> <h2>Bug fixes</h2> <ul> <li><strong>Batch files found in <code>PATH</code> see their own directory again</strong> (<…
- [act-rules/act-rules.github.io#2425](https://github.com/act-rules/act-rules.github.io/pull/2425) ACT 2.4.6 Heading descriptive rule update  
  updated · PR · @grifare · 💬10
- [act-rules/act-rules.github.io#2185](https://github.com/act-rules/act-rules.github.io/pull/2185) Boundary / Verbose examples  
  updated · PR · @Jym77 · 💬10 · Should we proceed?
- [act-rules/act-rules.github.io#2167](https://github.com/act-rules/act-rules.github.io/pull/2167) Target size minimum  
  updated · PR · @Jym77 · 💬7 · Rule, Blocked
- [act-rules/act-rules.github.io#2445](https://github.com/act-rules/act-rules.github.io/pull/2445) Create content-present-reflow-sc9kkf  
  updated · PR · @WilcoFiers · 💬5 · Rule
- [act-rules/act-rules.github.io#2341](https://github.com/act-rules/act-rules.github.io/pull/2341) Update programmatically-determined-link-context.md  
  updated · PR · @sujisreerama · 💬4
- [act-rules/act-rules.github.io#2455](https://github.com/act-rules/act-rules.github.io/pull/2455) Update rule ff89c9 (AKA the "context role rule" AKA the "parent role rule") to ARIA 1.3   
  updated · PR · @dan-tripp-siteimprove · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2466](https://github.com/act-rules/act-rules.github.io/pull/2466) Update role-required-states-and-properties per ARIA 1.3  
  updated · PR · @shunguoy · 💬3 · Rule, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2473](https://github.com/act-rules/act-rules.github.io/issues/2473) Adapting ACT implementations for AI-based tools  
  updated · Issue · @WilcoFiers · 💬3 · Agenda item, Discussion
- [act-rules/act-rules.github.io#2474](https://github.com/act-rules/act-rules.github.io/pull/2474) Add AI contribution policy  
  updated · PR · @WilcoFiers · 💬2 · Review call 2 weeks
- [act-rules/act-rules.github.io#2476](https://github.com/act-rules/act-rules.github.io/pull/2476) Document the Working Group approval process (AGWG and ARIA WG)  
  updated · PR · @WilcoFiers · 💬1

### COGA TF

- [w3c/coga#394](https://github.com/w3c/coga/issues/394) [WCAG3] User needs for "Visual non-verbal cues identified in captions" provision  
  updated · Issue · @MakotoUeki · 💬3

### ARIA WG

- [w3c/aria#2914](https://github.com/w3c/aria/pull/2914) Editorial: Security considerations (from 2869)  
  merged · PR · @daniel-montalvo · 💬9 · spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2914--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2914--wai-aria.netlify.app%2Findex.html) This PR recreates the part of #2869 that dealt with the security feedback provided b…
- [w3c/aria#2975](https://github.com/w3c/aria/pull/2975) Editorial: Correct the completeness condition for implicit aria-setsize  
  merged · PR · @JinDX · 💬4 · spec:aria
  > Clarify that authors must set `aria-setsize` when only part of the set is present. The user agent needs the full set to infer its size.
- [w3c/aria#2973](https://github.com/w3c/aria/pull/2973) editorial: Remove the live-region-only restriction from the aria-errormessage note  
  merged · PR · @JinDX · 💬4 · editorial, Agenda, spec:aria
  > Remove the live-region-only claim from the `aria-errormessage` note because roles such as `textbox` also support the property.
- [w3c/aria#2991](https://github.com/w3c/aria/pull/2991) HTML-AAM: update ATK mappings for date, datetime-local, month and week inputs  
  merged · PR · @stalgiag · 💬3 · spec:html-aam
  > In wpt CI, Chrome and Firefox both expose `date` and `datetime-local` inputs as `ATSPI_ROLE_DATE_EDITOR`, not `ATSPI_ROLE_CALENDAR` ([date](https://staging.wpt.fyi/results/html-aam/aamtests/element/input_date.py?label=pr_head&max-count=1&pr=65050), [datetime-local](https://staging.wpt.fyi/results/html-aam/aamtests/element/input_datetime_local.py?label=pr_head&max-count=1&pr=65050)) so this PR maps…
- [w3c/aria#2995](https://github.com/w3c/aria/pull/2995) clarification: image role must be named  
  merged · PR · @pkra · 💬2 · clarification, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2995--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2995--wai-aria.netlify.app%2Findex.html) Revises very old language to avoid the misreading as a conditional statement (which …
- [w3c/aria#2993](https://github.com/w3c/aria/pull/2993) Editorial: fix typo in event name  
  merged · PR · @spectranaut · 💬2 · spec:core-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-2993--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2993--wai-aria.netlify.app%2Fcore-aam%2Findex.html)
- [w3c/aria#3000](https://github.com/w3c/aria/pull/3000) editorial: align option parent role terminology  
  opened · PR · @NginxL · 💬1 · spec:aria
  > ## Summary Use the linked term **accessibility parent** in the `option` role's required parent roles row, matching the other role characteristic tables and the existing prose. Fixes #2997. This is an editorial terminology alignment, not a normative change to the role relationship. ## Checks - Confirmed the stale `with parent` wording was present at `index.html:7286` on the current default branch. …
- [w3c/aria#2999](https://github.com/w3c/aria/issues/2999) Implicit cell role mapping for the th element  
  opened · Issue · @giacomo-petri · 💬0 · spec:html-aam
  > The [ARIA in HTML](https://w3c.github.io/html-aria/#el-th) spec defines that a th element may have an implicit cell, columnheader or rowheader role, depending on its context. This is supported by [HTML-AAM](https://www.w3.org/TR/html-aam-1.0/#el-th). However, this mapping does not appear to be reflected in current browser accessibility tree implementations. In practice, browsers seem to consistent…
- [w3c/aria#2998](https://github.com/w3c/aria/issues/2998) §5.4: does an ARIA attribute set to its explicit default "undefined" count as a global state or property?  
  opened · Issue · @karlgroves · 💬0
  > §5.4 ignores `role="none"`/`"presentation"` on an element that has "global WAI-ARIA states or properties". §8.6 says user agents SHOULD treat an attribute with a value of `""` as absent. Neither says what an attribute explicitly set to its own defined default, `"undefined"`, means for §5.4. Engines split **by attribute**, not by reading, measured 2026-11-27 on `<h2>` and `<main>` (Chromium 153, Fi…
- [w3c/aria#2997](https://github.com/w3c/aria/issues/2997) option: "group with parent listbox" should say "accessibility parent"  
  opened · Issue · @Pryzmastudio · 💬0
  > # Describe the change In the `option` role, the "Required Accessibility Parent Roles" row reads: > `group` with parent `listbox` Every other row of this kind uses the linked term "accessibility parent": - `menuitem`, `menuitemcheckbox`, `menuitemradio`: `group` with accessibility parent `menu`, `group` with accessibility parent `menubar` - `treeitem`: `group` with accessibility parent `treeitem` `…
- [w3c/aria#2203](https://github.com/w3c/aria/pull/2203) [core-aam PR 117] Generic Role Section  
  closed · PR · @pkra · 💬4 · spec:core-aam
- [w3c/aria#2863](https://github.com/w3c/aria/pull/2863) Update a:not([href]) to map to link role  
  updated · PR · @lolaodelola · 💬20 · spec:html-aam
- [w3c/aria#2483](https://github.com/w3c/aria/pull/2483) Clarify Accessibility Parent-Child Relationships for menu, group, and menuitem  
  updated · PR · @giacomo-petri · 💬19 · Agenda, deep-dive, clarification, spec:aria
- [w3c/aria#2828](https://github.com/w3c/aria/issues/2828) Add explicit language and direction metadata to `AriaNotificationOptions`  
  updated · Issue · @xfq · 💬18 · i18n-needs-resolution
- [w3c/aria#2223](https://github.com/w3c/aria/pull/2223) [html-aam PR 395] add validity IDL  
  updated · PR · @pkra · 💬13 · spec:html-aam
- [w3c/aria#2856](https://github.com/w3c/aria/issues/2856) interactive elements contained in button?  
  updated · Issue · @spectranaut · 💬13 · F2FCandidate
- [w3c/aria#2670](https://github.com/w3c/aria/pull/2670) Change tooltip to name prohibited  
  updated · PR · @scottaohara · 💬11 · spec:aria
- [w3c/aria#2862](https://github.com/w3c/aria/pull/2862) Editorial: I18n considerations for translatable attributes  
  updated · PR · @daniel-montalvo · 💬10 · editorial, i18n-needs-resolution, spec:aria
- [w3c/aria#2910](https://github.com/w3c/aria/issues/2910) Should we add constraints to radiogroup children...?  
  updated · Issue · @spectranaut · 💬10
- [w3c/aria#2919](https://github.com/w3c/aria/pull/2919) Clarify setSize and posinSet calculation for radios  
  updated · PR · @spectranaut · 💬9 · spec:core-aam, spec:html-aam
- [w3c/aria#2930](https://github.com/w3c/aria/issues/2930) Clarify "Allowed Accessibility Child Roles"  
  updated · Issue · @gsnedders · 💬9
- [w3c/aria#2904](https://github.com/w3c/aria/issues/2904) review use of "label" (as a standalone word)  
  updated · Issue · @pkra · 💬9 · editorial, Agenda
- [w3c/aria#2976](https://github.com/w3c/aria/pull/2976) Include the minimum in aria-valuenow midpoint fallbacks  
  updated · PR · @JinDX · 💬7 · spec:aria
- [w3c/aria#2990](https://github.com/w3c/aria/pull/2990) clarification: role none prohibits global ARIA attributes  
  updated · PR · @pkra · 💬6 · clarification, spec:aria
- [w3c/aria#2965](https://github.com/w3c/aria/pull/2965) Prohibit aria-checked and aria-selected from both being used on option  
  updated · PR · @spectranaut · 💬5 · waiting for implementations, spec:core-aam, spec:aria
- [w3c/aria#1877](https://github.com/w3c/aria/issues/1877) Meta: tooling is not strict  
  updated · Issue · @annevk · 💬5 · editorial
- [w3c/aria#2958](https://github.com/w3c/aria/pull/2958) Editorial: updates to intro sections  
  updated · PR · @daniel-montalvo · 💬5 · editorial, spec:aria
- [w3c/aria#2838](https://github.com/w3c/aria/pull/2838) Clarify case-insensitive treatment of ARIA roles  
  updated · PR · @rahimabdi · 💬5 · clarification, spec:aria
- [w3c/aria#2980](https://github.com/w3c/aria/pull/2980) chore: Resolve ARIA and AccName links in Core AAM CRD builds merge when aria 1.3 is CR  
  updated · PR · @JinDX · 💬5 · spec:core-aam
- [w3c/aria#2963](https://github.com/w3c/aria/pull/2963) Editorial: Sentence case for core-aam  
  updated · PR · @daniel-montalvo · 💬4 · spec:core-aam
- [w3c/aria#2617](https://github.com/w3c/aria/pull/2617) Add interestfor attribute related mappings  
  updated · PR · @mfreed7 · 💬4 · spec:html-aam
- [w3c/aria#2959](https://github.com/w3c/aria/pull/2959) Editorial: Improve clarity and structure of "Rich Internet Application Accessibility" section  
  updated · PR · @tamsinewing555 · 💬4 · spec:aria
- [w3c/aria#2981](https://github.com/w3c/aria/pull/2981) Editorial: Update Core-AAM changelog  
  updated · PR · @daniel-montalvo · 💬3 · spec:core-aam
- [w3c/aria#2984](https://github.com/w3c/aria/pull/2984) HTML-AAM: map target attribute to link-target object attribute for IA2 and ATK  
  updated · PR · @KateZhaoTR · 💬3 · needs-automated-test, spec:html-aam
- [w3c/aria#2890](https://github.com/w3c/aria/issues/2890) Specify browser structure outside of web content in accessibility APIs?  
  updated · Issue · @spectranaut · 💬1 · Agenda
- [w3c/aria#2926](https://github.com/w3c/aria/issues/2926) role="time" lacks disambiguation (time vs. date vs. duration) for platform TTS APIs  
  updated · Issue · @dtsengchromium · 💬1 · Agenda
- [w3c/aria-practices#3515](https://github.com/w3c/aria-practices/pull/3515) Infrastructure: Bump cross-spawn from 7.0.6 to 7.1.2  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [cross-spawn](https://github.com/moxystudio/node-cross-spawn) from 7.0.6 to 7.1.2. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/moxystudio/node-cross-spawn/releases">cross-spawn's releases</a>.</em></p> <blockquote> <h2>v7.1.2</h2> <h2>Bug fixes</h2> <ul> <li><strong>Batch files found in <code>PATH</code> see their own directory again</strong> (<…
- [w3c/aria-practices#3514](https://github.com/w3c/aria-practices/pull/3514) Infrastructure: Bump minimatch from 9.0.5 to 9.0.9  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [minimatch](https://github.com/isaacs/minimatch) from 9.0.5 to 9.0.9. <details> <summary>Commits</summary> <ul> <li><a href="https://github.com/isaacs/minimatch/commit/8a10e473e2e0ff03c2d4de308f257093af2bce21"><code>8a10e47</code></a> 9.0.9</li> <li><a href="https://github.com/isaacs/minimatch/commit/c6f180636cebd4de2f9af7ef29ca4c9bf2eeef02"><code>c6f1806</code></a> brace-expansion@2</li> <l…
- [w3c/aria-practices#3513](https://github.com/w3c/aria-practices/pull/3513) Treegrid Example: Let Enter activate a focused link  
  opened · PR · @zaccesss · 💬0
  > Resolves #1128. In the [Treegrid Email Inbox Example](https://www.w3.org/WAI/ARIA/apg/patterns/treegrid/examples/treegrid-1/), pressing <kbd>Enter</kbd> while an email link has focus does nothing. The example's own keyboard table says Enter "performs default action associated with row or cell that has focus, e.g. opens message or navigate to link". **Cause.** `onKeyDown` in [`treegrid-1.js`](https…
- [w3c/aria-practices#3512](https://github.com/w3c/aria-practices/pull/3512) Fix arrow navigation past collapsed treeview branches  
  opened · PR · @srithangade · 💬0
  > Fixes #2544. The navigation treeview checked only a treeitem's immediate parent when deciding whether the item was visible. If a deeper ancestor was collapsed while its descendant remained expanded, ArrowDown could try to focus a hidden item. The fix checks every ancestor and preserves each descendant's expansion state. The regression expands About and Facts, collapses About, and verifies that Arr…
- [w3c/aria-practices#3511](https://github.com/w3c/aria-practices/pull/3511) Infrastructure: Bump geckodriver from 5.0.0 to 8.0.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [geckodriver](https://github.com/webdriverio/driver/tree/HEAD/packages/node-geckodriver) from 5.0.0 to 8.0.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/webdriverio/driver/releases">geckodriver's releases</a>.</em></p> <blockquote> <h2>Release 8.0.0</h2> <h2><a href="https://github.com/webdriverio/driver/compare/geckodriver%407.0.0...geckodrive…
- [w3c/aria-practices#3510](https://github.com/w3c/aria-practices/pull/3510) Infrastructure: Bump @babel/core from 7.28.0 to 8.1.4  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [@babel/core](https://github.com/babel/babel/tree/HEAD/packages/babel-core) from 7.28.0 to 8.1.4. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/babel/babel/releases">@​babel/core's releases</a>.</em></p> <blockquote> <h2>v8.1.4 (2026-11-27)</h2> <h4>:bug: Bug Fix</h4> <ul> <li><code>babel-plugin-transform-typescript</code> <ul> <li><a href="https:…
- [w3c/aria-practices#3509](https://github.com/w3c/aria-practices/pull/3509) Infrastructure: Bump node-html-parser from 5.2.0 to 9.0.7  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [node-html-parser](https://github.com/taoqf/node-fast-html-parser) from 5.2.0 to 9.0.7. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/taoqf/node-fast-html-parser/releases">node-html-parser's releases</a>.</em></p> <blockquote> <h2>v7.1.0</h2> <h2><a href="https://github.com/taoqf/node-fast-html-parser/compare/v7.0.2...v7.1.0">7.1.0</a> (2026-03-03…
- [w3c/aria-practices#3508](https://github.com/w3c/aria-practices/pull/3508) Infrastructure: Bump @octokit/rest from 18.12.0 to 22.0.1  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [@octokit/rest](https://github.com/octokit/rest.js) from 18.12.0 to 22.0.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/octokit/rest.js/releases">@​octokit/rest's releases</a>.</em></p> <blockquote> <h2>v22.0.1</h2> <h2><a href="https://github.com/octokit/rest.js/compare/v22.0.0...v22.0.1">22.0.1</a> (2025-10-31)</h2> <h3>Bug Fixes</h3> <ul> <li…
- [w3c/aria-practices#3507](https://github.com/w3c/aria-practices/pull/3507) Infrastructure: Bump glob from 8.1.0 to 14.0.6  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [glob](https://github.com/isaacs/node-glob) from 8.1.0 to 14.0.6. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/isaacs/node-glob/releases">glob's releases</a>.</em></p> <blockquote> <h2>v14.0.6</h2> <ul> <li><code>ignore</code> patterns lack the braceExpandMax limit applied to <code>pattern</code></li> </ul> <p>Fixes GHSA-qxr8-q827-836c: <a href="…
- [w3c/aria-practices#3506](https://github.com/w3c/aria-practices/pull/3506) Infrastructure: Bump vnu-jar from 24.10.17 to 26.11.28  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [vnu-jar](https://github.com/validator/validator) from 24.10.17 to 26.11.28. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/validator/validator/releases">vnu-jar's releases</a>.</em></p> <blockquote> <h2>latest</h2> <blockquote> <p>[!IMPORTANT] <strong>The <a href="https://github.com/validator/validator/releases/tag/latest">release named <em>“lates…
- [w3c/aria-practices#3505](https://github.com/w3c/aria-practices/pull/3505) Infrastructure: Bump eslint from 9.31.0 to 10.16.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [eslint](https://github.com/eslint/eslint) from 9.31.0 to 10.16.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/eslint/eslint/releases">eslint's releases</a>.</em></p> <blockquote> <h2>v10.16.0</h2> <h2>Features</h2> <ul> <li><a href="https://github.com/eslint/eslint/commit/7fff57a48b472ca12981997cd57bbb381feb970c"><code>7fff57a</code></a> feat: …
- [w3c/aria-practices#3504](https://github.com/w3c/aria-practices/pull/3504) Infrastructure: Bump eslint-plugin-ava from 15.1.0 to 18.0.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [eslint-plugin-ava](https://github.com/avajs/eslint-plugin-ava) from 15.1.0 to 18.0.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/avajs/eslint-plugin-ava/releases">eslint-plugin-ava's releases</a>.</em></p> <blockquote> <h2>v18.0.0</h2> <h3>Breaking</h3> <ul> <li>Add explicit <code>meta.languages</code> to each rule (<a href="https://redirect.g…
- [w3c/aria-practices#3503](https://github.com/w3c/aria-practices/pull/3503) Infrastructure: Bump cspell from 8.17.5 to 10.6.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [cspell](https://github.com/streetsidesoftware/cspell/tree/HEAD/packages/cspell) from 8.17.5 to 10.6.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/streetsidesoftware/cspell/releases">cspell's releases</a>.</em></p> <blockquote> <h2>v10.6.0</h2> <h2>Features</h2> <h3>feat: Make <code>--config</code> replace the configuration files where cspell r…
- [w3c/aria-practices#3502](https://github.com/w3c/aria-practices/pull/3502) Infrastructure: Bump lint-staged from 15.5.0 to 17.6.3  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [lint-staged](https://github.com/lint-staged/lint-staged) from 15.5.0 to 17.6.3. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/lint-staged/lint-staged/releases">lint-staged's releases</a>.</em></p> <blockquote> <h2>v17.6.3</h2> <h3>Patch Changes</h3> <ul> <li> <p><a href="https://redirect.github.com/lint-staged/lint-staged/pull/1873">#1873</a> <a …
- [w3c/aria-practices#3501](https://github.com/w3c/aria-practices/pull/3501) Infrastructure: Bump stylelint-config-standard from 36.0.1 to 41.1.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [stylelint-config-standard](https://github.com/stylelint/stylelint-config-standard) from 36.0.1 to 41.1.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/stylelint/stylelint-config-standard/releases">stylelint-config-standard's releases</a>.</em></p> <blockquote> <h2>41.1.0</h2> <ul> <li>Added: TypeScript types.</li> </ul> <h2>41.0.0</h2> <ul> <li>…
- [w3c/aria-practices#3500](https://github.com/w3c/aria-practices/pull/3500) Infrastructure: Bump ava from 6.4.1 to 8.5.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [ava](https://github.com/avajs/ava) from 6.4.1 to 8.5.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/avajs/ava/releases">ava's releases</a>.</em></p> <blockquote> <h2>v8.5.0</h2> <h2>What's Changed</h2> <ul> <li> <p>Handle worker thread arguments that Node.js rejects by <a href="https://github.com/novemberborn"><code>@​novemberborn</code></a> in…
- [w3c/aria-practices#3499](https://github.com/w3c/aria-practices/pull/3499) Infrastructure: Bump stylelint from 16.22.0 to 18.1.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [stylelint](https://github.com/stylelint/stylelint) from 16.22.0 to 18.1.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/stylelint/stylelint/releases">stylelint's releases</a>.</em></p> <blockquote> <h2>18.1.0</h2> <p>It runs the rules in multiple passes when autofixing so that fixes no longer introduce new problems, and it fixes 14 other bugs.</…
- [w3c/aria-practices#3498](https://github.com/w3c/aria-practices/pull/3498) Infrastructure: Bump dotenv from 16.5.0 to 18.0.10  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [dotenv](https://github.com/motdotla/dotenv) from 16.5.0 to 18.0.10. <details> <summary>Changelog</summary> <p><em>Sourced from <a href="https://github.com/motdotla/dotenv/blob/master/CHANGELOG.md">dotenv's changelog</a>.</em></p> <blockquote> <h2><a href="https://github.com/motdotla/dotenv/compare/v18.0.9...v18.0.10">18.0.10</a> (2026-11-08)</h2> <h3>Changed</h3> <ul> <li>Fix dotenv.parse i…
- [w3c/aria-practices#3497](https://github.com/w3c/aria-practices/pull/3497) Infrastructure: Bump @babel/eslint-parser from 7.28.0 to 8.1.2  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [@babel/eslint-parser](https://github.com/babel/babel/tree/HEAD/eslint/babel-eslint-parser) from 7.28.0 to 8.1.2. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/babel/babel/releases">@​babel/eslint-parser's releases</a>.</em></p> <blockquote> <h2>v8.1.2 (2026-11-11)</h2> <h4>:eyeglasses: Spec Compliance</h4> <ul> <li><code>babel-parser</code> <ul> …
- [w3c/aria-practices#3496](https://github.com/w3c/aria-practices/pull/3496) Infrastructure: Bump globals from 16.3.0 to 17.14.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [globals](https://github.com/sindresorhus/globals) from 16.3.0 to 17.14.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/sindresorhus/globals/releases">globals's releases</a>.</em></p> <blockquote> <h2>v17.14.0</h2> <ul> <li>Update globals (2026-11-01) (<a href="https://redirect.github.com/sindresorhus/globals/issues/355">#355</a>) 7abfb5d</li> </…
- [w3c/aria-practices#3495](https://github.com/w3c/aria-practices/pull/3495) Infrastructure: Bump eslint-plugin-jsdoc from 50.6.17 to 65.6.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [eslint-plugin-jsdoc](https://github.com/gajus/eslint-plugin-jsdoc) from 50.6.17 to 65.6.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/gajus/eslint-plugin-jsdoc/releases">eslint-plugin-jsdoc's releases</a>.</em></p> <blockquote> <h2>v65.6.0</h2> <h1><a href="https://github.com/gajus/eslint-plugin-jsdoc/compare/v65.5.7...v65.6.0">65.6.0</a> (202…
- [w3c/aria-practices#3494](https://github.com/w3c/aria-practices/pull/3494) Infrastructure: Bump the dependencies group with 7 updates  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps the dependencies group with 7 updates: | Package | From | To | | --- | --- | --- | | [cheerio](https://github.com/cheeriojs/cheerio) | `1.1.2` | `1.2.0` | | [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier) | `10.1.8` | `10.1.9` | | [eslint-plugin-html](https://github.com/BenoitZugmeyer/eslint-plugin-html) | `8.1.3` | `8.2.1` | | [htmlhint](https://github.com/htmlh…
- [w3c/aria-practices#3207](https://github.com/w3c/aria-practices/pull/3207) Infrastructure: Bump node-html-parser from 5.2.0 to 7.0.1  
  closed · PR · @dependabot[bot] · 💬4 · dependencies, javascript
- [w3c/aria-practices#3326](https://github.com/w3c/aria-practices/pull/3326) Infrastructure: Bump cspell from 8.17.5 to 9.2.0  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-practices#3323](https://github.com/w3c/aria-practices/pull/3323) Infrastructure: Bump lint-staged from 15.5.0 to 16.1.2  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-practices#3324](https://github.com/w3c/aria-practices/pull/3324) Infrastructure: Bump stylelint-config-standard from 36.0.1 to 39.0.0  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-practices#3325](https://github.com/w3c/aria-practices/pull/3325) Infrastructure: Bump dotenv from 16.5.0 to 17.2.1  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-practices#3327](https://github.com/w3c/aria-practices/pull/3327) Infrastructure: Bump eslint-plugin-jsdoc from 50.6.17 to 52.0.2  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-practices#3280](https://github.com/w3c/aria-practices/pull/3280) Infrastructure: Bump @octokit/rest from 18.12.0 to 22.0.0  
  closed · PR · @dependabot[bot] · 💬1 · dependencies, javascript
- [w3c/aria-practices#3322](https://github.com/w3c/aria-practices/pull/3322) Infrastructure: Bump glob from 8.1.0 to 11.0.3  
  closed · PR · @dependabot[bot] · 💬1 · dependencies, javascript
- [w3c/aria-practices#2991](https://github.com/w3c/aria-practices/pull/2991) Add Practice Page for Supporting Color Contrast Settings  
  updated · PR · @mcking65 · 💬71
- [w3c/aria-practices#3462](https://github.com/w3c/aria-practices/pull/3462) Update `wai-` workflows  
  updated · PR · @remibetin · 💬8
- [w3c/aria-practices#3458](https://github.com/w3c/aria-practices/issues/3458) Netlify prerendering now deprecated, why do we need it?  
  updated · Issue · @daniel-montalvo · 💬6 · Infrastructure
- [w3c/aria-practices#3436](https://github.com/w3c/aria-practices/pull/3436) Updated information for an aside element to define a complementary landmark  
  updated · PR · @jongund · 💬5
- [w3c/aria-practices#2544](https://github.com/w3c/aria-practices/issues/2544) Navigation Treeview Example - Keyboard navigation breaks when a node is collapsed with expanded children  
  updated · Issue · @casselc · 💬4 · bug, help wanted, Example Page
- [w3c/aria-practices#3493](https://github.com/w3c/aria-practices/pull/3493) Generate PR previews directly from this repository  
  updated · PR · @remibetin · 💬0
- [w3c/core-aam#273](https://github.com/w3c/core-aam/issues/273) Do we need to add a place for IDL attribute value in *-aam tables  
  closed · Issue · @cookiecrook · 💬1 · agenda, editorial
- [w3c/core-aam#270](https://github.com/w3c/core-aam/issues/270) aria-checked on option: how to expose in AX API?  
  updated · Issue · @spectranaut · 💬8
- [w3c/html-aam#623](https://github.com/w3c/html-aam/issues/623) Round 2 - Check mappings and a11y of HTMLButtonElement's declarative scroll commands  
  opened · Issue · @mcking65 · 💬3 · Agenda
  > A new version of the [proposal for declarative scroll buttons](https://github.com/davidsgrogan/scroll-buttons#proposal-add-declarative-scroll-commands-to-htmlbuttonelement) is ready for review by the ARIA WG. On [February 26](https://www.w3.org/2026/02/26-aria-minutes.html#3f2c) and [March 19](https://www.w3.org/2026/03/19-aria-minutes.html#353a), the ARIA WG discussed the previous [Explainer: add…
- [w3c/html-aam#624](https://github.com/w3c/html-aam/issues/624) input type=image: §4.1.3's name computation omits the `value` that §3.6.158 maps as the label  
  opened · Issue · @karlgroves · 💬0
  > §4.1.3 (`input type="image"` accessible name computation) lists `aria-labelledby`, `aria-label`, the label, `alt`, `title` and an implementation-defined string, with no `value` step. §3.6.158 (`value`, `input type=image`) says: "If specified, and the input in the image state has no alt attribute specified, then the value of the attribute will be the host language label used in the accessible name …
- [w3c/html-aam#600](https://github.com/w3c/html-aam/issues/600) check mappings and a11y of HTMLButtonElement's declarative scroll commands  
  closed · Issue · @davidsgrogan · 💬4
- [w3c/html-aam#598](https://github.com/w3c/html-aam/issues/598) posinset/setsize for radiogroups  
  updated · Issue · @slender789 · 💬21 · deep-dive
- [w3c/html-aam#618](https://github.com/w3c/html-aam/issues/618) Add Proposed Video Poster Element to HTML Accessibility API Mappings  
  updated · Issue · @scottjehl · 💬4
- [w3c/html-aam#612](https://github.com/w3c/html-aam/issues/612) Specify children of input date?  
  updated · Issue · @spectranaut · 💬3 · Agenda
- [w3c/html-aam#602](https://github.com/w3c/html-aam/issues/602) Restore `rb` and `rtc`  
  updated · Issue · @frivoal · 💬2
- [w3c/html-aam#616](https://github.com/w3c/html-aam/issues/616) Clarify mapping of multiple on <select multiple size="1"> (rendered as a drop-down box)  
  updated · Issue · @dtsengchromium · 💬2
- [w3c/html-aam#617](https://github.com/w3c/html-aam/issues/617) Consider mapping the form attribute on form-associated elements to a relationship  
  updated · Issue · @dtsengchromium · 💬1
- [w3c/svg-aam#58](https://github.com/w3c/svg-aam/issues/58) Should adding a focus event listener to an svg element make it focusable?  
  opened · Issue · @pkra · 💬0
  > I'm not sure where to file this - apologies if there's a better place. A while back I ran into a very old chrome bug https://issues.chromium.org/issues/41150362. The thread includes the following concern > The inconsistency in handling focus events on SVG elements versus HTML elements is not nice. But removing this behavior all together is not without risk, because web authors might be relying on …
- [w3c/html-aria#617](https://github.com/w3c/html-aria/pull/617) Forbid mixing of ARIA and native HTML radios in a role=radiogroup  
  opened · PR · @spectranaut · 💬1
  > --- labels: needs implementation commitment, needs changelog entry --- The ARIA specifications have never been clear about how to calculate and expose the index of a radio, and that is fixed with with PR against Core-AAM and HTML-AAM: https://github.com/w3c/aria/pull/2919 Additionally, after discussion in https://github.com/w3c/html-aam/issues/598 and an ARIA deep dive meeting ([meeting notes](htt…
- [w3c/aria-at#1419](https://github.com/w3c-cg/aria-at/pull/1419) Add HTML Anchor Element with href Test Plan  
  merged · PR · @mehm8128 · 💬2
  > [Preview Tests](https://deploy-preview-1419--aria-at.netlify.app) Add a new test plan for an HTML `a` element with the `href` attribute (`tests/html/href-a`), modeled on the HTML button and disabled button test plans. ## Tests | Test | Setup | Assertions | |---|---|---| | Navigate forwards to a link | focus on the link before | role `link`, name "W3C website" | | Navigate backwards to a link | foc…
- [w3c/aria-at#1428](https://github.com/w3c-cg/aria-at/pull/1428) Bump cross-spawn from 7.0.6 to 7.1.2  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [cross-spawn](https://github.com/moxystudio/node-cross-spawn) from 7.0.6 to 7.1.2. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/moxystudio/node-cross-spawn/releases">cross-spawn's releases</a>.</em></p> <blockquote> <h2>v7.1.2</h2> <h2>Bug fixes</h2> <ul> <li><strong>Batch files found in <code>PATH</code> see their own directory again</strong> (<…
- [w3c/aria-at#1424](https://github.com/w3c-cg/aria-at/pull/1424) Bump the dependencies group across 1 directory with 6 updates  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > [Preview Tests](https://deploy-preview-1424--aria-at.netlify.app) Bumps the dependencies group with 6 updates in the / directory: | Package | From | To | | --- | --- | --- | | [csv-parser](https://github.com/mafintosh/csv-parser) | `3.2.0` | `3.2.1` | | [fs-extra](https://github.com/jprichardson/node-fs-extra) | `11.3.2` | `11.4.1` | | [rimraf](https://github.com/isaacs/rimraf) | `6.0.1` | `6.1.4`…
- [w3c/aria-at#1427](https://github.com/w3c-cg/aria-at/issues/1427) Investigate Management Orgs  
  opened · Issue · @lolaodelola · 💬0 · Strategy
- [w3c/aria-at#1426](https://github.com/w3c-cg/aria-at/issues/1426) Incomplete test setup generates invalid NVDA results: "Request information about a disabled button" (Disabled HTML Button Element, Test 3, V26.10.07)  
  opened · Issue · @mcking65 · 💬0 · enhancement, tests, feedback, AT-Automation, nvda
  > NVDA output is: "Print Page section focused So, NVDA fails two assertions in the test plan: * convey the button role * convey the disable state Technically, NVDA is correct and the assertions are not entirely appropriate given the limitations of the test setup procedure. Because a disabled element cannot be focused, the setup script sets focus on a `div` that is wrapped around the disabled button.…
- [w3c/aria-at#1425](https://github.com/w3c-cg/aria-at/issues/1425) Document directory naming conventions for HTML and ARIA test plans  
  opened · Issue · @mcking65 · 💬0
  > It will be helpful to have directory names for test plans that are consistent. Proposal: elementName-attribute1Name-attribute2Name.... Rationale: Testing attributes always requires an element and the results of an attribute test should only be considered valid in a given element context. That is, an AT that supports disabled on button might not support it correctly on checkbox. Where should this b…
- [w3c/aria-at#705](https://github.com/w3c-cg/aria-at/pull/705) Create updated tests for APG design pattern example: Minimal Data Grid  
  closed · PR · @IsaDC · 💬3
- [w3c/aria-at#1402](https://github.com/w3c-cg/aria-at/issues/1402) TPAC Breakout: ARIA-AT Test Writing Workshop  
  closed · Issue · @lolaodelola · 💬3 · Agenda+Test Writing
- [w3c/aria-at#489](https://github.com/w3c-cg/aria-at/pull/489) Create tests for APG design pattern example: Tabs with Automatic Activation  
  closed · PR · @IsaDC · 💬2
- [w3c/aria-at#755](https://github.com/w3c-cg/aria-at/pull/755) Create updated tests for APG design pattern example: Tabs with Manual Activation  
  closed · PR · @IsaDC · 💬2
- [w3c/aria-at#1413](https://github.com/w3c-cg/aria-at/pull/1413) Bump the dependencies group across 1 directory with 5 updates  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/aria-at#1422](https://github.com/w3c-cg/aria-at/issues/1422) Resolving conflicting VoiceOver results: "Request information about a disabled button" (Disabled HTML Button Element, Test 3, V26.10.07)  
  closed · Issue · @mcking65 · 💬1 · feedback, vo
- [w3c/aria-at#1414](https://github.com/w3c-cg/aria-at/issues/1414) Adopt Web-Features Catalogue  
  updated · Issue · @lolaodelola · 💬3 · Agenda+App Development
- [w3c/aria-at#1423](https://github.com/w3c-cg/aria-at/issues/1423) The relative visual weights of percentage pills are misleading  
  updated · Issue · @mitchellevan · 💬0 · good first issue

### APA / 水平レビュー

- [w3c/a11y-request#203](https://github.com/w3c/a11y-request/issues/203) Semantic Sensor Network Ontology - 2023 Edition 2026-12-02 > 2027-01-02  
  opened · Issue · @dr-shorthair · 💬1 · LC, REVIEW REQUESTED, pending, s:vocab-ssn-2023
  > - name of spec to be reviewed: Semantic Sensor Network Ontology - shortname: vocab-ssn-2023 - URL of spec: https://www.w3.org/TR/vocab-ssn-2023/ - What and when is your next expected transition? WD > CR 2027-02 - What has changed since any previous review? No previous review of vocab-ssn-2023 - Please point to the results of your own self-review (see https://w3c.github.io/fast/checklist.html) http…
- [w3c/a11y-request#133](https://github.com/w3c/a11y-request/issues/133) Web Sustainability Guidelines 2025-10-06  
  closed · Issue · @jenstrickland · 💬0 · SR, WD, REVIEW REQUESTED, close?, pending
- [w3c/a11y-request#194](https://github.com/w3c/a11y-request/issues/194) SHACL 1.2 Profiling 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬3 · LC, REVIEW REQUESTED, s:shacl12-profiling
- [w3c/a11y-request#200](https://github.com/w3c/a11y-request/issues/200) SPARQL 1.2 RL 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬2 · LC, REVIEW REQUESTED, s:sparql12-rl
- [w3c/a11y-request#195](https://github.com/w3c/a11y-request/issues/195) SHACL 1.2 UI 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬2 · LC, REVIEW REQUESTED, s:shacl12-ui
- [w3c/a11y-request#199](https://github.com/w3c/a11y-request/issues/199) SHACL 1.2 SPARQL Inference Rules 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬2 · LC, REVIEW REQUESTED, s:shacl12-inference-rules
- [w3c/a11y-request#198](https://github.com/w3c/a11y-request/issues/198) SHACL 1.2 SPARQL-Related Features 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬2 · LC, REVIEW REQUESTED, s:shacl12-sparql
- [w3c/a11y-request#196](https://github.com/w3c/a11y-request/issues/196) SHACL 1.2 Core 2026-10-26 > 2026-11-30  
  updated · Issue · @nicholascar · 💬2 · LC, REVIEW REQUESTED, s:shacl12-core
- [w3c/a11y-request#193](https://github.com/w3c/a11y-request/issues/193) css-color-5 2026-10-20 > 2026-12-20  
  updated · Issue · @svgeesus · 💬1 · LC, REVIEW REQUESTED, pending, s:css-color-5
- [w3c/a11y-request#190](https://github.com/w3c/a11y-request/issues/190) CSS Color 4 2026-10-09 > 2026-12-09  
  updated · Issue · @svgeesus · 💬1 · CR, REVIEW REQUESTED, pending, s:css-color-4
- [w3c/csswg-drafts#14727](https://github.com/w3c/csswg-drafts/issues/14727) [css-fonts] Concern that <meta text-scale> could require users to change their device font size frequently, on a site-by-site basis  
  updated · Issue · @cookiecrook · 💬5 · a11y-tracker, css-fonts-5
- [w3c/csswg-drafts#11873](https://github.com/w3c/csswg-drafts/issues/11873) [css-forms-1] Switch input might need a state indicator  
  updated · Issue · @lukewarlow · 💬5 · css-forms-1, a11y-tracker

### WHATWG

- [whatwg/html#13360](https://github.com/whatwg/html/issues/13360) Calls to "hide popovers until" need to consider DOM mutation in the beforetoggle event  
  opened · Issue · @foolip · 💬1 · topic: popover
  > ### What is the issue with the HTML Standard? Both [`dialog.show()`](https://html.spec.whatwg.org/multipage/interactive-elements.html#dom-dialog-show) and [show a modal dialog](https://html.spec.whatwg.org/multipage/interactive-elements.html#show-a-modal-dialog) call [hide popovers until](https://html.spec.whatwg.org/multipage/popover.html#hide-popovers-until) with *fireEvents* set to true. [Hide …
- [whatwg/html#13375](https://github.com/whatwg/html/issues/13375) document.close() can re-enter module Evaluate()/Link() (violates ECMA-262 invariants)  
  opened · Issue · @annevk · 💬0 · topic: parser, topic: script, integration, topic: document lifecycle
  > `document.close()` runs "[the end](https://html.spec.whatwg.org/multipage/parsing.html#the-end)" synchronously, which executes any ready deferred scripts. When `close()` is called from **within a module's evaluation**, a deferred *module* script is evaluated re-entrantly, which ECMA-262 `Evaluate()` forbids: - step 1: *"this call to Evaluate is not happening at the same time as another call to Eva…
- [whatwg/html#12590](https://github.com/whatwg/html/pull/12590) Spell check custom dictionary  
  updated · PR · @bkardell · 💬10 · addition/proposal, i18n-tracker, needs tests, a11y-tracker, agenda+
- [whatwg/html#13281](https://github.com/whatwg/html/pull/13281) Don't scroll in focus() when the focus doesn't move  
  updated · PR · @mrego · 💬10
- [whatwg/html#13050](https://github.com/whatwg/html/pull/13050) Add the focusreset event  
  updated · PR · @noamr · 💬8 · agenda+
- [whatwg/html#13276](https://github.com/whatwg/html/issues/13276) Sequential focus navigation order for manually assigned slottables  
  updated · Issue · @frehner · 💬1 · topic: shadow, topic: focus

### ブラウザ / AT

- [web-platform-tests/interop-accessibility#267](https://github.com/web-platform-tests/interop-accessibility/issues/267) Implement web-feature ID for ARIA and AAM specs  
  opened · Issue · @cookiecrook · 💬0
  > > HTML-AAM doesn't have web-feature ID https://github.com/web-platform-dx/web-features _Originally posted by @lolaodelola in [#265](https://github.com/web-platform-tests/interop-accessibility/issues/265#issuecomment-7353051655)_
- [web-platform-tests/interop-accessibility#212](https://github.com/web-platform-tests/interop-accessibility/issues/212) Delete Tentative "Required Context Role" Tests  
  updated · Issue · @cookiecrook · 💬9 · good first issue
- [web-platform-tests/interop-accessibility#265](https://github.com/web-platform-tests/interop-accessibility/issues/265) Meeting: December 2, 2026, @ 9 AM PST  
  updated · Issue · @zcorpan · 💬7 · Agenda+
- [web-platform-tests/interop-accessibility#72](https://github.com/web-platform-tests/interop-accessibility/issues/72) Rename interop-2023-accessibility-testing to interop-accessibility-testing?  
  updated · Issue · @cookiecrook · 💬6 · Agenda+
- [web-platform-tests/interop-accessibility#259](https://github.com/web-platform-tests/interop-accessibility/issues/259) Discuss whether ReferenceTarget Focus Area proposal needs the new test types  
  updated · Issue · @cookiecrook · 💬5 · Agenda+
- [web-platform-tests/interop-accessibility#250](https://github.com/web-platform-tests/interop-accessibility/issues/250) Write tests for CSS generated content with alt text (::before/::after and ::marker)  
  updated · Issue · @zcorpan · 💬2 · Agenda+
- [web-platform-tests/interop-accessibility#237](https://github.com/web-platform-tests/interop-accessibility/issues/237) Discuss how aria-description, aria-describedby, and related host language features should be exposed, and what spec they land in  
  updated · Issue · @cookiecrook · 💬1
- [web-platform-tests/interop-accessibility#266](https://github.com/web-platform-tests/interop-accessibility/issues/266) Testing generic mappings?  
  updated · Issue · @spectranaut · 💬1

## 2. 議事録

- 2026-12-01 AGWG: https://www.w3.org/2026/12/01-ag-minutes.html
- 2026-12-02 APA WG: https://www.w3.org/2026/12/02-apa-minutes.html
- 2026-12-02 ARIA-AT CG: https://www.w3.org/2026/12/02-aria-at-minutes.html
- 2026-12-03 ARIA WG: https://www.w3.org/2026/12/03-aria-minutes.html

## 3. フィード

(なし)

## 4. リリース

- [nvaccess/nvda release-2026.3.2](https://github.com/nvaccess/nvda/releases/tag/release-2026.3.2) (2026-12-02)  
  * Highlights can be found in the [release blog post](https://www.nvaccess.org/post/nvda-2026-3-2/). * [VirusTotal scan results](https://www.virustotal.com/gui/file-analysis/M2MzYWMzODI4NGJlZmY4YjE1MDlkN2I3NjUzYjJiNzc6MTc5NjE5MjQxMQ==/detection) * SHA256 sum: `daf2abfe6f94ba4cb842d39f1a65224a6c6954ad
- [GoogleChrome/lighthouse v13.7.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.7.0) (2026-12-02)  
  # 13.7.0 (2026-12-02) [Full Changelog](https://github.com/GoogleChrome/lighthouse/compare/v13.6.0...v13.7.0) We expect this release to ship in the DevTools of [Chrome 161](https://chromiumdash.appspot.com/schedule), and to PageSpeed Insights within 2 weeks. ## New contributors Thanks to our new cont
- [adobe/react-spectrum react-aria-components@1.23.0](https://github.com/adobe/react-spectrum/releases/tag/react-aria-components%401.23.0) (2026-12-02)  
  This release adds two new components to the library for multi-step processes: ProgressList and Wizard! In addition, it adds editable Slider values, handle-only drag and drop for collections, focus events for collection items, customizable focus restoration, and many bug fixes. [Release Notes](https:
- [adobe/react-spectrum @react-spectrum/s2@1.9.0](https://github.com/adobe/react-spectrum/releases/tag/%40react-spectrum/s2%401.9.0) (2026-12-02)  
  This release adds editable values to Slider and RangeSlider, handle-only drag and drop for collections, and a new LightboxCarousel component for AI Components, along with bug fixes. [Release Notes](https://react-spectrum.adobe.com/releases/v1-9-0)
- [GoogleChrome/modern-web-guidance v1.0.3](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.3) (2026-11-30)  
  * Updated the **[dialog](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.3/skills/modern-web-guidance/guides/ui-components/dialog.md)** guide to correct the WCAG 2.4.11 guidance for non-modal dialogs, which must not completely obscure focused elements. * Updated the **[scroll-target-on

## 5. 新規リポジトリ

- [mocasus/unprompted](https://github.com/mocasus/unprompted) ★700 JavaScript — Art-directed web design engine & anti-slop filter for AI coding agents: 7 WCAG-checked archetypes, Tailwind v4 & shadcn exporters, 67-check evidence gate + auto-fixer, and a 6-tool MCP server.  
  topics: accessibility, agent-skills, ai-agents, anti-slop, antigravity, claude-code, codex, cursor
- [Merge-server/beyondtrust-privileged-remote-access](https://github.com/Merge-server/beyondtrust-privileged-remote-access) ★149 Rust — Beyondtrust Privileged Remote Access: privileged remote access platform for Windows 10/11, with credential injection, session brokering, file transfer controls and audit logging for IT admins and mana…  
  topics: access, accessibility, accesslint, beyondtrust-privileged-remote-access, beyondtrust-privileged-remote-access-download, beyondtrust-privileged-remote-access-free, beyondtrust-privileged-remote-access-installer, beyondtrust-privileged-remote-access-setup
- [zerotohero99e-alt/focuswriter-writing-environment](https://github.com/zerotohero99e-alt/focuswriter-writing-environment) ★120 HTML — Focuswriter: Distraction-accessible Fullscreen Writing Environment for Windows with Goals and Timers  
  topics: blog, desktop-app, distraction-free, editor, essay, productivity, software, software-engineering
- [huhuq/ia-writer-pro](https://github.com/huhuq/ia-writer-pro) ★120 HTML — IA Writer Pro: Distraction-accessible Markdown Editor for Windows with Syntax Highlighting  
  topics: blog, desktop-app, distraction-free, editor, essay, excel-writer, productivity, software
- [Karamba07/vpn-configs-bundle](https://github.com/Karamba07/vpn-configs-bundle) ★119 HTML — Accessible VPN subscriptions and verified proxy setups for Xray, sing-box, Mihomo and Hysteria2  
  topics: android-vpn, free-vpn-installer, free-vpn-internet, free-vpn-key, free-vpn-keys, free-vpn-russia, free-vpn-tool, hysteria2
- [tiotikopapo-creator/ulysses-writing-editor](https://github.com/tiotikopapo-creator/ulysses-writing-editor) ★118 HTML — Ulysses Writing Editor: Distraction-accessible Long-Form Composition with Chapter, Note, and Researc  
  topics: desktop-app, software, software-engineering, ulysses, windows, windows-10, windows-11, windows-app
- [aha-duoduoduo/UCU](https://github.com/aha-duoduoduo/UCU) ★20 Go — Background computer use for macOS, shared by every agent you use. An MCP server for Claude Code, Codex, Cursor, Pi and any MCP client.  
  topics: accessibility, ai-agents, automation, chrome-extension, claude-code, codex, computer-use, macos
- [TaH00R/chromatic](https://github.com/TaH00R/chromatic) ★19 TypeScript — Language-inspired VS Code themes powered by an OKLCH colour engine, designed for readability and comfortable coding.  
  topics: accessibility, color-engine, color-theme, dark-theme, developer-tools, oklch, syntax-highlighting, typescript
- [landie3310-bot/Design-master](https://github.com/landie3310-bot/Design-master) ★17 HTML — Stop AI slop: 30 curated open-source design skill collections (297 skills) + lean orchestrator & graph.json for Claude Code, Cursor, Codex, Windsurf & Gemini CLI  
  topics: accessibility, agent-skills, ai-agents, anti-slop, claude-code, codex, cursor, cursor-skills
- [joroizin/call-recorder](https://github.com/joroizin/call-recorder) ★16 Kotlin — Android call recorder that works without root: accessibility service + VOICE_RECOGNITION capture. No internet permission.  
  topics: accessibility-service, android, call-recorder, jetpack-compose, kotlin, privacy
- [zenthora/shield-display-switcher-app](https://github.com/zenthora/shield-display-switcher-app) ★10 Java — Standalone open-source per-app HDMI display mode & 120Hz switcher for NVIDIA Shield TV / Android TV (no root, no Tasker, no Accessibility)  
  topics: 120hz, 1440p, android-tv, artemis, display-mode, home-assistant, moonlight, nvidia-shield
- [Shpik-code/ai-screen](https://github.com/Shpik-code/ai-screen) ★7 Python — Let AI agents work in any open window on Windows and Linux: read it as text, click and type by labels, with one-time per-window consent. Claude Code skill, MCP server, CLI.  
  topics: accessibility, ai-agent, claude-code, computer-use, desktop-automation, linux, mcp, mcp-server
- [jmmana/WarUI](https://github.com/jmmana/WarUI) ★7 TypeScript — UI suite: 137 components, one live example per feature. Web Components + React, Angular, Vue, Blazor.  
  topics: accessibility, angular, blazor, component-library, data-grid, datagrid, design-system, lit
- [itzzhazzy/design-lint](https://github.com/itzzhazzy/design-lint) ★5 JavaScript — Design engineering QA CLI and AI agent skill for Next.js, React, and Tailwind CSS  
  topics: a11y, ai-skills, cli, design-engineering, nextjs, tailwindcss
- [liam-hyl/Native-LongScreenshot](https://github.com/liam-hyl/Native-LongScreenshot) ★5 Java — LSPosed module: a native-looking long-screenshot button in the LineageOS screenshot preview (auto scroll + stitch, no root/Shizuku/accessibility)  
  topics: android, lineageos, long-screenshot, lsposed, xposed
- [vxxqv/readme-media-check](https://github.com/vxxqv/readme-media-check) ★4 JavaScript — Catch wrong-case README image paths, missing alt text, and broken dark-mode pictures before merge.  
  topics: accessibility, alt-text, broken-links, cli, continuous-integration, dark-mode, developer-tools, documentation
- [AhmedAsh4/Omarti](https://github.com/AhmedAsh4/Omarti) ★4 HTML — Offline, Arabic-first bookkeeping for small building owners' associations: expenses, dues, WhatsApp messages and PDF statements. Android + PWA.  
  topics: accessibility, android, arabic, bookkeeping, capacitor, hoa, pwa, whatsapp
- [8wz9s7sjb7-debug/TouchTab](https://github.com/8wz9s7sjb7-debug/TouchTab) ★4 C# — Turn Windows Precision Touchpad into native touch input / 把 Windows 精确式触控板变成原生触摸输入：单文件 C#  
  topics: accessibility, csharp, hid, precision-touchpad, touch-injection, touchpad, windows
- [wasabihu/zero-focus-kit](https://github.com/wasabihu/zero-focus-kit) ★4 TypeScript — Zero-dependency security & orchestration kit for background AI desktop/web/CLI agents: STALE_REF hard-stops, credential guards, guarded batch steps, and non-blocking human approval cards.  
  topics: accessibility, agent-autoloop, ai-agents, computer-use, desktop-automation, human-in-the-loop, typescript, zero-dependencies
- [4yuying/locale-qa](https://github.com/4yuying/locale-qa) ★4 JavaScript — Local CLI that catches broken layouts and language bugs in web apps, in every language you ship: overflow, covered controls, CJK fonts, leaked i18n keys, RTL, synthetic IME, Unicode read-back, journey…  
  topics: accessibility, agent-skills, chromium, cjk, cli, i18n, ime, internationalization
- [RetroBunn/libdtusb](https://github.com/RetroBunn/libdtusb) ★4 C — Emulator for the DECtalk USB speech synthesizer: runs its original firmware on an emulated i.MX1, with drop-in drivers, an NVDA add-on and serial/USB bridges  
  topics: accessibility, dectalk, emulator, nvda, screen-reader, speech-synthesis, text-to-speech
- [BetaNYC/civic-display](https://github.com/BetaNYC/civic-display) ★4 Python — Home Assistant draws a calm, easy-to-read e-ink picture (weather, transit, city services) for an Xteink X4, set in Atkinson Hyperlegible  
  topics: accessibility, atkinson-hyperlegible, civic-tech, e-ink, eink, hacs, hacs-integration, home-assistant
- [FurqanMehdi/ToolShop-E2E-Automation](https://github.com/FurqanMehdi/ToolShop-E2E-Automation) ★4 TypeScript — End-to-end test automation framework using Playwright and TypeScript, covering UI, API, database, cross-browser, responsive, accessibility, visual, performance, and security testing.  
  topics: 
- [ali-berrehali/prism](https://github.com/ali-berrehali/prism) ★4 TypeScript — ✨ Prism — a design system that ships as a product 🧩 Tokens • 📖 Storybook • 🎨 Themes • ♿ WCAG 2.2 AA  
  topics: 
- [CircuitSavage/artled-anti-slop](https://github.com/CircuitSavage/artled-anti-slop) ★3 HTML — Anti-slop rules for AI coding agents: art-led design in four styles, a humanizer for text, and rules that strip AI tells from code. Works with Claude Code, Cursor, Codex and more.  
  topics: accessibility, agent-skills, ai-slop, anti-slop, claude-code, claude-skills, code-quality, codex
- [varun-r-mallya/xbox-claude-plugin](https://github.com/varun-r-mallya/xbox-claude-plugin) ★3 Python — Drive Claude Code with an Xbox controller: approve with A, interrupt with B, click-to-talk voice, rumble when Claude is done. Linux, USB/Bluetooth.  
  topics: accessibility, claude-code, claude-code-plugin, evdev, gamepad, linux, uinput, xbox-controller
- [AliRazaSaqib/blockquilt](https://github.com/AliRazaSaqib/blockquilt) ★3 TypeScript — Safe, accessible generative UI for React. Render LLM JSON into vetted, accessible Tailwind components, with Zod validation, streaming, and no raw HTML.  
  topics: accessibility, ai, generative-ui, llm, nextjs, react, streaming, tailwindcss
- [Magnifico4625/designpro-plus](https://github.com/Magnifico4625/designpro-plus) ★3 Python — Universal visual-first web design plugin for Claude Code, Codex, Antigravity, OpenCode, Cursor & any AI coding agent — anti-template Direct Build craft, legal local media engine, Playwright/axe-core l…  
  topics: accessibility, agent-skills, ai-agents, antigravity, claude-code, codex, cursor, d3
- [Skill2Cochon/C.L.O.V.I.S](https://github.com/Skill2Cochon/C.L.O.V.I.S) ★3 Python — Clovis: an open-source voice assistant for Android, with the AI model you choose.  
  topics: accessibility, android, llm, open-source, voice-assistant
- [Layfate/saiki](https://github.com/Layfate/saiki) ★3 TypeScript — Every named color, in your terminal. Color lookup CLI + library: Japanese traditional, CSS & xkcd colors, ΔE2000 nearest match, WCAG/APCA contrast, OKLCH palettes.  
  topics: apca, cli, color, colors, contrast, japanese, oklch, palette
- [BlackOwl242/uxui-studio](https://github.com/BlackOwl242/uxui-studio) ★3 TypeScript — Give your coding agent a senior designer's eye. 10 UX/UI skills, 1,010 design rules, 1-line npx installer, and live Chromium DOM/WCAG pixel auditing.  
  topics: agent-skills, antigravity, claude-code, codex, cursor, design-system, github-actions, mcp-server
- [arjunrawal1/swift-doctor](https://github.com/arjunrawal1/swift-doctor) ★3 Swift — Swift and Xcode codebase health CLI for build time, performance, concurrency, architecture, security, and accessibility  
  topics: agents, build-performance, cli, ios, linter, macos, static-analysis, swift
- [gvendony/resident-evil-4-remake-access](https://github.com/gvendony/resident-evil-4-remake-access) ★3 Lua — Screen reader accessibility mod for Resident Evil 4 Remake (2023) for blind and low-vision players  
  topics: 
- [MollySophia/gb10-gpudirect-rdma-experiments](https://github.com/MollySophia/gb10-gpudirect-rdma-experiments) ★3 Cuda — GB10 GPUDirect RDMA experiments: NIC / CPU accessible `cudaMalloc` buffer with limitations  
  topics: 
- [krzyywyy/sims2-castaway-windows](https://github.com/krzyywyy/sims2-castaway-windows) ★3 Python — Windows x64 accessibility source for The Sims 2: Castaway. NVDA via Prism, full-area scanner, keyboard navigation, crafting and save slots. Build requires a local PAL SLES-54903 v1.01 disc image.  
  topics: 
- [n3xu5-art/webcraft](https://github.com/n3xu5-art/webcraft) ★3 Rust — A visual web editor that writes plain, semantic, accessible HTML and CSS you own. Rust, egui. Candidate ArtCraft app.  
  topics: 
- [sqlblt/sqlblt](https://github.com/sqlblt/sqlblt) ★3 TSQL — Logs long running, blocked and top blocking SQL Server queries to a local database, accessible via an API and a web UI  
  topics: 
- [rsamwilson2323-cloud/Instagram_Backup](https://github.com/rsamwilson2323-cloud/Instagram_Backup) ★3 JavaScript — A browser-based Instagram backup utility built with JavaScript. Automatically collects and downloads accessible posts, reels, carousel media, profile pictures, and story highlights into organized fold…  
  topics: 
- [rsamwilson2323-cloud/Threads_backup](https://github.com/rsamwilson2323-cloud/Threads_backup) ★3 JavaScript — A JavaScript-based Threads profile backup utility that automatically scans your own profile and downloads accessible posts, images, and videos. Features automatic feed scrolling, duplicate detection, …  
  topics: 
- [rsamwilson2323-cloud/LinkedIn_Backup](https://github.com/rsamwilson2323-cloud/LinkedIn_Backup) ★3 JavaScript — A JavaScript-based LinkedIn profile backup utility that scans your own posts and downloads accessible photos, videos, and profile pictures. Features automatic scrolling, media detection, video recordi…  
  topics: 
- [rsamwilson2323-cloud/Facebook_Backup](https://github.com/rsamwilson2323-cloud/Facebook_Backup) ★3 JavaScript — A JavaScript-based Facebook profile backup utility that downloads accessible photos, albums, profile pictures, cover photos, videos, and reels. Features FAST and FULL SIZE photo modes, automatic scann…  
  topics: 
- [Iankulani/matrix-panda-v1](https://github.com/Iankulani/matrix-panda-v1) ★3 Python — Matrix Panda is an innovative, multi-platform cybersecurity software solution developed to make cybersecurity operations more accessible, flexible, and efficient. The platform enables users to interac…  
  topics: api, api-rest, cyber-physical-systems, cyber-security, cyber-threat-intelligence, cybersecurity, cybersecurity-education, cybersecurity-projects

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) ★40780 — Chakra UI is a component system for building SaaS products with speed ⚡️
- [radix-ui/primitives](https://github.com/radix-ui/primitives) ★19812 — Radix Primitives is an open-source UI component library for building high-quality, accessible design systems and web apps. Maintained by @workos.
- [wangzan101/Mika](https://github.com/wangzan101/Mika) ★10886 — An on-device AI agent for Android that operates apps and the web to get things done for you.
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8671 — Toolkit with accessible components, styles, and examples for your next web app
- [grommet/grommet](https://github.com/grommet/grommet) ★8351 — a react-based framework that provides accessibility, modularity, responsiveness, and theming in a tidy package
- [dequelabs/axe-core](https://github.com/dequelabs/axe-core) ★7986 — Accessibility engine for automated Web UI testing
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5298 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5243 — A minimal, accessible and SEO-friendly Astro blog theme.
- [omgovich/react-colorful](https://github.com/omgovich/react-colorful) ★3570 — 🎨 A tiny (3,1 KB) color picker component for React and Preact apps
- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) ★3182 — Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- [amontlabs/lcu](https://github.com/amontlabs/lcu) ★2615 — Codex computer use, decoupled from the app, for usage inside any harness.
- [sadmann7/diceui](https://github.com/sadmann7/diceui) ★2129 — Accessible shadcn/ui components built with React, TypeScript, and Tailwind CSS. Copy-paste ready, and customizable.
- [omgovich/colord](https://github.com/omgovich/colord) ★1910 — 👑 A tiny yet powerful JavaScript library for high-performance color manipulations and conversions
- [Read-Aloud/read-aloud](https://github.com/Read-Aloud/read-aloud) ★1803 — An awesome browser extension that reads aloud webpage content with one click
- [lycorp-jp/sim-use](https://github.com/lycorp-jp/sim-use) ★1571 — Give your AI agent eyes and hands on iOS Simulator and Android emulator/devices.
- [Andrews54757/FastStream](https://github.com/Andrews54757/FastStream) ★1040 — Stream videos without buffering in the browser. An extension that gives you a better, accessible video player designed for your needs.
- [yamada-ui/yamada-ui](https://github.com/yamada-ui/yamada-ui) ★1031 — React UI components of the Yamada, by the Yamada, for the Yamada built with React and Emotion.
- [ooade/NextSimpleStarter](https://github.com/ooade/NextSimpleStarter) ★948 — :whale: Simple and Accessible PWA boilerplate with Nextjs 15 and MUI
- [AvdLee/RocketSimApp](https://github.com/AvdLee/RocketSimApp) ★819 — RocketSim — 30+ tools for Xcode's iOS Simulator. Testing, debugging, network monitoring, captures, accessibility, app actions, and AI agent automation via the RocketSim CLI. Used by 80k+ developers.
- [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame) ★733 — QuietFrame — open-source AI glasses that stay quiet until they're sure.
- [lxsmnsyc/terracotta](https://github.com/lxsmnsyc/terracotta) ★711 — Headless UI for SolidJS
- [AgentiLoop/Agent](https://github.com/AgentiLoop/Agent) ★660 — Agent! now supports macOS 14.6 or later, Apple Silicon and Intel, latest release. The Best AI agent for Mac: drives any app via Accessibility, codes/builds in Xcode, automates AppleScript, JXA, Swift …
- [focus-trap/tabbable](https://github.com/focus-trap/tabbable) ★632 — Find descendants of a DOM node that are in the tab order
- [McShelby/hugo-theme-relearn](https://github.com/McShelby/hugo-theme-relearn) ★610 — Relearn the joy of building websites with Hugo
- [fatihaydost/brand-identity-skill](https://github.com/fatihaydost/brand-identity-skill) ★551 — A Claude Code skill that designs a brand identity as one system: logo, typography and colour palette built together from one brief, measured, compared as identity cards, and delivered as a brand guide…
- [appica-dev/appica-ui](https://github.com/appica-dev/appica-ui) ★507 — A beautifully styled UI component library for building accessible, modern web applications and scalable design systems.
- [qpst4/XGesture](https://github.com/qpst4/XGesture) ★416 — The ultimate open-source Android gesture & one-hand navigation suite. An all-in-one OHO+ (One Hand Operation+), FooView & Quick Cursor alternative with offline OCR and Shizuku.
- [toyota-connected/ivi-homescreen](https://github.com/toyota-connected/ivi-homescreen) ★407 — Flutter Linux C++ embedder for desktop and embedded/automotive displays — Wayland, DRM/KMS, EGL, Vulkan (incl. zero-copy dma-buf), and software backends
- [cvs-health/ios-swiftui-accessibility-techniques](https://github.com/cvs-health/ios-swiftui-accessibility-techniques) ★391 — Demonstrates iOS SwiftUI Accessibility programming techniques using live good and bad examples that can be tested with VoiceOver and other AT. Includes documentation for developers explaining how to c…
- [janosh/svelte-widgets](https://github.com/janosh/svelte-widgets) ★387 — Accessible Svelte components, attachments, and Markdown tools for interactive apps and documentation.
- [CMSgov/design-system](https://github.com/CMSgov/design-system) ★377 — Open source design and front-end development resources for creating Section 508 compliant, responsive, and consistent websites.
- [public-ui/kolibri](https://github.com/public-ui/kolibri) ★292 — The accessible HTML-Standard
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★234 — Free, on-device AI dictation and meeting notes for macOS. Sub-second dictation with Parakeet and Whisper on Apple Silicon, plus optional AI polish. EnviousMeet (Beta): record calls with no bot, get wh…
- [nuxt/a11y](https://github.com/nuxt/a11y) ★233 — Nuxt module to provide accessibility hinting and utilities.
- [zetxek/adritian-free-hugo-theme](https://github.com/zetxek/adritian-free-hugo-theme) ★227 — Adritian - High performance Hugo Theme for Personal Websites. With job experience, portfolio, dark/light theme, blog, multi-language and best frontend practices out of the box.
- [incluud/accessible-astro-dashboard](https://github.com/incluud/accessible-astro-dashboard) ★220 — An Accessible Admin Dashboard Theme for Astro with a login page and a dashboard overview. Includes accessibility features such as landmarks, better focus-outline and skip-links navigation.

## 6. Awesome 系リストへの追加

(なし)

## 取得失敗

(なし)
