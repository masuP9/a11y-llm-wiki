# Collected: 2026-12-06 〜 2026-12-13

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#5450](https://github.com/w3c/wcag/pull/5450) Update the base stylesheet used in relative-luminance.html  
  merged · PR · @remibetin · 💬5 · Bug Fixes
  > Re-opens https://github.com/w3c/wcag/pull/5425 without the `.toc-inline` class. This PR should be merged _after_ https://github.com/w3c/tr-design/pull/391 Resolves https://github.com/w3c/wcag/issues/5424 Note: The change will also need to be backported to the WCAG-2.1 branch.
- [w3c/wcag#5489](https://github.com/w3c/wcag/pull/5489) Tweak the definition of "image of text"  
  opened · PR · @patrickhlauke · 💬3 · Normative, 1.4.5 Images of text, WCAG 2.3, Glossary
  > This proposed normative change for WCAG 2.3 aims to close the gap with contrast SCs that currently *don't* apply in cases where meaningful text is part of an image that also includes other important visual content. --- ### Current gap If low-contrast important text is part of the image on the left, it's exempt, as the definition of "image of text" excludes (with its note) text in an image that has…
- [w3c/wcag#5504](https://github.com/w3c/wcag/pull/5504) Audio Description / Media Alternative understanding notes  
  opened · PR · @patrickhlauke · 💬1 · Understanding, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description, Substantive, 1.2.8 Media Alternative
  > From the discussion around https://github.com/w3c/wcag/pull/5432 (which proposed a WCAG 2.3 normative change), there are a few tweaks/mentions that should already be added to WCAG 2.2 understanding * reformat/expand existing notes for how the various SCs are interrelated * add further advice for authors creating new content (/cc @giacomo-petri) Previews: * https://deploy-preview-5504--wcag2.netlif…
- [w3c/wcag#5501](https://github.com/w3c/wcag/pull/5501) Clean up terms formatting/indentation in markup  
  opened · PR · @patrickhlauke · 💬1 · Bug Fixes
  > split out from https://github.com/w3c/wcag/pull/5465 should not affect anything visual/visible ... just an "under the hood" change to the markup/spacing/indentation
- [w3c/wcag#5502](https://github.com/w3c/wcag/pull/5502) Prevent false alarm "term not found" within removed content  
  opened · PR · @kfranqueiro · 💬1
  > This prevents false-alarm "Term not found" warnings when building the informative docs for WCAG 2.1, where the "not found" terms are within a `class="wcag22"` element which will end up removed. Terms are processed prior to class="wcagXY" elements, but the latter needs to be done after notes and examples are processed in order to annotate note markers correctly when the class is used on a note. I d…
- [w3c/wcag#5488](https://github.com/w3c/wcag/pull/5488) Fix broken grammar in labels or instructions intro paragraph  
  opened · PR · @patrickhlauke · 💬1 · Understanding, 3.3.2 Labels or instructions, Bug Fixes
- [w3c/wcag#5500](https://github.com/w3c/wcag/pull/5500) F103: remove implementation-specific step from test procedure  
  opened · PR · @marcoesposito · 💬1
  > Closes #5282 Changes to `techniques/failures/F103.html`: - **Procedure:** removed step 3 (check for `status`/`alert`/`log` role or `aria-live`). It is implementation-specific: a live region with `aria-relevant="removals"` passes it yet announces nothing useful, and approaches such as `ariaNotify` or the `output` element (listed in the Description but not in step 3) are not covered. Step 4 already …
- [w3c/wcag#5496](https://github.com/w3c/wcag/pull/5496) Bump minimatch, @11ty/recursive-copy and glob  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [minimatch](https://github.com/isaacs/minimatch) to 11.0.12 and updates ancestor dependencies [minimatch](https://github.com/isaacs/minimatch), [@11ty/recursive-copy](https://github.com/11ty/recursive-copy) and [glob](https://github.com/isaacs/node-glob). These dependencies need to be updated together. Updates `minimatch` from 10.2.4 to 11.0.12 <details> <summary>Release notes</summary> <p><…
- [w3c/wcag#5491](https://github.com/w3c/wcag/pull/5491) Bump ws from 8.21.0 to 8.23.1  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [ws](https://github.com/websockets/ws) from 8.21.0 to 8.23.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/websockets/ws/releases">ws's releases</a>.</em></p> <blockquote> <h2>8.23.1</h2> <h1>Bug fixes</h1> <ul> <li>Window bits values that do not conform to the RFC 7692 <code>1*DIGIT</code> ABNF rule are no longer accepted (<a href="https://redir…
- [w3c/wcag#5487](https://github.com/w3c/wcag/pull/5487) Update base stylesheet used in relative-luminance.html for 2.1  
  opened · PR · @kfranqueiro · 💬1 · Bug Fixes
  > This backports #5450 to the WCAG-2.1 branch. Refs #5424 @netlify /guidelines/relative-luminance.html
- [w3c/wcag#4273](https://github.com/w3c/wcag/issues/4273) Feedback on https://deploy-preview-4055--wcag2.netlify.app/understanding/reflow  
  closed · Issue · @ChrisLoiselle · 💬7 · Understanding, Member Comment, 1.4.10 Reflow
- [w3c/wcag#5446](https://github.com/w3c/wcag/pull/5446) Expand normative wording for contrast SCs to include text *in* images  
  closed · PR · @patrickhlauke · 💬4 · Normative, 1.4.3 Contrast (Minimum), WCAG 2.3, 1.4.6 Contrast (Enhanced), Substantive
- [w3c/wcag#5479](https://github.com/w3c/wcag/pull/5479) Bump glob from 13.0.6 to 14.0.6  
  closed · PR · @dependabot[bot] · 💬2 · dependencies, javascript
- [w3c/wcag#5503](https://github.com/w3c/wcag/issues/5503) [spam]  
  closed · Issue · @maxagapitotenorioescobar-commits · 💬0
- [w3c/wcag#5499](https://github.com/w3c/wcag/issues/5499) [spam]  
  closed · Issue · @esenciasietetres-cybernetredaccestotal · 💬0
- [w3c/wcag#5498](https://github.com/w3c/wcag/issues/5498) [spam]  
  closed · Issue · @esenciasietetres-cybernetredaccestotal · 💬0
- [w3c/wcag#5497](https://github.com/w3c/wcag/issues/5497) [spam]  
  closed · Issue · @esenciasietetres-cybernetredaccestotal · 💬0
- [w3c/wcag#5492](https://github.com/w3c/wcag/issues/5492) [spam]  
  closed · Issue · @h9963032-droid · 💬0
- [w3c/wcag#5493](https://github.com/w3c/wcag/issues/5493) [spam]  
  closed · Issue · @phaelngsnam247-bot · 💬0
- [w3c/wcag#5494](https://github.com/w3c/wcag/issues/5494) [spam]  
  closed · Issue · @phaelngsnam247-bot · 💬0
- [w3c/wcag#5495](https://github.com/w3c/wcag/issues/5495) [spam]  
  closed · Issue · @phaelngsnam247-bot · 💬0
- [w3c/wcag#5490](https://github.com/w3c/wcag/issues/5490) [spam]  
  closed · Issue · @sarahcallaghan62-rgb · 💬0
- [w3c/wcag#5424](https://github.com/w3c/wcag/issues/5424) Update the stylesheet used for relative-luminance.html  
  closed · Issue · @remibetin · 💬0 · Technical (bug)
- [w3c/wcag#4574](https://github.com/w3c/wcag/issues/4574) Make ARIA11, ARIA13 and H101 advisory techniques  
  updated · Issue · @WilcoFiers · 💬30
- [w3c/wcag#5362](https://github.com/w3c/wcag/pull/5362) Update 1.4.11 Non-text Contrast with additional boundary examples  
  updated · PR · @Blackbaud-MattGregg · 💬14 · Understanding, 1.4.11 Non-text contrast, Substantive
- [w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432) Normatively address audio description/no sufficient gaps problem  
  updated · PR · @patrickhlauke · 💬13 · WCAG.next, Normative, WCAG 2.3, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description
- [w3c/wcag#1702](https://github.com/w3c/wcag/issues/1702) Seeking clarification - do error message and/or input instructions have to be programmatically associated with their inputs?  
  updated · Issue · @jamesjacobs · 💬13 · Techniques, WCAG 2.0, Conformance WCAG 2.x, WCAG 2.3
- [w3c/wcag#5474](https://github.com/w3c/wcag/issues/5474) 2.2.2 Pause, Stop, Hide - applicability to real-time indicators  
  updated · Issue · @detlevhfischer · 💬12
- [w3c/wcag#5465](https://github.com/w3c/wcag/pull/5465) Fix definitions that should have notes  
  updated · PR · @patrickhlauke · 💬11 · ErratumRaised, Normative, WCAG 2.3
- [w3c/wcag#2532](https://github.com/w3c/wcag/pull/2532) Update 3.3.2 Labels or Instructions understanding - add requirement for permanently available labels  
  updated · PR · @detlevhfischer · 💬5 · Understanding, 3.3.2 Labels or instructions, Substantive
- [w3c/wcag#5442](https://github.com/w3c/wcag/issues/5442) 2.4.11 Focus not obscured: assessing status messages appearing as a result of user actions  
  updated · Issue · @detlevhfischer · 💬5
- [w3c/wcag#5445](https://github.com/w3c/wcag/pull/5445) Rename 1.4.9 Images of Text (No Exception) to (Enhanced)  
  updated · PR · @patrickhlauke · 💬5 · ErratumRaised, Normative, WCAG 2.3
- [w3c/wcag#5086](https://github.com/w3c/wcag/issues/5086) Request for <link rel="canonical"> on Understanding docs  
  updated · Issue · @HadleyLuker · 💬5
- [w3c/wcag#4149](https://github.com/w3c/wcag/issues/4149) Definition formating  
  updated · Issue · @alastc · 💬4 · Editorial, ErratumRaised, Normative, Glossary
- [w3c/wcag#3357](https://github.com/w3c/wcag/pull/3357) Update Contrast Minimum understanding for CVD  
  updated · PR · @Myndex · 💬2 · Understanding, 1.4.3 Contrast (Minimum), Substantive
- [w3c/wcag#5464](https://github.com/w3c/wcag/pull/5464) Expand dragging movement intent bit about on-screen keyboard/entry  
  updated · PR · @patrickhlauke · 💬2 · Understanding, 2.5.7 Dragging Movements
- [w3c/wcag#5471](https://github.com/w3c/wcag/pull/5471) update label in name to address issue 855  
  updated · PR · @fstrr · 💬1 · Understanding, 2.5.3 Label in Name, Substantive
- [w3c/wcag#5485](https://github.com/w3c/wcag/pull/5485) H2: fix the contradictory test procedure  
  updated · PR · @zaccesss · 💬1
- [w3c/wcag#5484](https://github.com/w3c/wcag/pull/5484) Spell "path-dependent" consistently in F54 and Understanding 2.1.1  
  updated · PR · @zaccesss · 💬1
- [w3c/wcag3#701](https://github.com/w3c/wcag3/pull/701) Multi-step process provisions  
  merged · PR · @giacomo-petri · 💬2
  > This is a tentative PR intended to help users preview and review the final outcome of all provisions related to multi-step processes. I believe these provisions should be reviewed as a group, since each serves a distinct purpose and contributes to the overall effectiveness and clarity of the multi-step process indication. For those who prefer reviewing the content in google docs, the links are pro…
- [w3c/wcag3#998](https://github.com/w3c/wcag3/pull/998) Build: Upgrade dependencies found in npm audit  
  merged · PR · @kfranqueiro · 💬1
  > This intentionally only includes trivial version bumps applicable via `npm audit fix`, and does not affect build output.
- [w3c/wcag3#1001](https://github.com/w3c/wcag3/pull/1001) Consistently sort "related" collections when queried (again)  
  merged · PR · @kfranqueiro · 💬1
  > This is a follow-up to #798, to additionally consistently sort lists of ACT Rules, etc. when they appear within individual provision pages. (#798 only sorted within the index page.) This also shortens the logic to use lodash's `sortBy`, and defines a function to use in both places where this is needed. I looked through all instances of `getCollection` in the code, and the one additional instance I…
- [w3c/wcag3#1002](https://github.com/w3c/wcag3/pull/1002) Expand post-process definition checks  
  merged · PR · @kfranqueiro · 💬1
  > This expands what was formerly `checkReferencedExploratoryDefinitions` to perform additional checks: - Applies the existing check (for references to exploratory/placeholder definitions) to developing-or-higher definitions in addition to provisions - This catches a couple of culprits that flew under the radar before (user interface component and rendered content), which were flagged in #972 - This …
- [w3c/wcag3#969](https://github.com/w3c/wcag3/pull/969) Removing provision - Virtual cursor supported  
  merged · PR · @alastc · 💬1
  > No one commented in favor of this requirement, we can remove it. https://www.w3.org/wbs/35422/wcag3-provision-survey-04/results/#xq5
- [w3c/wcag3#1003](https://github.com/w3c/wcag3/issues/1003) SOON - need global search to make all provisions "Product" focused rather than some being "Web" focused  
  opened · Issue · @GreggVan · 💬8
  > Currently we are moving from WCAG being web to WCAG being all products. In the process we sometimes are only thinking Web when we write provisions - and then later will be trying to apply them to all Products. To make sure that we are all thinking Product when writing **- and reviewing -** provisions - we should (as soon as possible) do a sweep of the draft (before release) and make sure that ever…
- [w3c/wcag3#1009](https://github.com/w3c/wcag3/issues/1009) Should sharing one id value between two form controls be a critical error in WCAG 3?  
  opened · Issue · @kinti · 💬5
  > ## 1. The barrier People who rely on screen readers, voice control, or keyboard navigation fill in and submit forms on pages where a template renders the same field twice: a sign-up form and a newsletter subscription form, a modal that copies the page form, a card list with a form per card. When two form controls share the same `id` value, every explicit association resolves to the first element i…
- [w3c/wcag3#1005](https://github.com/w3c/wcag3/issues/1005) What is the difference between CAPTIONS, TRANSCRIPT and FULL SCRIPT  
  opened · Issue · @GreggVan · 💬3
  > In WCAG -- there is reference to both CAPTIONS and TRANSCRIPT. What is the difference between CAPTIONS and TRANSCRIPT and how do they relate to a FULL SCRIPT Are the following correct? - **Captions** - **Captions**: transcript of all spoken content as well as important sounds and preferably speaker identification that is shown in parallel with video - **Open captions** = captions that are burned i…
- [w3c/wcag3#1006](https://github.com/w3c/wcag3/issues/1006) Text Size Adjustable  - needs "without loss of content or functionality"  -  also Wrap?  
  opened · Issue · @GreggVan · 💬3
  > in our current **[Text Sized Adjustable ](https://w3c.github.io/wcag3/guidelines/#text-size-adjustable)** we do not say "without loss of content or functionality" which I think is essential. ALSO if the reason for making font size adjustable - is to make it readable - then what happened to "without requiring horizontal scrolling" ? Shouldn't this be ### Core requirement Text can be increased in si…
- [w3c/wcag3#1008](https://github.com/w3c/wcag3/issues/1008) “Focus indicator contrast sufficient” lists applies when twice  
  opened · Issue · @hidde · 💬1 · P - Focus indicator contrast sufficient, P - Focus indicator size sufficient
  > [Focus indicator contrast sufficient](https://w3c.github.io/wcag3/informative/interactive-components/keyboard-focus-appearance/focus-indicator-contrast-sufficient/) reads: > If a custom [focus indicator](https://w3c.github.io/wcag3/guidelines/#dfn-focus-indicator) is used, it has sufficient adjacent contrast and change of contrast. > > **Applies when** the [user agent’s](https://w3c.github.io/wcag…
- [w3c/wcag3#1007](https://github.com/w3c/wcag3/pull/1007) initial commit of target size adjustable provision  
  opened · PR · @fstrr · 💬1 · P - Target size adjustable
  > [Deploy preview](https://deploy-preview-1007--wcag3.netlify.app/guidelines/#target-size-adjustable)
- [w3c/wcag3#999](https://github.com/w3c/wcag3/pull/999) Make “No redundant entry” a Core requirement (was: Supplemental)  
  opened · PR · @hidde · 💬1
  > This makes “No redundant entry” a core requirement (as resolved in today's Errors subgroup meeting). closes #999 _(to add to December survey)_
- [w3c/wcag3#1000](https://github.com/w3c/wcag3/pull/1000) Move “No memorization” to developing, add exception  
  opened · PR · @hidde · 💬1
  > closes #94 (by adding exception that explicitly mentions educational content) (as resolved in today's subgroup meeting)
- [w3c/wcag3#997](https://github.com/w3c/wcag3/issues/997) Reclassify no redundant entry from a Supplemental requirement to a Core requirement  
  opened · Issue · @HaTheo · 💬1 · Path: Errors⹁ task completion and help, P - No redundant entry
  > We discussed this in our subgroup meeting today; below are the rationales for moving this to core. 1. **Regression from WCAG 2.2 Level A:** In WCAG 2.2, **3.3.7 Redundant Entry** is a Level A success criterion. Since WCAG 3 Core requirements are intended to cover a baseline of needs comparable to WCAG 2.2 Level AA, marking this as Supplemental represents a regression in baseline accessibility prot…
- [w3c/wcag3#1004](https://github.com/w3c/wcag3/issues/1004) WCAG 3 doesn't seem to address non-interference  
  opened · Issue · @mraccess77 · 💬0
  > Whether it's the accessibile conforming version, alternative content on the same page, accessibility supported, etc. WCAG 3 seems to lack the non-interference concept. Below is from WCAG 2.2 If [technologies ](https://www.w3.org/TR/WCAG22/#dfn-technologies)are used in a way that is not [accessibility supported](https://www.w3.org/TR/WCAG22/#dfn-accessibility-supported), or if they are used in a no…
- [w3c/wcag3#983](https://github.com/w3c/wcag3/pull/983) Suggested edits criteria  
  closed · PR · @rachaelbradley · 💬2
- [w3c/wcag3#744](https://github.com/w3c/wcag3/issues/744) Update the definition of text  
  updated · Issue · @alastc · 💬19 · Path: Text and wording, Other: Definitions & Terminology, P - Text contrast sufficient (minimum), P - Text detectable
- [w3c/wcag3#987](https://github.com/w3c/wcag3/issues/987) default readable text style characteristics  
  updated · Issue · @lbeaze · 💬11 · i18n, Path: Text and wording
- [w3c/wcag3#533](https://github.com/w3c/wcag3/issues/533) Do we need “Human” in “Human languages detectable”?  
  updated · Issue · @sydneycolemanfromgoogle · 💬9 · i18n, Path: Text and wording, Other: Definitions & Terminology, P - Common words used, P - Diacritics available
- [w3c/wcag3#971](https://github.com/w3c/wcag3/issues/971) Change term "method" to facilitate other ways of using the common word "method"  
  updated · Issue · @mcking65 · 💬6 · Other: Definitions & Terminology
- [w3c/wcag3#991](https://github.com/w3c/wcag3/pull/991) Update change-of-focus-notified.md  
  updated · PR · @HelenBurge · 💬6
- [w3c/wcag3#985](https://github.com/w3c/wcag3/issues/985) Focus relevant: Rationale for excluding static/read-only content from the focus order  
  updated · Issue · @ryan-moukhaiber · 💬5
- [w3c/wcag3#875](https://github.com/w3c/wcag3/pull/875) include variations  
  updated · PR · @hidde · 💬5
- [w3c/wcag3#892](https://github.com/w3c/wcag3/issues/892) Provision "All steps listed" should not include redundant programmatic availability requirements  
  updated · Issue · @mcking65 · 💬4 · P - All steps listed
- [w3c/wcag3#902](https://github.com/w3c/wcag3/pull/902) Move accessibility supported to a new testing section and recast it as user agent supported  
  updated · PR · @mcking65 · 💬3
- [w3c/wcag3#938](https://github.com/w3c/wcag3/pull/938) Place permalinks after headings (fixes #868)  
  updated · PR · @philorien · 💬2
- [w3c/wcag3#928](https://github.com/w3c/wcag3/issues/928) COGA support for non-verbal cues identified in captions  
  updated · Issue · @lseeman · 💬2 · coga, P - Non-verbal cues identified in captions
- [w3c/wcag3#939](https://github.com/w3c/wcag3/pull/939) Update reporting tier definitions and structure  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#980](https://github.com/w3c/wcag3/pull/980) Adding the criteria for requirements  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#841](https://github.com/w3c/wcag3/pull/841) Matt's suggestions for clarifying conformance requirements  
  updated · PR · @mcking65 · 💬1
- [w3c/wcag3#986](https://github.com/w3c/wcag3/pull/986) Update “Keyboard operable” and “Keyboard accessible”  
  updated · PR · @adampage · 💬1
- [w3c/wcag3#746](https://github.com/w3c/wcag3/pull/746) Removing the programmatically determinable part of "text"  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#489](https://github.com/w3c/wcag3/issues/489) Add dark mode  
  updated · Issue · @fstrr · 💬1 · Path: Single sense and contrast
- [w3c/wcag3#967](https://github.com/w3c/wcag3/pull/967) authoring tool badge  
  updated · PR · @rachaelbradley · 💬1
- [w3c/wcag3#888](https://github.com/w3c/wcag3/pull/888) Revise provision "errors associated" to use programmatically determinable instead of programmatically associated  
  updated · PR · @mcking65 · 💬1 · Path: Errors⹁ task completion and help, P - Errors associated
- [w3c/wcag3#682](https://github.com/w3c/wcag3/issues/682) We need a Page Variations conformance requirement  
  updated · Issue · @fstrr · 💬1 · Conformance
- [w3c/wcag3#993](https://github.com/w3c/wcag3/pull/993) Experiment with RFC 2119 key words  
  updated · PR · @iadawn · 💬1
- [w3c/wcag3#964](https://github.com/w3c/wcag3/issues/964) Summaries available exception approach  
  updated · Issue · @alastc · 💬1 · Type: editorial, Path: Text and wording, P - Summaries available
- [w3c/wcag3#94](https://github.com/w3c/wcag3/issues/94) 'No memorization' -[exploratory]   
  updated · Issue · @simonrupniak · 💬0 · Path: Errors⹁ task completion and help, P - No memorization
- [w3c/wcag2ict#1015](https://github.com/w3c/wcag2ict/pull/1015) Account for dark mode in custom styles  
  merged · PR · @kfranqueiro · 💬2
  > This adds a `.darkmode` override for the custom background color applied to notes and examples within WCAG 2 blockquotes. For context, this is the appearance both before and after in light mode: <img width="785" height="326" alt="black text on a light gray background; the note and example markers are dark green and dark gold, respectively" src="https://github.com/user-attachments/assets/4806f0ab-7…
- [w3c/wcag2ict#1022](https://github.com/w3c/wcag2ict/pull/1022) [Editorial] 11 Dec 2026  
  merged · PR · @pday1 · 💬1
  > Fix issues identified in https://github.com/w3c/wcag2ict/issues/1021 https://github.com/w3c/wcag2ict/issues/1019 https://github.com/w3c/wcag2ict/issues/1020 fixes #1021, fixes #1020, fixes #1019
- [w3c/wcag2ict#1018](https://github.com/w3c/wcag2ict/pull/1018) Removed editor's note from comments on level AAA  
  merged · PR · @pday1 · 💬1
  > As per https://github.com/w3c/wcag2ict/issues/577, editor's note was removed from Comments on Level AAA. All other editor's notes had already been removed.
- [w3c/wcag2ict#1017](https://github.com/w3c/wcag2ict/pull/1017) 3.3.8 Accessible Authentication -- take legal precedence over -> clash with  
  merged · PR · @daniel-montalvo · 💬1
  > Fixes #918 Adjust wording. Saying "may clash with" is a fact. Saying "may be judged to take precedence over" goes beyond our remit.
- [w3c/wcag2ict#1016](https://github.com/w3c/wcag2ict/issues/1016) Fix change log by amending PR titles  
  opened · Issue · @daniel-montalvo · 💬0
  > Mainly mark anything editorial as [Editorial] or chore as [Chore], and review the script to reflect those changes.
- [w3c/wcag2ict#918](https://github.com/w3c/wcag2ict/issues/918) Amend wording in accessible authentication about other legal requirements being judged as taking precedence over accessibility requirements  
  closed · Issue · @daniel-montalvo · 💬8
- [w3c/wcag2ict#1020](https://github.com/w3c/wcag2ict/issues/1020) Editorial - Comments on Level AAA SCs, Conformance block quote  
  closed · Issue · @pday1 · 💬3 · Editorial
- [w3c/wcag2ict#577](https://github.com/w3c/wcag2ict/issues/577) Project task: Remove editor's notes before finalizing WCAG2ICT Note  
  closed · Issue · @maryjom · 💬3 · Project task
- [w3c/wcag2ict#1019](https://github.com/w3c/wcag2ict/issues/1019) Editorial - inconsistent style in references to informative references (bib_)  
  closed · Issue · @pday1 · 💬2 · Editorial
- [w3c/wcag2ict#1021](https://github.com/w3c/wcag2ict/issues/1021) Editorial - formatting on 2.4.13 and 2.5.6 word substitution is incorrect  
  closed · Issue · @pday1 · 💬1 · Editorial
- [w3c/wcag2ict#588](https://github.com/w3c/wcag2ict/issues/588) Project Task: Ready draft and communications for second publication  
  closed · Issue · @maryjom · 💬1 · Project task
- [w3c/wcag2ict#780](https://github.com/w3c/wcag2ict/pull/780) 1.3.4 Orientation: update guidance for non-web documents and software and add examples  
  updated · PR · @maryjom · 💬7
- [w3c/wcag2ict#801](https://github.com/w3c/wcag2ict/pull/801) [Editorial] Update contributors and editors lists  
  updated · PR · @maryjom · 💬4
- [w3c/wcag2ict#827](https://github.com/w3c/wcag2ict/pull/827) Incorporate document structure for adding Level AAA and guidance for SC 1.2.7 Extended Audio Description  
  updated · PR · @maryjom · 💬3
- [w3c/wcag2ict#828](https://github.com/w3c/wcag2ict/pull/828) Create proposed changes to SC problematic to add Level AAA criteria  
  updated · PR · @maryjom · 💬2 · Editorial
- [w3c/wcag2ict#826](https://github.com/w3c/wcag2ict/pull/826) Proposal 1: Level AAA SC included inline with other Level A and AA SC  
  updated · PR · @maryjom · 💬2
- [w3c/wcag2ict#814](https://github.com/w3c/wcag2ict/pull/814) [Editorial] PR to add editor's notes for Level AAA criteria review  
  updated · PR · @maryjom · 💬2 · AAA
- [w3c/wcag2ict#799](https://github.com/w3c/wcag2ict/pull/799) 1.3.4 Orientation: Alternative proposal to make these changes more consistent with WCAG2ICT writing style  
  updated · PR · @daniel-montalvo · 💬2
- [w3c/wcag2ict#797](https://github.com/w3c/wcag2ict/pull/797) Update script to add "for non-web document/software" on examples  
  updated · PR · @maryjom · 💬2
- [w3c/wcag2ict#743](https://github.com/w3c/wcag2ict/pull/743) [Editorial] Add precondition scoping to software on platforms with a keyboard interface service  
  updated · PR · @maryjom · 💬2
- [w3c/wcag2ict#741](https://github.com/w3c/wcag2ict/pull/741) 2.1.1 Keyboard - provide scoping language to platforms supporting keyboard services  
  updated · PR · @maryjom · 💬2
- [w3c/wcag2ict#721](https://github.com/w3c/wcag2ict/pull/721) [Editorial] 4.1.2 Name, Role, Value: Add "underlying" to the word substitution per comments  
  updated · PR · @maryjom · 💬2 · Editorial
- [w3c/wcag2ict#996](https://github.com/w3c/wcag2ict/pull/996) [Editorial] Added new section "Comparison with the December 2025 WCAG2ICT Note" to Introduction  
  updated · PR · @pday1 · 💬2
- [w3c/wcag2ict#1014](https://github.com/w3c/wcag2ict/issues/1014) Project task - list of changes for AG WG publication  
  updated · Issue · @pday1 · 💬2 · Project task
- [w3c/wcag2ict#586](https://github.com/w3c/wcag2ict/issues/586) Project task: TF review candidate for final Note and CfC to send to AG WG to publish  
  updated · Issue · @maryjom · 💬2 · Project task
- [w3c/wcag2ict#833](https://github.com/w3c/wcag2ict/pull/833) [Editorial] Change Comments on... section titles for Level A and AA, and Level AAA per 29 January meeting  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#831](https://github.com/w3c/wcag2ict/pull/831) Add sub-section headings and add user agent/browser  
  updated · PR · @bruce-usab · 💬1
- [w3c/wcag2ict#813](https://github.com/w3c/wcag2ict/pull/813) Proposal 2: Level AAA SC guidance is in a separate section  
  updated · PR · @maryjom · 💬1 · AAA
- [w3c/wcag2ict#821](https://github.com/w3c/wcag2ict/pull/821) [Editorial] Puts back changes suggested by AWK on AD notes  
  updated · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#819](https://github.com/w3c/wcag2ict/pull/819) sotd updates  
  updated · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#816](https://github.com/w3c/wcag2ict/pull/816) [Editorial] 2.4.2 AWK's edit 2 of 2, use "Title property" rather than '"Title" attribute'  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#807](https://github.com/w3c/wcag2ict/pull/807) [Editorial] Fix link now that 1.3.4 is split  
  updated · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#764](https://github.com/w3c/wcag2ict/pull/764) 2.1.1 Keyboard - Reinstate interpretation for non-web documents  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#759](https://github.com/w3c/wcag2ict/pull/759) [Editorial] NOTE -> Note  
  updated · PR · @shawna-slh · 💬1 · Editorial
- [w3c/wcag2ict#755](https://github.com/w3c/wcag2ict/pull/755) [Editorial] 1.4.4 Resize Text: Add note from EN 301 549 per TF resolution  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#754](https://github.com/w3c/wcag2ict/pull/754) [Editorial] 2.1.1 Keyboard: Reinstate interpretation for non-web documents  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#734](https://github.com/w3c/wcag2ict/pull/734) [Editorial] Use consistent verbiage "underlying" and "other platform software"  
  updated · PR · @maryjom · 💬1
- [w3c/wcag2ict#719](https://github.com/w3c/wcag2ict/pull/719) [Editorial] Incorporate additional edits from WCAG 2.2 that were missed in the definitions section  
  updated · PR · @maryjom · 💬1 · Editorial
- [w3c/wcag2ict#297](https://github.com/w3c/wcag2ict/pull/297) Replaces 21 understanding links  
  updated · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#979](https://github.com/w3c/wcag2ict/pull/979) [Editorial] - fix level AAA editor's note  
  updated · PR · @pday1 · 💬1 · Editorial
- [w3c/wcag2ict#980](https://github.com/w3c/wcag2ict/pull/980) key-terms changed - non-web documents  
  updated · PR · @pday1 · 💬1
- [w3c/wcag2ict#998](https://github.com/w3c/wcag2ict/pull/998) Slight edits to note 1 of 1.2.6 Sign Language (Prerecorded)  
  updated · PR · @pday1 · 💬1
- [w3c/wcag2ict#999](https://github.com/w3c/wcag2ict/pull/999) Modify interpretation of web terminology - to include v4.1.1 update of EN 301 549  
  updated · PR · @pday1 · 💬1
- [w3c/wcag2ict#579](https://github.com/w3c/wcag2ict/issues/579) Project task: Update acknowledgements for Second public draft  
  updated · Issue · @maryjom · 💬1 · Project task
- [w3c/wcag2ict#589](https://github.com/w3c/wcag2ict/issues/589) Project task: Ready final note, communications and WAI announcements for finalized WCAG2ICT Group Note  
  updated · Issue · @maryjom · 💬0 · Project task
- [act-rules/act-rules.github.io#2488](https://github.com/act-rules/act-rules.github.io/pull/2488) docs(glossary): fix plural typo in outcome.md  
  opened · PR · @Cat441 · 💬2
  > Fixes #2486. ### Changes - Fixed plural typo in `pages/glossary/outcome.md` (`one of its constituent test target` -> `one of its constituent test targets`).
- [act-rules/act-rules.github.io#2485](https://github.com/act-rules/act-rules.github.io/pull/2485) Chore: make checkout branch explicit in prettier workflow  
  opened · PR · @daniel-montalvo · 💬2
  > Developed with assistance of an AI tool Tested in https://github.com/daniel-montalvo/act-rules.github.io/pull/4, where the workflow does commit back the prettier format changes. In https://github.com/daniel-montalvo/act-rules.github.io/pull/3 (original workflow) the workflow never commits the changes.
- [act-rules/act-rules.github.io#2487](https://github.com/act-rules/act-rules.github.io/pull/2487) Bump follow-redirects from 1.16.1 to 1.16.3  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [follow-redirects](https://github.com/follow-redirects/follow-redirects) from 1.16.1 to 1.16.3. <details> <summary>Commits</summary> <ul> <li><a href="https://github.com/follow-redirects/follow-redirects/commit/0130c9ab9296132408319cf53b5e6bd47c055510"><code>0130c9a</code></a> Release version 1.16.3 of the npm package.</li> <li><a href="https://github.com/follow-redirects/follow-redirects/co…
- [act-rules/act-rules.github.io#2483](https://github.com/act-rules/act-rules.github.io/issues/2483) [6a7281]Check and update the rule "ARIA state or property has valid value" for ARIA 1.3 compliance  
  opened · Issue · @shunguoy · 💬1
  > ARIA 1.3 updated some allowed and default values for some properties. This issue is to check if any of the description or example needs to be updated.
- [act-rules/act-rules.github.io#2486](https://github.com/act-rules/act-rules.github.io/issues/2486) Typo in outcome.md  
  opened · Issue · @fstrr · 💬0
  > [outcome.md](https://github.com/act-rules/act-rules.github.io/blob/f301ec6249233c9f5c5c6d5cc22fb04b9ea0295b/pages/glossary/outcome.md?plain=1#L8) says > A conclusion that comes from evaluating an ACT Rule on a test subject or one of its constituent test target. It should be "test targets"
- [act-rules/act-rules.github.io#2482](https://github.com/act-rules/act-rules.github.io/issues/2482) Update links and references from ARIA 1.2 to ARIA 1.3 for all the applicable rules  #2481  
  opened · Issue · @shunguoy · 💬0
  > this is a generic updates for ARIA 1.3.
- [act-rules/act-rules.github.io#2484](https://github.com/act-rules/act-rules.github.io/issues/2484) [4e8ab6] Check and update the rule "Element with role attribute has required states and properties" and examples for ARIA 1.3  
  opened · Issue · @shunguoy · 💬0
  > ARIA 1.3 updated some allowed and default values for some properties. This issue is to check if any of the description or example needs to be updated.
- [act-rules/act-rules.github.io#2481](https://github.com/act-rules/act-rules.github.io/issues/2481) Update links and references from ARIA 1.2 to ARIA 1.3 for all the applicable rules  
  closed · Issue · @shunguoy · 💬0 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2185](https://github.com/act-rules/act-rules.github.io/pull/2185) Boundary / Verbose examples  
  updated · PR · @Jym77 · 💬11 · Should we proceed?
- [act-rules/act-rules.github.io#2445](https://github.com/act-rules/act-rules.github.io/pull/2445) Create content-present-reflow-sc9kkf  
  updated · PR · @WilcoFiers · 💬5 · Rule
- [act-rules/act-rules.github.io#2341](https://github.com/act-rules/act-rules.github.io/pull/2341) Update programmatically-determined-link-context.md  
  updated · PR · @sujisreerama · 💬4
- [act-rules/act-rules.github.io#2473](https://github.com/act-rules/act-rules.github.io/issues/2473) Adapting ACT implementations for AI-based tools  
  updated · Issue · @WilcoFiers · 💬4 · Agenda item, Discussion
- [act-rules/act-rules.github.io#2455](https://github.com/act-rules/act-rules.github.io/pull/2455) Update rule ff89c9 (AKA the "context role rule" AKA the "parent role rule") to ARIA 1.3   
  updated · PR · @dan-tripp-siteimprove · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2439](https://github.com/act-rules/act-rules.github.io/issues/2439) [ff89c9]Update the rule "ARIA required context role" and examples to comply with ARIA 1.3  
  updated · Issue · @shunguoy · 💬3 · Rule Update, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2450](https://github.com/act-rules/act-rules.github.io/pull/2450) [rule]update to Aria 1.3: ARIA allowed accessibility child roles  
  updated · PR · @shunguoy · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2474](https://github.com/act-rules/act-rules.github.io/pull/2474) Add AI contribution policy  
  updated · PR · @WilcoFiers · 💬2 · Review call 2 weeks
- [act-rules/act-rules.github.io#2475](https://github.com/act-rules/act-rules.github.io/pull/2475) Add failing example for aria-label on tooltip role  
  updated · PR · @giacomo-petri · 💬2 · Rule Update, reviewers wanted, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2447](https://github.com/act-rules/act-rules.github.io/pull/2447) Create text-cutoff-reflow-lf4ym8  
  updated · PR · @WilcoFiers · 💬2 · Rule
- [act-rules/act-rules.github.io#2391](https://github.com/act-rules/act-rules.github.io/issues/2391) Change tooltip to name prohibited  
  updated · Issue · @giacomo-petri · 💬1 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2440](https://github.com/act-rules/act-rules.github.io/issues/2440) [4e8ab6] Update the rule "Element with role attribute has required states and properties" and the examples to comply with ARIA 1.3  
  updated · Issue · @shunguoy · 💬0 · Rule Update, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2438](https://github.com/act-rules/act-rules.github.io/issues/2438) [bc4a75] Update the rule "ARIA required owned elements" and examples to comply with ARIA1.3  
  updated · Issue · @shunguoy · 💬0 · Rule Update, WAI-ARIA 1.3

### COGA TF

- [w3c/coga#394](https://github.com/w3c/coga/issues/394) [WCAG3] User needs for "Visual non-verbal cues identified in captions" provision  
  updated · Issue · @MakotoUeki · 💬4

### ARIA WG

- [w3c/aria#3001](https://github.com/w3c/aria/issues/3001) Consider mentioning how named nested group / menu can impact name of parent treeitem/menuitem  
  opened · Issue · @scottaohara · 💬1 · Agenda
  > Should the ARIA spec / APG and/or accName spec overtly mention that while authors can nest sub-groupings of treeitems within a treeitem, or a sub-menu within a menuitem - naming these nested groups or menus will result in likely a potentially unexpected (to users and/or devs) accessible name change for the parent tree or menu item? For instance, ```html <div role=tree> <div role=treeitem aria-expa…
- [w3c/aria#2926](https://github.com/w3c/aria/issues/2926) role="time" lacks disambiguation (time vs. date vs. duration) for platform TTS APIs  
  closed · Issue · @dtsengchromium · 💬2
- [w3c/aria#2483](https://github.com/w3c/aria/pull/2483) Clarify Accessibility Parent-Child Relationships for menu, group, and menuitem  
  updated · PR · @giacomo-petri · 💬20 · Agenda, deep-dive, clarification, spec:aria
- [w3c/aria#2210](https://github.com/w3c/aria/pull/2210) [accname PR 183] Step "Embedded Control" includes controls with value that are directly referenced by labelledby or describedby  
  updated · PR · @pkra · 💬12 · needs-automated-test, spec:accname
- [w3c/aria#2904](https://github.com/w3c/aria/issues/2904) review use of "label" (as a standalone word)  
  updated · Issue · @pkra · 💬11 · editorial, Agenda
- [w3c/aria#2200](https://github.com/w3c/aria/pull/2200) [core-aam PR 221]  Update: UIA mappings for elements that had control type text  
  updated · PR · @pkra · 💬10 · waiting for implementations, spec:core-aam
- [w3c/aria#2919](https://github.com/w3c/aria/pull/2919) Clarify implicit index calculations for radios  
  updated · PR · @spectranaut · 💬9 · spec:core-aam, spec:html-aam
- [w3c/aria#2208](https://github.com/w3c/aria/pull/2208) [accname PR 235] feat: update step 2F to exclude nodes referenced by aria-actions  
  updated · PR · @pkra · 💬8 · spec:accname
- [w3c/aria#2976](https://github.com/w3c/aria/pull/2976) Include the minimum in aria-valuenow midpoint fallbacks  
  updated · PR · @JinDX · 💬7 · clarification, needs-automated-test, spec:aria
- [w3c/aria#2965](https://github.com/w3c/aria/pull/2965) Prohibit aria-checked and aria-selected from both being used on option  
  updated · PR · @spectranaut · 💬5 · waiting for implementations, spec:core-aam, spec:aria
- [w3c/aria#2956](https://github.com/w3c/aria/issues/2956) Improving mappings for multi-select dropdowns  
  updated · Issue · @josepharhar · 💬5 · Agenda
- [w3c/aria#2958](https://github.com/w3c/aria/pull/2958) Editorial: updates to intro sections  
  updated · PR · @daniel-montalvo · 💬5 · editorial, spec:aria
- [w3c/aria#2836](https://github.com/w3c/aria/issues/2836) Text nodes and Allowed Accessibility Child Roles  
  updated · Issue · @giacomo-petri · 💬4 · needs champion!
- [w3c/aria#2959](https://github.com/w3c/aria/pull/2959) Editorial: Improve clarity and structure of "Rich Internet Application Accessibility" section  
  updated · PR · @tamsinewing555 · 💬4 · spec:aria
- [w3c/aria#2970](https://github.com/w3c/aria/pull/2970) Chore: Try removing spec-based biblios and update common biblio  
  updated · PR · @daniel-montalvo · 💬4 · spec:html-aam, spec:svg-aam, spec:css-aam
- [w3c/aria#2205](https://github.com/w3c/aria/pull/2205) [core-aam PR 153] core-aam: aria-haspopup at button should not change role except for menu and true  
  updated · PR · @pkra · 💬4 · waiting for implementations, spec:core-aam, Has consensus
- [w3c/aria#2981](https://github.com/w3c/aria/pull/2981) Editorial: Update Core-AAM changelog  
  updated · PR · @daniel-montalvo · 💬3 · spec:core-aam
- [w3c/aria#3000](https://github.com/w3c/aria/pull/3000) editorial: align option parent role terminology  
  updated · PR · @NginxL · 💬2 · editorial, spec:aria
- [w3c/aria#2324](https://github.com/w3c/aria/issues/2324) Missing ARIA roles and attributes for colgroup and rowgroup  
  updated · Issue · @JAWS-test · 💬1
- [w3c/aria#2998](https://github.com/w3c/aria/issues/2998) §5.4: does an ARIA attribute set to its explicit default "undefined" count as a global state or property?  
  updated · Issue · @karlgroves · 💬1
- [w3c/aria#2997](https://github.com/w3c/aria/issues/2997) option: "group with parent listbox" should say "accessibility parent"  
  updated · Issue · @Pryzmastudio · 💬0
- [w3c/aria#2996](https://github.com/w3c/aria/issues/2996) combobox: required `aria-expanded` cannot be met for elements with an implicit combobox role  
  updated · Issue · @dd8 · 💬0 · Agenda
- [w3c/aria-practices#3493](https://github.com/w3c/aria-practices/pull/3493) Infrastructure: Generate PR previews directly from this repository  
  merged · PR · @remibetin · 💬0
  > This PR uses Netlify to directly generate PR previews from the `w3c/aria-practices` repository. It replaces the multiple GitHub Actions workflows that are currently used to: - trigger PR creation or update in `w3c/wai-aria-practices` when a PR is opened or updated in `w3c/aria-practices` - create or update the corresponding branch and pull request in `w3c/wai-aria-practices`, which triggers the ge…
- [w3c/aria-practices#3531](https://github.com/w3c/aria-practices/pull/3531) PR: Data Grid Example: Add accessible name to description edit inputs  
  opened · PR · @Lachine1 · 💬1
  > - **Issue:** w3c/aria-practices#2969 — "Input in data grid example is missing its accessible name" - **Branch:** `fix/2969-data-grid-edit-input-accessible-name` - **Commit:** `c9f1e80` (parent: `58ad827`) - **Patch:** `0001-Data-Grid-Example-Add-accessible-name-to-description.patch` ## Problem In Example 2 (Sortable Data Grid With Editable Cells) of `content/patterns/grid/examples/data-grids.html`…
- [w3c/aria-practices#3530](https://github.com/w3c/aria-practices/pull/3530) Infrastructure: Bump flatted from 3.3.3 to 3.6.1  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [flatted](https://github.com/WebReflection/flatted) from 3.3.3 to 3.6.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/WebReflection/flatted/releases">flatted's releases</a>.</em></p> <blockquote> <h2>v3.6.1</h2> <p>Go security patch: <code>Parse()</code> no longer recurses while resolving long acyclic reference chains, applying a reviver, or wrap…
- [w3c/aria-practices#3529](https://github.com/w3c/aria-practices/pull/3529) Infrastructure: Bump @humanfs/node from 0.16.6 to 0.16.8  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [@humanfs/node](https://github.com/humanwhocodes/humanfs/tree/HEAD/packages/node) from 0.16.6 to 0.16.8. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/humanwhocodes/humanfs/releases">@​humanfs/node's releases</a>.</em></p> <blockquote> <h2>node: v0.16.8</h2> <h2><a href="https://github.com/humanwhocodes/humanfs/compare/node-v0.16.7...node-v0.16.8"…
- [w3c/aria-practices#3528](https://github.com/w3c/aria-practices/pull/3528) Infrastructure: Bump tmp from 0.2.5 to 0.2.7  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [tmp](https://github.com/raszi/node-tmp) from 0.2.5 to 0.2.7. <details> <summary>Commits</summary> <ul> <li><a href="https://github.com/raszi/node-tmp/commit/8ea1f37d75c67569e0f151448330d52f7babf211"><code>8ea1f37</code></a> Bump up the version</li> <li><a href="https://github.com/raszi/node-tmp/commit/8f24f788a356b5d45c9bec894632bd4931338153"><code>8f24f78</code></a> Merge commit from fork<…
- [w3c/aria-practices#3527](https://github.com/w3c/aria-practices/pull/3527) Infrastructure: Bump browserslist from 4.24.5 to 4.29.6  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [browserslist](https://github.com/browserslist/browserslist) from 4.24.5 to 4.29.6. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/browserslist/browserslist/releases">browserslist's releases</a>.</em></p> <blockquote> <h2>4.29.6</h2> <ul> <li>Added error for misspelled config files (by <a href="https://github.com/blueDaydreaming725"><code>@​blueDay…
- [w3c/aria-practices#3526](https://github.com/w3c/aria-practices/pull/3526) Infrastructure: Bump ws from 8.18.3 to 8.23.1  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [ws](https://github.com/websockets/ws) from 8.18.3 to 8.23.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/websockets/ws/releases">ws's releases</a>.</em></p> <blockquote> <h2>8.23.1</h2> <h1>Bug fixes</h1> <ul> <li>Window bits values that do not conform to the RFC 7692 <code>1*DIGIT</code> ABNF rule are no longer accepted (<a href="https://redir…
- [w3c/aria-practices#3525](https://github.com/w3c/aria-practices/pull/3525) Infrastructure: Bump postcss from 8.5.6 to 8.5.34  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [postcss](https://github.com/postcss/postcss) from 8.5.6 to 8.5.34. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/postcss/postcss/releases">postcss's releases</a>.</em></p> <blockquote> <h2>8.5.34</h2> <ul> <li>Fixed slow parsing of <code>important</code> word after a long value (by <a href="https://github.com/g4lb"><code>@​g4lb</code></a>).</li> …
- [w3c/aria-practices#3524](https://github.com/w3c/aria-practices/pull/3524) Infrastructure: Bump lodash from 4.17.21 to 4.18.1  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [lodash](https://github.com/lodash/lodash) from 4.17.21 to 4.18.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/lodash/lodash/releases">lodash's releases</a>.</em></p> <blockquote> <h2>4.18.1</h2> <h2>Bugs</h2> <p>Fixes a <code>ReferenceError</code> issue in <code>lodash</code> <code>lodash-es</code> <code>lodash-amd</code> and <code>lodash.templ…
- [w3c/aria-practices#3523](https://github.com/w3c/aria-practices/pull/3523) Infrastructure: Bump js-yaml from 4.1.0 to 4.3.3  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [js-yaml](https://github.com/nodeca/js-yaml) from 4.1.0 to 4.3.3. <details> <summary>Changelog</summary> <p><em>Sourced from <a href="https://github.com/nodeca/js-yaml/blob/4.3.3/CHANGELOG.md">js-yaml's changelog</a>.</em></p> <blockquote> <h2>4.3.3 - 2026-12-06</h2> <h3>Security</h3> <ul> <li>Limit string length when converting array keys to strings to prevent potential DoS.</li> </ul> <h2>…
- [w3c/aria-practices#3522](https://github.com/w3c/aria-practices/pull/3522) Infrastructure: Bump brace-expansion from 2.0.2 to 2.1.8  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [brace-expansion](https://github.com/juliangruber/brace-expansion) from 2.0.2 to 2.1.8. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/juliangruber/brace-expansion/releases">brace-expansion's releases</a>.</em></p> <blockquote> <h2>v2.1.1</h2> <ul> <li>Backport v5.0.6 change to v2 (<a href="https://redirect.github.com/juliangruber/brace-expansion/i…
- [w3c/aria-practices#3521](https://github.com/w3c/aria-practices/pull/3521) Infrastructure: Bump nanoid from 3.3.11 to 3.3.20  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [nanoid](https://github.com/ai/nanoid) from 3.3.11 to 3.3.20. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/ai/nanoid/releases">nanoid's releases</a>.</em></p> <blockquote> <h2>3.3.20</h2> <ul> <li>Fixed types (by <a href="https://github.com/johnemau"><code>@​johnemau</code></a>).</li> </ul> <h2>3.3.19</h2> <ul> <li>Fixed killing the app by settin…
- [w3c/aria-practices#3520](https://github.com/w3c/aria-practices/pull/3520) Infrastructure: Bump undici from 7.12.0 to 7.30.5  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [undici](https://github.com/nodejs/undici) from 7.12.0 to 7.30.5. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/nodejs/undici/releases">undici's releases</a>.</em></p> <blockquote> <h2>v7.30.5</h2> <h2>What's Changed</h2> <ul> <li>fix: disable SIMD for RISC-V (v7.x backport) by <a href="https://github.com/sxa"><code>@​sxa</code></a> in <a href="ht…
- [w3c/aria-practices#3519](https://github.com/w3c/aria-practices/pull/3519) Infrastructure: Bump fast-uri from 3.0.3 to 3.1.9  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [fast-uri](https://github.com/fastify/fast-uri) from 3.0.3 to 3.1.9. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/fastify/fast-uri/releases">fast-uri's releases</a>.</em></p> <blockquote> <h2>v3.1.9</h2> <h2>Security</h2> <p>This security release fixes four URI parsing and normalization vulnerabilities in fast-uri 3.x. Applications that process u…
- [w3c/aria-practices#3518](https://github.com/w3c/aria-practices/pull/3518) Infrastructure: Bump postcss-selector-parser from 7.1.0 to 7.2.1  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [postcss-selector-parser](https://github.com/postcss/postcss-selector-parser) from 7.1.0 to 7.2.1. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/postcss/postcss-selector-parser/releases">postcss-selector-parser's releases</a>.</em></p> <blockquote> <h2>7.2.1</h2> <ul> <li>revert: the class constructor writes <code>value</code> as given again, as i…
- [w3c/aria-practices#3517](https://github.com/w3c/aria-practices/pull/3517) Infrastructure: Bump source-map-js from 1.2.1 to 1.3.0  
  opened · PR · @dependabot[bot] · 💬0 · dependencies, javascript
  > Bumps [source-map-js](https://github.com/7rulnik/source-map-js) from 1.2.1 to 1.3.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/7rulnik/source-map-js/releases">source-map-js's releases</a>.</em></p> <blockquote> <h2>v1.3.0</h2> <h3>Minor Changes</h3> <ul> <li> <p>Add <code>SourceMapConsumer#ignoreList</code>, the indices of the sources that are third…
- [w3c/aria-practices#3516](https://github.com/w3c/aria-practices/issues/3516) Modal Dialog Example: aria-modal="true" does not automatically imply underlying content is inert - Mismatch with ARIA spec  
  opened · Issue · @ivnc · 💬0
  > In content/patterns/dialog-modal/examples/dialog.html (https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/examples/dialog): > 2. Applying the aria-modal property to the dialog element replaces the technique of using aria-hidden on the background for informing assistive technologies that content outside a dialog is inert. However, ARIA 1.2 explicitly states for aria-modal (https://www.w3.org/TR/…
- [w3c/aria-practices#3016](https://github.com/w3c/aria-practices/issues/3016) No build error displayed when WAI Preview fails to build in PR  
  closed · Issue · @howard-e · 💬2 · bug, Infrastructure
- [w3c/aria-practices#3405](https://github.com/w3c/aria-practices/pull/3405) Infrastructure: Bump lodash from 4.17.21 to 4.17.23  
  closed · PR · @dependabot[bot] · 💬1 · dependencies, javascript
- [w3c/aria-practices#3403](https://github.com/w3c/aria-practices/pull/3403) Infrastructure: Bump js-yaml  
  closed · PR · @dependabot[bot] · 💬1 · dependencies, javascript
- [w3c/aria-practices#2991](https://github.com/w3c/aria-practices/pull/2991) Add Practice Page for Supporting Color Contrast Settings  
  updated · PR · @mcking65 · 💬71
- [w3c/aria-practices#3436](https://github.com/w3c/aria-practices/pull/3436) Updated information for an aside element to define a complementary landmark  
  updated · PR · @jongund · 💬5
- [w3c/aria-practices#3473](https://github.com/w3c/aria-practices/pull/3473) Accordion Example: Animate expand and collapse unless reduced motion is preferred  
  updated · PR · @jsabutis · 💬4
- [w3c/aria-practices#3474](https://github.com/w3c/aria-practices/pull/3474) [For preview Only; Do not merge] Accordion Example: Animate expand and collapse unless reduced motion is preferred  
  updated · PR · @daniel-montalvo · 💬1
- [w3c/aria-practices#3483](https://github.com/w3c/aria-practices/pull/3483) Infrastructure: Bump actions/checkout from 5 to 7  
  updated · PR · @dependabot[bot] · 💬1 · dependencies, github_actions
- [w3c/aria-practices#3482](https://github.com/w3c/aria-practices/pull/3482) Infrastructure: Bump actions/setup-node from 4 to 7  
  updated · PR · @dependabot[bot] · 💬1 · dependencies, github_actions
- [w3c/aria-practices#3484](https://github.com/w3c/aria-practices/pull/3484) Infrastructure: Bump actions/github-script from 7 to 9  
  updated · PR · @dependabot[bot] · 💬1 · dependencies, github_actions
- [w3c/core-aam#277](https://github.com/w3c/core-aam/issues/277) `<strong>` mapping on AX API -- incorrect?  
  opened · Issue · @spectranaut · 💬2
  > Open the following in a browser: ``` data:text/html,<p><strong>In </strong>a <strong>hole </strong>in <strong>the </strong>ground <strong>lived </strong>a <strong>hobbit. </strong></p> ``` The spec maps [`strong` elements](https://w3c.github.io/aria/html-aam/#el-strong) (equiv to [role=strong](https://w3c.github.io/aria/core-aam/#role-map-strong)) to a AXGroup with AXSubrole AXStrongStyleGroup. Ch…
- [w3c/core-aam#276](https://github.com/w3c/core-aam/issues/276) Guidance/Clarification sought on nsAccessibility events related to aria-expanded changes  
  opened · Issue · @joanmarie · 💬1
  > According to the Core-AAM, [`aria-expanded` is mapped to the `AXExpanded` property](https://w3c.github.io/aria/core-aam/#ariaExpandedTrue). But that property is not mentioned in the [associated property-changed events](https://w3c.github.io/aria/core-aam/#event-aria-expanded). Is that an oversight? Currently [Chromium is firing `AXExpandedChanged` for non-row/tree items](https://source.chromium.or…
- [w3c/core-aam#275](https://github.com/w3c/core-aam/issues/275) aria-hidden change events in core-aam are incorrect  
  updated · Issue · @spectranaut · 💬0
- [w3c/html-aam#629](https://github.com/w3c/html-aam/issues/629) Only a `<main>` element (not role=main) scopes the role of `<footer>`  
  opened · Issue · @cookiecrook · 💬0
  > According to HTML-AAM, only a `<main>` element (not role=main) scopes the role of `<footer>`. Shouldn't Core-AAM and HTML-AAM align on these? Since `<main>` was derived from, and is mapped to ARIA's `main` role, there should be no difference, unless that difference comes from the `<footer>` element which predates ARIA. Whatever the outcome, this should affect all of the "inside" scoped definitions…
- [w3c/html-aam#627](https://github.com/w3c/html-aam/issues/627) Missing mappings for `command` attribute in `Request Close` state.  
  opened · Issue · @mukilan · 💬0
  > There are mappings for the `command` attribute in ["Toggle, Show, and Hide popover states"]( https://w3c.github.io/aria/html-aam/#att-command-popovers) and ["Close and Show modal states"](https://w3c.github.io/aria/html-aam/#att-command-dialogs) but there is no mapping specified for the[ 'Request Close'](https://html.spec.whatwg.org/multipage/form-elements.html#attr-button-command-request-close) s…
- [w3c/html-aam#626](https://github.com/w3c/html-aam/issues/626) Clarify if 'descendant' refers to accessibility tree descendant or DOM tree descendant.  
  opened · Issue · @mukilan · 💬0
  > The 'Comments' section for [command](https://w3c.github.io/aria/html-aam/#att-command-popovers), [popover](https://w3c.github.io/aria/html-aam/#att-popover) and [popovertarget](https://w3c.github.io/aria/html-aam/#att-popovertarget) attributes specify exceptions that apply when the invoker is a descendant of the invokee. For example, in the case of `popovertarget` the spec says: > User Agents MUST…
- [w3c/html-aam#598](https://github.com/w3c/html-aam/issues/598) posinset/setsize for radiogroups  
  updated · Issue · @slender789 · 💬21
- [w3c/html-aam#623](https://github.com/w3c/html-aam/issues/623) Round 2 - Check mappings and a11y of HTMLButtonElement's declarative scroll commands  
  updated · Issue · @mcking65 · 💬5 · Agenda
- [w3c/html-aam#624](https://github.com/w3c/html-aam/issues/624) input type=image: §4.1.3's name computation omits the `value` that §3.6.158 maps as the label  
  updated · Issue · @karlgroves · 💬2
- [w3c/html-aam#625](https://github.com/w3c/html-aam/issues/625) Implicit cell role mapping for the th element  
  updated · Issue · @giacomo-petri · 💬1
- [w3c/svg-aam#58](https://github.com/w3c/svg-aam/issues/58) Should adding a focus event listener to an svg element make it focusable?  
  updated · Issue · @pkra · 💬3
- [w3c/html-aria#618](https://github.com/w3c/html-aria/issues/618) `input[type="file"]` missing `aria-errormessage` attribute  
  opened · Issue · @woody-li · 💬0
  > The `input[type="file"]` has added `aria-invalid` attribute in #457 . But for `aria-invalid`, need the `aria-errormessage` property to describe the details. So, can we add `aria-errormessage` for `input[type="file"]` as well?
- [w3c/aria-at#1431](https://github.com/w3c-cg/aria-at/pull/1431) Bump css-what and node-html-parser  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [css-what](https://github.com/fb55/css-what) to 8.1.0 and updates ancestor dependency [node-html-parser](https://github.com/taoqf/node-html-parser). These dependencies need to be updated together. Updates `css-what` from 6.1.0 to 8.1.0 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/fb55/css-what/releases">css-what's releases</a>.</em></p> <blockquo…
- [w3c/aria-at#1430](https://github.com/w3c-cg/aria-at/pull/1430) Bump minimatch from 10.0.1 to 10.2.6  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [minimatch](https://github.com/isaacs/minimatch) from 10.0.1 to 10.2.6. <details> <summary>Changelog</summary> <p><em>Sourced from <a href="https://github.com/isaacs/minimatch/blob/main/changelog.md">minimatch's changelog</a>.</em></p> <blockquote> <h1>change log</h1> <h2>11.0</h2> <ul> <li>Match each path portion with <code>Matcher</code> from <code>@isaacs/nonrecursive-glob-match</code>, i…
- [w3c/aria-at#1429](https://github.com/w3c-cg/aria-at/pull/1429) Add HTML Image Element with alt Test Plan  
  opened · PR · @mehm8128 · 💬1
  > [Preview Tests](https://deploy-preview-1429--aria-at.netlify.app) Add a new test plan for an HTML `img` element with a non-empty `alt` attribute (`tests/html/img-alt`), modeled on the HTML anchor element with href test plan (#1419). ## Tests | Test | Setup | Assertions | |---|---|---| | Navigate forwards to an image | focus on the link before | role `image`, name "W3C" | | Navigate backwards to an…

### APA / 水平レビュー

- [w3c/a11y-request#204](https://github.com/w3c/a11y-request/issues/204) Quantum-Resistant Cryptosuites v1.0 2026-12-08 > 2027-02-14  
  opened · Issue · @antonymott · 💬1 · LC, REVIEW REQUESTED, pending, s:vc-di-quantum-resistant-1.0
  > - name of spec to be reviewed: Quantum-Resistant Cryptosuites v1.0 - shortname: vc-di-quantum-resistant-1.0 - URL of spec: https://w3c.github.io/vc-di-quantum-resistant/ - What and when is your next expected transition? Candidate Recommendation (CR), targeted February 2027 - What has changed since any previous review? No previous review - Please point to the results of your own self-review: [Acces…
- [w3c/a11y-request#205](https://github.com/w3c/a11y-request/issues/205) Spec_name YYYY-MM-DD  
  opened · Issue · @e6654962-del · 💬0 · SR, WD, REVIEW REQUESTED, pending, s:-
  > We have conducted a self-review of our spec [SPEC_NAME_HERE](URL_GOES_HERE), and the results can be found at URL_FOR_THE_ISSUE_IN_YOUR_REPO. Please check our findings. - name of spec to be reviewed: - shortname: - URL of spec: - Do you need a reply by a particular date? Other comments:

### WHATWG

- [whatwg/html#13430](https://github.com/whatwg/html/pull/13430) Editorial: register autofocus candidates from insertion steps  
  merged · PR · @domenic · 💬0 · clarification, topic: focus
  > Give autofocus candidate registration an explicit call site in the HTML Standard's insertion steps instead of defining it through the "inserted into a document" hook. Helps with #10331. --- This is editorial since it only modifies the candidate list, which isn't observable until the candidates are flushed. So, there is no observable ordering consequence we have to be careful about and write tests …
- [whatwg/html#13431](https://github.com/whatwg/html/pull/13431) Order sequential focus navigation by slot assigned nodes  
  opened · PR · @frehner · 💬0
  > Order sequential focus navigation by each slot's assigned nodes list instead of shadow-including tree order, so Tab order matches visual and accessibility order when `slot.assign()` reorders light-DOM children. Closes https://github.com/whatwg/html/issues/13276. - Defines **focus navigation tree order** as a preorder, depth-first traversal that visits each shadow host's shadow root, each slot's as…
- [whatwg/html#13427](https://github.com/whatwg/html/pull/13427) Use the supplied button for popover light-dismiss form guards  
  opened · PR · @JinDX · 💬0
  > Use node in the three checks for form-associated command buttons. The algorithm has already verified that node is a button element. - [ ] At least two implementers are interested (and none opposed): * … * … - [ ] [Tests](https://github.com/web-platform-tests/wpt) are written and can be reviewed and commented upon at: * … - [ ] [Implementation bugs](https://github.com/whatwg/meta/blob/main/MAINTAIN…
- [whatwg/html#13413](https://github.com/whatwg/html/pull/13413) Editorial: use descendant variable in respond to base URL changes  
  closed · PR · @robin11030o · 💬1
- [whatwg/html#10143](https://github.com/whatwg/html/issues/10143) Improve DX of element reference attributes by allowing relative references instead of only ids  
  updated · Issue · @LeaVerou · 💬134 · addition/proposal, needs implementer interest, accessibility, a11y-tracker
- [whatwg/html#5401](https://github.com/whatwg/html/issues/5401) Element reflection and shadow roots  
  updated · Issue · @alice · 💬53 · topic: shadow, accessibility, a11y-tracker, topic: reflect
- [whatwg/html#5812](https://github.com/whatwg/html/issues/5812) Consider allowing label elements to provide a label for landmark elements  
  updated · Issue · @carmacleod · 💬14 · addition/proposal, needs implementer interest, accessibility, a11y-tracker
- [whatwg/html#11448](https://github.com/whatwg/html/issues/11448) Proposal: New attribute alt-origin to indicate provenance of alt text (machine vs. human authored)  
  updated · Issue · @chaos-dotcom · 💬13 · addition/proposal, needs implementer interest, accessibility, topic: img, a11y-tracker
- [whatwg/html#12842](https://github.com/whatwg/html/issues/12842) Alternative to `blur` and `focusout` on removal  
  updated · Issue · @noamr · 💬12 · addition/proposal, needs implementer interest, accessibility, topic: focus, implementer prototyping
- [whatwg/html#13268](https://github.com/whatwg/html/pull/13268) Resolve the focused area’s document during a focus update  
  updated · PR · @JinDX · 💬11 · topic: focus
- [whatwg/html#12590](https://github.com/whatwg/html/pull/12590) Spell check custom dictionary  
  updated · PR · @bkardell · 💬10 · addition/proposal, i18n-tracker, needs tests, a11y-tracker, stage: 2
- [whatwg/html#12117](https://github.com/whatwg/html/issues/12117) Coordinates of keyboard-driven click events  
  updated · Issue · @annevk · 💬10 · accessibility, security/privacy, needs tests, topic: events, a11y-tracker
- [whatwg/html#7490](https://github.com/whatwg/html/issues/7490) Clarify how canvas fallback content relates to the accessibility tree  
  updated · Issue · @medeaoblongata · 💬9 · clarification, topic: canvas, accessibility, a11y-tracker
- [whatwg/html#6218](https://github.com/whatwg/html/issues/6218) Consider specifying heuristics for when <ul> represents a list  
  updated · Issue · @zcorpan · 💬9 · accessibility, a11y-tracker, topic: grouping content
- [whatwg/html#13050](https://github.com/whatwg/html/pull/13050) Add the focusreset event  
  updated · PR · @noamr · 💬8 · topic: focus
- [whatwg/html#13159](https://github.com/whatwg/html/issues/13159) Should focused elements which become disabled lose focus?  
  updated · Issue · @josepharhar · 💬7 · normative change, accessibility, topic: focus, a11y-tracker, implementer prototyping
- [whatwg/html#9084](https://github.com/whatwg/html/issues/9084) Accessibility Attribute Request  
  updated · Issue · @JaninaSajka · 💬7 · addition/proposal, document conformance, accessibility, a11y-tracker
- [whatwg/html#7954](https://github.com/whatwg/html/issues/7954) Considerations for providing alternative text to video poster graphics  
  updated · Issue · @scottaohara · 💬7 · addition/proposal, needs implementer interest, topic: media, accessibility, a11y-tracker
- [whatwg/html#7534](https://github.com/whatwg/html/issues/7534) Explicit display:none should prevent element from being used as relevant canvas fallback content  
  updated · Issue · @Loirooriol · 💬7 · normative change, topic: canvas, accessibility, topic: focus, a11y-tracker
- [whatwg/html#12582](https://github.com/whatwg/html/issues/12582) [popover] Light dismiss with associated popover should behave consistently / be specified  
  updated · Issue · @emilio · 💬7 · normative change, topic: popover
- [whatwg/html#13045](https://github.com/whatwg/html/pull/13045) Don't hide popovers that moved document while hiding a popover stack  
  updated · PR · @jakearchibald · 💬6 · needs tests, topic: select
- [whatwg/html#9677](https://github.com/whatwg/html/issues/9677) Rendering of <input type=image> that does not represent an image  
  updated · Issue · @annevk · 💬5 · topic: rendering, topic: forms, interop, a11y-tracker
- [whatwg/html#9126](https://github.com/whatwg/html/issues/9126) Consider allowing <hr> within list elements (ol, ul, menu)  
  updated · Issue · @scottaohara · 💬4 · addition/proposal, document conformance, accessibility, a11y-tracker, topic: grouping content
- [whatwg/html#6890](https://github.com/whatwg/html/issues/6890) Drop export to "role" attribute  
  updated · Issue · @marcoscaceres · 💬4 · accessibility, integration, a11y-tracker
- [whatwg/html#12649](https://github.com/whatwg/html/issues/12649) Should autofocus-delegate use the flat tree?  
  updated · Issue · @ltenmoz · 💬4 · normative change, topic: shadow, interop, topic: focus
- [whatwg/html#13276](https://github.com/whatwg/html/issues/13276) Sequential focus navigation order for manually assigned slottables  
  updated · Issue · @frehner · 💬3 · normative change, topic: shadow, accessibility, interop, topic: focus
- [whatwg/html#13360](https://github.com/whatwg/html/issues/13360) Calls to "hide popovers until" need to consider DOM mutation in the beforetoggle event  
  updated · Issue · @foolip · 💬3 · topic: popover
- [whatwg/html#13299](https://github.com/whatwg/html/issues/13299) "topmost clicked popover" doesn't handle targetPopover or clickedPopover being null  
  updated · Issue · @skyz1 · 💬3 · clarification, topic: popover
- [whatwg/html#12871](https://github.com/whatwg/html/issues/12871) Relationship between popover and children/shadow root in focus navigation is unclear  
  updated · Issue · @ltenmoz · 💬3 · interop, topic: focus, topic: popover
- [whatwg/html#12776](https://github.com/whatwg/html/issues/12776) [focusgroupV2] Grid Navigation and supporting features.  
  updated · Issue · @janewman · 💬3 · addition/proposal, needs implementer interest, topic: focus, implementer prototyping
- [whatwg/html#9632](https://github.com/whatwg/html/issues/9632) Allow additional elements to be considered labelable  
  updated · Issue · @dmjohnsson23 · 💬2 · addition/proposal, needs implementer interest, accessibility, topic: forms, a11y-tracker
- [whatwg/html#5813](https://github.com/whatwg/html/issues/5813) Allow for the possibility of user agents implementing landmark navigation  
  updated · Issue · @carmacleod · 💬2 · clarification, accessibility, topic: focus, a11y-tracker
- [whatwg/html#12916](https://github.com/whatwg/html/pull/12916) Clarify ordering between popover and popover trigger's shadow root.  
  updated · PR · @ltenmoz · 💬2 · topic: focus, topic: popover
- [whatwg/html#13375](https://github.com/whatwg/html/issues/13375) document.close() can re-enter module Evaluate()/Link() (violates ECMA-262 invariants)  
  updated · Issue · @annevk · 💬1 · topic: parser, topic: script, integration, topic: document lifecycle
- [whatwg/html#13303](https://github.com/whatwg/html/pull/13303) Let "get the popover stack position" take null  
  updated · PR · @josepharhar · 💬1 · topic: popover
- [whatwg/html#13170](https://github.com/whatwg/html/pull/13170) Allow focused elements to retain focus when setting disabled attribute.  
  updated · PR · @keithamus · 💬1 · topic: focus
- [whatwg/html#13116](https://github.com/whatwg/html/issues/13116) Can a focusable element match `:active` if it has no activation behavior?  
  updated · Issue · @cdoublev · 💬1 · topic: selectors
- [whatwg/html#12596](https://github.com/whatwg/html/issues/12596) Scrolling to a fragment should have consistent focus handling  
  updated · Issue · @Th3S4mur41 · 💬1 · topic: navigation, accessibility, topic: focus
- [whatwg/html#13298](https://github.com/whatwg/html/issues/13298) "nearest inclusive target popover" is missing a final return step  
  updated · Issue · @skyz1 · 💬0 · clarification, topic: popover
- [whatwg/html#13283](https://github.com/whatwg/html/issues/13283) Focus order ambiguous after opening popover from trigger with negative tabindex  
  updated · Issue · @jamesnw · 💬0 · interop, topic: focus, topic: popover
- [whatwg/html#13280](https://github.com/whatwg/html/issues/13280) Focusing steps: the "already focused" check never matches without system focus  
  updated · Issue · @mrego · 💬0 · normative change, topic: focus
- [whatwg/html#13206](https://github.com/whatwg/html/issues/13206) "Respond to base URL changes" uses undefined variable element  
  updated · Issue · @zcorpan · 💬0 · editorial, topic: url
- [whatwg/html#13197](https://github.com/whatwg/html/pull/13197) Update show the picker algorithm for WebDriver BiDi file dialog behavior  
  updated · PR · @sweetFish8 · 💬0 · topic: forms
- [whatwg/html#13138](https://github.com/whatwg/html/pull/13138) Recheck document activity after the dialog beforetoggle event  
  updated · PR · @JinDX · 💬0 · topic: dialog
- [whatwg/html#13133](https://github.com/whatwg/html/pull/13133) Fix the event variable in the navigation interception example  
  updated · PR · @JinDX · 💬0 · topic: navigation
- [whatwg/html#13127](https://github.com/whatwg/html/pull/13127) Compare popover attribute states consistently  
  updated · PR · @JinDX · 💬0 · topic: popover
- [whatwg/html#13126](https://github.com/whatwg/html/pull/13126) Guard a null ancestor when showing a hint popover  
  updated · PR · @JinDX · 💬0 · topic: popover
- [whatwg/html#13119](https://github.com/whatwg/html/pull/13119) Focus the viewport when closing a dialog without previous focus  
  updated · PR · @hjanuschka · 💬0 · topic: focus, topic: dialog
- [whatwg/html#13118](https://github.com/whatwg/html/issues/13118) Reset focus when closing a dialog with no previously focused element  
  updated · Issue · @hjanuschka · 💬0 · topic: focus, topic: dialog, implementer shipped
- [whatwg/html#13104](https://github.com/whatwg/html/issues/13104) HTML integration for document.advanceFocus() and beforefocus  
  updated · Issue · @mshoho · 💬0 · addition/proposal, needs implementer interest, topic: focus
- [whatwg/html#12985](https://github.com/whatwg/html/issues/12985) Should setting designMode = "on" clear the focused element even if it's in a shadow root?  
  updated · Issue · @ltenmoz · 💬0 · topic: shadow, topic: editing
- [whatwg/html#12843](https://github.com/whatwg/html/pull/12843) Fix focus navigation trap when starting point is inside focused area, but before any other focusable areas.  
  updated · PR · @ltenmoz · 💬0 · topic: focus
- [whatwg/html#12795](https://github.com/whatwg/html/issues/12795) Add keyboard modifiers to focused <input type="number">  
  updated · Issue · @jsnkuhn · 💬0 · addition/proposal, needs implementer interest, topic: forms
- [whatwg/html#12635](https://github.com/whatwg/html/pull/12635) Remove exception for nested popover showing  
  updated · PR · @josepharhar · 💬0 · topic: popover

### ブラウザ / AT

- [web-platform-tests/interop#1530](https://github.com/web-platform-tests/interop/issues/1530) Align `required` field `aria-invalid` mapping with updated HTML-AAM  
  opened · Issue · @knowler · 💬0
  > _I know the proposal period is over and voting may be underway, but if this could be snuck in it would be a major accessibility win for both users and authors._ The updated spec text for the `required` attribute in HTML-AAM, says that those elements should not be exposed as `aria-invalid=true` until after there’s “purposeful interaction.” This is similar to the CSS `:user-invalid` pseudo-class. Th…

## 2. 議事録

- 2026-12-07 COGA TF: https://www.w3.org/2026/12/07-coga-minutes.html
- 2026-12-08 AGWG: https://www.w3.org/2026/12/08-ag-minutes.html
- 2026-12-09 ARIA APG TF: https://www.w3.org/2026/12/09-aria-apg-minutes.html
- 2026-12-09 APA WG: https://www.w3.org/2026/12/09-apa-minutes.html
- 2026-12-10 ARIA WG: https://www.w3.org/2026/12/10-aria-minutes.html

## 3. フィード

(なし)

## 4. リリース

- [IBMa/equal-access 4.0.36](https://github.com/IBMa/equal-access/releases/tag/4.0.36) (2026-12-11)  
  ## What's Changed * chore(repo): security audit, update dependencies by @tombrunet in https://github.com/IBMa/equal-access/pull/2672 * chore(archive): Create archive for 11 Dec 2026 by @tombrunet in https://github.com/IBMa/equal-access/pull/2675 **Full Changelog**: https://github.com/IBMa/equal-acce
- [GoogleChrome/lighthouse v13.8.0](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.8.0) (2026-12-09)  
  # 13.8.0 (2026-12-09) [Full Changelog](https://github.com/GoogleChrome/lighthouse/compare/v13.7.0...v13.8.0) We expect this release to ship in the DevTools of [Chrome 161](https://chromiumdash.appspot.com/schedule), and to PageSpeed Insights within 2 weeks. ## New contributors Thanks to our new cont
- [GoogleChrome/modern-web-guidance v1.0.4](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.4) (2026-12-07)  
  * Introduced a new guide for **[skeleton](https://github.com/GoogleChrome/modern-web-guidance/blob/v1.0.4/skills/modern-web-guidance/guides/ui-components/skeleton.md)** detailing how to implement accessible, CSS-driven skeleton loading screens that improve perceived performance and minimize cumulati

## 5. 新規リポジトリ

- [htsecurity/movil-abuelos](https://github.com/htsecurity/movil-abuelos) ★176 Java — AbueloOS turns an Android phone into a photo dialer with reminders. Family members can update contacts from their own phones.  
  topics: abuelos, accessibility, android, android-launcher, caregiver, device-owner, elderly, elderly-care
- [HyunSeob/droidpod](https://github.com/HyunSeob/droidpod) ★156 Java — Standalone Android Remote MCP server with embedded Tailscale Funnel, OAuth 2.0, Accessibility tree, and Notification RemoteInput  
  topics: accessibility, ai-agent, ai-agents, android, android-automation, mcp, mcp-server, model-context-protocol
- [Nexvyn/atelier](https://github.com/Nexvyn/atelier) ★49 TypeScript — The base structure of my portfolio. Fast, accessible, and easy to make your own.  
  topics: 
- [pierridotite/web-agent-testers](https://github.com/pierridotite/web-agent-testers) ★36 TypeScript — AI testers use your website like real people, on desktop and phone. Every path becomes a Playwright test.  
  topics: accessibility, ai-agents, claude-code, claude-code-plugin, e2e-testing, personas, playwright, qa
- [ailtonvivaz/trail](https://github.com/ailtonvivaz/trail) ★23 Swift — Mac app, CLI and MCP server to see, drive and inspect iOS Simulators, Android emulators and real iPhones and Android phones, for you and your AI agent. Real VoiceOver and TalkBack.  
  topics: accessibility, ai-agents, android, android-emulator, automation, claude-code, codex, developer-tools
- [springmagecairn/Screen-Color-Picker-Palette-Lab](https://github.com/springmagecairn/Screen-Color-Picker-Palette-Lab) ★20  — Instant Screen HEX/RGB/HSL Color Picker for Windows 10/11: Sample pixel-accurate colors anywhere on screen with WCAG contrast checking and palette export.  
  topics: 2026, color-picker, design-tools, desktop-application, free-tool, hex-color, portable, productivity
- [limingming66/clear-bar](https://github.com/limingming66/clear-bar) ★14 Swift — A lightweight macOS 27+ native menu bar switches. Zero Screen Recording · Zero Accessibility · No Background Daemon  
  topics: 
- [m1kasaz/anypath](https://github.com/m1kasaz/anypath) ★11 Python — One macOS shortcut (⌘2) to copy pure text paths, editor line anchors, and tagged context for AI tools.  
  topics: accessibility, ai-tools, applescript, claude-code, clipboard, codex, context-engineering, cursor
- [cloud-mining-2027/crypto-mining](https://github.com/cloud-mining-2027/crypto-mining) ★10  — Gpuflash makes cloud mining accessible through AI-powered GPU computing. Own a GPU server or a share, earn from AI computing demand, and withdraw earnings to your crypto wallet or bank card.  
  topics: 
- [tharunkumardeveloper/amberox](https://github.com/tharunkumardeveloper/amberox) ★9 TypeScript — AI event planner: three agents (Mastermind, Workhorse, Devil's Advocate) plan, check in code and fix your event's schedule, budget and checklist. Gemini + Groq, live task graph, readiness score, stres…  
  topics: accessibility, agent-trio, ai-agents, event-planner, express, gemini, google-gemini, groq
- [FoldingSpaceIntelligence/pointa](https://github.com/FoldingSpaceIntelligence/pointa) ★8 Swift — 指点一下 pointa：开源 Android 远程指点工具，帮家人看清应该点哪里。Open-source Android remote pointing for helping family use their phones.  
  topics: accessibility, android, eldercare, kotlin, open-source, pointa, remote-support, screen-sharing
- [himanshu5trpth/keyboard-warrior](https://github.com/himanshu5trpth/keyboard-warrior) ★7 Python — Audit HTML, JSX/TSX, Vue, and localhost apps for keyboard traps, broken modals, missing accessible names, CSS focus-ring suppression, and contrast failures, then forge verified semantic repairs.  
  topics: a11y, accessibility, ai-agent-skill, antigravity-plugin, aria, claude-plugin, codex-skill, keyboard-navigation
- [himanshu5trpth/lost-in-the-waiting-room](https://github.com/himanshu5trpth/lost-in-the-waiting-room) ★7 Python — Lost in the Waiting Room: The appointment is booked. Is the clinic ready?  
  topics: accessibility, agent-skills, clinic-operations, constraint-solving, fhir, health-equity, healthcare, python
- [rootremon/RekanBridge](https://github.com/rootremon/RekanBridge) ★6 Python — Let an AI agent drive your own Android phone: accessibility companion app + end-to-end encrypted Cloudflare relay + CLI (guarded programs, skill replay, OCR).  
  topics: accessibility, ai-agent, android, android-automation, automation, cloudflare-workers, kotlin, ocr
- [DefensiveSniper/Waisland](https://github.com/DefensiveSniper/Waisland) ★6 Rust — Spotlight-style AI agent in your Mac's notch. Computer use: drives any app in the background via the accessibility tree, waking hidden AX trees in Electron, Chromium and Flutter apps, without moving y…  
  topics: accessibility, ai-agent, browser-automation, browser-use, cdp, cef, chromium, computer-use
- [dhruvchhabra29/ESP-Brain](https://github.com/dhruvchhabra29/ESP-Brain) ★6 C — A portable, self-hosted AI memory appliance built around the ESP32-S3 N16R8 and removable USB storage. ESP Brain aims to keep personal knowledge, project context and AI-generated memories accessible i…  
  topics: 
- [huytdps13400/nitro-ui-charts](https://github.com/huytdps13400/nitro-ui-charts) ★5 TypeScript — Native charts for NitroUI: line, area, bar, scatter, bubble, candlestick, pie, donut and sparkline charts drawn with Core Graphics (iOS) and Canvas (Android), with scrubbing, pinch zoom, haptics, anim…  
  topics: accessibility, android, bar-chart, candlestick-chart, chart-library, charts, core-graphics, data-visualization
- [Yaltopia/EGDS](https://github.com/Yaltopia/EGDS) ★5 HTML — Ethiopian Government Design System: open, accessible components for public websites in Amharic, Afaan Oromoo, Tigrinya, Somali, Afar and English.  
  topics: accessibility, amharic, design-system, ethiopia, govtech, open-source, php, react
- [Karos44/YuanBao-DailyHelper](https://github.com/Karos44/YuanBao-DailyHelper) ★5 Java — 基于 Android 原生无障碍服务的腾讯元宝每日积分任务与积分自动兑换助手，支持微信/QQ双号独立管理。| Native Android Accessibility assistant for Tencent Yuanbao daily point tasks, auto-redemption, and dual-account switching.  
  topics: accessibility-service, android, automation, daily-tasks, java
- [Cindyhui22/uiuc-thesis-skills](https://github.com/Cindyhui22/uiuc-thesis-skills) ★4 Python — This Codex skill set helped me pass UIUC thesis format review and deposit smoothly, without last-minute reformatting. Includes LaTeX formatting, accessibility, and PDF checks. Unofficial.  
  topics: academic-writing, accessibility, agent-skills, codex, graduate-school, graduation-thesis, latex, pdf-ua
- [yeegz/kalima](https://github.com/yeegz/kalima) ★4 Rust — Free, open-source AI dictation for macOS, Windows and Linux. Offline speech-to-text, contextual rewriting, multilingual support, Arabic dictation and developer integrations. An alternative to Wispr Fl…  
  topics: accessibility, apple-intelligence, arabic, developer-tools, dictation, linux, local-ai, macos
- [mattcurtis1912/wrapper-offline-accessible](https://github.com/mattcurtis1912/wrapper-offline-accessible) ★4 TypeScript — An accessible version of Wrapper: Offline for blind and visually impaired users: an accessible video editor and character creator that work with NVDA, JAWS and Narrator, plus MP4 export. Unofficial.  
  topics: a11y, accessibility, blind, goanimate, jaws, nvda, screen-reader, visually-impaired
- [Harshul23/taptic-braille](https://github.com/Harshul23/taptic-braille) ★4 Swift — Experimental macOS prototype turning a MacBook Force Touch trackpad into a tactile Braille reader via Apple's Taptic Engine  
  topics: accessibility, braille, haptics, macos, swift, taptic-engine, trackpad
- [umeshteja16/travelers-log](https://github.com/umeshteja16/travelers-log) ★4 TypeScript — Your private Markdown journal, accessible from any browser when self-hosted. Sign in with your own username and password. No email address or phone number required.  
  topics: 
- [wozi-io/Typeee](https://github.com/wozi-io/Typeee) ★3 Swift — Fix typos where you type on your Mac. Use Apple's on-device model or your own AI provider.  
  topics: accessibility, grammar, macos, menu-bar, proofreading, swift
- [riyadmondol2006/TellyBari](https://github.com/riyadmondol2006/TellyBari) ★3 Kotlin — 📺 TellyBari – free, open-source live TV & IPTV player for Android TV, Google TV, phones & tablets. Zero setup: install, open, watch 10,000+ free channels. M3U/M3U8 + EPG, remote-friendly, big-text Sim…  
  topics: accessibility, android-app, android-tv, bengali, epg, exoplayer, free-tv, google-tv
- [ardacankyaa/chalko](https://github.com/ardacankyaa/chalko) ★3 JavaScript — The completion gate for coding agents: runs your project's checks when the agent tries to stop and sends failures back to the same session.  
  topics: accessibility, agentic-coding, ai, ai-agents, ai-coding, antigravity, claude-code, cli
- [tonygeb23/access-for-tiktok](https://github.com/tonygeb23/access-for-tiktok) ★3 Python — Makes TikTok's website and TikTok LIVE Studio usable with the NVDA screen reader. Free and open source. Not affiliated with TikTok.  
  topics: a11y, accessibility, blind, chrome-extension, nvda, nvda-addon, screen-reader, tiktok
- [QAQmmttyyy/TrayBox](https://github.com/QAQmmttyyy/TrayBox) ★3 Swift — Lightweight native macOS menu bar tray overflow manager — zero Screen Recording permission, Apple Notarized.  
  topics: accessibility, macos, menu-bar-manager, menubar, notarized, notch, swift, swiftui
- [aijacob/unslop-kit](https://github.com/aijacob/unslop-kit) ★3 JavaScript — 28 free Claude Code skills that see, find and fix AI-looking UI and copy in light and dark themes, and check security, SEO and speed before it ships.  
  topics: accessibility, agent-skills, ai-slop, claude-code, claude-skills, dark-mode, elementor, seo
- [Taylor0819/ttobak](https://github.com/Taylor0819/ttobak) ★3 Swift — 또박 (Ttobak) — macOS 메뉴바 한국어 맞춤법·띄어쓰기 교정기. 어느 앱에서든 단축키 한 번, Tab으로 반영  
  topics: accessibility, korean, macos, menubar-app, spell-checker, swiftui, ttobak
- [Connascent-Dev/connascent-seo-extension](https://github.com/Connascent-Dev/connascent-seo-extension) ★3 JavaScript — Free, open-source Chrome extension for on-page SEO analysis: Lighthouse and Core Web Vitals, headings, links, images, schema, social tags, Modern Web checks and legacy code scans. Optional MCP bridge …  
  topics: accessibility, chrome-extension, claude-code, core-web-vitals, lighthouse, manifest-v3, mcp, model-context-protocol
- [EschatiaLabs/Deixis](https://github.com/EschatiaLabs/Deixis) ★3 Python — Deixis: small multilingual vision-language models that point, box, drag and refuse on screens. Code, generators and the DeixisBench scorer.  
  topics: accessibility, benchmark, computer-use, gguf, gui-agent, gui-grounding, huggingface, llama-cpp
- [kingpinzero/DEADAGAIN](https://github.com/kingpinzero/DEADAGAIN) ★3 C — A native Windows/Linux static recompilation and remaster (with tons of options, cheats and accessibility settings) of the cult-fighting game Pray for Death, a 1996 game by Lightshock Software for the …  
  topics: 
- [chouket-be/weave](https://github.com/chouket-be/weave) ★3 JavaScript — Open-core framework for simple business apps and pages: design tokens, accessible React components, a project engine and the Weave Studio desktop editor.  
  topics: 

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) ★40794 — Chakra UI is a component system for building SaaS products with speed ⚡️
- [darkreader/darkreader](https://github.com/darkreader/darkreader) ★22686 — Dark Reader Chrome and Firefox extension
- [radix-ui/primitives](https://github.com/radix-ui/primitives) ★19785 — Radix Primitives is an open-source UI component library for building high-quality, accessible design systems and web apps. Maintained by @workos.
- [wangzan101/Mika](https://github.com/wangzan101/Mika) ★11355 — An on-device AI agent for Android that operates apps and the web to get things done for you.
- [webstudio-is/webstudio](https://github.com/webstudio-is/webstudio) ★9232 — Open source website builder and Webflow alternative. Webstudio is an advanced visual builder that connects to any headless CMS, supports all CSS properties, and can be hosted anywhere, including with …
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8687 — Toolkit with accessible components, styles, and examples for your next web app
- [grommet/grommet](https://github.com/grommet/grommet) ★8350 — a react-based framework that provides accessibility, modularity, responsiveness, and theming in a tidy package
- [dequelabs/axe-core](https://github.com/dequelabs/axe-core) ★8017 — Accessibility engine for automated Web UI testing
- [unovue/reka-ui](https://github.com/unovue/reka-ui) ★7006 — An open-source UI component library for building high-quality, accessible design systems and web apps for Vue. Previously Radix Vue
- [skeletonlabs/skeleton](https://github.com/skeletonlabs/skeleton) ★6101 — Skeleton is an adaptive design system powered by Tailwind CSS.
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5314 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5248 — A minimal, accessible and SEO-friendly Astro blog theme.
- [pa11y/pa11y](https://github.com/pa11y/pa11y) ★4615 — Pa11y is your automated accessibility testing pal
- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) ★3809 — Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- [Fate-Grand-Automata/FGA](https://github.com/Fate-Grand-Automata/FGA) ★2494 — Auto-battle app for F/GO Android
- [mathjax/MathJax-src](https://github.com/mathjax/MathJax-src) ★2422 — MathJax source code for version 3 and beyond
- [cypress-io/cypress-documentation](https://github.com/cypress-io/cypress-documentation) ★1049 — Cypress Documentation for the Cypress App, API, Cypress Cloud, UI Coverage and Cypress Accessibility.
- [yamada-ui/yamada-ui](https://github.com/yamada-ui/yamada-ui) ★1032 — React UI components of the Yamada, by the Yamada, for the Yamada built with React and Emotion.
- [y3owk1n/neru](https://github.com/y3owk1n/neru) ★1002 — Hints, grids and vim keys for your whole desktop. Built for macOS, linux and windows, natively.
- [ngocanhnckh/renderlint](https://github.com/ngocanhnckh/renderlint) ★849 — Lint the rendered UI: catches overflowing text, low contrast, overlaps, broken responsive layouts, emoji icons and more in any web framework. Built for AI coding agents.
- [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame) ★836 — QuietFrame — open-source AI glasses that stay quiet until they're sure.
- [cboard-org/cboard](https://github.com/cboard-org/cboard) ★772 — Free, open-source AAC app for people with speech and language impairments. Supports symbols, text-to-speech in 50+ languages, offline use, and switch scanning. Available on web, Android, iOS, and Wind…
- [qwikifiers/qwik-ui](https://github.com/qwikifiers/qwik-ui) ★695 — Qwik's Headless and styled component library
- [McShelby/hugo-theme-relearn](https://github.com/McShelby/hugo-theme-relearn) ★614 — Relearn the joy of building websites with Hugo
- [qpst4/XGesture](https://github.com/qpst4/XGesture) ★438 — The ultimate open-source Android gesture & one-hand navigation suite. An all-in-one OHO+ (One Hand Operation+), FooView & Quick Cursor alternative with offline OCR and Shizuku.
- [vmware-clarity/ng-clarity](https://github.com/vmware-clarity/ng-clarity) ★437 — Clarity Angular is a scalable, accessible, customizable, open-source design system built for Angular.
- [cvs-health/ios-swiftui-accessibility-techniques](https://github.com/cvs-health/ios-swiftui-accessibility-techniques) ★391 — Demonstrates iOS SwiftUI Accessibility programming techniques using live good and bad examples that can be tested with VoiceOver and other AT. Includes documentation for developers explaining how to c…
- [nuxt/hints](https://github.com/nuxt/hints) ★348 — Nuxt module that shows hints for aspects of your application such as Performance, A11Y, Security, and more!
- [ryersondmp/sa11y](https://github.com/ryersondmp/sa11y) ★338 — Sa11y is an accessibility quality assurance tool that visually highlights common accessibility and usability issues. Geared towards content authors, Sa11y straightforwardly identifies errors or warnin…
- [public-ui/kolibri](https://github.com/public-ui/kolibri) ★292 — The accessible HTML-Standard
- [qeude/Defi](https://github.com/qeude/Defi) ★250 — A fast, native scrollable-tiling window manager for macOS, inspired by Niri.
- [ckryptickunal/OpenDesigner](https://github.com/ckryptickunal/OpenDesigner) ★246 — A free, open-source add-on for Claude, ChatGPT, Codex and Cursor that turns a few plain answers into a design system, so everything you build looks like it belongs together.
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★238 — Free, on-device AI dictation and meeting notes for macOS. Sub-second dictation with Parakeet and Whisper on Apple Silicon, plus optional AI polish. EnviousMeet (Beta): record calls with no bot, get wh…
- [felix-berlin/astro-breadcrumbs](https://github.com/felix-berlin/astro-breadcrumbs) ★231 — Well configurable breadcrumb component for Astro.js. Create breadcrumbs completely dynamically or specify exactly how they should look.
- [ouestlabs/audio-ui](https://github.com/ouestlabs/audio-ui) ★230 — Audio controls for React: knobs, faders, meters, waveforms, timelines, sequencers and piano rolls, as headless primitives on npm or shadcn/ui components.
- [zetxek/adritian-free-hugo-theme](https://github.com/zetxek/adritian-free-hugo-theme) ★228 — Adritian - High performance Hugo Theme for Personal Websites. With job experience, portfolio, dark/light theme, blog, multi-language and best frontend practices out of the box.

## 6. Awesome 系リストへの追加

- (brunopulis/awesome-a11y) - [Accessibility for Teams](https://digital.gov/guides/accessibility-for-teams)
- (brunopulis/awesome-a11y) - [Lívia Gabos](https://liviagabos.com.br/)
- (brunopulis/awesome-a11y) Overlay-based accessibility tools are explicitly rejected (see README disclaimer and [Overlay Fact Sheet](https://overlayfactsheet.com/en/)). Do not add them.
- (brunopulis/awesome-a11y) - [UAAG 2.0 Reference](https://www.w3.org/TR/UAAG20-Reference/)
- (brunopulis/awesome-a11y) - [ATAG 2.0](https://www.w3.org/TR/ATAG20/)
- (brunopulis/awesome-a11y) - [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- (brunopulis/awesome-a11y) - [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)
- (brunopulis/awesome-a11y) - [Digital Publishing WAI-ARIA Module 1.0](https://www.w3.org/TR/dpub-aria-1.0/)
- (brunopulis/awesome-a11y) - [Introduction to Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro)
- (brunopulis/awesome-a11y) - [Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles)
- (brunopulis/awesome-a11y) - [Tips](https://www.w3.org/WAI/design-develop/#tips)
- (brunopulis/awesome-a11y) - [User Stories](https://www.w3.org/WAI/people-use-web)
- (brunopulis/awesome-a11y) - [Preliminary Checks](https://www.w3.org/WAI/test-evaluate/preliminary)
- (brunopulis/awesome-a11y) - [Involving Users](https://www.w3.org/WAI/planning/involving-users)
- (brunopulis/awesome-a11y) - [Courses List](https://www.w3.org/WAI/courses/foundations-course/)
- (brunopulis/awesome-a11y) - [Accessibility Cheatsheet](https://moritzgiessmann.de/accessibility-cheatsheet/)
- (brunopulis/awesome-a11y) - [Accessibility Code Examples](https://github.com/appt-org/accessibility-code-examples)
- (brunopulis/awesome-a11y) - [Accessibility Guidelines](http://accessibility.voxmedia.com/)
- (brunopulis/awesome-a11y) - [Accessibility Guideline used at BBC](https://github.com/bbc/bbc-a11y/blob/master/guides/coverage.md)
- (brunopulis/awesome-a11y) - [Acessibilidade for Devs](https://github.com/acessibilidade-for-devs/acessibilidade-for-devs.github.io)
- (brunopulis/awesome-a11y) - [Accessibility for Robots](https://bocoup.com/blog/accessibility-for-robots)
- (brunopulis/awesome-a11y) - [Acessibilidade Toolkit](https://github.com/acessibilidade/toolkit)
- (brunopulis/awesome-a11y) - [Accessible Mega Menu](https://github.com/adobe-accessibility/Accessible-Mega-Menu)
- (brunopulis/awesome-a11y) - [ACT-Rules Community](https://act-rules.github.io/rules/)
- (brunopulis/awesome-a11y) - [APG Gherkin](https://github.com/AFixt/apg-gherkin)
- (brunopulis/awesome-a11y) - [Awesome A11y Vue](https://github.com/vue-a11y/awesome-a11y-vue)
- (brunopulis/awesome-a11y) - [Easy Checks - A First Review of Web Accessibility](http://www.w3.org/WAI/eval/preliminary.html)
- (brunopulis/awesome-a11y) - [eMAG - Modelo de Acessibilidade em Governo Eletrônico](http://emag.governoeletronico.gov.br/)
- (brunopulis/awesome-a11y) - [Horcel - Guia de Recomendações de Design Inclusivo para pessoas com TDAH, dislexia, discalculia e disortografia](https://horcel.wiki.br/)
- (brunopulis/awesome-a11y) - [How To Meet WCAG Quick Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- (brunopulis/awesome-a11y) - [Introduction to Web Accessibility](https://www.udacity.com/course/web-accessibility--ud891)
- (brunopulis/awesome-a11y) - [Manual Accessibility Testing: How You Can Check Website Accessibility](https://equalizedigital.com/accessibility-checker/documentation/)
- (brunopulis/awesome-a11y) - [Orange Mobile Accessibility Guidelines for Android and iOS](https://a11y-guidelines.orange.com/en/mobile/)
- (brunopulis/awesome-a11y) - [Orange Mobile Accessibility Guidelines for Android and iOS](https://a11y-guidelines.orange.com/fr/mobile/)
- (brunopulis/awesome-a11y) - [Shift Left with Accessibility Checklist](https://equalizedigital.com/shift-left-with-accessibility-checklist/)
- (brunopulis/awesome-a11y) - [Tuts+ Web Accessibility learning guide for Wordpress](http://code.tutsplus.com/series/accessibility--cms-799)
- (brunopulis/awesome-a11y) - [Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/)
- (brunopulis/awesome-a11y) - [Web Accesible](http://webaccesible.xyz/)
- (brunopulis/awesome-a11y) - [Web Accessibility Tutorials](http://www.w3.org/WAI/tutorials/)
- (brunopulis/awesome-a11y) - [UK Home Office's Do's and Don'ts](https://github.com/UKHomeOffice/posters/tree/master/accessibility/dos-donts)
- (brunopulis/awesome-a11y) - [UK Government's accessibility guide](https://www.gov.uk/service-manual/helping-people-to-use-your-service/making-your-service-accessible-an-introduction)
- (brunopulis/awesome-a11y) - [USA Government's accessibility guide](https://digital.gov/guides/accessibility-for-teams/)
- (brunopulis/awesome-a11y) - [WebAIM WCAG 2.1 Checklist](https://webaim.org/standards/wcag/checklist)
- (brunopulis/awesome-a11y) - [10 Rules For Efficient Form Design](https://babich.biz/blog/10-rules-for-efficient-form-design)
- (brunopulis/awesome-a11y) - [A Software Tester's Guide to Web Accessibility](https://www.ministryoftesting.com/articles/a-software-tester-s-guide-to-web-accessibility)
- (brunopulis/awesome-a11y) - [A11Y Dialog](https://github.com/edenspiekermann/a11y-dialog)
- (brunopulis/awesome-a11y) - [Accessibility and React: Tips and Best Practices](https://www.aditus.io/talks/react-and-accessibility/)
- (brunopulis/awesome-a11y) - [Advice for creating content that works well with screen readers](https://accessibility.blog.gov.uk/2017/02/08/advice-for-creating-content-that-works-well-with-screen-readers/)
- (brunopulis/awesome-a11y) - [An introduction to accessibility: Part 1](https://getflywheel.com/layout/an-introduction-to-accessibility-part-1/) ([Part 2](https://getflywheel.com/layout/an-introduction-to-accessibility-part-2/))
- (brunopulis/awesome-a11y) - [Automated Accessibility Checking with aXe](https://www.sitepoint.com/automated-accessibility-checking-with-axe/)
- (brunopulis/awesome-a11y) - [Basic screen reader commands for accessibility testing](https://www.paciellogroup.com/blog/2015/01/basic-screen-reader-commands-for-accessibility-testing/)
- (brunopulis/awesome-a11y) - [Building the most inaccessible site possible with a perfect Lighthouse score](https://www.matuzo.at/blog/building-the-most-inaccessible-site-possible-with-a-perfect-lighthouse-score/)
- (brunopulis/awesome-a11y) - [CAPTCHA - Inaccessible to Everyone](http://www.sitepoint.com/captcha-inaccessible-to-everyone/)
- (brunopulis/awesome-a11y) - [Creating Accessible HTML: A Crash Course in ARIA Landmark Regions](https://c2experience.com/blog/2018/03/creating-accessible-html-a-crash-course-in-aria-landmark-regions/)
- (brunopulis/awesome-a11y) - [Designing an accessible color palette with magic numbers](https://darekkay.com/blog/accessible-color-palette/)
- (brunopulis/awesome-a11y) - [Designing for accessibility is not that hard](https://uxdesign.cc/designing-for-accessibility-is-not-that-hard-c04cc4779d94)
- (brunopulis/awesome-a11y) - [Gap Analysis/ADHD](https://www.w3.org/WAI/PF/cognitive-a11y-tf/wiki/Gap_Analysis/ADHD)
- (brunopulis/awesome-a11y) - [How to Write an Accessibility Statement, with Examples](https://equalizedigital.com/how-to-write-an-accessibility-statement-in-2025-with-examples/)
- (brunopulis/awesome-a11y) - [Implementing an accessible focus indicator](https://darekkay.com/blog/accessible-focus-indicator/)
- (brunopulis/awesome-a11y) - [Introduction to Web Accessibility](http://webaim.org/intro/)
- (brunopulis/awesome-a11y) - [Lesson from building mobile frindly accessible data tables](https://medium.com/shopify-ux/lessons-from-building-mobile-friendly-accessible-data-tables-1e05c6924eaf#.yxri88ccf)
- (brunopulis/awesome-a11y) - [Links vs. Buttons in Modern Web Applications](https://marcysutton.com/links-vs-buttons-in-modern-web-applications/)
- (brunopulis/awesome-a11y) - [Making Accessible Links: 15 Golden Rules For Developers](http://www.sitepoint.com/15-rules-making-accessible-links/)
- (brunopulis/awesome-a11y) - [Making Open-Source Accessible for All](https://medium.com/@kaelig/making-open-source-accessible-for-all-8131429913b1)
- (brunopulis/awesome-a11y) - [Microsoft Active Accessibility and UI Automation Compared](https://learn.microsoft.com/en-us/windows/win32/winauto/microsoft-active-accessibility-and-ui-automation-compared)
- (brunopulis/awesome-a11y) - [NGX-Skeleton-Loader — States, Animations, Performance, and Accessibility for your Angular App](https://medium.com/@willmendesneto/ngx-skeleton-loader-states-animations-performance-and-accessibility-for-your-angular-app-ad0fd86da7a5)
- (brunopulis/awesome-a11y) - [Serviços para adicionar legendas em vídeos](http://reinaldoferraz.com.br/servicos-para-adicionar-legendas-em-videos/)
- (brunopulis/awesome-a11y) - [Should I Add an Accessibility Toolbar to My Website?](https://equalizedigital.com/should-i-add-an-accessibility-toolbar-to-my-website/)
- (brunopulis/awesome-a11y) - [Testes automatizados de acessibilidade com Axe e Puppeteer](https://medium.com/@oieduardorabelo/testes-automatizados-de-acessibilidade-6a164e77e11e)
- (brunopulis/awesome-a11y) - [The Accessibility Cheatsheet](http://bitsofco.de/the-accessibility-cheatsheet/)
- (brunopulis/awesome-a11y) - [The state of accessible web UI frameworks](https://darekkay.com/blog/accessible-ui-frameworks/)
- (brunopulis/awesome-a11y) - [The Ultimate Guide to the European Accessibility Act for WordPress](https://equalizedigital.com/european-accessibility-act/)
- (brunopulis/awesome-a11y) - [Variable Fonts and Dyslexia](http://adrianroselli.com/2018/08/variable-fonts-and-dyslexia.html)
- (brunopulis/awesome-a11y) - [a11y - Accessibility audits powered by Chrome Accessibility Developer Tools](https://github.com/addyosmani/a11y)
- (brunopulis/awesome-a11y) - [What is WAI-ARIA, what does it do for me, and what not?](https://www.marcozehe.de/what-is-wai-aria-what-does-it-do-for-me-and-what-not)
- (brunopulis/awesome-a11y) - [What is Web Accessibility](http://alistapart.com/article/wiwa)
- (brunopulis/awesome-a11y) - [WordPress Page Builder Accessibility Comparison](https://equalizedigital.com/wordpress-page-builder-accessibility/)
- (brunopulis/awesome-a11y) - [Writing JavaScript with accessibility in mind](https://medium.com/@matuzo/writing-javascript-with-accessibility-in-mind-a1f6a5f467b9)
- (brunopulis/awesome-a11y) - [Cognitive and Learning Disabilities Accessibility Task Force](https://www.w3.org/WAI/PF/cognitive-a11y-tf/wiki/Main_Page)
- (brunopulis/awesome-a11y) - [Equalize Digital Learning Center](https://equalizedigital.com/resources/)
- (brunopulis/awesome-a11y) - [Introduction to Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- (brunopulis/awesome-a11y) - [Web Accessibility Tutorials](https://www.w3.org/WAI/tutorials/)
- (brunopulis/awesome-a11y) - [A11ycasts](https://www.youtube.com/watch?v=HtTyRajRuyY)
- (brunopulis/awesome-a11y) - [Demystifying WAI-ARIA](https://davidmacd.com/blog/wai-aria-accessbility-for-average-web-developers.html)
- (brunopulis/awesome-a11y) - [Deque Systems YouTube Channel](https://www.youtube.com/channel/UCvNQ5aJllZ5Oi49jtMKeb0Q)
- (brunopulis/awesome-a11y) - [Design like we give a damn!](https://www.vimeo.com/110965713)
- (brunopulis/awesome-a11y) - [Equalize Digital YouTube Channel](https://www.youtube.com/@equalizedigital?sub_confirmation=1)
- (brunopulis/awesome-a11y) - [GUI Challenges](https://github.com/argyleink/gui-challenges)
- (brunopulis/awesome-a11y) - [Improving Single Page App Accessibility with a11y_kit](https://www.vimeo.com/117614181)
- (brunopulis/awesome-a11y) - [QA in London - Shifting Accessibility Testing To The Left, With Marie Drake](https://www.youtube.com/watch?v=0URKi9NmL-I)
- (brunopulis/awesome-a11y) - [Accessibility For Everyone](https://abookapart.com/products/accessibility-for-everyone)
- (brunopulis/awesome-a11y) - [Acessibilidade na Web](https://www.amazon.com.br/Acessibilidade-web-Universit%C3%A1ria-Reinaldo-Ferraz-ebook/dp/B077ZW7267?qid=1527961804&refinements=p_27%3AReinaldo+Ferraz&sr=1-2&text=Reinaldo+Ferraz&ref=sr_1_2)
- (brunopulis/awesome-a11y) - [Acessibilidade na Web: Boas práticas para construir sites e aplicações acessíveis](https://www.casadocodigo.com.br/products/livro-acessibilidade)
- (brunopulis/awesome-a11y) - [Adaptive Web Design: Crafting Rich Experiences with Progressive Enhancement](https://www.amazon.com/Adaptive-Web-Design-Experiences-Progressive/dp/098358950X)
- (brunopulis/awesome-a11y) - [Agile Accessibility Handbook](https://accessibility.deque.com/agile-accessibility-handbook)
- (brunopulis/awesome-a11y) - [Apps For All: Coding Accessible Web Applications](https://www.smashingmagazine.com/ebooks/apps-for-all-coding-accessible-web-applications/)
- (brunopulis/awesome-a11y) - [A Web for Everyone: Designing Accessible User Experiences](http://rosenfeldmedia.com/books/a-web-for-everyone/)
- (brunopulis/awesome-a11y) - [Building Access: Universal Design and the Politics of Disability](https://www.upress.umn.edu/book-division/books/building-access)
- (brunopulis/awesome-a11y) - [Building Accessible Websites](http://joeclark.org/book/) - [Joe Clark](http://joeclark.org/)
- (brunopulis/awesome-a11y) - [Color Accessibility Workflows](https://abookapart.com/products/color-accessibility-workflows)
- (brunopulis/awesome-a11y) - [Digital Accessibility as a Business Practice](https://pressbooks.library.torontomu.ca/dabp/)
- (brunopulis/awesome-a11y) - [Design for real life](https://abookapart.com/products/design-for-real-life)
- (brunopulis/awesome-a11y) - [Designing with Progressive Enhancement: Building the Web that Works for Everyone](https://www.amazon.com/Designing-Progressive-Enhancement-Building-Everyone/dp/0321658884/)
- (brunopulis/awesome-a11y) - [Designing with Web Standards](https://www.amazon.com/Designing-Web-Standards-Jeffrey-Zeldman/dp/0321616952)
- (brunopulis/awesome-a11y) - [Disability visibility](https://www.penguinrandomhouse.com/books/617802/disability-visibility-by-alice-wong/)
- (brunopulis/awesome-a11y) - [Form Design Patterns](https://www.smashingmagazine.com/printed-books/form-design-patterns/)
- (brunopulis/awesome-a11y) - [Gaia: Um Guia de Recomendações Sobre Design Digital Inclusivo para Pessoas com Autismo (Portuguese Edition)](https://www.amazon.com/-/pt/dp/B08BPGVS87) - [Talita Pagani](http://talitapagani.com/)
- (brunopulis/awesome-a11y) - [How to Meet the Web Content Accessibility Guidelines 2.0](https://www.wuhcag.com/)
- (brunopulis/awesome-a11y) - [Inclusive Components](https://www.smashingmagazine.com/printed-books/inclusive-components/)
- (brunopulis/awesome-a11y) - [Inclusive Design Patterns](https://www.smashingmagazine.com/ebooks/inclusive-design-patterns-ebook/)
- (brunopulis/awesome-a11y) - [Mismatch: How Inclusion Shapes Design](https://mitpress.mit.edu/books/mismatch)
- (brunopulis/awesome-a11y) - [Practical Web Inclusion & Accessibility](https://learna11y.com/)
- (brunopulis/awesome-a11y) - [Pro HTML5 Accessibility](https://www.amazon.com/Pro-HTML5-Accessibility-Professional-Apress/dp/1430241942)
- (brunopulis/awesome-a11y) - [The Small Business Accessibility Playbook for WordPress](https://equalizedigital.com/the-small-business-accessibility-playbook-for-wordpress/)
- (brunopulis/awesome-a11y) - [Tragic Design](http://www.tragicdesign.com/)
- (brunopulis/awesome-a11y) - [What Can a Body Do? How We Meet the Built World](https://www.penguinrandomhouse.com/books/561049/what-can-a-body-do-by-sara-hendren/)
- (brunopulis/awesome-a11y) - [Web and App Accessibility: Your Roadmap to Digital Inclusion](https://info.usablenet.com/web-and-app-accessibility)
- (brunopulis/awesome-a11y) - [Web Accessibility: Web Standards and Regulatory Compliance](https://www.amazon.com/Web-Accessibility-Standards-Regulatory-Compliance/dp/1590596382)
- (brunopulis/awesome-a11y) > Also see the [Books section](https://a11yproject.com/resources/#books) on the A11y Project
- (brunopulis/awesome-a11y) - [A Beginner's Guide to Web Accessibility](https://webdesign.tutsplus.com/courses/a-beginners-guide-to-web-accessibility)
- (brunopulis/awesome-a11y) - [Accessibility Courses](https://github.com/accessibility/a11y-courses)
- (brunopulis/awesome-a11y) - [Develop Accessible Web Apps with React](https://egghead.io/courses/develop-accessible-web-apps-with-react)
- (brunopulis/awesome-a11y) - [Deque University](https://dequeuniversity.com/)
- (brunopulis/awesome-a11y) - [How to Position and Sell Accessibility Offers](https://equalizedigital.com/learn/courses/how-to-position-and-sell-accessibility-offers/)
- (brunopulis/awesome-a11y) - [Introduction to Web Accessibility](https://www.edx.org/course/web-accessibility-introduction)
- (brunopulis/awesome-a11y) - [NVDA Screen Reader Testing (Windows)](https://equalizedigital.com/learn/courses/nvda-screen-reader-testing-for-windows/)
- (brunopulis/awesome-a11y) - [Start Building Accessible Web Applications Today](https://egghead.io/courses/start-building-accessible-web-applications-today)
- (brunopulis/awesome-a11y) - [Teach Access Portal](https://teachaccess.github.io/tutorial/)
- (brunopulis/awesome-a11y) - [Testing Accessibility](https://testingaccessibility.com/)
- (brunopulis/awesome-a11y) - [Treehouse Accessibility course](https://teamtreehouse.com/library/accessibility)
- (brunopulis/awesome-a11y) - [VoiceOver Screen Reader Testing (Mac)](https://equalizedigital.com/learn/courses/voiceover-screen-reader-testing-on-mac/)
- (brunopulis/awesome-a11y) - [Web Accessibility - Developing with Empathy](https://www.udacity.com/course/web-accessibility--ud891)
- (brunopulis/awesome-a11y) - [Web Accessibility training in London](https://www.webcredible.com/training/web-accessibility-training/)
- (brunopulis/awesome-a11y) - [AccessBoost](https://www.accessboost.com.br/)
- (brunopulis/awesome-a11y) - [Curso básico de acessibilidade digital](https://www.udemy.com/course/curso-basico-de-acessibilidade-digital/)
- (brunopulis/awesome-a11y) - [Curso eMAG para Desenvolvedor](https://www.escolavirtual.gov.br/curso/42)
- (brunopulis/awesome-a11y) - [Curso eMAG para Conteudista](https://www.escolavirtual.gov.br/curso/41)
- (brunopulis/awesome-a11y) - [Introdução à Audiodescrição](https://www.escolavirtual.gov.br/curso/320)
- (brunopulis/awesome-a11y) - [Accessible Document Specialist - ADS](https://www.accessibilityassociation.org/s/accessible-document-specialist)
- (brunopulis/awesome-a11y) - [Certified Professional in Accessibility Core Competencies - CPAAC](https://www.accessibilityassociation.org/s/certified-professional)
- (brunopulis/awesome-a11y) - [Certified Professional in Accessible Built Environments - CPABE](https://www.accessibilityassociation.org/cpabe)
- (brunopulis/awesome-a11y) - [Certified Professional in Web Accessibility - CPWA](https://www.accessibilityassociation.org/s/certified-professional-web-accessibility)
- (brunopulis/awesome-a11y) - [DHS Trusted Tester Process & Certification Program](https://www.section508.gov/test/trusted-tester/)
- (brunopulis/awesome-a11y) - [Digital Accessibility Testing](https://bstqb.online/ct-dat)
- (brunopulis/awesome-a11y) - [NVDA Expert Certification](https://www.nvaccess.org/product/nvda-expert-certification/)
- (brunopulis/awesome-a11y) - [Web Accessibility Specialist - WAS](https://www.accessibilityassociation.org/s/wascertification)
- (brunopulis/awesome-a11y) - [Accessibility Weekly](http://a11yweekly.com/)
- (brunopulis/awesome-a11y) - [Axess Lab Newsletter](https://axesslab.com/newsletter/)
- (brunopulis/awesome-a11y) - [Bruno Pulis Newsletter](https://subscribepage.io/cartas)
- (brunopulis/awesome-a11y) - [Deque News](https://www.deque.com/get-accessibility-help/deque-news/)
- (brunopulis/awesome-a11y) - [Focus State Newsletter from Equalize Digital](https://equalizedigital.com/focus-state/)
- (brunopulis/awesome-a11y) - [Microassist](https://www.microassist.com/about/newsletter-subscriptions/)
- (brunopulis/awesome-a11y) - [t12t Accessibility Newsletter](http://t12t.se/accessibility-newsletter/)
- (brunopulis/awesome-a11y) - [The A11y Project](https://buttondown.com/the-a11y-project)
- (brunopulis/awesome-a11y) - [The WebAIM Newsletter](https://webaim.org/newsletter/)
- (brunopulis/awesome-a11y) - [University of Minnesota Duluth Webdev Newsletter](https://www.d.umn.edu/itss/training/online/webdesign/webdev_listserv.html)
- (brunopulis/awesome-a11y) - [Adam Silver](https://adamsilver.io/blog/)
- (brunopulis/awesome-a11y) - [Adrian Roselli](https://adrianroselli.com/)
- (brunopulis/awesome-a11y) - [Alastair Campbell](https://alastairc.uk/blog/)
- (brunopulis/awesome-a11y) - [Bruno Pulis](https://brunopulis.com/)
- (brunopulis/awesome-a11y) - [Carie Fisher](https://cariefisher.com/writing)
- (brunopulis/awesome-a11y) - [Derek Featherstone](https://feather.ca/)
- (brunopulis/awesome-a11y) - [Eric Bailey](https://ericwbailey.website/published/)
- (brunopulis/awesome-a11y) - [Eric Eggert](https://yatil.net/blog)
- (brunopulis/awesome-a11y) - [Federeico Monaco](https://www.federicomonaco.it/)
- (brunopulis/awesome-a11y) - [Hidde](https://hidde.blog/)
- (brunopulis/awesome-a11y) - [Karl Groves](https://karlgroves.com/category/accessibility)
- (brunopulis/awesome-a11y) - [Léonie Watson Blog](http://tink.uk/)
- (brunopulis/awesome-a11y) - [Lívia Gabos](https://liviagabos.com/)
- (brunopulis/awesome-a11y) - [Luis Garcia](https://www.garcialo.com/)
- (brunopulis/awesome-a11y) - [Marcelo Sales](https://medium.com/@msales)
- (brunopulis/awesome-a11y) - [Marco Zehe](https://www.marcozehe.de/)
- (brunopulis/awesome-a11y) - [Marcy Sutton](https://marcysutton.com/writing/)
- (brunopulis/awesome-a11y) - [Reinaldo Ferraz](https://reinaldoferraz.com.br/)
- (brunopulis/awesome-a11y) - [Sara Soueidan](https://www.sarasoueidan.com/blog/)
- (brunopulis/awesome-a11y) - [Scott O'Hara](https://www.scottohara.me/)
- (brunopulis/awesome-a11y) - [Scott Vinkle](https://scottvinkle.me/)
- (brunopulis/awesome-a11y) - [Steve Faulkner](https://stevefaulkner.github.io/Articles/index.html)
- (brunopulis/awesome-a11y) - [Zoë Bijl](https://moiety.me/thinks/)
- (brunopulis/awesome-a11y) - [A11y Rules](https://a11yrules.com/)
- (brunopulis/awesome-a11y) - [Accessibility Craft](https://accessibilitycraft.com/)
- (brunopulis/awesome-a11y) - [NPR Throughline: A.D.A. Now!](https://www.npr.org/2020/07/27/895896462/a-d-a-now)
- (brunopulis/awesome-a11y) - [10 Simples Rules for Making My Site Accessible](http://pt.slideshare.net/HelenaZubkow/10-simple-rules-for-making-my-site-accessible)
- (brunopulis/awesome-a11y) - [30 Minutes or Less: The Magic of Automated Accessibility Testing](http://marcysutton.github.io/a11y-automated-testing/)
- (brunopulis/awesome-a11y) - [Accessibility in pattern libraries](https://www.slideshare.net/maxdesign/accessibility-in-pattern-libraries/)
- (brunopulis/awesome-a11y) - [Accessibility: Where to start?](https://www.youtube.com/watch?v=byh6G3vViWM)
- (brunopulis/awesome-a11y) - [Accessibility Debt](https://www.youtube.com/watch?v=BViy4ToaJZs)
- (brunopulis/awesome-a11y) - [Accessible Web](https://darekkay.github.io/presentations/accessible-web/index.html#/)
- (brunopulis/awesome-a11y) - [A Saga dos 12 Tópicos de Acessibilidade](https://www.youtube.com/watch?v=RFg6XP6oluE)
- (brunopulis/awesome-a11y) - [Acessibilidade na Web modo Jedi Master](https://www.youtube.com/watch?v=MMLQioPwbik)
- (brunopulis/awesome-a11y) - [Acessibilidade na Web: Levando nosso conteúdo a todas as pessoas -](http://slides.com/yanmagale/acessibilidade-web/)
- (brunopulis/awesome-a11y) - [Acessibilidade Web: Muito além da tag ALT -](https://www.youtube.com/watch?v=SzmAa5rS5RU&t=17s)
- (brunopulis/awesome-a11y) - [Building Accessible Applications: A Reasonable Approach](https://www.youtube.com/watch?v=qxvNXBT03AY)
- (brunopulis/awesome-a11y) - [Designing for visual accessibility](https://www.youtube.com/watch?v=BYh6658PCXc)
- (brunopulis/awesome-a11y) - [Frontend com Acessibilidade](https://www.youtube.com/watch?v=UzTVq7we84w)
- (brunopulis/awesome-a11y) - [HTML Acessível](http://www.slideshare.net/reinaldoferraz/html-acessvel)
- (brunopulis/awesome-a11y) - [The Modern Web and Accessibility](https://www.youtube.com/watch?v=KIruVNEi6mI)
- (brunopulis/awesome-a11y) - [Trabalhando com WCAG e WAI-ARIA de forma correta](http://slides.com/talitapagani/wcag-aria-webbr2015#/16)
- (brunopulis/awesome-a11y) - [Yes, your site too can (and should) be accessible](https://www.youtube.com/watch?v=H4FzW9oFObs)
- (brunopulis/awesome-a11y) - [WordPress Accessibility Meetup Recordings (100+)](https://equalizedigital.com/wordpress-accessibility-meetup/#recordings)
- (brunopulis/awesome-a11y) - [WordPress.TV Accessibility Talks from Conferences Worldwide](https://wordpress.tv/?post_tag=accessibility)
- (brunopulis/awesome-a11y) - [a11yTO Conf](https://conf.a11yto.com/)
- (brunopulis/awesome-a11y) - [axe-con](https://www.deque.com/axe-con/)
- (brunopulis/awesome-a11y) - [Inclusive Design 24](https://inclusivedesign24.org)
- (brunopulis/awesome-a11y) - [Web4All](https://www.w4a.info/)
- (brunopulis/awesome-a11y) - [WordPress Accessibility Day](https://wpaccessibility.day)
- (brunopulis/awesome-a11y) Digital A11y maintains their own [accessibility conference list](https://www.digitala11y.com/accessibility-conferences-events/).
- (brunopulis/awesome-a11y) - [WordPress Accessibility Meetup](https://equalizedigital.com/wordpress-accessibility-meetup/)
- (brunopulis/awesome-a11y) - [@a11ybytes](https://twitter.com/a11ybytes)
- (brunopulis/awesome-a11y) - [@a11yTO](https://twitter.com/a11yTO)
- (brunopulis/awesome-a11y) - [@a11yMTL](https://twitter.com/a11yMTL)
- (brunopulis/awesome-a11y) - [@a11yqc](https://twitter.com/a11yqc/)
- (brunopulis/awesome-a11y) - [@a11yYOW](https://twitter.com/a11yYOW)
- (brunopulis/awesome-a11y) - [@a11yberlin](https://twitter.com/a11yberlin)
- (brunopulis/awesome-a11y) - [@a11yclub](https://twitter.com/a11yclub)
- (brunopulis/awesome-a11y) - [@a11yscotland](https://twitter.com/a11yscotland)
- (brunopulis/awesome-a11y) - [@BrisInclusive](https://twitter.com/BrisInclusive)
- (brunopulis/awesome-a11y) - [@a11ybudapest](https://www.meetup.com/Budapest-Accessibility-Meetup/)
- (brunopulis/awesome-a11y) - [LinkedIn](https://www.linkedin.com/groups/12499821/)
- (brunopulis/awesome-a11y) - [@a11yLondon](https://twitter.com/a11yLondon)
- (brunopulis/awesome-a11y) - [@openmcr](https://twitter.com/openmcr)
- (brunopulis/awesome-a11y) - [Paris Web Accessibility](https://www.meetup.com/Paris-Web-Accessibility/)
- (brunopulis/awesome-a11y) - [@roledrinks](https://twitter.com/roledrinks)
- (brunopulis/awesome-a11y) - [@weba11y](https://twitter.com/weba11y)
- (brunopulis/awesome-a11y) - [@a11ybay](https://twitter.com/a11ybay)
- (brunopulis/awesome-a11y) - [@A11YCh](https://twitter.com/A11YChi)
- (brunopulis/awesome-a11y) - [@AccessibilityDC](https://twitter.com/AccessibilityDC)
- (brunopulis/awesome-a11y) - [@a11yNYC](https://twitter.com/a11yNYC)
- (brunopulis/awesome-a11y) - [@a11yrtp](https://www.meetup.com/a11yrtp/)
- (brunopulis/awesome-a11y) - [@a11ysea](https://twitter.com/a11ysea)
- (brunopulis/awesome-a11y) - [@annarbora11y](https://twitter.com/annarbora11y)
- (brunopulis/awesome-a11y) - [@buffa11y](https://twitter.com/buffa11y)
- (brunopulis/awesome-a11y) - [@A11yCLE](https://www.meetup.com/Cleveland-Accessibility-Meetup/)
- (brunopulis/awesome-a11y) - [@MidMOA11Y](https://twitter.com/MidMOA11Y)
- (brunopulis/awesome-a11y) - [PDXAUX on Meetup](https://www.meetup.com/Portland-Accessibility-and-User-Experience-Meetup/)
- (brunopulis/awesome-a11y) > Find meetups in your area through [meetups.com](https://www.meetup.com/find/?allMeetups=false&keywords=a11y&radius=Infinity&sort=recommended&eventFilter=mysugg)
- (brunopulis/awesome-a11y) - [3play Media](https://www.3playmedia.com/)
- (brunopulis/awesome-a11y) - [@a11y](https://twitter.com/a11y)
- (brunopulis/awesome-a11y) - [A11Y Project](https://a11yproject.com/)
- (brunopulis/awesome-a11y) - [Accessible360](https://accessible360.com/)
- (brunopulis/awesome-a11y) - [AccessibilityOz](https://www.accessibilityoz.com/)
- (brunopulis/awesome-a11y) - [@AccessTechcomm](https://twitter.com/AccessTechcomm)
- (brunopulis/awesome-a11y) - [Acesso para Todos](https://www.acessoparatodos.com.br/)
- (brunopulis/awesome-a11y) - [AudioEye](https://www.audioeye.com/)
- (brunopulis/awesome-a11y) - [Audima](https://audima.co/)
- (brunopulis/awesome-a11y) - [Awesome japanese a11y companies](https://github.com/yamanoku/awesome-japanese-a11y-companies)
- (brunopulis/awesome-a11y) - [Axess Lab](https://axesslab.com/)
- (brunopulis/awesome-a11y) - [Deque Systems](http://www.deque.com/)
- (brunopulis/awesome-a11y) - [Equalize Digital](https://equalizedigital.com/)
- (brunopulis/awesome-a11y) - [GetWCAG](https://www.getwcag.com)
- (brunopulis/awesome-a11y) - [Google Accessibility](https://www.google.com/accessibility/)
- (brunopulis/awesome-a11y) - [Hand Talk](https://www.handtalk.me/)
- (brunopulis/awesome-a11y) - [IAAP](https://www.accessibilityassociation.org/)
- (brunopulis/awesome-a11y) - [IBMAccess](https://www.ibm.com/able/)
- (brunopulis/awesome-a11y) - [Intopia](https://intopia.digital/)
- (brunopulis/awesome-a11y) - [Knowbility](https://knowbility.org/)
- (brunopulis/awesome-a11y) - [Level Access](https://www.levelaccess.com/)
- (brunopulis/awesome-a11y) - [Microsoft Accessibility](https://www.microsoft.com/en-us/accessibility/)
- (brunopulis/awesome-a11y) - [NV Access](https://www.nvaccess.org/)
- (brunopulis/awesome-a11y) - [Open Inclusion](https://openinclusion.com/)
- (brunopulis/awesome-a11y) - [Oswald Labs](https://oswaldlabs.com/)
- (brunopulis/awesome-a11y) - [The Paciello Group](https://www.paciellogroup.com/)
- (brunopulis/awesome-a11y) - [@TwitterA11y](https://twitter.com/TwitterA11y)
- (brunopulis/awesome-a11y) - [UsableNet](https://usablenet.com/)
- (brunopulis/awesome-a11y) - [WAI at W3C](https://www.w3.org/WAI/)
- (brunopulis/awesome-a11y) - [WebAIM](https://webaim.org/)
- (brunopulis/awesome-a11y) - [Web Axe](http://www.webaxe.org/)
- (brunopulis/awesome-a11y) - [@websembarreiras](https://twitter.com/websembarreiras)
- (brunopulis/awesome-a11y) - [WordPress Accessibility Team](https://make.wordpress.org/accessibility/)
- (brunopulis/awesome-a11y) > Also see [Professional Help section](https://a11yproject.com/resources/#professional-help) on the A11y Project website.
- (brunopulis/awesome-a11y) This is a list, in no particular order, of people to follow who contribute greatly to web accessibility and web standards. You can see a detailed list of this resource in [People to follow in a11y](https://github.com/joe-watkins/top-people-to-follow-in-web-accessibility) by [Joe Watkins](https://git
- (brunopulis/awesome-a11y) - Accessibility is important - [@a11yisimportant](https://twitter.com/a11yisimportant)
- (brunopulis/awesome-a11y) - Accessabilly - [@accessabilly](https://twitter.com/accessabilly)
- (brunopulis/awesome-a11y) - Adrian Roselli - [@aardrian](https://twitter.com/aardrian)
- (brunopulis/awesome-a11y) - Alice Boxhall - [@sundress](https://twitter.com/sundress)
- (brunopulis/awesome-a11y) - Alistair Duggin - [@dugboticus](https://twitter.com/dugboticus)
- (brunopulis/awesome-a11y) - Amber Hinds - [@HeyAmberHinds](https://x.com/heyamberhinds)
- (brunopulis/awesome-a11y) - Anand Chowdhary - [@anandchowdhary](https://twitter.com/anandchowdhary)
- (brunopulis/awesome-a11y) - Andrea Skeries - [@Artistic_Abode](https://twitter.com/Artistic_Abode)
- (brunopulis/awesome-a11y) - Andrew Arch - [@amja](https://twitter.com/amja)
- (brunopulis/awesome-a11y) - Andy Ronksley - [@RooRonks](https://twitter.com/RooRonks)
- (brunopulis/awesome-a11y) - Arthur Rigaud - [@arigaud_ca](https://twitter.com/arigaud_ca)
- (brunopulis/awesome-a11y) - Ashley Bischoff - [@handcoding](https://twitter.com/handcoding)
- (brunopulis/awesome-a11y) - Becky Gibson - [@becka11y](https://twitter.com/becka11y)
- (brunopulis/awesome-a11y) - Billy Gregory - [@thebillygregory](https://twitter.com/thebillygregory)
- (brunopulis/awesome-a11y) - Bruno Pulis - [@brunopulis](https://mastodon.social/@brunopulis)
- (brunopulis/awesome-a11y) - Cameron Cundiff - [@ckundo](https://twitter.com/ckundo)
- (brunopulis/awesome-a11y) - Carie Fisher - [@cariefisher](https://twitter.com/cariefisher)
- (brunopulis/awesome-a11y) - Charlie Turrell - [@AccessibilityC3](https://twitter.com/AccessibilityC3)
- (brunopulis/awesome-a11y) - Chris Hinds - [@mr_chrishinds](https://x.com/mr_chrishinds)
- (brunopulis/awesome-a11y) - Claudia Nascimento - [@claumartin](https://twitter.com/claumartin)
- (brunopulis/awesome-a11y) - Claudio Luís Vera - [@modulist](https://twitter.com/modulist)
- (brunopulis/awesome-a11y) - Cordelia McGee-Tubb - [@cordeliadillon](https://twitter.com/cordeliadillon)
- (brunopulis/awesome-a11y) - Cynthia Shelly - [@cyns](https://twitter.com/cyns)
- (brunopulis/awesome-a11y) - Daniel Göransson - [@DanielGoransson](https://twitter.com/DanielGoransson)
- (brunopulis/awesome-a11y) - Darek Kay - [@darek_kay](https://twitter.com/darek_kay)
- (brunopulis/awesome-a11y) - Dave Rupert - [@davatron5000](https://twitter.com/davatron5000)
- (brunopulis/awesome-a11y) - David A. Kennedy - [@davidakennedy](https://twitter.com/davidakennedy)
- (brunopulis/awesome-a11y) - Deborah Edwards-Oñoro - [@redcrew](https://twitter.com/redcrew)
- (brunopulis/awesome-a11y) - Debra Ruh - [@debraruh](https://twitter.com/debraruh)
- (brunopulis/awesome-a11y) - Denis Boudreau - [@dboudreau](https://twitter.com/dboudreau)
- (brunopulis/awesome-a11y) - Dennis Gaebel - [@gryghostvisuals](https://twitter.com/gryghostvisuals)
- (brunopulis/awesome-a11y) - Dennis Lembrée - [@dennisl](https://twitter.com/dennisl)
- (brunopulis/awesome-a11y) - Derek Featherstone - [@feather](https://twitter.com/feather)
- (brunopulis/awesome-a11y) - Devon Persing - [@devonpersing](https://twitter.com/devonpersing)
- (brunopulis/awesome-a11y) - Doug Schepers - [@shepazu](https://twitter.com/shepazu)
- (brunopulis/awesome-a11y) - Dylan Barrell - [@dylanbarrell](https://twitter.com/dylanbarrell)
- (brunopulis/awesome-a11y) - Eliza Greenwood - [@E_lizaG](https://twitter.com/E_lizaG)
- (brunopulis/awesome-a11y) - Eric Bailey - [@ericwbailey](https://twitter.com/ericwbailey)
- (brunopulis/awesome-a11y) - Eric Eggert - [@yatil](https://twitter.com/yatil)
- (brunopulis/awesome-a11y) - Eric Wright - [@ewaccess](https://twitter.com/ewaccess)
- (brunopulis/awesome-a11y) - Glenda Sims - [@goodwitch](https://twitter.com/goodwitch)
- (brunopulis/awesome-a11y) - Graham Armfield - [@coolfields](https://twitter.com/coolfields)
- (brunopulis/awesome-a11y) - Greg Tarnoff - [@gregtarnoff](https://twitter.com/gregtarnoff)
- (brunopulis/awesome-a11y) - Harcourt Hamsa - [@freescrpt](https://twitter.com/freescrpt)
- (brunopulis/awesome-a11y) - Hector Minto - [@hminto](https://twitter.com/hminto)
- (brunopulis/awesome-a11y) - Helena McCabe - [@misshelenasue](https://twitter.com/misshelenasue)
- (brunopulis/awesome-a11y) - Henny Swan - [@iheni](https://twitter.com/iheni)
- (brunopulis/awesome-a11y) - Heydon Pickering - [@heydonworks](http://twitter.com/heydonworks)
- (brunopulis/awesome-a11y) - Hidde de Vries - [@hdv](http://twitter.com/hdv)
- (brunopulis/awesome-a11y) - Ida Franceen - [@kolombiken](http://twitter.com/kolombiken)
- (brunopulis/awesome-a11y) - Ire Aderinokun - [@ireaderinokun](http://twitter.com/ireaderinokun)
- (brunopulis/awesome-a11y) - Jamie Knight - [@JamieKnight](https://twitter.com/JamieKnight)
- (brunopulis/awesome-a11y) - Jared Smith - [@jared_w_smith](https://twitter.com/jared_w_smith)
- (brunopulis/awesome-a11y) - Jeffrey Zeldman - [@zeldman](https://twitter.com/zeldman)
- (brunopulis/awesome-a11y) - Jen Simmons - [@jensimmons](https://twitter.com/jensimmons)
- (brunopulis/awesome-a11y) - Jennison Asuncion - [@Jennison](https://twitter.com/Jennison)
- (brunopulis/awesome-a11y) - JoAnna Hunt - [@johunt0311](https://twitter.com/johunt0311)
- (brunopulis/awesome-a11y) - Joe Dolson - [@joedolson](https://twitter.com/joedolson)
- (brunopulis/awesome-a11y) - Joe Watkins - [@\_josephwatkins](https://twitter.com/_josephwatkins)
- (brunopulis/awesome-a11y) - John Foliot - [@johnfoliot](https://twitter.com/johnfoliot)
- (brunopulis/awesome-a11y) - John McNabb - [@JohnKMcNabb](https://twitter.com/JohnKMcNabb)
- (brunopulis/awesome-a11y) - Jonathan Hassell - [@jonhassell](https://twitter.com/jonhassell)
- (brunopulis/awesome-a11y) - Jonny James - [@heresjonnyjames](https://twitter.com/heresjonnyjames)
- (brunopulis/awesome-a11y) - Joseph Karr O'Connor - [@AccessibleJoe](https://twitter.com/AccessibleJoe)
- (brunopulis/awesome-a11y) - Jules Ernst - [@JulezRulez](https://twitter.com/JulezRulez)
- (brunopulis/awesome-a11y) - Julianna Rowsell - [@JuliannaRowsell](https://twitter.com/JuliannaRowsell)
- (brunopulis/awesome-a11y) - Karl Groves - [@karlgroves](https://twitter.com/karlgroves)
- (brunopulis/awesome-a11y) - Lainey Feingold - [@LFLegal](https://twitter.com/LFLegal)
- (brunopulis/awesome-a11y) - Laura Carlson - [@laura_carlson](https://twitter.com/laura_carlson)
- (brunopulis/awesome-a11y) - Laura Kalbag - [@laurakalbag](https://twitter.com/laurakalbag)
- (brunopulis/awesome-a11y) - Léonie Watson - [@LeonieWatson](http://twitter.com/LeonieWatson)
- (brunopulis/awesome-a11y) - Luis Garcia - [@garcialo](https://twitter.com/garcialo)
- (brunopulis/awesome-a11y) - Lucy Greco - [@accessaces](https://twitter.com/accessaces)
- (brunopulis/awesome-a11y) - Luke McGrath - [@lukejmcgrath](https://twitter.com/lukejmcgrath)
- (brunopulis/awesome-a11y) - Manjula Dube - [@manjula_dube](https://twitter.com/mmatuzomanjula_dube)
- (brunopulis/awesome-a11y) - Manuel Matuzović - [@mmatuzo](https://twitter.com/mmatuzo)
- (brunopulis/awesome-a11y) - Marcelo Sales - [@msales](https://twitter.com/msales)
- (brunopulis/awesome-a11y) - Marco Zehe - [@MarcoZehe](https://twitter.com/MarcoZehe)
- (brunopulis/awesome-a11y) - Marcy Sutton - [@marcysutton](http://twitter.com/marcysutton)
- (brunopulis/awesome-a11y) - Melanie Sumner - [@a11yMel](https://bsky.app/profile/a11ymel.bsky.social)
- (brunopulis/awesome-a11y) - Michael Spellacy - [@spellacy](https://twitter.com/spellacy)
- (brunopulis/awesome-a11y) - Michiel Bijl - [@MichielBijl](https://twitter.com/MichielBijl)
- (brunopulis/awesome-a11y) - Mike Gifford - [@mgifford](https://twitter.com/mgifford)
- (brunopulis/awesome-a11y) - Mike Paciello - [@mpaciello](https://twitter.com/mpaciello)
- (brunopulis/awesome-a11y) - Molly Watt - [@MollyWattTalks](https://twitter.com/MollyWattTalks)
- (brunopulis/awesome-a11y) - Monika Piotrowicz - [@monsika](https://twitter.com/monsika)
- (brunopulis/awesome-a11y) - Neil Milliken - [@NeilMilliken](https://twitter.com/NeilMilliken)
- (brunopulis/awesome-a11y) - Nicolas Steenhout - [@vavroom](https://twitter.com/vavroom)
- (brunopulis/awesome-a11y) - Patrick Fox - [@patrickfox](https://twitter.com/patrickfox)
- (brunopulis/awesome-a11y) - Patrick H. Lauke - [@patrick_h_lauke](https://twitter.com/patrick_h_lauke)
- (brunopulis/awesome-a11y) - Paul Adam - [@pauljadam](https://twitter.com/pauljadam)
- (brunopulis/awesome-a11y) - Reinaldo Ferraz - [@reinaldoferraz](https://twitter.com/reinaldoferraz)
- (brunopulis/awesome-a11y) - Rachel Carden - [@bamadesigner](https://twitter.com/bamadesigner)
- (brunopulis/awesome-a11y) - Rachel R. Vasquez - [@RachelRVasquez](https://twitter.com/RachelRVasquez)
- (brunopulis/awesome-a11y) - Rian Rietveld - [@RianRietveld](https://twitter.com/RianRietveld)
- (brunopulis/awesome-a11y) - Rob Dodson - [@rob_dodson](https://twitter.com/rob_dodson)
- (brunopulis/awesome-a11y) - Russ Weakley - [russweakley](https://www.linkedin.com/in/russweakley/)
- (brunopulis/awesome-a11y) - Sarah Horton - [@gradualclearing](https://twitter.com/gradualclearing)
- (brunopulis/awesome-a11y) - Sarah Pulis - [@sarahtp](https://twitter.com/sarahtp)
- (brunopulis/awesome-a11y) - Scott O'Hara - [@scottohara](https://twitter.com/scottohara)
- (brunopulis/awesome-a11y) - Scott Vinkle - [@svinkle](https://twitter.com/svinkle)
- (brunopulis/awesome-a11y) - Shawn Lauriat - [@slauriat](https://twitter.com/slauriat)
- (brunopulis/awesome-a11y) - Shawn Lawton Henry - [@shawn_slh](https://twitter.com/shawn_slh)
- (brunopulis/awesome-a11y) - Sina Bahram - [@SinaBahram](https://twitter.com/SinaBahram)
- (brunopulis/awesome-a11y) - Sommer Panage - [@Sommer](https://twitter.com/Sommer)
- (brunopulis/awesome-a11y) - Stefan Judis - [@stefanjudis](https://twitter.com/stefanjudis)
- (brunopulis/awesome-a11y) - Steph Slattery - [@sublimemarch](https://twitter.com/sublimemarch)
- (brunopulis/awesome-a11y) - Steve Faulkner - [@stevefaulkner](https://twitter.com/stevefaulkner)
- (brunopulis/awesome-a11y) - Steve Jones - [@SteveJonesDev](https://x.com/stevejonesdev)
- (brunopulis/awesome-a11y) - Suz Hinton - [@noopkat](https://twitter.com/noopkat)
- (brunopulis/awesome-a11y) - Svetlana Kouznetsova - [@svknyc](https://twitter.com/svknyc)
- (brunopulis/awesome-a11y) - Ted Drake - [@ted_drake](https://twitter.com/ted_drake)
- (brunopulis/awesome-a11y) - [A11y Jobs](https://www.a11yjobs.com/)
- (brunopulis/awesome-a11y) - [A11y Careers on Twitter](https://twitter.com/a11ycareers)
- (brunopulis/awesome-a11y) - [A11y Careers on LinkedIn](https://www.linkedin.com/groups/14152047/)
- (brunopulis/awesome-a11y) - [Accessibility Jobs](https://www.indeed.com/q-accessibility-jobs.html)
- (brunopulis/awesome-a11y) - [Americans with Disabilities Act (ADA)](https://www.ada.gov/)
- (brunopulis/awesome-a11y) - [Barrierefreie-Informationstechnik-Verordnung (BITV)](https://www.gesetze-im-internet.de/bitv_2_0/BJNR184300011.html)
- (brunopulis/awesome-a11y) - [European Accessibility Act](https://www.a11y-act.eu/)
- (brunopulis/awesome-a11y) - [Laws worldwide](https://framacarte.org/fr/map/global-accessibility-laws_33141#3/27.14/16.00)
- (brunopulis/awesome-a11y) - [Lei Brasileira de Inclusão](http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13146.htm)
- (brunopulis/awesome-a11y) - [Leis Federais sobre acessibilidade](http://mwpt.com.br/acessibilidade-digital/leis-federais-sobre-acessibilidade-na-web/)
- (brunopulis/awesome-a11y) - [Section 508](https://www.section508.gov/)
- (brunopulis/awesome-a11y) - [24 Accessibility](https://www.24a11y.com)
- (brunopulis/awesome-a11y) - [A11Y Coffee](https://a11y.coffee/)
- (brunopulis/awesome-a11y) - [A11y Color Tokens](https://github.com/5t3ph/a11y-color-tokens)
- (brunopulis/awesome-a11y) - [A11y Quest](https://rgaa-checker.com/a11y-quest)
- (brunopulis/awesome-a11y) - [A11Y Support](https://a11ysupport.io/)
- (brunopulis/awesome-a11y) - [A11Y Style Guide](https://github.com/cehfisher/a11y-style-guide)
- (brunopulis/awesome-a11y) - [A11y Wins](http://a11ywins.tumblr.com/)
- (brunopulis/awesome-a11y) - [A11yProject](https://github.com/a11yproject/a11yproject.com)
- (brunopulis/awesome-a11y) - [AIIY.js](http://allyjs.io/)
- (brunopulis/awesome-a11y) - [Accessibility section - jQuery Plugins using ARIA](http://a11y.nicolas-hoffmann.net/)
- (brunopulis/awesome-a11y) - [Accessibility for Teams](https://accessibility.digital.gov/)
- (brunopulis/awesome-a11y) - [Accessibility Awareness Lab Resources](https://www.deque.com/empathy-lab-online/)
- (brunopulis/awesome-a11y) - [Alix](https://github.com/ireade/alix)
- (brunopulis/awesome-a11y) - [Atalan - Digital Accessibility: How can we help](https://atalan.fr/agissons/en/index.html)
- (brunopulis/awesome-a11y) - [Colorable](https://colorable.jxnblk.com/)
- (brunopulis/awesome-a11y) - [Color Safe](http://colorsafe.co/)
- (brunopulis/awesome-a11y) - [Color Tool - Material Design](https://material.io/color/#!/?view.left=0&view.right=0)
- (brunopulis/awesome-a11y) - [Contentsquare Foundation Behind the screen experience](https://foundation-immersion.vercel.app/)
- (brunopulis/awesome-a11y) - [Copy and Paste Accessible Code](https://mikemai.net/cpac)
- (brunopulis/awesome-a11y) - [Dos and don'ts for accessibility posters](https://accessibility.blog.gov.uk/2016/09/02/dos-and-donts-on-designing-for-accessibility/)
- (brunopulis/awesome-a11y) - [Dos and don'ts for aphasia posters](https://cpb-eu-w2.wpmucdn.com/blogs.city.ac.uk/dist/5/1740/files/2018/05/aphasia-tpqt60.pdf)
- (brunopulis/awesome-a11y) - [Ebay's accessibility patterns for the web](https://ebay.gitbooks.io/mindpatterns/content/)
- (brunopulis/awesome-a11y) - [Ember A11y](https://github.com/ember-a11y/ember-a11y)
- (brunopulis/awesome-a11y) - [Ember A11y Landmarks](https://github.com/ember-a11y/ember-a11y-landmarks)
- (brunopulis/awesome-a11y) - [Léonie Watson Blog](http://tink.uk/)
- (brunopulis/awesome-a11y) - [Middleman Aria_Current](https://github.com/thoughtbot/middleman-aria_current)
- (brunopulis/awesome-a11y) - [Mozilla developer network's accessibility section](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- (brunopulis/awesome-a11y) - [Not so Super Mario](https://www.youtube.com/watch?v=DvaPRlZtfyc)
- (brunopulis/awesome-a11y) - [Open Color](https://yeun.github.io/open-color)
- (brunopulis/awesome-a11y) - [Open Source Accessibility Resources](https://accessibility.civicactions.com/)
- (brunopulis/awesome-a11y) - [Reasonable Colors](https://reasonable.work/colors/)
- (brunopulis/awesome-a11y) - [Stories of Web Users](https://www.w3.org/WAI/people-use-web/user-stories/)
- (brunopulis/awesome-a11y) - [Skip Links](https://github.com/Muhnad/skip-links)
- (brunopulis/awesome-a11y) - [Trello accessibility cards generator](https://github.com/luarmr/trello-a11y-cards)
- (brunopulis/awesome-a11y) - [UK Government's accessibility blog](https://accessibility.blog.gov.uk/)
- (brunopulis/awesome-a11y) - [Vox accessibility guidelines](http://accessibility.voxmedia.com/)
- (brunopulis/awesome-a11y) - [van11y](https://van11y.net/)
- (brunopulis/awesome-a11y) - [WCAG 2.1 Map poster](https://intopia.digital/articles/intopia-launches-wcag-2-1-map/)
- (brunopulis/awesome-a11y) - [Web Accessibility Handbook](https://www.ogcio.gov.hk/en/our_work/community/web_mobileapp_accessibility/promulgating_resources/handbook/)
- (brunopulis/awesome-a11y) - [Web Accessiblity Test Cases](https://github.com/narayananpalani/webAccessibilityTestCases)
- (brunopulis/awesome-a11y) - [A11Y.css](https://github.com/ffoodd/a11y.css)
- (brunopulis/awesome-a11y) - [A11yWatch](https://github.com/a11ywatch/a11ywatch)
- (brunopulis/awesome-a11y) - [a11y-checker](https://github.com/Muhnad/a11y-checker)
- (brunopulis/awesome-a11y) - [A11y Starter Kit](https://github.com/thefrontkit/a11y-starter-kit-code)
- (brunopulis/awesome-a11y) - [AccessibilityJS](https://github.com/github/accessibilityjs)
- (brunopulis/awesome-a11y) - [AccessLint](https://www.accesslint.com/)
- (brunopulis/awesome-a11y) - [Accessibility Checker](https://www.npmjs.com/package/accessibility-checker)
- (brunopulis/awesome-a11y) - [Accessibility Checker — ADA & WCAG Scanner](https://chromewebstore.google.com/detail/kpodpjenpjodkoihfjibmdaoppeicklk)
- (brunopulis/awesome-a11y) - [Accessibility Developer Tools](https://github.com/GoogleChrome/accessibility-developer-tools)
- (brunopulis/awesome-a11y) - [Accessibility DevKit](https://github.com/lukeslp/accessibility-devkit)
- (brunopulis/awesome-a11y) - [Accessibility DevKit LLM](https://github.com/lukeslp/accessibility-devkit-llm)
- (brunopulis/awesome-a11y) - [Accessibility Tools for Designers](https://accessibility.tools/)
- (brunopulis/awesome-a11y) - [Appt](https://appt.org/en)
- (brunopulis/awesome-a11y) - [ARIA DevTools](https://chrome.google.com/webstore/detail/aria-devtools/dneemiigcbbgbdjlcdjjnianlikimpck)
- (brunopulis/awesome-a11y) - [aslint.org](https://www.aslint.org/)
- (brunopulis/awesome-a11y) - [aXe Core](https://www.npmjs.com/package/axe-core)
- (brunopulis/awesome-a11y) - [BA II Plus Accessible Calculator](https://github.com/shankar1593/accessible_tools)
- (brunopulis/awesome-a11y) - [Checka11y.css](https://checka11y.jackdomleo.dev)
- (brunopulis/awesome-a11y) - [Chrome extension: IBM Equal Access Accessibility Checker](https://chrome.google.com/webstore/detail/ibm-equal-access-accessib/lkcagbfjnkomcinoddgooolagloogehp)
- (brunopulis/awesome-a11y) - [Cypress Accessibility Checker](https://www.npmjs.com/package/cypress-accessibility-checker)
- (brunopulis/awesome-a11y) - [Enabler](https://github.com/musienkoyuriy/enabler)
- (brunopulis/awesome-a11y) - [Firefox add-on: IBM Equal Access Accessibility Checker](https://addons.mozilla.org/en-US/firefox/addon/accessibility-checker/)
- (brunopulis/awesome-a11y) - [GetWCAG](https://getwcag.com/)
- (brunopulis/awesome-a11y) - [Guia WCAG](https://guia-wcag.com/)
- (brunopulis/awesome-a11y) - [Guidepup](https://github.com/guidepup/guidepup)
- (brunopulis/awesome-a11y) - [Headings Map](https://addons.mozilla.org/en-US/firefox/addon/headingsmap/)
- (brunopulis/awesome-a11y) - [HTML5 Accessibility](http://www.html5accessibility.com/)
- (brunopulis/awesome-a11y) - [Lecteur PDF accessible (RGAA Checker)](https://rgaa-checker.com/outils/lecteur-pdf-accessible)
- (brunopulis/awesome-a11y) - [RatedWithAI](https://ratedwithai.com/)
- (brunopulis/awesome-a11y) - [Readapt](https://www.contentsquare-foundation.org/readapt/)
- (brunopulis/awesome-a11y) - [RGAA Checker Companion](https://chromewebstore.google.com/detail/ignlacbeeoohadiojeajmnnghbpokllj)
- (brunopulis/awesome-a11y) - [This is WCAG](https://thisiswcag.com/)
- (brunopulis/awesome-a11y) - [Semantic A11Y](https://www.npmjs.com/package/semantica11y)
- (brunopulis/awesome-a11y) - [Site Unseen](https://chrome.google.com/webstore/detail/site-unseen/aflfgnngnnhdoffmmpmakkdflfedldlh?hl=en)
- (brunopulis/awesome-a11y) - [Stylelint a11y](https://github.com/YozhikM/stylelint-a11y)
- (brunopulis/awesome-a11y) - [Tactual](https://github.com/tactual-dev/tactual)
- (brunopulis/awesome-a11y) - [Transcription Vidéo (RGAA Checker)](https://rgaa-checker.com/outils/transcription-video)
- (brunopulis/awesome-a11y) - [Virtual Screen Reader](https://github.com/guidepup/virtual-screen-reader)
- (brunopulis/awesome-a11y) - [Web Accessibility Toolbar (WAT)](https://www.dhs.gov/archive/publication/web-accessibility-toolbar)
- (brunopulis/awesome-a11y) - [AltTextLab](https://www.alttextlab.com/)
- (brunopulis/awesome-a11y) - [Awesome Assistive Technology](https://github.com/openassistive/awesome-assistivetech)
- (brunopulis/awesome-a11y) - [Android Accessibility Suite](https://play.google.com/store/apps/details?id=com.google.android.marvin.talkback)
- (brunopulis/awesome-a11y) - [ChromeVox](http://www.chromevox.com/)
- (brunopulis/awesome-a11y) - [JAWS](https://www.freedomscientific.com/Products/software/JAWS/)
- (brunopulis/awesome-a11y) - [Narrator](https://support.microsoft.com/en-us/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1)
- (brunopulis/awesome-a11y) - [NVDA](https://www.nvaccess.org/download/)
- (brunopulis/awesome-a11y) - [Orca](https://wiki.gnome.org/Projects/Orca)
- (brunopulis/awesome-a11y) - [VoiceOver](https://www.apple.com/accessibility/vision/)
- (brunopulis/awesome-a11y) - [OptiKey](https://github.com/OptiKey/OptiKey/wiki) - Windows
- (brunopulis/awesome-a11y) - [Windows On-Screen Keyboard](https://support.microsoft.com/en-us/help/10762/windows-use-on-screen-keyboard) - Windows 10, 8.1, and 7
- (brunopulis/awesome-a11y) - [Numen](https://numenvoice.org)
- (brunopulis/awesome-a11y) - [Plainsay](https://plainsay.app)
- (brunopulis/awesome-a11y) - [Talon](https://talonvoice.com)
- (brunopulis/awesome-a11y) - [TypeWhisper](https://www.typewhisper.com)
- (brunopulis/awesome-a11y) - [Voice Attack](https://voiceattack.com)
- (brunopulis/awesome-a11y) - [A11y Tools](https://a11y-tools.com/bookmarklets)
- (brunopulis/awesome-a11y) - [Ajbar](https://howlowck.github.io/Akbar/)
- (brunopulis/awesome-a11y) - [ANDI](https://www.ssa.gov/accessibility/andi/help/howtouse.html)
- (brunopulis/awesome-a11y) - [Inacessible Twitter](https://defaced.dev/tools/inaccessible-twitter/)
- (brunopulis/awesome-a11y) - [Javascript Bookmarklets for Accessibility](https://pauljadam.com/bookmarklets/index.html)
- (brunopulis/awesome-a11y) - [Nu Markup Validation Service Bookmarklets](https://developer.paciellogroup.com/blog/2012/06/nu-markup-validation-service-bookmarklets/)
- (brunopulis/awesome-a11y) - [The Visual ARIA Bookmarklet](http://whatsock.com/training/matrices/visual-aria.htm)
- (brunopulis/awesome-a11y) - [tota11y](https://github.com/Khan/tota11y)
- (brunopulis/awesome-a11y) - [a11y-contrast](https://github.com/darekkay/a11y-contrast)
- (brunopulis/awesome-a11y) - [Accessible Colors](https://accessible-colors.com/)
- (brunopulis/awesome-a11y) - [Calculateur de Contraste (RGAA Checker)](https://rgaa-checker.com/outils/calculateur-contraste)
- (brunopulis/awesome-a11y) - [Color Contrast Checker](https://coolors.co/contrast-checker/112a46-acc8e5)
- (brunopulis/awesome-a11y) - [Colour Contrast Analyser](https://www.paciellogroup.com/resources/contrastanalyser/)
- (brunopulis/awesome-a11y) - [Color Oracle](http://colororacle.org/)
- (brunopulis/awesome-a11y) - [Simulateur de Daltonisme (RGAA Checker)](https://rgaa-checker.com/outils/simulateur-daltonisme)
- (brunopulis/awesome-a11y) - [Tanaguru Contrast Finder](http://contrast-finder.tanaguru.com/?lang=en)
- (brunopulis/awesome-a11y) - [Smart Color Contrast Assistant](https://www.thecolorcontrastchecker.com) Also available as a [Figma plugin](https://www.figma.com/community/plugin/1548100074928472068)
- (brunopulis/awesome-a11y) - [Who Can use](https://whocanuse.com/)
- (brunopulis/awesome-a11y) - [Access Monitor](http://accessmonitor.acessibilidade.gov.pt/)
- (brunopulis/awesome-a11y) - [AMA Web](https://amaweb.unifesp.br/)
- (brunopulis/awesome-a11y) - [ExcellentWebCheck](https://excellentwebcheck.com/website-accessibility-checker)
- (brunopulis/awesome-a11y) - [Google Lighthouse](https://developers.google.com/web/tools/lighthouse/)
- (brunopulis/awesome-a11y) - [PageGuard](https://pageguard.qiudeqiu.workers.dev)
- (brunopulis/awesome-a11y) - [RGAA Checker](https://rgaa-checker.com)
- (brunopulis/awesome-a11y) - [Sim Daltonism](https://michelf.ca/projects/sim-daltonism/)
- (brunopulis/awesome-a11y) - [levelaccess](https://www.levelaccess.com/solutions/accessibility-audit-and-testing/)
- (brunopulis/awesome-a11y) - [tota11y - Accessibility Visualization Toolkit](https://github.com/Khan/tota11y)
- (brunopulis/awesome-a11y) - [WAVE](http://wave.webaim.org/)
- (brunopulis/awesome-a11y) - [Accessibility New Window Warnings](https://wordpress.org/plugins/accessibility-new-window-warnings/)
- (brunopulis/awesome-a11y) - [ArchiveWP](https://equalizedigital.com/archivewp/)
- (brunopulis/awesome-a11y) - [Ember A11y Testing](https://github.com/ember-a11y/ember-a11y-testing)
- (brunopulis/awesome-a11y) - [eslint-plugin-jsx-a11y](https://www.npmjs.com/package/eslint-plugin-jsx-a11y)
- (brunopulis/awesome-a11y) - [eslint-plugin-vue-a11y](https://github.com/maranran/eslint-plugin-vue-a11y)
- (brunopulis/awesome-a11y) - [Equalize Digital Accessibility Checker](https://equalizedigital.com/accessibility-checker)
- (brunopulis/awesome-a11y) - [React A11y](https://github.com/reactjs/react-a11y)
- (brunopulis/awesome-a11y) - [ReCalibri](https://github.com/lukeslp/recalibri)
- (brunopulis/awesome-a11y) - [pa11y](http://www.pa11y.org/)
- (brunopulis/awesome-a11y) - [ReaKit](https://reakit.io/)
- (brunopulis/awesome-a11y) - [vue-a11y-utils](https://github.com/Jinjiang/vue-a11y-utils)
- (brunopulis/awesome-a11y) - [vue-axe](https://github.com/vue-a11y/vue-axe)
- (brunopulis/awesome-a11y) - [WP Accessibility](https://www.joedolson.com/wp-accessibility/)

## 取得失敗

(なし)
