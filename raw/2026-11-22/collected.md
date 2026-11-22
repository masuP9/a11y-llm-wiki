# Collected: 2026-11-15 〜 2026-11-22

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#5457](https://github.com/w3c/wcag/pull/5457) PDF1: remove duplicate images  
  merged · PR · @momdo · 💬2 · Techniques, Bug Fixes
  > The images have been loaded twice. Current: https://www.w3.org/WAI/WCAG22/Techniques/pdf/PDF1 Preview: https://deploy-preview-5457--wcag2.netlify.app/techniques/pdf/pdf1 Diff: https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FWAI%2FWCAG22%2FTechniques%2Fpdf%2FPDF1&doc2=https%3A%2F%2Fdeploy-preview-5457--wcag2.netlify.app%2Ftechniques%2Fpdf%2Fpdf1 (but it doesn't actually show the di…
- [w3c/wcag#5437](https://github.com/w3c/wcag/pull/5437) Fix incorrectly-capitalized instances of "Website"  
  merged · PR · @kfranqueiro · 💬1 · Techniques, Bug Fixes
  > This changes a few capitalized instances of Website to lowercase, one or more of which were flagged a few months ago.
- [w3c/wcag#5436](https://github.com/w3c/wcag/pull/5436) Fix grammatical errors related to Success Criterion/a  
  merged · PR · @kfranqueiro · 💬1 · Techniques, Understanding, Bug Fixes
  > At some point a few months ago (possibly when reviewing #5241), a few more instances were noted where Success Criterion/a were incorrectly capitalized or pluralized. I performed a pass and this PR resolves the instances I found.
- [w3c/wcag#5471](https://github.com/w3c/wcag/pull/5471) update label in name to address issue 855  
  opened · PR · @fstrr · 💬1 · 2.5.3 Label in Name
  > closes #855 1. Since the issue was created in 2019, the `placeholder` attribute now can create the accessible name for certain elements. This update clarifies situations involving the use of the `placeholder` with respect to accessible names and labels. 2. Update AAM link to point to spec rather than a github pages version 3. Added another couple of examples 4. Added a potential future failure tec…
- [w3c/wcag#5420](https://github.com/w3c/wcag/issues/5420) WCAG 2.2 JSON Duplicate Technique G101 in JSON  
  closed · Issue · @airbr · 💬4
- [w3c/wcag#5470](https://github.com/w3c/wcag/issues/5470) Requesting standardize accessible QR code patterns in WCAG: Require programmatic/non-camera alternatives (e.g., send link via email/SMS, direct URL) for desktop QR flows  
  closed · Issue · @AmruthRaj-David · 💬1
- [w3c/wcag#5468](https://github.com/w3c/wcag/issues/5468) [spam]  
  closed · Issue · @faisealmoubark-prog · 💬1
- [w3c/wcag#5472](https://github.com/w3c/wcag/issues/5472) [spam]  
  closed · Issue · @carloscervantes56795-dot · 💬0
- [w3c/wcag#4717](https://github.com/w3c/wcag/issues/4717) Is iOS's three finger zoom defined as "assistive technology" on native mobile apps?  
  updated · Issue · @kylenowcrylater · 💬19 · Public Comment, Response-Only
- [w3c/wcag#855](https://github.com/w3c/wcag/issues/855) Applicability of 2.5.3 Label in Name when no label is present (or just placeholder)  
  updated · Issue · @detlevhfischer · 💬15 · Discussion, WCAG 2.1, 2.5.3 Label in Name
- [w3c/wcag#5448](https://github.com/w3c/wcag/pull/5448) Reword "extend" clause for Timing Adjustable  
  updated · PR · @patrickhlauke · 💬14 · Normative, 2.2.1 Timing Adjustable, WCAG 2.3
- [w3c/wcag#5409](https://github.com/w3c/wcag/issues/5409) In Understanding, replace heading “Key Terms” with “Relevant Glossary Entries” or similar  
  updated · Issue · @yatil · 💬11
- [w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432) Normatively address audio description/no sufficient gaps problem  
  updated · PR · @patrickhlauke · 💬10 · WCAG.next, Normative, WCAG 2.3, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description
- [w3c/wcag#5362](https://github.com/w3c/wcag/pull/5362) Update 1.4.11 Non-text Contrast with additional boundary examples  
  updated · PR · @Blackbaud-MattGregg · 💬9 · 1.4.11 Non-text contrast
- [w3c/wcag#5465](https://github.com/w3c/wcag/pull/5465) Fix definitions that should have notes  
  updated · PR · @patrickhlauke · 💬5 · ErratumRaised, Normative, WCAG 2.3
- [w3c/wcag#5450](https://github.com/w3c/wcag/pull/5450) Update the base stylesheet used in relative-luminance.html  
  updated · PR · @remibetin · 💬4 · Bug Fixes
- [w3c/wcag#5445](https://github.com/w3c/wcag/pull/5445) Rename 1.4.9 Images of Text (No Exception) to (Enhanced)  
  updated · PR · @patrickhlauke · 💬3 · ErratumRaised, Normative, WCAG 2.3
- [w3c/wcag#5464](https://github.com/w3c/wcag/pull/5464) Expand dragging movement intent bit about on-screen keyboard/entry  
  updated · PR · @patrickhlauke · 💬1 · Understanding, 2.5.7 Dragging Movements
- [w3c/wcag3#978](https://github.com/w3c/wcag3/pull/978) Extend maturity status levels to ACT rules  
  merged · PR · @adampage · 💬3
  > Extends the `exploratory` / `developing` / `refining` / `mature` maturity status levels to ACT rules.
- [w3c/wcag3#982](https://github.com/w3c/wcag3/pull/982) Suggestions for modern version of bypass blocks  
  merged · PR · @mcking65 · 💬1
  > still WIP ... replaces #981 ... had some branch naming confusion. New target time 3:20 pacific
- [w3c/wcag3#974](https://github.com/w3c/wcag3/pull/974) Remove unusedDefinition where it is no longer needed  
  merged · PR · @kfranqueiro · 💬1
  > This cleans up stale usage of `unusedDefinition`, which was flagged in #972. (I went through all instances myself and checked each one's references popover manually.) ReSpec does not produce any warnings with these changes.
- [w3c/wcag3#979](https://github.com/w3c/wcag3/pull/979) no or low background audio  
  opened · PR · @rachaelbradley · 💬1
  > Added provision and restructured to include this, figure captions, and graphical contrast under a new section "images and media presentation"
- [w3c/wcag3#980](https://github.com/w3c/wcag3/pull/980) Adding the criteria for requirements  
  opened · PR · @alastc · 💬1
  > Adjusting the tags / tiers, and adding the criteria for requirements. From the draft in [this doc](https://docs.google.com/document/d/1-928xvVwWh-_bIt7FaRcSBllabgwLWXErdNDa4dZIUE/edit?tab=t.0), and discussion from [these minutes](https://www.w3.org/2026/11/17-ag-minutes.html). The main section added to the explainer is the [Criteria for core requirements - preview](https://deploy-preview-980--wcag…
- [w3c/wcag3#977](https://github.com/w3c/wcag3/issues/977) Captions unobstructed appears to be a misnomer  
  opened · Issue · @scottaohara · 💬1 · Path: Image and media alternatives, P - Captions unobstructed
  > At face value, I would have anticipated the supplemental requirement "captions unobstructed" to mean that the captions were not obstructed. But, [per the requirement's text](https://www.w3.org/TR/wcag-3.0/#captions-unobstructed) - it's not the caption that needs to be unobstructed - but that the captions themselves are not to obstruct other information. Seems that should instead be "Captions are n…
- [w3c/wcag3#975](https://github.com/w3c/wcag3/pull/975) Update text-reflow-supported.md  
  opened · PR · @HelenBurge · 💬1
  > Updates due to feedback from the [survey.](https://www.w3.org/wbs/35422/wcag3-provision-survey-04/results/#xq8) **Wendy Reid:** The scope of the provision is blocks of text, so tables as a whole are not in scope, although chunks of text within a table cell would be in scope. I’m not sure what needs accounting for in regards to mobile? E.g. Most UI components containing text don’t include blocks of…
- [w3c/wcag3#976](https://github.com/w3c/wcag3/issues/976) why are these in the assertion and not requirements?  
  opened · Issue · @lbeaze · 💬0 · coga, P - Errors preventable
  > A lot of these assertions could be reworked to be requirements and conventionally testable. At least part of them could be reworked as a requirement, even if some have a slightly reduced scope. For example: - Make the user enter as little information as possible. Maybe we could add some qualifier such as: the user is not required to provide information that is not necessary for the process that th…
- [w3c/wcag3#981](https://github.com/w3c/wcag3/pull/981) [WIP] suggestions for new bypass blocks  
  closed · PR · @mcking65 · 💬1
- [w3c/wcag3#494](https://github.com/w3c/wcag3/issues/494) What does "detectable" mean in "Non-decorative images are detectable"  
  updated · Issue · @WilcoFiers · 💬8 · Path: Image and media alternatives, Other: Definitions & Terminology, P - Images detectable
- [w3c/wcag3#923](https://github.com/w3c/wcag3/pull/923) Refactors glossary to use headings instead of definition list  
  updated · PR · @adampage · 💬5
- [w3c/wcag3#971](https://github.com/w3c/wcag3/issues/971) Change term "method" to facilitate other ways of using the common word "method"  
  updated · Issue · @mcking65 · 💬5 · Other: Definitions & Terminology
- [w3c/wcag3#605](https://github.com/w3c/wcag3/issues/605) 2.1.1 - Core requirement: Images detectable: "Detectable" is ambiguous and requires a definition.  
  updated · Issue · @JasonAment · 💬4 · Path: Image and media alternatives, P - Images detectable
- [w3c/wcag3#962](https://github.com/w3c/wcag3/issues/962) Consider merging the "Current step indicated" and "Current step position indicated" provisions  
  updated · Issue · @giacomo-petri · 💬3 · Path: User orientation⹁ layout and structure, P - All steps listed, P - Current step indicated
- [w3c/wcag3#949](https://github.com/w3c/wcag3/pull/949) Adding bypass blocks requirement  
  updated · PR · @iadawn · 💬3 · P - Bypass Blocks
- [w3c/wcag3#950](https://github.com/w3c/wcag3/pull/950) conforming alternative version  
  updated · PR · @rachaelbradley · 💬3
- [w3c/wcag3#775](https://github.com/w3c/wcag3/issues/775) Consider unbundling “Pointer contrast sufficient” so pointer size gets its own provision  
  updated · Issue · @julierawe · 💬1 · P - Pointer contrast sufficient
- [w3c/wcag2ict#1011](https://github.com/w3c/wcag2ict/pull/1011) Editorial - fix 3.3.9 NOTE 4 markdown issue  
  merged · PR · @pday1 · 💬1
  > markdown not rendering added newline after div class to fix it. As per https://github.com/w3c/wcag2ict/issues/930
- [w3c/wcag2ict#892](https://github.com/w3c/wcag2ict/issues/892) AG WG Review: 1.4.6 Contrast (Enhanced) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬9 · Please Review
- [w3c/wcag2ict#909](https://github.com/w3c/wcag2ict/issues/909) AG WG Review: 2.2.6 Timeouts (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬9 · Please Review
- [w3c/wcag2ict#903](https://github.com/w3c/wcag2ict/issues/903) AG WG Review: 1.3.6 Identify Purpose (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬8 · Please Review
- [w3c/wcag2ict#1000](https://github.com/w3c/wcag2ict/issues/1000) AG WG Review: 3.1.6 Pronunciation (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @maryjom · 💬8 · Editorial, Please Review
- [w3c/wcag2ict#944](https://github.com/w3c/wcag2ict/issues/944) AG WG Review: 3.1.5 Reading Level (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬8 · Please Review
- [w3c/wcag2ict#917](https://github.com/w3c/wcag2ict/issues/917) AG WG Review: 2.4.10 Section Headings (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬8 · Please Review
- [w3c/wcag2ict#896](https://github.com/w3c/wcag2ict/issues/896) AG WG Review: 2.1.3 Keyboard (No Exception) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬7 · Please Review
- [w3c/wcag2ict#894](https://github.com/w3c/wcag2ict/issues/894) AG WG Review: 1.4.8 Visual Presentation (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬6 · Editorial, Please Review
- [w3c/wcag2ict#995](https://github.com/w3c/wcag2ict/issues/995) AG WG Review: SC problematic for closed functionality, new content for level AAA - WCAG2ICT guidance  
  closed · Issue · @pday1 · 💬6 · Editorial, Please Review
- [w3c/wcag2ict#978](https://github.com/w3c/wcag2ict/issues/978) AG WG Review: 2.4.13 Focus Appearance (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬6 · Please Review
- [w3c/wcag2ict#953](https://github.com/w3c/wcag2ict/issues/953) AG WG Review: 3.3.5 Help (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬6 · Please Review
- [w3c/wcag2ict#912](https://github.com/w3c/wcag2ict/issues/912) AG WG Review: WCAG2ICT adding level AAA success criteria  
  closed · Issue · @pday1 · 💬5 · Please Review
- [w3c/wcag2ict#889](https://github.com/w3c/wcag2ict/issues/889) AG WG Review: 1.2.7 Extended Audio Description (Prerecorded) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Please Review
- [w3c/wcag2ict#899](https://github.com/w3c/wcag2ict/issues/899) AG WG Review: 2.2.5 Re-authenticating (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Please Review
- [w3c/wcag2ict#915](https://github.com/w3c/wcag2ict/issues/915) AG WG Review: 2.4.8 Location (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Editorial, Please Review
- [w3c/wcag2ict#927](https://github.com/w3c/wcag2ict/issues/927) AG WG Review: 2.4.12 Focus Not Obscured (Enhanced) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Editorial, Please Review
- [w3c/wcag2ict#929](https://github.com/w3c/wcag2ict/issues/929) AG WG Review: 3.3.6 Error Prevention (All) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Editorial, Please Review
- [w3c/wcag2ict#951](https://github.com/w3c/wcag2ict/issues/951) AG WG Review: 2.5.5 Target Size (Enhanced) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬4 · Editorial, Please Review
- [w3c/wcag2ict#989](https://github.com/w3c/wcag2ict/issues/989) Comments on Level AAA success criteria: Introductory content contains an editor's note rather than a regular note  
  closed · Issue · @maryjom · 💬4
- [w3c/wcag2ict#993](https://github.com/w3c/wcag2ict/issues/993) Interpretation of web terminology in an non-web context: 2nd paragraph after Note 2 is not correct for the new EN 301 549 version  
  closed · Issue · @maryjom · 💬3
- [w3c/wcag2ict#988](https://github.com/w3c/wcag2ict/issues/988) Recommend adding a "Comparison with the December 2025 Note" section  
  closed · Issue · @maryjom · 💬3
- [w3c/wcag2ict#1003](https://github.com/w3c/wcag2ict/issues/1003) 1.2.6 Sign Language (Prerecorded): the comment should acknowledge Deaf signers  
  closed · Issue · @mitchellevan · 💬3
- [w3c/wcag2ict#890](https://github.com/w3c/wcag2ict/issues/890) AG WG Review: 1.2.8 Media Alternative (Prerecorded) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬2 · Editorial, Please Review
- [w3c/wcag2ict#990](https://github.com/w3c/wcag2ict/issues/990) 1.2.6 Sign Language (Prerecorded) - Suggest a few edits to Note 1  
  closed · Issue · @maryjom · 💬2
- [w3c/wcag2ict#930](https://github.com/w3c/wcag2ict/issues/930) AG WG Review: 3.3.9 Accessible Authentication (Enhanced) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬2 · Please Review
- [w3c/wcag2ict#943](https://github.com/w3c/wcag2ict/issues/943) AG WG Review: 3.1.4 Abbreviations (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬2 · Please Review
- [w3c/wcag2ict#910](https://github.com/w3c/wcag2ict/issues/910) AG WG Review: 2.3.2 Three Flashes (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬1 · Editorial, Please Review
- [w3c/wcag2ict#1001](https://github.com/w3c/wcag2ict/issues/1001) General editorial comments on the WCAG2ICT draft  
  closed · Issue · @maryjom · 💬1 · Editorial
- [w3c/wcag2ict#1002](https://github.com/w3c/wcag2ict/issues/1002) Key Terms: Comments on changes to this section  
  closed · Issue · @maryjom · 💬1 · Editorial
- [w3c/wcag2ict#1005](https://github.com/w3c/wcag2ict/issues/1005) non-web documents AND/OR non-web software  
  closed · Issue · @GreggVan · 💬1
- [w3c/wcag2ict#891](https://github.com/w3c/wcag2ict/issues/891) AG WG Review: 1.2.9 Audio-only (Live) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬1 · Please Review
- [w3c/wcag2ict#888](https://github.com/w3c/wcag2ict/issues/888) AG WG Review: 1.2.6 Sign Language (Prerecorded) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬1 · Please Review
- [w3c/wcag2ict#901](https://github.com/w3c/wcag2ict/issues/901) AG WG Review: Brief overview at start of comments on level AAA section - WCAG2ICT guidance  
  closed · Issue · @pday1 · 💬1 · Please Review
- [w3c/wcag2ict#1006](https://github.com/w3c/wcag2ict/issues/1006) AG WG Review - tidy up  
  closed · Issue · @pday1 · 💬1
- [w3c/wcag2ict#574](https://github.com/w3c/wcag2ict/issues/574) Add editor's notes for FPWD AAA publication  
  closed · Issue · @maryjom · 💬0 · Project task, AAA
- [w3c/wcag2ict#575](https://github.com/w3c/wcag2ict/issues/575) Add/update editor's notes for publication adding AAA criteria  
  closed · Issue · @maryjom · 💬0 · Project task, AAA
- [w3c/wcag2ict#928](https://github.com/w3c/wcag2ict/issues/928) AG WG Review: 3.2.5 Change on Request (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#942](https://github.com/w3c/wcag2ict/issues/942) AG WG Review: 3.1.3 Unusual Words (Level AAA)  WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#952](https://github.com/w3c/wcag2ict/issues/952) AG WG Review: 2.5.6 Concurrent Input Mechanisms (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#916](https://github.com/w3c/wcag2ict/issues/916) AG WG Review: 2.4.9 Link Purpose (Link Only) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#911](https://github.com/w3c/wcag2ict/issues/911) AG WG Review: 2.3.3 Animation from Interactions (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#898](https://github.com/w3c/wcag2ict/issues/898) AG WG Review: 2.2.4 Interruptions (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#897](https://github.com/w3c/wcag2ict/issues/897) AG WG Review: 2.2.3 No Timing (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#895](https://github.com/w3c/wcag2ict/issues/895) AG WG Review: 1.4.9 Images of Text (No Exception) (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [w3c/wcag2ict#893](https://github.com/w3c/wcag2ict/issues/893) AG WG Review: 1.4.7 Low or No Background Audio (Level AAA) WCAG2ICT Guidance  
  closed · Issue · @pday1 · 💬0 · Please Review
- [act-rules/act-rules.github.io#2472](https://github.com/act-rules/act-rules.github.io/issues/2472) WCAG Understanding docs, "Test Rules" section, "Test Rules are Partial Checks"  
  updated · Issue · @dan-tripp-siteimprove · 💬4 · Agenda item
- [act-rules/act-rules.github.io#2466](https://github.com/act-rules/act-rules.github.io/pull/2466) Update role-required-states-and-properties per ARIA 1.3  
  updated · PR · @shunguoy · 💬3 · Rule, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2445](https://github.com/act-rules/act-rules.github.io/pull/2445) Create content-present-reflow-sc9kkf  
  updated · PR · @WilcoFiers · 💬3 · Rule
- [act-rules/act-rules.github.io#2450](https://github.com/act-rules/act-rules.github.io/pull/2450) [rule]update to Aria 1.3: ARIA allowed accessibility child roles  
  updated · PR · @shunguoy · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2455](https://github.com/act-rules/act-rules.github.io/pull/2455) Update rule ff89c9 (AKA the "context role rule" AKA the "parent role rule") to ARIA 1.3   
  updated · PR · @dan-tripp-siteimprove · 💬2 · WAI-ARIA 1.3

### ARIA WG

- [w3c/aria#2986](https://github.com/w3c/aria/pull/2986) editorial: removes img related content from role=none definition  
  merged · PR · @pkra · 💬2 · editorial, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2986--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2986--wai-aria.netlify.app%2Findex.html) Replaces #2983 and resolves #2982 - Removes text about images in HTML which seems be…
- [w3c/aria#2979](https://github.com/w3c/aria/pull/2979) editorial: Correct the aria-activedescendant value type in the correspondence table  
  merged · PR · @JinDX · 💬2 · editorial, spec:aria
  > Change the `aria-activedescendant` row in the ARIA Attribute Correspondence table to `ID reference` to match the property's definition.
- [w3c/aria#2974](https://github.com/w3c/aria/pull/2974) editorial: Describe the content change in the aria-errormessage example  
  merged · PR · @JinDX · 💬2 · editorial, spec:aria
  > Update the `aria-errormessage` example introduction to describe the text added to the alert.
- [w3c/aria#2977](https://github.com/w3c/aria/pull/2977) editorial: Correct the aria-busy removal comment in the IDL example  
  merged · PR · @JinDX · 💬2 · editorial, spec:aria
  > Correct the example comment to say that removing `aria-busy` makes `el.ariaBusy` return `null`.
- [w3c/aria#2978](https://github.com/w3c/aria/pull/2978) editorial: Fix the closing tag in the braille role description example  
  merged · PR · @JinDX · 💬2 · spec:aria
  > Replace `</div>` with `</article>` to match the opening tag in the second `aria-brailleroledescription` example.
- [w3c/aria#2990](https://github.com/w3c/aria/pull/2990) clarification: role none prohibits global ARIA attributes  
  opened · PR · @pkra · 💬3 · clarification, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2990--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2990--wai-aria.netlify.app%2Findex.html) - /index.html - clear list of prohibited ARIA attributes (cf. below) - add comment t…
- [w3c/aria#2988](https://github.com/w3c/aria/pull/2988) Editorial: HTML-AAM: fill 'Use WAI-ARIA mapping' cells from Core AAM  
  opened · PR · @jnurthen · 💬2 · spec:html-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2988--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2988--wai-aria.netlify.app%2Findex.html) - [html-aam preview](https://deploy-preview-2988--wai-aria.netlify.app/html-aam/inde…
- [w3c/aria#2989](https://github.com/w3c/aria/issues/2989) Consider revising allowed accessibility children of role="menu"  
  opened · Issue · @HadleyLuker · 💬0
  > # Describe your concern The current allowed accessibility child roles for `role="menu"` make it awkward to provide a visible name for a group of menu items. I'm not sure if that was intentional. I think either of these implementations would be reasonable: ``` <div role="menu"> <div role="group" aria-labelledby="example-group-name-id"> <div id="example-group-name-id">Lorem</div> <div role="menuitem…
- [w3c/aria#2987](https://github.com/w3c/aria/issues/2987) Clarify allowed accessibility children of group within listbox  
  opened · Issue · @giacomo-petri · 💬0
  > According to [this comment](https://github.com/w3c/aria/pull/2929#issuecomment-7003262609) there seems to be some ambiguity about how the group role is intended to be used in the context of a listbox. If you interpret it as "group with allowed accessibility child options", then the [WAI-ARIA APG grouped listbox example](https://www.w3.org/WAI/ARIA/apg/patterns/listbox/examples/listbox-grouped/) wo…
- [w3c/aria#2929](https://github.com/w3c/aria/pull/2929) clarification: text nodes and allowed accessibility child roles  
  closed · PR · @pkra · 💬16 · Agenda, clarification, spec:aria, needs ACT review
- [w3c/aria#2217](https://github.com/w3c/aria/pull/2217) [html-aam PR 510] switch attribute for checkbox inputs  
  closed · PR · @pkra · 💬11 · do not merge, spec:html-aam
- [w3c/aria#2983](https://github.com/w3c/aria/pull/2983) Editorial: Remove redundant "and" and clarify the role="none" example for images  
  closed · PR · @giacomo-petri · 💬4 · editorial, spec:aria
- [w3c/aria#2969](https://github.com/w3c/aria/issues/2969) Refine language on presentational role conflict resolution  
  closed · Issue · @pkra · 💬1 · editorial
- [w3c/aria#2982](https://github.com/w3c/aria/issues/2982) Editorial: Remove redundant "and" in role="none" example for images  
  closed · Issue · @giacomo-petri · 💬0 · editorial
- [w3c/aria#1805](https://github.com/w3c/aria/pull/1805) feat: aria-actions addition to the ARIA spec  
  updated · PR · @smhigley · 💬44 · ARIA 1.3, Agenda, waiting for implementations, spec:core-aam, spec:aria
- [w3c/aria#2237](https://github.com/w3c/aria/pull/2237) Presentational Roles Conflict Resolution - global WAI-ARIA states or properties on inherited presentational roles  
  updated · PR · @giacomo-petri · 💬23 · Agenda, User Agent Tests, spec:aria
- [w3c/aria#2863](https://github.com/w3c/aria/pull/2863) Update a:not([href]) to map to link role  
  updated · PR · @lolaodelola · 💬20 · Agenda, spec:html-aam
- [w3c/aria#2483](https://github.com/w3c/aria/pull/2483) Clarify Accessibility Parent-Child Relationships for menu, group, and menuitem  
  updated · PR · @giacomo-petri · 💬17 · Agenda, clarification, spec:aria
- [w3c/aria#2210](https://github.com/w3c/aria/pull/2210) [accname PR 183] Step "Embedded Control" includes controls with value that are directly referenced by labelledby or describedby  
  updated · PR · @pkra · 💬11 · needs-automated-test, spec:accname
- [w3c/aria#2221](https://github.com/w3c/aria/pull/2221) [html-aam PR 451] clarify img mappings  
  updated · PR · @pkra · 💬9 · spec:html-aam, needs-issues-on-browsers
- [w3c/aria#2200](https://github.com/w3c/aria/pull/2200) [core-aam PR 221]  Update: UIA mappings for elements that had control type text  
  updated · PR · @pkra · 💬9 · waiting for implementations, spec:core-aam
- [w3c/aria#2423](https://github.com/w3c/aria/issues/2423) A generic element (with aria-live) intervening with the parent/descendant relationship.  
  updated · Issue · @giacomo-petri · 💬7 · Agenda
- [w3c/aria#2976](https://github.com/w3c/aria/pull/2976) Include the minimum in aria-valuenow midpoint fallbacks  
  updated · PR · @JinDX · 💬4 · Agenda, spec:aria
- [w3c/aria#2836](https://github.com/w3c/aria/issues/2836) Text nodes and Allowed Accessibility Child Roles  
  updated · Issue · @giacomo-petri · 💬3 · needs champion!
- [w3c/aria#2205](https://github.com/w3c/aria/pull/2205) [core-aam PR 153] core-aam: aria-haspopup at button should not change role except for menu and true  
  updated · PR · @pkra · 💬3 · waiting for implementations, spec:core-aam, Has consensus
- [w3c/aria#2938](https://github.com/w3c/aria/issues/2938) updating the language in Section 7 (Accessibility Tree) beyond DOM nodes  
  updated · Issue · @pkra · 💬2
- [w3c/aria#2984](https://github.com/w3c/aria/pull/2984) HTML-AAM: map target attribute to link-target object attribute for IA2 and ATK  
  updated · PR · @KateZhaoTR · 💬2 · Agenda, spec:html-aam
- [w3c/aria#2203](https://github.com/w3c/aria/pull/2203) [core-aam PR 117] Generic Role Section  
  updated · PR · @pkra · 💬2 · spec:core-aam
- [w3c/aria#2966](https://github.com/w3c/aria/issues/2966) ACT review: Further clarify `generic` inclusion/exclusion in accessibility tree  
  updated · Issue · @shunguoy · 💬2 · Agenda, needs ACT review
- [w3c/aria#2975](https://github.com/w3c/aria/pull/2975) Correct the completeness condition for implicit aria-setsize  
  updated · PR · @JinDX · 💬2 · Agenda, spec:aria
- [w3c/aria#2973](https://github.com/w3c/aria/pull/2973) Remove the live-region-only restriction from the aria-errormessage note  
  updated · PR · @JinDX · 💬2 · Agenda, spec:aria
- [w3c/aria#2980](https://github.com/w3c/aria/pull/2980) chore: Resolve ARIA and AccName links in Core AAM CRD builds  
  updated · PR · @JinDX · 💬2 · spec:core-aam
- [w3c/aria#2985](https://github.com/w3c/aria/issues/2985) Consider marking role=link as a feature not generally meant for authors  
  updated · Issue · @scottaohara · 💬1 · Agenda
- [w3c/aria-practices#3490](https://github.com/w3c/aria-practices/pull/3490) Preview 3477 - Do Not Review or Merge  
  opened · PR · @mcking65 · 💬2
  > ## Do not Review or Merge For security reasons, this repo currently cannot automatically generate previews of pull requests made from forks. This PR is a manual alternative that provides a Netlify Preview for #3477. Please provide all feedback on the PR in #3477. ## Editor Instructions for Updating the Preview If new commits are pushed to the contributor's fork, this preview has to be updated manu…
- [w3c/aria-practices#3492](https://github.com/w3c/aria-practices/pull/3492) Table Example: Remove rowgroup wrappers from the table  
  opened · PR · @jsabutis · 💬0
  > ## What Removes the two `<div role="rowgroup">` wrappers from the table example, as agreed in the [2025-02-25 APG meeting](https://www.w3.org/2025/02/25-aria-apg-minutes.html): they serve no purpose in the example and only add code that people copy. - `table.html`: the header row and the body rows are now direct children of the `table` element. The `rowgroup` row is removed from the Role, Property…
- [w3c/aria-practices#3491](https://github.com/w3c/aria-practices/pull/3491) Explain aria-current in the navigation tree example  
  opened · PR · @emmjaymedia · 💬0
  > Add a note to the Navigation Treeview Example explaining how `aria-current="page"` identifies the displayed page and why the example omits `aria-selected`. Closes #3371
- [w3c/aria-practices#3488](https://github.com/w3c/aria-practices/pull/3488) [Preview for PR 3477 - Do Not Review or Merge] Slider Examples: Move the thumb on pointer down when the rail is pressed  
  opened · PR · @mcking65 · 💬0
- [w3c/aria-practices#3489](https://github.com/w3c/aria-practices/pull/3489) Preview for Slider Examples: Move the thumb on pointer down when the rail is pressed  
  closed · PR · @mcking65 · 💬1
- [w3c/aria-practices#3487](https://github.com/w3c/aria-practices/pull/3487) [Preview for 3477 - Do Not Review or Merge] Slider Examples: Move the thumb on pointer down when the rail is pressed  
  closed · PR · @mcking65 · 💬1
- [w3c/aria-practices#3462](https://github.com/w3c/aria-practices/pull/3462) Update workflows  
  updated · PR · @remibetin · 💬7
- [w3c/aria-practices#3353](https://github.com/w3c/aria-practices/issues/3353) Select-Only Combobox example: list popup not operable with arrows when Voice Over is on (on Chrome)  
  updated · Issue · @claurennt · 💬6 · Feedback
- [w3c/aria-practices#3371](https://github.com/w3c/aria-practices/issues/3371) Navigation Tree View Sets State not in Tree View Pattern  
  updated · Issue · @jonahShaf · 💬3 · enhancement, editorial, good first issue
- [w3c/aria-practices#3477](https://github.com/w3c/aria-practices/pull/3477) Slider Examples: Move the thumb on pointer down when the rail is pressed  
  updated · PR · @Ritesh7202 · 💬2
- [w3c/html-aam#620](https://github.com/w3c/html-aam/issues/620) Add AXRoleDescription mapping for <output>  
  closed · Issue · @neet · 💬11 · Agenda
- [w3c/html-aam#122](https://github.com/w3c/html-aam/issues/122) 'Use WAI-ARIA mapping' is not descriptive  
  updated · Issue · @asurkov · 💬10 · editorial, spec chore, Clarification
- [w3c/aria-at#1422](https://github.com/w3c-cg/aria-at/issues/1422) Resolving conflicting VoiceOver results: "Request information about a disabled button" (Disabled HTML Button Element, Test 3, V26.10.07)  
  opened · Issue · @mcking65 · 💬1 · feedback, vo
  > ## Description of Behavior Amruth didn't get output whereas Joe observed expected output. Open question for @AmruthRaj-David: Are you sure your function keys were operating as functions keys? Please repeat the test, but before executing it, ensure the function keys are operating as function keys by pressing ctrl-opt-F8. If the VoiceOver utility does not open, check your keyboard settings: [Change …
- [w3c/aria-at#1423](https://github.com/w3c-cg/aria-at/issues/1423) The relative visual weights of percentage pills are misleading  
  opened · Issue · @mitchellevan · 💬0
  > ### Currently The table of percentages has a usability issue. The table gives the false impression that column 4 (the rightmost one) has higher relative support levels than it actually does. This is because column 4 is wider than columns 2 and 3, and the percentage pills expand to fill the width of the column. https://aria-at.w3.org/reports, Firefox screenshot: <img width="1307" height="152" alt="…

### APA / 水平レビュー

- [w3c/a11y-request#202](https://github.com/w3c/a11y-request/issues/202) Web Application Manifest 2026-11-18 > 2027-01-18  
  opened · Issue · @siusin · 💬0 · LC, REVIEW REQUESTED, pending, s:appmanifest
  > In the issue title above add the document name followed by the date of this request, then the date of your proposed deadline for comments. - name of spec to be reviewed: Web Application Manifest - shortname: appmanifest - URL of spec: https://www.w3.org/TR/2026/WD-appmanifest-20261118/ - What and when is your next expected transition? CR - What has changed since any previous review? - Please point…
- [w3c/a11y-request#153](https://github.com/w3c/a11y-request/issues/153) rdf12-n-quads 2026-03-22 > 2026-04-24  
  closed · Issue · @ktk · 💬1 · LC, REVIEW REQUESTED, s:rdf12-n-quads
- [w3c/a11y-request#152](https://github.com/w3c/a11y-request/issues/152) rdf12-turtle 2026-03-22 > 2026-04-24  
  closed · Issue · @ktk · 💬0 · LC, REVIEW REQUESTED, s:rdf12-turtle
- [w3c/a11y-request#154](https://github.com/w3c/a11y-request/issues/154) rdf12-trig 2026-03-22 > 2026-04-24  
  updated · Issue · @ktk · 💬1 · LC, REVIEW REQUESTED, s:rdf12-trig
- [w3c/adapt#338](https://github.com/w3c/adapt/pull/338) Refine agentic AI explainer and Proposed W3C Note for integration patterns  
  merged · PR · @abhina-kumar · 💬0
  > Refine agentic AI explainer and Proposed W3C Note for integration patterns
- [w3c/adapt#340](https://github.com/w3c/adapt/issues/340) account-settings  
  opened · Issue · @abhina-kumar · 💬2 · Discoverable Destinations
  > It may be required for Agents
- [w3c/adapt#341](https://github.com/w3c/adapt/issues/341) accessibility-preferences  
  opened · Issue · @abhina-kumar · 💬2 · Discoverable Destinations
  > This may be required by Agents
- [w3c/adapt#339](https://github.com/w3c/adapt/pull/339) Separate Note and explainer content, remove duplication, editorial cleanup  
  opened · PR · @abhina-kumar · 💬0
- [w3c/csswg-drafts#5038](https://github.com/w3c/csswg-drafts/issues/5038) [css-color-adjust] Properties to control backplates?  
  updated · Issue · @chrishtr · 💬8 · Agenda+, a11y-tracker, css-color-adjust-1, css-color-adjust-2

### WHATWG

- [whatwg/html#13286](https://github.com/whatwg/html/pull/13286) Editorial: use the navigable variable when creating a Document  
  merged · PR · @annevk · 💬0
  > "Create and initialize a Document object" binds navigable to navigationParams's navigable, but two steps still spelled out the latter. *** <a href="https://whatpr.org/html/13286/document-lifecycle.html" title="Last updated on Nov 19, 2026, 10:22 AM UTC (ae1e60c)">/document-lifecycle.html</a> ( <a href="https://whatpr.org/html/13286/94e4f34...ae1e60c/document-lifecycle.html" title="Last updated on …
- [whatwg/html#13268](https://github.com/whatwg/html/pull/13268) Resolve the focused area’s document during a focus update  
  opened · PR · @JinDX · 💬11
  > Derive the document from the current focusable area’s DOM anchor, then use that document when checking and updating its focused area and ongoing-navigation flag. *** <a href="https://whatpr.org/html/13268/interaction.html" title="Last updated on Nov 18, 2026, 11:48 PM UTC (a4f442d)">/interaction.html</a> ( <a href="https://whatpr.org/html/13268/985d443...a4f442d/interaction.html" title="Last updat…
- [whatwg/html#13281](https://github.com/whatwg/html/pull/13281) Don't scroll in focus() when the focus doesn't move  
  opened · PR · @mrego · 💬5
  > focus() now only scrolls the element into view and indicates focus when the focus actually moves. This matches implementations, which neither scroll nor change the focus indication (e.g., :focus-visible) when focus() is called on the element that already has focus, whatever the preventScroll and focusVisible options are. For a shadow host that delegates focus, "get the focusable area" now returns …
- [whatwg/html#13299](https://github.com/whatwg/html/issues/13299) "topmost clicked popover" doesn't handle targetPopover or clickedPopover being null  
  opened · Issue · @skyz1 · 💬3
  > ### What is the issue with the HTML Standard? While implementing servo/servo#50044, I noticed that [topmost clicked popover](https://html.spec.whatwg.org/multipage/#topmost-clicked-popover) doesn't handle targetPopover or clickedPopover being null. Steps 1 sets clickedPopover to the result [nearest inclusive open popover](https://html.spec.whatwg.org/multipage/#nearest-inclusive-open-popover). Tha…
- [whatwg/html#13303](https://github.com/whatwg/html/pull/13303) Let "get the popover stack position" take null  
  opened · PR · @josepharhar · 💬0
  > "Topmost clicked popover" passes the results of "nearest inclusive open popover" and "nearest inclusive target popover" to "get the popover stack position". Either can be null, for example when the click is outside every popover, but "get the popover stack position" only accepted an HTML element. Make it accept null and return 0, which is lower than the position of any showing auto or hint popover…
- [whatwg/html#13298](https://github.com/whatwg/html/issues/13298) "nearest inclusive target popover" is missing a final return step  
  opened · Issue · @skyz1 · 💬0
  > ### What is the issue with the HTML Standard? While implementing servo/servo#50044, I noticed that [nearest inclusive target popover](https://html.spec.whatwg.org/multipage/#nearest-inclusive-target-popover) has no return value for the case where no node has a matching target popover. The algorithm walks up the flat tree and only return early when it finds a node with an open target popover in the…
- [whatwg/html#13283](https://github.com/whatwg/html/issues/13283) Focus order ambiguous after opening popover from trigger with negative tabindex  
  opened · Issue · @jamesnw · 💬0 · topic: focus, topic: popover
  > ### What is the issue with the HTML Standard? The [tabindex-ordered focus navigation scope](https://html.spec.whatwg.org/multipage/interaction.html#tabindex-ordered-focus-navigation-scope) step seems to explicitly exclude [focus navigation scope owners](https://html.spec.whatwg.org/multipage/interaction.html#focus-navigation-scope-owner) with a negative tabindex. My read of this is that opening a …
- [whatwg/html#13280](https://github.com/whatwg/html/issues/13280) Focusing steps: the "already focused" check never matches without system focus  
  opened · Issue · @mrego · 💬0 · topic: focus
  > ### What is the issue with the HTML Standard? Step 5 of the [focusing steps](https://html.spec.whatwg.org/multipage/interaction.html#focusing-steps) returns early when "new focus target is the [currently focused area of a top-level traversable](https://html.spec.whatwg.org/multipage/interaction.html#currently-focused-area-of-a-top-level-traversable)". But that algorithm starts with "If *traversabl…
- [whatwg/html#13279](https://github.com/whatwg/html/issues/13279) `focus()` scrolls its target into view even if a focus event handler moved the focus elsewhere  
  opened · Issue · @mrego · 💬0 · topic: focus
  > ### What is the issue with the HTML Standard? If a `focus` event handler moves the focus to another element while `focus()` is running, the spec scrolls the original target into view at the end, so the element that actually ends up focused is scrolled out of view: ```html <div id="a" tabindex="-1" style="margin-top: 200vh"></div> <div id="b" tabindex="-1" style="margin-top: 200vh"></div> <script> …
- [whatwg/html#13276](https://github.com/whatwg/html/issues/13276) Sequential focus navigation order for manually assigned slottables  
  opened · Issue · @frehner · 💬0 · topic: shadow, topic: focus
  > ### What is the issue with the HTML Standard? With `slotAssignment: "manual"`, `slot.assign()` sets assigned nodes in dev-assigned order, so rendering and the accessibility tree follow that order. Sequential focus navigation orders a slot's scope in "shadow-including tree order" ([tabindex](https://html.spec.whatwg.org/multipage/interaction.html#attr-tabindex)), which is the host's child order. Wh…
- [whatwg/html#4180](https://github.com/whatwg/html/issues/4180) <input type=checkbox switch>  
  closed · Issue · @atishay · 💬77 · addition/proposal, topic: rendering, accessibility, topic: forms, i18n-tracker
- [whatwg/html#11970](https://github.com/whatwg/html/pull/11970) Remove the inert document from the HTML fragment parsing algorithm  
  closed · PR · @foolip · 💬2
- [whatwg/html#4219](https://github.com/whatwg/html/issues/4219) Syntax for <template> variables  
  updated · Issue · @indolering · 💬14 · addition/proposal, needs implementer interest, needs incubation
- [whatwg/html#11839](https://github.com/whatwg/html/issues/11839) [focus-without-user-activation] Clarify focus behavior across browsing contexts when policy is denied  
  updated · Issue · @ffiori · 💬12 · topic: focus
- [whatwg/html#6077](https://github.com/whatwg/html/issues/6077) Add option to Element.focus() to specify async application  
  updated · Issue · @chrishtr · 💬10 · topic: focus
- [whatwg/html#4512](https://github.com/whatwg/html/issues/4512) The behaviour for repeated calls to `focus({ preventScroll })` should be clarified  
  updated · Issue · @mbrodesser · 💬8 · interop, topic: focus
- [whatwg/html#4151](https://github.com/whatwg/html/issues/4151) WebDriver extension for sequential focus navigation  
  updated · Issue · @foolip · 💬6 · topic: focus
- [whatwg/html#11505](https://github.com/whatwg/html/issues/11505) Focusing of dead <area>s is wonky and non-compliant in browsers.  
  updated · Issue · @Psychpsyo · 💬6 · needs tests, topic: focus
- [whatwg/html#6694](https://github.com/whatwg/html/issues/6694) Specify scroll into view for find-in-page and sequential focus navigation  
  updated · Issue · @zcorpan · 💬5 · topic: navigation
- [whatwg/html#12132](https://github.com/whatwg/html/issues/12132) Simplify inset styles for dialog  
  updated · Issue · @Loirooriol · 💬3 · topic: style, topic: dialog
- [whatwg/html#11211](https://github.com/whatwg/html/issues/11211) Should focus fixup be its own "update the rendering" phase  
  updated · Issue · @emilio · 💬3 · topic: focus
- [whatwg/html#11873](https://github.com/whatwg/html/issues/11873) Focus chain algorithm and firing focus events  
  updated · Issue · @dSalieri · 💬3 · topic: focus
- [whatwg/html#8663](https://github.com/whatwg/html/issues/8663) Proposal: a concise syntax offering a more general, less brittle alternative to Markdown and its variants  
  updated · Issue · @bford · 💬1 · addition/proposal, needs incubation
- [whatwg/html#13116](https://github.com/whatwg/html/issues/13116) Can a focusable element match `:active` if it has no activation behavior?  
  updated · Issue · @cdoublev · 💬1 · topic: focus
- [whatwg/html#12329](https://github.com/whatwg/html/issues/12329) Focus update steps do not match browser behavior when Element#focus() is called in a blur event handler  
  updated · Issue · @mrobinson · 💬1 · topic: focus
- [whatwg/html#12131](https://github.com/whatwg/html/issues/12131) What's about accessible semantics of a popover?  
  updated · Issue · @kantoche · 💬1 · accessibility, topic: popover
- [whatwg/html#11268](https://github.com/whatwg/html/issues/11268) Should "nearest inclusive open popover" check that `currentNode` is a `HTMLElement`?  
  updated · Issue · @Gingeh · 💬1 · topic: popover
- [whatwg/html#8680](https://github.com/whatwg/html/issues/8680) Should the `dialog` element be considered interactive content?  
  updated · Issue · @gnpivo · 💬0 · topic: dialog
- [whatwg/html#6061](https://github.com/whatwg/html/issues/6061) Proposal: HTML use of remote alt text; matching extension/formalization for HTTP Content-Disposition & MIME [xpost html-aam]  
  updated · Issue · @saizai · 💬0 · addition/proposal, accessibility
- [whatwg/html#10885](https://github.com/whatwg/html/issues/10885) ARIA and Accessibility API in HTML specification  
  updated · Issue · @dSalieri · 💬0 · accessibility
- [whatwg/html#12125](https://github.com/whatwg/html/issues/12125) Editorial anomaly re "blocked by a modal dialog"  
  updated · Issue · @jmdyck · 💬0 · editorial, topic: dialog
- [whatwg/html#12287](https://github.com/whatwg/html/issues/12287) Behavior of showModal on dialog within a hidden container  
  updated · Issue · @Nettsentrisk · 💬0 · topic: dialog
- [whatwg/html#13105](https://github.com/whatwg/html/issues/13105) Should `focus-without-user-activation` be able to allow cross-origin autofocus?  
  updated · Issue · @ffiori · 💬0 · topic: focus
- [whatwg/html#12470](https://github.com/whatwg/html/issues/12470) [focus-without-user-activation] Restricted frames should not be authorized by the target frame's user activation  
  updated · Issue · @ffiori · 💬0 · topic: focus
- [whatwg/html#12343](https://github.com/whatwg/html/issues/12343) Allow multiple elements with the same nearest ancestor `autofocus` scoping root element to have `autofocus`  
  updated · Issue · @andyearnshaw · 💬0 · topic: focus
- [whatwg/html#12032](https://github.com/whatwg/html/issues/12032) [focus-without-user-activation] Parent frame should be able to focus a child with policy denied  
  updated · Issue · @ffiori · 💬0 · topic: focus
- [whatwg/html#9973](https://github.com/whatwg/html/issues/9973) Should the "focus update steps" consider an `input` element's "input activation steps" rather than just its "activation steps"?  
  updated · Issue · @trflynn89 · 💬0 · topic: focus
- [whatwg/html#12799](https://github.com/whatwg/html/issues/12799) `autofocus` can be flaky on a custom element that’s defined asynchronously  
  updated · Issue · @marchbox · 💬0 · topic: focus
- [whatwg/html#12469](https://github.com/whatwg/html/issues/12469) Missing null check in potentially-reset-the-focus  
  updated · Issue · @ltenmoz · 💬0 · topic: focus
- [whatwg/html#12386](https://github.com/whatwg/html/issues/12386) Native Popover API: Esc key causes focus loss with nested popovers  
  updated · Issue · @shanthambi · 💬0 · topic: popover
- [whatwg/html#11886](https://github.com/whatwg/html/issues/11886) Changing of the focus chain algorithm  
  updated · Issue · @dSalieri · 💬0 · topic: focus
- [whatwg/html#13118](https://github.com/whatwg/html/issues/13118) Reset focus when closing a dialog with no previously focused element  
  updated · Issue · @hjanuschka · 💬0 · topic: focus, topic: dialog
- [whatwg/html#13206](https://github.com/whatwg/html/issues/13206) "Respond to base URL changes" uses undefined variable element  
  updated · Issue · @zcorpan · 💬0 · topic: url

### ブラウザ / AT

- [web-platform-tests/interop-accessibility#265](https://github.com/web-platform-tests/interop-accessibility/issues/265) Meeting: December 2, 2026, @ 9 AM PST  
  opened · Issue · @zcorpan · 💬0 · Agenda+
  > Previous meeting: - #249 This meeting will be December 2, 2026 @ 9AM Pacific. The meeting is usually recurring the first Wednesday of the month. Please let @zcorpan know (or comment below) if you'd like to participate in the meeting and he can add you to the calendar invitation (or anyone who is invited can edit). Use the [Agenda+ label](https://github.com/web-platform-tests/interop-accessibility/…
- [web-platform-tests/interop-accessibility#264](https://github.com/web-platform-tests/interop-accessibility/issues/264) [Accessibility] Required accessibility parent role with multiple role tokens  
  opened · Issue · @giacomo-petri · 💬0
  > Following up on [my comment on #2237](https://github.com/w3c/aria/pull/2237/changes#r4610770087), there seems to be an inconsistency in how user agents expose accessibility children when the required accessibility parent has multiple role tokens. For example: ``` <ul role="list none"> <li tabindex="0">a</li> </ul> ``` In this case, list is the first supported role and should be selected, while non…
- [web-platform-tests/interop-accessibility#249](https://github.com/web-platform-tests/interop-accessibility/issues/249) Meeting: November 4, 2026, @ 9 AM PST  
  closed · Issue · @cookiecrook · 💬0 · Agenda+
- [web-platform-tests/interop-accessibility#259](https://github.com/web-platform-tests/interop-accessibility/issues/259) Discuss whether ReferenceTarget Focus Area proposal needs the new test types  
  updated · Issue · @cookiecrook · 💬4 · Agenda+

## 2. 議事録

- 2026-11-16 COGA TF: https://www.w3.org/2026/11/16-coga-minutes.html
- 2026-11-17 AGWG: https://www.w3.org/2026/11/17-ag-minutes.html
- 2026-11-17 WAI-Adapt TF: https://www.w3.org/2026/11/17-adapt-minutes.html
- 2026-11-18 APA WG: https://www.w3.org/2026/11/18-apa-minutes.html
- 2026-11-18 ARIA-AT CG: https://www.w3.org/2026/11/18-aria-at-minutes.html
- 2026-11-19 ARIA WG: https://www.w3.org/2026/11/19-aria-minutes.html

## 3. フィード

- [WebKit Blog] [Introducing spatial CSS: A developer preview](https://webkit.org/blog/18621/introducing-spatial-css-a-developer-preview/) (2026-11-16)  
  Safari on visionOS 27.3 comes with an important update: a limited feature preview of the proposed spatial CSS API, with an initial focus on working with 3D objects through the &#60;model&#62; element.

## 4. リリース

- [dequelabs/axe-core v4.14.1](https://github.com/dequelabs/axe-core/releases/tag/v4.14.1) (2026-11-16)  
  This patch release contains only bug fixes. Most of them remove false positives, so issue counts will mostly go down: empty-table-header, link-in-text-block, target-size and aria-valid-attr-value (fewer "needs review" results for aria-controls). Two changes can add new issues: - meta-viewport-scale 
- [oxc-project/oxc oxlint_v1.94.0](https://github.com/oxc-project/oxc/releases/tag/oxlint_v1.94.0) (2026-11-16)  
  - dcb465f linter/jsx-a11y/prefer-tag-over-role: Allow role="img" on svg (#29440) (Nadir Ali) - dc5add7 linter/jsx-a11y/lang: Don't report a missing lang attribute (#29441) (Nadir Ali) - 9abb941 linter/jsx-a11y/scope: Preserve effectful attribute values in safe fixes (#29507) (oxc-captain[bot]) - a16
- [GoogleChrome/modern-web-guidance v1.0.1](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.1) (2026-11-16)  
  * Updated the **[slider](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.1/skills/modern-web-guidance/guides/forms/slider.md)** guide to specify minimum 3:1 non-text contrast requirements for custom range tracks and keyboard focus indicators against adjacent colors. * Updated the **[sw

## 5. 新規リポジトリ

- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) ★503 Python — 20 AI testers on 20 different phones, in parallel, on GitHub's free runners: Claude Code agents on iOS Simulators and Android emulators that find broken flows, translation, layout and accessibility bu…  
  topics: accessibility-testing, ai-agents, ai-testing, android, android-emulator, claude, claude-code, e2e-testing
- [nimraabid-hub/gta-6-controller-layout-presets](https://github.com/nimraabid-hub/gta-6-controller-layout-presets) ★145 TypeScript — Controller layouts for GTA 6, ready to drop in and play.  
  topics: accessibility, configuration, controller, ergonomics, gamepad, input-mapping, keybindings, presets
- [championkazekagemold/wallpaper-engine-free](https://github.com/championkazekagemold/wallpaper-engine-free) ★101 JavaScript — Wallpaper Engine Free is a free desktop wallpaper project designed to bring your screen to life. Discover beautiful animated wallpapers, customize your desktop environment, and create a unique visual …  
  topics: free-theme, open-source-wallpaper, theme-customization, theme-customizer, wallpaper-crack, wallpaper-customization, wallpaper-engine-community, wallpaper-free-tools
- [detailedinc/FREE-AI-AGENT-CODER](https://github.com/detailedinc/FREE-AI-AGENT-CODER) ★64  — FREE AI AGENT CODER – Free Cloud-Based AI Programmer for Windows FREE AI AGENT CODER is a free, cloud-based AI programming assistant designed to make software development easier, faster, and more acce…  
  topics: 
- [asimawdah/material-expressive-skill](https://github.com/asimawdah/material-expressive-skill) ★47 Python — An AI Agent Skill for designing, implementing, and reviewing production-ready interfaces with Material 3 Expressive across Android, Flutter, Web, and other platforms. Covers expressive design principl…  
  topics: agent-skills, ai-agents, flutter, jetpack-compose, kotlin, material-3-expressive, material-3-expressive-design, material-design
- [Mudb0y/linda](https://github.com/Mudb0y/linda) ★37 Python — Linda Is Non-visual Desktop Access: the NVDA screen reader brought to the Linux desktop. Independent of NV Access.  
  topics: a11y, accessibility, at-spi, linux, nvda, screen-reader
- [Phz-06/agent-frontdesk](https://github.com/Phz-06/agent-frontdesk) ★30 TypeScript — One web page for every desktop AI on your computer. Send a new AI one prompt and it connects itself. Works with Codex, Claude and Antigravity today.  
  topics: accessibility, agent-ui, ai-agents, antigravity, chatgpt, claude, claude-code, codex
- [jakob-meyer/unaverage](https://github.com/jakob-meyer/unaverage) ★28 JavaScript — Design skill for Claude, Claude Code and Codex that aims for studio-level results instead of the generic AI look: websites, product UI, decks, social posts, ads and brand. Asks about your world first,…  
  topics: accessibility, agent-skills, ai-design, branding, claude-code, claude-code-plugin, claude-skills, codex
- [TheVicky1/HandsFree](https://github.com/TheVicky1/HandsFree) ★18 TypeScript — Turn natural speech into instant, deterministic macOS actions. Voice-driven desktop assistant with sub-2ms matching, clipboard isolation, and an in-browser virtual macOS simulator.  
  topics: accessibility, desktop-automation, hactoberfest, macos, open-source, react, swift, tailwindcss
- [ahmedgourmat/Frontend-roadmap](https://github.com/ahmedgourmat/Frontend-roadmap) ★15 TypeScript — 73 frontend interview questions, junior to senior. Each starts with a real bug running live in your browser: break it, think, then reveal the fix. Learning map with progress, English and French.  
  topics: accessibility, coding-interviews, css, frontend, frontend-interview, frontend-roadmap, interview-preparation, interview-questions
- [ViviBeri/webcraft-pro](https://github.com/ViviBeri/webcraft-pro) ★9 JavaScript — A framework-agnostic engineering toolkit for AI agents — 44 skills, 8 stages, and verifiable quality workflows.  
  topics: accessibility, agent-skills, ai-agents, automation, developer-tools, framework-agnostic, frontend, performance
- [mizchi/veriss](https://github.com/mizchi/veriss) ★7 JavaScript — verified accessible style sheet and prover  
  topics: 
- [gsel001/one-meal-forward](https://github.com/gsel001/one-meal-forward) ★6 Python — SDG 2: Zero Hunger. Free, open-source volunteer collaboration: meaningful tasks for writers, translators, researchers, designers, and developers.  
  topics: accessibility, hunger, open-source, sdg-2, social-good, volunteering
- [DavidMolina001/swap](https://github.com/DavidMolina001/swap) ★5 Swift — Swap window switcher: hold Option, tap Tab, pick any window from a last-used list, one page per desktop. macOS (Accessibility only) and Windows. MIT.  
  topics: accessibility, alt-tab, macos, productivity, swift, window-switcher, windows
- [Muratuzun0/qa-guardian](https://github.com/Muratuzun0/qa-guardian) ★5 TypeScript — Open-source CLI for website testing, accessibility checks, API smoke tests, and regression detection.  
  topics: 
- [qualixar/brief2motion](https://github.com/qualixar/brief2motion) ★4 JavaScript — Website animation skill for Claude Code and Codex. Write a plain brief, get a site or landing page with GSAP ScrollTrigger scroll animation, three.js 3D, kinetic type and page transitions, in 32 visua…  
  topics: 3d-website, accessibility, agent-skills, claude-code, claude-skills, codex, design-systems, framer-motion
- [nkzw-tech/typeahead](https://github.com/nkzw-tech/typeahead) ★4 TypeScript — An accessible, customizable React typeahead with Unicode-aware search.  
  topics: 
- [tobi/shopify-storefront-ux-sdk](https://github.com/tobi/shopify-storefront-ux-sdk) ★4 TypeScript — Accessible, agent-ready storefront components for Shopify's Storefront API, built on ui-sdk  
  topics: 
- [moisesaguiarjunior/handcrafted_flutter](https://github.com/moisesaguiarjunior/handcrafted_flutter) ★3 Dart — Handmade surfaces for Flutter: seeded paper, cloth, leather and EVA textures, contour stitching, watercolor, relief and accessible finite animation around native widgets.  
  topics: accessibility, animation, creative-coding, custom-paint, dart, embroidery, fabric, flutter
- [mohamadkhoshnava/scroll-wheel-fix](https://github.com/mohamadkhoshnava/scroll-wheel-fix) ★3 C++ — Fix mouse scroll wheel jumping, bouncing and random reverse scrolling on macOS, Windows and Linux. Brand-independent input filter with automatic builds.  
  topics: accessibility, cpp, linux, logitech, macos, menubar, mouse, mouse-wheel
- [layer8labs8/EYRA](https://github.com/layer8labs8/EYRA) ★3 Rust — Eye + Ear + Action for AI agents on Windows. Single-binary Rust MCP server: sees any app as compact text (UI Automation + OCR) - Chrome, Edge, File Explorer, Office, Electron apps, games - hears syste…  
  topics: accessibility, ai-agents, claude, computer-use, desktop-automation, gemini, gemini-cli-extension, mcp
- [VladislavKorzh/trayui](https://github.com/VladislavKorzh/trayui) ★3 HTML — A design system in plain HTML and CSS: 108 components, 64 blocks, 10 themes. Three files, no build step.  
  topics: accessibility, agent-skill, agent-skills, claude-plugins, claude-skill, claude-skills, component-library, css
- [racheleasen/iris_vision](https://github.com/racheleasen/iris_vision) ★3 Python — Experimental webcam-based gaze tracking for accessible communication. Explore real-time eye tracking, single-point calibration, and gaze interaction using consumer hardware.  
  topics: accessibility, accessibility-testing, accessibility-tools, assistive-technology, augmentative-communication, computer-vision, computer-vision-opencv, eye-tracking
- [fanyzp/unofficial-instagram-mcp](https://github.com/fanyzp/unofficial-instagram-mcp) ★3 JavaScript — Instagram, now accessible to your AI agent.  
  topics: ai-agent, automation, instagram, mcp, mcp-server, model-context-protocol, playwright
- [ayushcmd/iitp-cet-mock](https://github.com/ayushcmd/iitp-cet-mock) ★3 HTML — Unofficial IIT Patna CET website replica built with HTML5, CSS3 and vanilla JavaScript for frontend learning, responsive UI design and accessibility practice.  
  topics: css3, educational-project, html5, iit-patna, javascript, static-site, vanilla-javascript
- [1999luyi/mayoi-plus](https://github.com/1999luyi/mayoi-plus) ★3 C# — Accessibility Mod for Phoenix Wright: Ace Attorney Trilogy | 为《逆转裁判123 成步堂精选集》制作的无障碍 Mod  
  topics: 
- [deecalov/tourkit](https://github.com/deecalov/tourkit) ★3 TypeScript — Lightweight, dependency-free product tours, onboarding walkthroughs and contextual hints. MIT-licensed, accessible, framework-agnostic.  
  topics: 
- [HGCollier/Blazix](https://github.com/HGCollier/Blazix) ★3 C# — Headless, accessible Blazor primitives on NuGet, plus a .NET CLI that copies styled Tailwind components into your project as source you own. Supports Server, WebAssembly and Auto render modes. No Node…  
  topics: 

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) ★30359 — PDF Parser for AI-ready data. Automate PDF accessibility. Open-source.
- [shipshapecode/shepherd](https://github.com/shipshapecode/shepherd) ★13838 — Guide your users through a tour of your app
- [wangzan101/Mika](https://github.com/wangzan101/Mika) ★9631 — An on-device AI agent for Android that operates apps and the web to get things done for you.
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8645 — Toolkit with accessible components, styles, and examples for your next web app
- [grommet/grommet](https://github.com/grommet/grommet) ★8351 — a react-based framework that provides accessibility, modularity, responsiveness, and theming in a tidy package
- [vercel-labs/ui](https://github.com/vercel-labs/ui) ★6551 — A library of behaviors for agents to build the next generation of user interfaces.
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5290 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5226 — A minimal, accessible and SEO-friendly Astro blog theme.
- [britecharts/britecharts](https://github.com/britecharts/britecharts) ★3722 — Finished, accessible charts that any page, and any agent, can add with one script tag or one validated JSON config.
- [omgovich/react-colorful](https://github.com/omgovich/react-colorful) ★3565 — 🎨 A tiny (3,1 KB) color picker component for React and Preact apps
- [nvaccess/nvda](https://github.com/nvaccess/nvda) ★2692 — NVDA, the free and open source Screen Reader for Microsoft Windows
- [Fate-Grand-Automata/FGA](https://github.com/Fate-Grand-Automata/FGA) ★2445 — Auto-battle app for F/GO Android
- [peteonrails/voxtype](https://github.com/peteonrails/voxtype) ★1816 — Voice-to-text with push-to-talk for Wayland compositors
- [ankit/stylebot](https://github.com/ankit/stylebot) ★1718 — Restyle any website
- [incluud/accessible-astro-starter](https://github.com/incluud/accessible-astro-starter) ★1196 — An Accessible, WCAG compliant Starter Theme for Astro 6+ including several accessibility features such as, better focus-outline, landmarks, semantics, interactive components and skip-link navigation. …
- [houmain/keymapper](https://github.com/houmain/keymapper) ★1187 — A cross-platform context-aware key remapper.
- [cypress-io/cypress-documentation](https://github.com/cypress-io/cypress-documentation) ★1050 — Cypress Documentation for the Cypress App, API, Cypress Cloud, UI Coverage and Cypress Accessibility.
- [yamada-ui/yamada-ui](https://github.com/yamada-ui/yamada-ui) ★1033 — React UI components of the Yamada, by the Yamada, for the Yamada built with React and Emotion.
- [ooade/NextSimpleStarter](https://github.com/ooade/NextSimpleStarter) ★949 — :whale: Simple and Accessible PWA boilerplate with Nextjs 15 and MUI
- [agent-sh/computer-use-linux](https://github.com/agent-sh/computer-use-linux) ★920 — Native Linux desktop control for AI agents (MCP, Pi, CLI): semantic AT-SPI trees, screenshots, window targeting, and input across GNOME, KDE, Hyprland, niri, COSMIC, i3, Sway, labwc and other wlroots …
- [qwikifiers/qwik-ui](https://github.com/qwikifiers/qwik-ui) ★694 — Qwik's Headless and styled component library
- [focus-trap/tabbable](https://github.com/focus-trap/tabbable) ★628 — Find descendants of a DOM node that are in the tab order
- [incluud/accessible-astro-components](https://github.com/incluud/accessible-astro-components) ★581 — A collection of accessible components for Astro projects with built-in ARIA attributes, keyboard navigation and interactive elements. Easy to implement and customize to your needs.
- [appica-dev/appica-ui](https://github.com/appica-dev/appica-ui) ★504 — A beautifully styled UI component library for building accessible, modern web applications and scalable design systems.
- [DresdenGman/AIGlasses_for_navigation](https://github.com/DresdenGman/AIGlasses_for_navigation) ★486 — Open-source, sub-$35 AI glasses and Lifelog, an all-day memory app — built on one rule: stay silent or say 'uncertain' instead of guessing. Printable enclosure, community build kit.
- [toyota-connected/ivi-homescreen](https://github.com/toyota-connected/ivi-homescreen) ★404 — Flutter Linux C++ embedder for desktop and embedded/automotive displays — Wayland, DRM/KMS, EGL, Vulkan (incl. zero-copy dma-buf), and software backends
- [CMSgov/design-system](https://github.com/CMSgov/design-system) ★375 — Open source design and front-end development resources for creating Section 508 compliant, responsive, and consistent websites.
- [nuxt/hints](https://github.com/nuxt/hints) ★348 — Nuxt module that shows hints for aspects of your application such as Performance, A11Y, Security, and more!
- [squirrelscan/squirrelscan](https://github.com/squirrelscan/squirrelscan) ★332 — The website QA tool for your coding agent. 350+ audit rules across SEO, performance, security, accessibility and agent experience.
- [ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android) ★318 — Android AI assistant in a floating bubble: Claude Code, Codex, OpenCode, Gemini (Antigravity CLI) or Grok use your phone for you — read the screen, tap, type. Runs on your own plan, open source, no ro…
- [nuxt/a11y](https://github.com/nuxt/a11y) ★234 — Nuxt module to provide accessibility hinting and utilities.
- [felix-berlin/astro-breadcrumbs](https://github.com/felix-berlin/astro-breadcrumbs) ★231 — Well configurable breadcrumb component for Astro.js. Create breadcrumbs completely dynamically or specify exactly how they should look.
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★228 — Free, on-device AI dictation and meeting notes for macOS. Sub-second dictation with Parakeet and Whisper on Apple Silicon, plus optional AI polish. EnviousMeet (Beta): record calls with no bot, get wh…
- [zetxek/adritian-free-hugo-theme](https://github.com/zetxek/adritian-free-hugo-theme) ★228 — Adritian - High performance Hugo Theme for Personal Websites. With job experience, portfolio, dark/light theme, blog, multi-language and best frontend practices out of the box.
- [nuxt-modules/html-validator](https://github.com/nuxt-modules/html-validator) ★205 — HTML validation for Nuxt

## 6. Awesome 系リストへの追加

(なし)

## 取得失敗

(なし)
