# Collected: 2026-11-01 〜 2026-11-08

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#4934](https://github.com/w3c/wcag/pull/4934) Proposed new Failure Technique for 1.4.13 (Content on hover or focus)  
  merged · PR · @detlevhfischer · 💬6 · Techniques, 1.4.13 Content on Hover or Focus, Substantive
  > Related to https://github.com/w3c/wcag/issues/4378 EDIT: additionally, removes reference to future technique about using ARIA `role="tooltip"` as this won't help for this SC Previews: * https://deploy-preview-4934--wcag2.netlify.app/techniques/failures/f114 * https://deploy-preview-4934--wcag2.netlify.app/understanding/content-on-hover-or-focus#techniques
- [w3c/wcag#5374](https://github.com/w3c/wcag/pull/5374) Update Intent of Accessible Authentication (Enhanced)  
  merged · PR · @bruce-usab · 💬4 · Understanding, WCAG 2.2, 3.3.9 Accessible Authentication (Enhanced)
  > Relates to #3264 Adds paragraph to end of Intent for 3.3.9 Accessible Authentication (Enhanced): > This Success Criterion does not address creation of a username or initiating an account. For many web sites, establishing an initial username is not significantly different than logging in with that username. However, for many other web sites, the processes are quite different. Moreover, the means us…
- [w3c/wcag#5407](https://github.com/w3c/wcag/pull/5407) Change "correct" to "appropriate" in 4.1.2 "in brief"  
  merged · PR · @patrickhlauke · 💬4 · Understanding, 4.1.2 Name Role Value
  > throughout the body of the document, we talk about "appropriate" ... but the "in brief" mentions "correct", which is contentious. it implies that there is always a "correct" name/role/property/state, which is not necessarily the case. a late follow-up to https://github.com/w3c/wcag/pull/2207 (where we put "appropriate" everywhere but missed this one out) diff: https://services.w3.org/htmldiff?doc1…
- [w3c/wcag#4975](https://github.com/w3c/wcag/pull/4975) Update H91  
  merged · PR · @goetsu · 💬3 · Techniques
  > new commit to update related techniques of new version of h91 as requested in https://github.com/w3c/wcag/issues/167 (associating all aria techniques relating to forms element and links without the one already listed as sufficient technique associated to the SC)
- [w3c/wcag#5375](https://github.com/w3c/wcag/pull/5375) Update error identification to add reference to 1.3.1 and remove some links to ARIA techniques  
  merged · PR · @fstrr · 💬3 · Techniques, Understanding, 1.3.1 Info and Relationships
  > Closes #696 Note that some of issue 696 was dealt with in [PRs from 2024 and 2025](https://github.com/w3c/wcag/issues/696#issuecomment-5837022554). This PR adds a sentence about using 1.3.1 Info And Relationships alongside the existing sentence abour 4.1.2 Name, Role, Value. It also removes references to [ARIA2](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA2), [ARIA19](https://www.w3.org/WAI/…
- [w3c/wcag#5402](https://github.com/w3c/wcag/pull/5402) Note for 2.5.8 Target Size (Minimum) and how 24x24 was chosen  
  merged · PR · @patrickhlauke · 💬1 · Understanding, 2.5.8 Target Size (Minimum)
  > Closes #4178 Preview: https://deploy-preview-5402--wcag2.netlify.app/understanding/target-size-minimum#brief Diff: https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FWAI%2FWCAG22%2FUnderstanding%2Ftarget-size-minimum.html&doc2=https%3A%2F%2Fdeploy-preview-5402--wcag2.netlify.app%2Funderstanding%2Ftarget-size-minimum
- [w3c/wcag#5408](https://github.com/w3c/wcag/pull/5408) Tweak two of the examples in 3.3.2 Labels or Instructions  
  merged · PR · @patrickhlauke · 💬1 · Understanding, 3.3.2 Labels or instructions
  > * simplifies the example about strict username rules - there's really no reason why it talks about TWO websites? * modify the US phone number example - mention the overarching label earlier, make it clear that we think the punctuation acts as a label. don't mention use of `title`, but `aria-label` instead. and cross-reference 4.1.2 because that aspect of giving an accessible name is NOT the concer…
- [w3c/wcag#5386](https://github.com/w3c/wcag/pull/5386) Expand F13: add example image, expand the explanation and test procedure, make it a 1.3.3 failure as well  
  merged · PR · @patrickhlauke · 💬1 · Techniques, Substantive
  > A counter-proposal to https://github.com/w3c/wcag/pull/5102 - keep the failure as a 1.1.1 / 1.4.1 failure, but make it clearer what actually fails and why. Also make it a 1.3.3 failure. Closes https://github.com/w3c/wcag/issues/4784 Preview: https://deploy-preview-5386--wcag2.netlify.app/techniques/failures/f13 Diff: https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FWAI%2FWCAG22%2FT…
- [w3c/wcag#5448](https://github.com/w3c/wcag/pull/5448) Reword "extend" clause for Timing Adjustable  
  opened · PR · @patrickhlauke · 💬11 · Normative, 2.2.1 Timing Adjustable, WCAG 2.3
  > **Proposed change for WCAG 2.3** A new clean attempt at clarifying what, according to https://github.com/w3c/wcag/pull/1040#issuecomment-1215750521, was always the intention. In short: the intention was always that the "ten times" for extend meant "extending the time limit by the default amount, up to having 10 times the default length". this hopefully makes it clearer. some recent notes about thi…
- [w3c/wcag#5450](https://github.com/w3c/wcag/pull/5450) Update the base stylesheet used in relative-luminance.html  
  opened · PR · @remibetin · 💬4
  > Re-opens https://github.com/w3c/wcag/pull/5425 without the `.toc-inline` class. This PR should be merged _after_ https://github.com/w3c/tr-design/pull/391 Resolves https://github.com/w3c/wcag/issues/5424 Note: The change will also need to be backported to the WCAG-2.1 branch.
- [w3c/wcag#5444](https://github.com/w3c/wcag/issues/5444) Would pagination links fail SC 2.4.4 if they are within a named nav region.  
  opened · Issue · @mraccess77 · 💬4 · Understanding, 2.4.4 Link Purpose (In Context)
  > SC 2.4.4 seems to only allow list item, sentence, paragraph, table cell, and table header cells to pass links in context. It does raise the question though if pagination links like 1,2,3,4 are in named nav region - would that be enough to meet the requirements of SC 2.4.4 link purpose (in context).
- [w3c/wcag#5457](https://github.com/w3c/wcag/pull/5457) PDF1: remove duplicate images  
  opened · PR · @momdo · 💬2 · Techniques, Bug Fixes
  > The images have been loaded twice. Current: https://www.w3.org/WAI/WCAG22/Techniques/pdf/PDF1 Preview: https://deploy-preview-5457--wcag2.netlify.app/techniques/pdf/pdf1 Diff: https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fwww.w3.org%2FWAI%2FWCAG22%2FTechniques%2Fpdf%2FPDF1&doc2=https%3A%2F%2Fdeploy-preview-5457--wcag2.netlify.app%2Ftechniques%2Fpdf%2Fpdf1 (but it doesn't actually show the di…
- [w3c/wcag#5446](https://github.com/w3c/wcag/pull/5446) Expand normative wording for contrast SCs to include text *in* images  
  opened · PR · @patrickhlauke · 💬1 · Normative, 1.4.3 Contrast (Minimum), WCAG 2.3, 1.4.6 Contrast (Enhanced), Substantive
  > This proposed normative change for WCAG 2.3 aims to close the gap with contrast SCs that currently *don't* apply in cases where meaningful text is part of an image that also includes other important visual content. Current: if low-contrast important text is part of the image on the left, it's exempt; only if the caption is in a separate image of text contrast fails ![two photos of the mona lisa wi…
- [w3c/wcag#5445](https://github.com/w3c/wcag/pull/5445) Rename 1.4.9 Images of Text (No Exception) to (Enhanced)  
  opened · PR · @patrickhlauke · 💬1 · Normative, WCAG 2.3
  > WCAG 2.3 proposal Closes https://github.com/w3c/wcag/issues/1749 Previews: * https://deploy-preview-5445--wcag2.netlify.app/guidelines/#images-of-text-enhanced * https://deploy-preview-5445--wcag2.netlify.app/understanding/images-of-text-enhanced This would also need a change for https://www.w3.org/WAI/WCAG22/quickref/#images-of-text-enhanced
- [w3c/wcag#5451](https://github.com/w3c/wcag/pull/5451) Understanding 1.4.5: Rephrase "definition of images of text" sentence  
  opened · PR · @kfranqueiro · 💬1 · Editorial, Understanding, 1.4.5 Images of text
  > This is an alternative approach to #5337 for #5318, based on discussions in a [WCAG 2.x Backlog TF meeting](https://github.com/w3c/wcag/wiki/2026%E2%80%9309%E2%80%9304) and with @iadawn. The current wording doesn't have the most natural flow, and can be seen as ambiguous as to where exactly the note ends. #5337 initially experimented with making a separate dedicated note box, but this appeared hea…
- [w3c/wcag#5447](https://github.com/w3c/wcag/issues/5447) Need a clarification of color requirements for images *with* text  
  opened · Issue · @patrickhlauke · 💬1
  > ### Discussed in https://github.com/w3c/wcag/discussions/5012 <div type='discussions-op-text'> <sup>Originally posted by **innoticFR** March 21, 2026</sup> Hello, I have always considered "standard" text in images as being covered by SC 1.4.5, but I think I might be wrong... The definition of "images of text" is: > "text that has been rendered in a non-text form (e.g., an image) in order to achiev…
- [w3c/wcag#1040](https://github.com/w3c/wcag/pull/1040) Errata/clarification of 2.2.1 Timing Adjustable extension  
  closed · PR · @patrickhlauke · 💬139 · Surveyed - Left Open, ErratumRaised, WCAG 2.2, WCAG 2.0, Normative
- [w3c/wcag#755](https://github.com/w3c/wcag/issues/755) Bad/incomplete example for Understanding 3.3.2  
  closed · Issue · @patrickhlauke · 💬19 · Understanding, WCAG 2.0, 3.3.2 Labels or instructions
- [w3c/wcag#2581](https://github.com/w3c/wcag/pull/2581) Errata/clarification of 2.2.1 Timing Adjustable extension (counterproposal)  
  closed · PR · @patrickhlauke · 💬15 · Survey - Ready for, WCAG 2.1, ErratumRaised, WCAG 2.0, Normative
- [w3c/wcag#696](https://github.com/w3c/wcag/issues/696) Overlap between 3.3.1 and 4.1.2?  
  closed · Issue · @patrickhlauke · 💬14 · Understanding
- [w3c/wcag#5425](https://github.com/w3c/wcag/pull/5425) Update the base stylesheet used in relative-luminance.html  
  closed · PR · @remibetin · 💬9 · Bug Fixes
- [w3c/wcag#4178](https://github.com/w3c/wcag/issues/4178) 2.5.8 Understanding origin of minimum "24"  
  closed · Issue · @jamieherrera · 💬9 · 2.5.8 Target Size (Minimum)
- [w3c/wcag#5013](https://github.com/w3c/wcag/pull/5013) Rework note and example in definition of "image of text"  
  closed · PR · @patrickhlauke · 💬4 · ErratumRaised, Normative
- [w3c/wcag#4784](https://github.com/w3c/wcag/issues/4784) F13 is ambiguous as for what causes which SC to fail  
  closed · Issue · @baldino-m · 💬2 · Techniques, 1.4.1 Use of Color
- [w3c/wcag#5456](https://github.com/w3c/wcag/issues/5456) [spam]  
  closed · Issue · @localilmolina-cpu · 💬1
- [w3c/wcag#5453](https://github.com/w3c/wcag/issues/5453) [spam]  
  closed · Issue · @thekingq20 · 💬1
- [w3c/wcag#4913](https://github.com/w3c/wcag/issues/4913) SC 3.3.2 misleading example  
  closed · Issue · @goetsu · 💬1 · Understanding
- [w3c/wcag#5458](https://github.com/w3c/wcag/issues/5458) [spam]  
  closed · Issue · @alextimoteo500-dotcom · 💬0
- [w3c/wcag#5455](https://github.com/w3c/wcag/issues/5455) [spam]  
  closed · Issue · @victorenriquezca-arch · 💬0
- [w3c/wcag#5454](https://github.com/w3c/wcag/issues/5454) [spam]  
  closed · Issue · @Saviourlistik · 💬0
- [w3c/wcag#5452](https://github.com/w3c/wcag/issues/5452) [spam]  
  closed · Issue · @billeldiboun1996-lgtm · 💬0
- [w3c/wcag#3264](https://github.com/w3c/wcag/issues/3264) 3.3.8/3.3.9: How is "authentication process" defined?  
  updated · Issue · @dbjorge · 💬42 · Understanding, WCAG 2.2, 3.3.7 Accessible Authentication, 3.3.8 Accessible Authentication (No Exception), Substantive
- [w3c/wcag#5113](https://github.com/w3c/wcag/pull/5113) Add clarification to 1.4.11 Non-text contrast understanding about logos acting as user interface components - UIC needs to have *some* sufficiently contrasting aspect  
  updated · PR · @patrickhlauke · 💬35 · Understanding, 1.4.11 Non-text contrast, Substantive
- [w3c/wcag#4257](https://github.com/w3c/wcag/pull/4257) Replaces the previous name of the working group in Understanding  
  updated · PR · @momdo · 💬9 · Editorial, Understanding
- [w3c/wcag#4261](https://github.com/w3c/wcag/pull/4261) Remove links to too old Editor's Draft in Understanding SC 4.1.2  
  updated · PR · @momdo · 💬8 · Editorial, Understanding, 4.1.2 Name Role Value
- [w3c/wcag#4551](https://github.com/w3c/wcag/pull/4551) Remove broken NCAM link  
  updated · PR · @momdo · 💬7 · Editorial, Bug Fixes
- [w3c/wcag#5362](https://github.com/w3c/wcag/pull/5362) Update 1.4.11 Non-text Contrast with additional boundary examples  
  updated · PR · @Blackbaud-MattGregg · 💬7 · 1.4.11 Non-text contrast
- [w3c/wcag#5429](https://github.com/w3c/wcag/issues/5429) [spam]  
  updated · Issue · @25kvz6jmwy-arch · 💬6
- [w3c/wcag#5287](https://github.com/w3c/wcag/pull/5287) Update Statement of Partial Conformance  
  updated · PR · @bruce-usab · 💬6 · ErratumRaised, Conformance WCAG 2.x
- [w3c/wcag#5413](https://github.com/w3c/wcag/pull/5413) Rename "Key Terms" to "Glossary" in understanding and add intro paragraph  
  updated · PR · @patrickhlauke · 💬6 · Understanding
- [w3c/wcag#4258](https://github.com/w3c/wcag/pull/4258) Update links in Understanding SC 4.1.3  
  updated · PR · @momdo · 💬5 · Understanding, 4.1.3 Status Messages
- [w3c/wcag#2532](https://github.com/w3c/wcag/pull/2532) Update 3.3.2 Labels or Instructions understanding - add requirement for permanently available labels  
  updated · PR · @detlevhfischer · 💬5 · Understanding, 3.3.2 Labels or instructions, Substantive
- [w3c/wcag#2508](https://github.com/w3c/wcag/pull/2508) Tweaks to G183  
  updated · PR · @patrickhlauke · 💬5 · WCAG 2.1, Techniques, 1.4.1 Use of Color
- [w3c/wcag#5133](https://github.com/w3c/wcag/pull/5133) Add clarification to 1.4.11 Non-text contrast understanding about logos acting as user interface components - UIC "inherits" the exemption for logos with insufficient contrast  
  updated · PR · @patrickhlauke · 💬5 · Understanding, 1.4.11 Non-text contrast, Substantive
- [w3c/wcag#5249](https://github.com/w3c/wcag/pull/5249) Add clarification to 1.4.11 Non-text contrast understanding about exempt graphical objects acting as user interface components - UIC needs to have *some* sufficiently contrasting aspect  
  updated · PR · @patrickhlauke · 💬5 · Understanding, 1.4.11 Non-text contrast, Substantive
- [w3c/wcag#5414](https://github.com/w3c/wcag/pull/5414) Add styles to open details/summary disclosures when printing  
  updated · PR · @patrickhlauke · 💬5 · Technical (bug)
- [w3c/wcag#2693](https://github.com/w3c/wcag/issues/2693) Images of text definition on "significant content" is vague; also link to text definition should not exist!  
  updated · Issue · @mbgower · 💬5 · WCAG.next, ACT-TF, 1.4.5 Images of text, WCAG 2.3
- [w3c/wcag#4302](https://github.com/w3c/wcag/pull/4302) Update related resource section in Understanding SC 3.2.5 (superseded RFC)  
  updated · PR · @momdo · 💬4 · Editorial, Bug Fixes
- [w3c/wcag#4476](https://github.com/w3c/wcag/pull/4476) H98 Remove HTML 5.2  
  updated · PR · @momdo · 💬4 · Editorial, Techniques
- [w3c/wcag#5432](https://github.com/w3c/wcag/pull/5432) Normatively address audio description/no sufficient gaps problem  
  updated · PR · @patrickhlauke · 💬4 · WCAG.next, Normative, WCAG 2.3, 1.2.3 Audio Description or Media Alternative, 1.2.5 Audio Description
- [w3c/wcag#4770](https://github.com/w3c/wcag/pull/4770) New Failure Technique for 1.4.13 Content on hover or focus when popup content cannot be dismissed  
  updated · PR · @detlevhfischer · 💬4 · Techniques, 1.4.13 Content on Hover or Focus
- [w3c/wcag#4251](https://github.com/w3c/wcag/pull/4251) Remove redundant word "Rules"  
  updated · PR · @momdo · 💬3 · Editorial, Bug Fixes
- [w3c/wcag#4335](https://github.com/w3c/wcag/pull/4335) Some editorial updates to Understanding SC 2.5.3  
  updated · PR · @momdo · 💬3 · Editorial, Bug Fixes
- [w3c/wcag#4336](https://github.com/w3c/wcag/pull/4336) Update Understanding SC 2.5.6 links  
  updated · PR · @momdo · 💬3 · Bug Fixes
- [w3c/wcag#4474](https://github.com/w3c/wcag/pull/4474) G224: fix missing close parenthesis  
  updated · PR · @momdo · 💬2 · Editorial, Techniques
- [w3c/wcag#4527](https://github.com/w3c/wcag/pull/4527) G183: fix link  
  updated · PR · @momdo · 💬2 · Techniques, Bug Fixes
- [w3c/wcag#4580](https://github.com/w3c/wcag/pull/4580) Remove "advisory techniques" mention from G54 / G160  
  updated · PR · @momdo · 💬2 · Understanding
- [w3c/wcag#5326](https://github.com/w3c/wcag/pull/5326) Update color contrast references  
  updated · PR · @patrickhlauke · 💬2
- [w3c/wcag#5403](https://github.com/w3c/wcag/pull/5403) Tweak "programmatically determined" definition example  
  updated · PR · @patrickhlauke · 💬2 · ErratumRaised, Normative
- [w3c/wcag#5437](https://github.com/w3c/wcag/pull/5437) Fix incorrectly-capitalized instances of "Website"  
  updated · PR · @kfranqueiro · 💬1 · Techniques, Bug Fixes
- [w3c/wcag#5436](https://github.com/w3c/wcag/pull/5436) Fix grammatical errors related to Success Criterion/a  
  updated · PR · @kfranqueiro · 💬1 · Techniques, Understanding, Bug Fixes
- [w3c/wcag#5411](https://github.com/w3c/wcag/pull/5411) non-text-contrast: add clarification on button indication, fix typo  
  updated · PR · @fstrr · 💬1 · 1.4.11 Non-text contrast, Substantive
- [w3c/wcag#5421](https://github.com/w3c/wcag/pull/5421) Tweak 1.4.1 Use of Color understanding note wording regarding contrast  
  updated · PR · @patrickhlauke · 💬1 · Understanding, 1.4.1 Use of Color, Substantive
- [w3c/wcag#5404](https://github.com/w3c/wcag/pull/5404) Make the example for the `role` definition feel more current/relevant  
  updated · PR · @patrickhlauke · 💬1 · ErratumRaised, Normative
- [w3c/wcag3#968](https://github.com/w3c/wcag3/issues/968) Pointer accessible name  
  opened · Issue · @alastc · 💬3 · P - Pointer accessible
  > The name "Pointer accessible" indicates to me that an interface should work with pointing devices. That wouldn't be a bad requirement, but it isn't this one, which is: > Pointer selection of elements moves the [keyboard focus](https://w3c.github.io/wcag3/guidelines/#dfn-keyboard-focus) to that element, even if the user selects an [interactive element](https://w3c.github.io/wcag3/guidelines/#dfn-in…
- [w3c/wcag3#950](https://github.com/w3c/wcag3/pull/950) conforming alternative version  
  opened · PR · @rachaelbradley · 💬3
  > An initial draft of conforming alterantive versions for review.
- [w3c/wcag3#967](https://github.com/w3c/wcag3/pull/967) authoring tool badge  
  opened · PR · @rachaelbradley · 💬1
  > Initial draft of a new section in reporting that tackles the problem: How do companies demonstrate that they have done something about user-generated content. It adds a reporting "badge" that essentially says: We've done what we can to make it possible for users to generate content, but we are not trying to claim conformance for that content. The methods for authoring tools would be things you can…
- [w3c/wcag3#966](https://github.com/w3c/wcag3/issues/966) Progress saved exception  
  opened · Issue · @alastc · 💬1 · Type: editorial, P - Progress saved
  > The current exception is: > Except when the task completion is part of a real-time event, and no alternative to the time limit is possible. That was confusing to me, would it make more sense as: > Except when no alternative to the time limit is possible, and the task completion is part of a real-time event.
- [w3c/wcag3#953](https://github.com/w3c/wcag3/pull/953) Updating Notifications Available to a recommended practice  
  opened · PR · @alastc · 💬1
  > Apologies for the mistake in the link of the [survey ](https://www.w3.org/wbs/35422/wcag3-provision-survey-04/results/#xq6)(saying "assertion"), but the document outlined this as a best-practice (now called "recommended practice"). The text is slightly updated from the document by the survey comments. ### Detailed responses **Erin Evans:** It's not clear how this assertion would be made. The draft…
- [w3c/wcag3#952](https://github.com/w3c/wcag3/pull/952) Convert AT supported to assertion  
  opened · PR · @alastc · 💬1 · Path: User control and prevent harm, P - Assistive technology supported
  > In the Sept survey there was agreement to [remove the Accessibility Supported requirement](https://www.w3.org/wbs/35422/wcag3-provision-survey-04/results/#xq1). This PR removes that requirement. The proposal was to create an assertion of a similar nature, which was [reviewed in question 7](https://www.w3.org/wbs/35422/wcag3-provision-survey-04/results/#xq3). There were several points against this …
- [w3c/wcag3#951](https://github.com/w3c/wcag3/pull/951) update reference to ISO  
  opened · PR · @fstrr · 💬1
  > - aligns with other references to ISO in the document - aligns with [WCAG 2 erratum PR](https://github.com/w3c/wcag/pull/5325)
- [w3c/wcag3#965](https://github.com/w3c/wcag3/issues/965) Order detectable scoping  
  opened · Issue · @alastc · 💬0 · P - Order detectable
  > The current text is: > Ordered content includes [programmatically determinable](https://w3c.github.io/wcag3/guidelines/#dfn-programmatically-determinable) markers that indicate the position of each item. I think this is generally a good update to Meaningful sequence, but is "ordered content" the best scoping term? The most common fail I come across for Meaningful Sequence is when there are multipl…
- [w3c/wcag3#964](https://github.com/w3c/wcag3/issues/964) Summaries available exception approach  
  opened · Issue · @alastc · 💬0 · Type: editorial, P - Summaries available
  > The current exception is: > **Except when** long-form text content continues on multiple pages/views, only the first page/view requires a summary. I'm not sure that it works to have an exception that is an "if/then" statement. (@GreggVan can that be a problem for standards, in general?) How about: > **Except when** the long-form text content continues from a previous page/view
- [w3c/wcag3#962](https://github.com/w3c/wcag3/issues/962) Consider merging the "Current step indicated" and "Current step position indicated" provisions  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - All steps listed, P - Current step indicated
  > From @Finnberrys and @andrewhick in Oct 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): @Finnberrys: > I don't see the value of having 'Current step indicated' and 'Current step position indicated'. I think these would be better merged into one. @andrewhick: > We support the provisions and think they're valuable from a government service point of view. However, we sugg…
- [w3c/wcag3#963](https://github.com/w3c/wcag3/issues/963) Clarify whether completion pages presented as steps are included in the definition of "step"  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - All steps listed
  > From @murata2makoto in Oct 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): > Definition of “step”: inconsistency between the definition and Note 2 > The revised definition defines a step as a part of the process “that the user interface presents as a distinct stage,” but Note 2 excludes completion pages. These conflict when a completion page is presented as a stage. Th…
- [w3c/wcag3#960](https://github.com/w3c/wcag3/issues/960) [EDITORIAL] Create/edit labels for new multi-step process provisions  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure
  > Update and create labels for new multi-step process provisions
- [w3c/wcag3#958](https://github.com/w3c/wcag3/issues/958) Clarify current step indication when the total number of steps is dynamic or unknown  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - Current step indicated
  > From @GreggVan in Ovt 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): > Within a multi-step process, there is a visual and programmatic indication of which step is current. > Problem: what if number of steps is not known? or changes depending on user input? Perhaps one could say you have carried out 6 of unknown number of steps but.. and if you go back I presume you wo…
- [w3c/wcag3#961](https://github.com/w3c/wcag3/issues/961) Clarify what constitutes a complete and equivalent representation of a multi-step process  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - All steps listed
  > From @GreggVan in Oct 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): > A complete list of steps in a multi-step process, or another representation that provides equivalent understanding of the process structure, is provided when appropriate to support user understanding and orientation within the process. > Problem: "complete" is not defined. > Problem: What if number…
- [w3c/wcag3#959](https://github.com/w3c/wcag3/issues/959) Clarify what constitutes the position of the current step  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - All steps listed
  > From @GreggVan in Oct 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): > The position of the current step within the multi-step process is visually and programmatically available. > Problem: this is not about what step -- but the position within a step. What does that mean? "Position within a step" is not defined. And not clear at all. Does that mean where you are on a …
- [w3c/wcag3#957](https://github.com/w3c/wcag3/issues/957) Clarify step identification, numbering, and structure in multi-step processes  
  opened · Issue · @giacomo-petri · 💬0 · Path: User orientation⹁ layout and structure, P - All steps listed
  > From @GreggVan in Oct 26 survey (https://www.w3.org/wbs/35422/wcag3-provision-survey-05/results/): > Steps in a multi-step process are identified and convey their number or structure. > Problem - this says that the STEPS must convey their number. it should be the PAGE or CONTENT or something that conveys the number or structure. > Problem - what does "the structure" of steps mean? This needs to be…
- [w3c/wcag3#956](https://github.com/w3c/wcag3/issues/956) Unnecessary steps: ending a commitment should take no more effort than starting it  
  opened · Issue · @DaleenRabe · 💬0
  > Related: Avoid deception (2.9.3); the Safety & Deception subgroup working document I propose comparing the effort to end a commitment with the effort to start it, instead of setting a fixed number of steps. A fixed baseline (one reviewer in the working document suggested about three: reach the page, activate, acknowledge) has to be defended for every kind of product, becomes a target services can …
- [w3c/wcag3#955](https://github.com/w3c/wcag3/issues/955) No artificial time limits: define "artificial" and extend the test beyond reset checks  
  opened · Issue · @daleen-rabe-lrn · 💬0
  > For the "No artificial time limits (2.9.3.2, supplemental, exploratory)" https://w3c.github.io/wcag3/informative/process-and-task-completion/avoid-deception/no-artificial-time-limits/ and related #936 ### Problem The provision has one test: check that each time limit "does not restart or reset immediately". That catches a timer that visibly loops, but not these cases: - a countdown that never rese…
- [w3c/wcag3#954](https://github.com/w3c/wcag3/issues/954) Define "meaningful location" and require consistent focus placement when an action moves or removes the focused item  
  opened · Issue · @DaleenRabe · 💬0
  > These are related but doesn't cover this issue completely: - #616 - #915 - #172 ### Problem / user need When a user moves an item from a source list to a drop target using a keyboard or assistive technology, the focused item leaves the source list and focus is lost, usually to `<body>`. Keyboard and screen reader users must then re-find their place. If focus moves to different places after differe…
- [w3c/wcag3#880](https://github.com/w3c/wcag3/pull/880) Scoping statement update  
  updated · PR · @alastc · 💬4 · Other: Introduction
- [w3c/wcag3#616](https://github.com/w3c/wcag3/issues/616) Focus placed should be a core requirement  
  updated · Issue · @ajsaucier · 💬3 · Path: Input and focus⹁ interactive components, P - Focus retained, P - Focus placed
- [w3c/wcag3#934](https://github.com/w3c/wcag3/issues/934) COGA support for "Non-verbal cues identified in transcripts"  
  updated · Issue · @julierawe · 💬1 · coga, P - Non-verbal cues identified in transcripts
- [w3c/wcag3#939](https://github.com/w3c/wcag3/pull/939) Update reporting tier definitions and structure  
  updated · PR · @alastc · 💬1
- [w3c/wcag3#936](https://github.com/w3c/wcag3/issues/936) COGA support for no artificial time limits  
  updated · Issue · @lseeman · 💬1 · coga, P - No artificial time limits
- [w3c/wcag3#931](https://github.com/w3c/wcag3/issues/931) COGA support for interactive element importance indicated  
  updated · Issue · @lseeman · 💬0 · coga, Path: Input and focus⹁ interactive components, P - Interactive element importance indicated
- [w3c/wcag2ict#1007](https://github.com/w3c/wcag2ict/pull/1007) AGWG review changes, 5 November 2026  
  merged · PR · @pday1 · 💬1
  > Changes agreed in task force meetings of last few weeks. - 1.3.6. Notes 2 & 3 to be changed. Done https://github.com/w3c/wcag2ict/issues/903 - 1.4.6 Notes changes. Done. https://github.com/w3c/wcag2ict/issues/892 - 2.1.3 Keyboard. Done. https://github.com/w3c/wcag2ict/issues/896 - 2.4.13 Focus Appearance. Done. https://github.com/w3c/wcag2ict/issues/978 - 3.1.6. Done. https://github.com/w3c/wcag2i…
- [w3c/wcag2ict#1008](https://github.com/w3c/wcag2ict/pull/1008) add vscode to git exceptions  
  merged · PR · @daniel-montalvo · 💬1
- [w3c/wcag2ict#1009](https://github.com/w3c/wcag2ict/pull/1009) AGWG updates 6 nov2026  
  opened · PR · @pday1 · 💬1
  > Changes to 1.2.6 and 2.4.10 as per consensus reached in meeting https://www.w3.org/2026/11/05-wcag2ict-minutes.html#9f25
- [w3c/wcag2ict#1006](https://github.com/w3c/wcag2ict/issues/1006) AG WG Review - tidy up  
  opened · Issue · @pday1 · 💬1
  > Misc updates to pick up from last few meetings. - [x] Update [w3c/wcag2ict#1000](https://urldefense.com/v3/__https://github.com/w3c/wcag2ict/issues/1000__;!!D5WlZnHMtQ!RMX1FWhdGItJLCBiBa05unsSVhi35vSpA7gFx8W390-WvmEwVq9dMbidRTVkS_I1ZMx-zul1Sq_R3S2YfAJzGsdKnw0$) to PR to say "One way to meet the SC would be a help mechanism that provides pronunciation of words or phrases". This is in 3.1.6 Pronunci…
- [w3c/wcag2ict#892](https://github.com/w3c/wcag2ict/issues/892) AG WG Review: 1.4.6 Contrast (Enhanced) (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬9 · Please Review
- [w3c/wcag2ict#1000](https://github.com/w3c/wcag2ict/issues/1000) AG WG Review: 3.1.6 Pronunciation (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @maryjom · 💬8 · Editorial, Please Review
- [w3c/wcag2ict#903](https://github.com/w3c/wcag2ict/issues/903) AG WG Review: 1.3.6 Identify Purpose (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬8 · Please Review
- [w3c/wcag2ict#896](https://github.com/w3c/wcag2ict/issues/896) AG WG Review: 2.1.3 Keyboard (No Exception) (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬7 · Please Review
- [w3c/wcag2ict#917](https://github.com/w3c/wcag2ict/issues/917) AG WG Review: 2.4.10 Section Headings (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬6 · Please Review
- [w3c/wcag2ict#978](https://github.com/w3c/wcag2ict/issues/978) AG WG Review: 2.4.13 Focus Appearance (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬6 · Please Review
- [w3c/wcag2ict#909](https://github.com/w3c/wcag2ict/issues/909) AG WG Review: 2.2.6 Timeouts (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬5 · Please Review
- [w3c/wcag2ict#944](https://github.com/w3c/wcag2ict/issues/944) AG WG Review: 3.1.5 Reading Level (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬4 · Please Review
- [w3c/wcag2ict#899](https://github.com/w3c/wcag2ict/issues/899) AG WG Review: 2.2.5 Re-authenticating (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬4 · Please Review
- [w3c/wcag2ict#1003](https://github.com/w3c/wcag2ict/issues/1003) 1.2.6 Sign Language (Prerecorded): the comment should acknowledge Deaf signers  
  updated · Issue · @mitchellevan · 💬3
- [w3c/wcag2ict#953](https://github.com/w3c/wcag2ict/issues/953) AG WG Review: 3.3.5 Help (Level AAA) WCAG2ICT Guidance  
  updated · Issue · @pday1 · 💬2 · Please Review
- [act-rules/act-rules.github.io#2400](https://github.com/act-rules/act-rules.github.io/issues/2400) Migrate ACT rules to use ARIA 1.3  
  updated · Issue · @WilcoFiers · 💬12 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2185](https://github.com/act-rules/act-rules.github.io/pull/2185) Boundary / Verbose examples  
  updated · PR · @Jym77 · 💬7 · Should we proceed?
- [act-rules/act-rules.github.io#2425](https://github.com/act-rules/act-rules.github.io/pull/2425) ACT 2.4.6 Heading descriptive rule update  
  updated · PR · @grifare · 💬6
- [act-rules/act-rules.github.io#1814](https://github.com/act-rules/act-rules.github.io/pull/1814) Bump minimist from 1.2.5 to 1.2.6  
  updated · PR · @dependabot[bot] · 💬5 · dependencies
- [act-rules/act-rules.github.io#2279](https://github.com/act-rules/act-rules.github.io/pull/2279) "Target Size Enhanced" - atomic rule  
  updated · PR · @Jym77 · 💬4 · Rule, help wanted
- [act-rules/act-rules.github.io#2416](https://github.com/act-rules/act-rules.github.io/issues/2416) ACT is invited to thoroughly review WAI-ARIA 1.3  
  updated · Issue · @daniel-montalvo · 💬3 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2466](https://github.com/act-rules/act-rules.github.io/pull/2466) Update role-required-states-and-properties per ARIA 1.3  
  updated · PR · @shunguoy · 💬3 · Rule, WAI-ARIA 1.3
- [act-rules/act-rules.github.io#2413](https://github.com/act-rules/act-rules.github.io/pull/2413) [kb1m8s] Failed example 5 does not fail the rule  
  updated · PR · @giacomo-petri · 💬2 · Rule Update, Review Call 1 week
- [act-rules/act-rules.github.io#1830](https://github.com/act-rules/act-rules.github.io/pull/1830) Bump moment from 2.29.1 to 2.29.2  
  updated · PR · @dependabot[bot] · 💬2 · dependencies
- [act-rules/act-rules.github.io#2447](https://github.com/act-rules/act-rules.github.io/pull/2447) Create text-cutoff-reflow-lf4ym8  
  updated · PR · @WilcoFiers · 💬2 · Rule
- [act-rules/act-rules.github.io#2445](https://github.com/act-rules/act-rules.github.io/pull/2445) Create content-present-reflow-sc9kkf  
  updated · PR · @WilcoFiers · 💬2 · Rule
- [act-rules/act-rules.github.io#2450](https://github.com/act-rules/act-rules.github.io/pull/2450) [rule]update to Aria 1.3: ARIA allowed accessibility child roles  
  updated · PR · @shunguoy · 💬1 · WAI-ARIA 1.3
- [act-rules/act-rules.github.io#1983](https://github.com/act-rules/act-rules.github.io/pull/1983) Bump decode-uri-component from 0.2.0 to 0.2.2  
  updated · PR · @dependabot[bot] · 💬1 · dependencies
- [act-rules/act-rules.github.io#1795](https://github.com/act-rules/act-rules.github.io/pull/1795) Bump ajv from 6.12.0 to 6.12.6  
  updated · PR · @dependabot[bot] · 💬1 · dependencies
- [act-rules/act-rules.github.io#2455](https://github.com/act-rules/act-rules.github.io/pull/2455) Update rule ff89c9 (AKA the "context role rule" AKA the "parent role rule") to ARIA 1.3   
  updated · PR · @dan-tripp-siteimprove · 💬0 · WAI-ARIA 1.3

### ARIA WG

- [w3c/aria#2972](https://github.com/w3c/aria/pull/2972) Editorial: Fix whatwg spec references  
  merged · PR · @daniel-montalvo · 💬2 · spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2972--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2972--wai-aria.netlify.app%2Findex.html)
- [w3c/aria#2968](https://github.com/w3c/aria/pull/2968) Chore: Fix prettier error  
  merged · PR · @daniel-montalvo · 💬2 · spec:core-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-2968--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2968--wai-aria.netlify.app%2Fcore-aam%2Findex.html)
- [w3c/aria#2957](https://github.com/w3c/aria/pull/2957) Chore: Fix accname reference  
  merged · PR · @daniel-montalvo · 💬2 · spec:core-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-2957--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2957--wai-aria.netlify.app%2Fcore-aam%2Findex.html) I think the intent here was to reference to the accn…
- [w3c/aria#2967](https://github.com/w3c/aria/pull/2967) Editorial: blow -> below  
  merged · PR · @daniel-montalvo · 💬2 · editorial
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2967--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2967--wai-aria.netlify.app%2Findex.html)
- [w3c/aria#2964](https://github.com/w3c/aria/pull/2964) Chore: Update accname change log  
  merged · PR · @daniel-montalvo · 💬2 · spec:accname
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [accname preview](https://deploy-preview-2964--wai-aria.netlify.app/accname/index.html) &mdash; [accname diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faccname%2F&doc2=https%3A%2F%2Fdeploy-preview-2964--wai-aria.netlify.app%2Faccname%2Findex.html)
- [w3c/aria#2958](https://github.com/w3c/aria/pull/2958) Editorial: updates to intro sections  
  opened · PR · @daniel-montalvo · 💬5 · editorial, spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2958--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2958--wai-aria.netlify.app%2Findex.html) As a new policy within WAI to have intro, abstract, and status of this document revi…
- [w3c/aria#2959](https://github.com/w3c/aria/pull/2959) Editorial: Improve clarity and structure of "Rich Internet Application Accessibility" section  
  opened · PR · @tamsinewing555 · 💬4 · spec:aria
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2959--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2959--wai-aria.netlify.app%2Findex.html) Restructure and clarify the "Rich Internet Application Accessibility" section to imp…
- [w3c/aria#2963](https://github.com/w3c/aria/pull/2963) Editorial: Sentence case for core-aam  
  opened · PR · @daniel-montalvo · 💬4 · spec:core-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-2963--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2963--wai-aria.netlify.app%2Fcore-aam%2Findex.html) Relates to #2962
- [w3c/aria#2965](https://github.com/w3c/aria/pull/2965) Prohibit aria-checked and aria-selected from both being used on option  
  opened · PR · @spectranaut · 💬2 · spec:core-aam, spec:aria, needs ACT review
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [core-aam preview](https://deploy-preview-2965--wai-aria.netlify.app/core-aam/index.html) &mdash; [core-aam diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Fcore-aam%2F&doc2=https%3A%2F%2Fdeploy-preview-2965--wai-aria.netlify.app%2Fcore-aam%2Findex.html) - [ARIA preview](https://deploy-preview-2965--wai-ar…
- [w3c/aria#2970](https://github.com/w3c/aria/pull/2970) Chore: Try removing spec-based biblios and update common biblio  
  opened · PR · @daniel-montalvo · 💬2 · spec:html-aam, spec:svg-aam, spec:css-aam
  > 🚀 **Netlify Preview**: 🔄 **this PR updates the following specs**: - [ARIA preview](https://deploy-preview-2970--wai-aria.netlify.app/index.html) &mdash; [ARIA diff](https://services.w3.org/htmldiff?doc1=https%3A%2F%2Fw3c.github.io%2Faria%2F&doc2=https%3A%2F%2Fdeploy-preview-2970--wai-aria.netlify.app%2Findex.html) - [svg-aam preview](https://deploy-preview-2970--wai-aria.netlify.app/svg-aam/index.…
- [w3c/aria#2966](https://github.com/w3c/aria/issues/2966) ACT review: Further clarify `generic` inclusion/exclusion in accessibility tree  
  opened · Issue · @shunguoy · 💬2 · needs ACT review
  > # Describe your concern In the [current draft](https://w3c.github.io/aria/), multiple sections mention `generic` as if they should or should not be in accessibility tree: 1. The [generic role definition](https://w3c.github.io/aria/#generic) implies a `generic` element is exposed in accessibility tree if it has any permitted accessibility attribute: > unlike elements with role presentation, user ag…
- [w3c/aria#2979](https://github.com/w3c/aria/pull/2979) Correct the aria-activedescendant value type in the correspondence table  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Change the `aria-activedescendant` row in the ARIA Attribute Correspondence table to `ID reference` to match the property's definition.
- [w3c/aria#2978](https://github.com/w3c/aria/pull/2978) Fix the closing tag in the braille role description example  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Replace `</div>` with `</article>` to match the opening tag in the second `aria-brailleroledescription` example.
- [w3c/aria#2977](https://github.com/w3c/aria/pull/2977) Correct the aria-busy removal comment in the IDL example  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Correct the example comment to say that removing `aria-busy` makes `el.ariaBusy` return `null`.
- [w3c/aria#2976](https://github.com/w3c/aria/pull/2976) Include the minimum in aria-valuenow midpoint fallbacks  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Add `aria-valuemin` to the `aria-valuenow` midpoint fallback for scrollbars, focusable separators, and sliders. For bounds of 10 and 20, this gives 15.
- [w3c/aria#2975](https://github.com/w3c/aria/pull/2975) Correct the completeness condition for implicit aria-setsize  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Clarify that authors must set `aria-setsize` when only part of the set is present. The user agent needs the full set to infer its size.
- [w3c/aria#2974](https://github.com/w3c/aria/pull/2974) Describe the content change in the aria-errormessage example  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Update the `aria-errormessage` example introduction to describe the text added to the alert.
- [w3c/aria#2973](https://github.com/w3c/aria/pull/2973) Remove the live-region-only restriction from the aria-errormessage note  
  opened · PR · @JinDX · 💬1 · spec:aria
  > Remove the live-region-only claim from the `aria-errormessage` note because roles such as `textbox` also support the property.
- [w3c/aria#2971](https://github.com/w3c/aria/issues/2971) aria.js: support IDL changes  
  opened · Issue · @pkra · 💬0 · editorial
  > Follow up to discussions around #2922. We may want or need to adjust aria.js in the process of replacing states&properties with (IDL) attributes.
- [w3c/aria#2969](https://github.com/w3c/aria/issues/2969) Refine language on presentational role conflict resolution  
  opened · Issue · @pkra · 💬0 · editorial
  > > This is great! It's so simple now, I wonder if we can take it further > > If an element with role `none` is focusable or has global attributes, then user agents MUST expose the element must as follows: > > - If the implicit role of the element has a Required Accessibility Parent Role and the element's required accessibility parent has a none or presentation role, user agents MUST NOT expose the …
- [w3c/aria#2961](https://github.com/w3c/aria/issues/2961) Fix preview script so that it picks up right diff for stacked PRs  
  opened · Issue · @daniel-montalvo · 💬0 · github_actions
  > If we plan on using stacked PRs we need for the preview diffs to get the previous chained PR as the source, for a more comprehensible diff. It does not really help to compare the top-stacked PR with the Editor's Draft.
- [w3c/aria#2962](https://github.com/w3c/aria/issues/2962) Change title case to sentence case  
  opened · Issue · @daniel-montalvo · 💬0
  > For background, see https://github.com/w3c/aria/pull/2958#issuecomment-6591382660. I propose: - [ ] Tackle main ARIA spec in #2958 - [ ] Tackle rest of specs as we approach publication (Core-AAM is the immediate that comes to mind and I've already seen that it is inconsistent)
- [w3c/aria#2691](https://github.com/w3c/aria/issues/2691) aria-actions: handling focus when actions are synthetically triggered  
  closed · Issue · @smhigley · 💬54 · ARIA 1.3
- [w3c/aria#2942](https://github.com/w3c/aria/pull/2942) Editorial: clarify "list" as "list of roles" in Allowed Accessibility Child roles  
  closed · PR · @jnurthen · 💬3 · spec:aria
- [w3c/aria#2941](https://github.com/w3c/aria/pull/2941) Chore: Try wpt referencing from within respec  
  closed · PR · @daniel-montalvo · 💬2 · spec:html-aam
- [w3c/aria#2898](https://github.com/w3c/aria/issues/2898) Re: privacy review and privacy considerations  
  closed · Issue · @sandandsnow · 💬2 · privacy-tracker
- [w3c/aria#2303](https://github.com/w3c/aria/issues/2303) 9.3 Presentational Roles Conflict Resolution does not consider custom element use cases  
  updated · Issue · @aleventhal · 💬31
- [w3c/aria#1044](https://github.com/w3c/aria/issues/1044) Create property for repeated content  
  updated · Issue · @joanmarie · 💬20
- [w3c/aria#2841](https://github.com/w3c/aria/issues/2841) Filtering a listbox with a text field (filterable select)  
  updated · Issue · @josepharhar · 💬19 · F2F
- [w3c/aria#2237](https://github.com/w3c/aria/pull/2237) Presentational Roles Conflict Resolution - global WAI-ARIA states or properties on inherited presentational roles  
  updated · PR · @giacomo-petri · 💬17 · Agenda, User Agent Tests, spec:aria
- [w3c/aria#2036](https://github.com/w3c/aria/issues/2036) Interactive Lists  
  updated · Issue · @MarioBatusic · 💬13 · F2F, feature
- [w3c/aria#2863](https://github.com/w3c/aria/pull/2863) Update a no href to map to link role  
  updated · PR · @lolaodelola · 💬11 · Agenda, spec:html-aam
- [w3c/aria#2223](https://github.com/w3c/aria/pull/2223) [html-aam PR 395] add validity IDL  
  updated · PR · @pkra · 💬10 · spec:html-aam
- [w3c/aria#2929](https://github.com/w3c/aria/pull/2929) clarification: text nodes and allowed accessibility child roles  
  updated · PR · @pkra · 💬10 · Agenda, clarification, spec:aria, needs ACT review
- [w3c/aria#2930](https://github.com/w3c/aria/issues/2930) Clarify "Allowed Accessibility Child Roles"  
  updated · Issue · @gsnedders · 💬10 · Agenda
- [w3c/aria#2862](https://github.com/w3c/aria/pull/2862) Editorial: I18n considerations for translatable attributes  
  updated · PR · @daniel-montalvo · 💬10 · editorial, Agenda, i18n-needs-resolution, spec:aria
- [w3c/aria#2914](https://github.com/w3c/aria/pull/2914) Editorial: Security considerations (from 2869)  
  updated · PR · @daniel-montalvo · 💬9 · Agenda, spec:aria
- [w3c/aria#2800](https://github.com/w3c/aria/pull/2800) Core-AAM: Add Computed Accessibility Properties section  
  updated · PR · @spectranaut · 💬9 · spec:core-aam
- [w3c/aria#2748](https://github.com/w3c/aria/issues/2748) gathering ideas for browser dev tools improvements and what to do about them  
  updated · Issue · @pkra · 💬9
- [w3c/aria#2869](https://github.com/w3c/aria/pull/2869) Editorial: ARIA Notify intro and i18n example  
  updated · PR · @daniel-montalvo · 💬6 · spec:aria
- [w3c/aria#2501](https://github.com/w3c/aria/issues/2501) continue aria.js work  
  updated · Issue · @pkra · 💬6 · editorial
- [w3c/aria#2782](https://github.com/w3c/aria/issues/2782) Draft menu-element accessibility proposal  
  updated · Issue · @davidsgrogan · 💬6 · F2F
- [w3c/aria#2916](https://github.com/w3c/aria/issues/2916) What should "supported" be in ACD?  
  updated · Issue · @lolaodelola · 💬6 · F2F
- [w3c/aria#1393](https://github.com/w3c/aria/issues/1393) Editorial: most instances of "States" and Properties" should be changed to "Attribute(s)"  
  updated · Issue · @cookiecrook · 💬5 · editorial
- [w3c/aria#2922](https://github.com/w3c/aria/issues/2922) Advancing ARIA IDL  
  updated · Issue · @rahimabdi · 💬5 · F2FCandidate
- [w3c/aria#2876](https://github.com/w3c/aria/issues/2876) Intro to using AI tools for ARIA contributors  
  updated · Issue · @jnurthen · 💬5 · F2F
- [w3c/aria#2861](https://github.com/w3c/aria/issues/2861) Security Horizontal Review  
  updated · Issue · @simoneonofri · 💬5 · security-needs-resolution
- [w3c/aria#2838](https://github.com/w3c/aria/pull/2838) Clarify case-insensitive treatment of ARIA roles  
  updated · PR · @rahimabdi · 💬4 · Agenda, clarification, spec:aria, needs ACT review
- [w3c/aria#2915](https://github.com/w3c/aria/issues/2915) Introduction to AT Driver  
  updated · Issue · @jugglinmike · 💬4 · F2F
- [w3c/aria#2818](https://github.com/w3c/aria/pull/2818) Add mappings for CSS display property.  
  updated · PR · @jcsteh · 💬4 · spec:css-aam
- [w3c/aria#2617](https://github.com/w3c/aria/pull/2617) Add interestfor attribute related mappings  
  updated · PR · @mfreed7 · 💬4 · spec:html-aam
- [w3c/aria#2860](https://github.com/w3c/aria/pull/2860) CORE-AAM: Require ariaNotify announcements to be translated when the page is auto-translated  
  updated · PR · @cookiecrook · 💬3 · ARIA 1.3, i18n-needs-resolution, 1.3-Blocking, spec:core-aam
- [w3c/aria#2956](https://github.com/w3c/aria/issues/2956) Improving mappings for multi-select dropdowns  
  updated · Issue · @josepharhar · 💬3 · Agenda
- [w3c/aria#2879](https://github.com/w3c/aria/pull/2879) Editorial: Add ids for security and privacy considerations  
  updated · PR · @daniel-montalvo · 💬3 · spec:core-aam, spec:aria, spec:html-aam, spec:dpub-aria, spec:dpub-aam
- [w3c/aria#2909](https://github.com/w3c/aria/pull/2909) Adjust repo names and ED URLs in ReSpec config  
  updated · PR · @tidoust · 💬3 · spec:core-aam, spec:html-aam, spec:accname, spec:mathml-aam, spec:dpub-aria
- [w3c/aria#2917](https://github.com/w3c/aria/pull/2917) Chore: [Accname] Resolve ambiguity in "role" references  
  updated · PR · @daniel-montalvo · 💬3 · editorial, spec:accname
- [w3c/aria#2928](https://github.com/w3c/aria/pull/2928) Chore: Enable stricter tooling -- enable respec validator and some specprod validators  
  updated · PR · @daniel-montalvo · 💬3
- [w3c/aria#2903](https://github.com/w3c/aria/issues/2903) F2F: WPT Accessibility Updates Session in the ARIA WG TPAC schedule  
  updated · Issue · @cookiecrook · 💬3 · F2F
- [w3c/aria#2950](https://github.com/w3c/aria/pull/2950) Addition: fix the long-standing gap of how th scope=rowgroup should be mapped to align with HTML semantics  
  updated · PR · @scottaohara · 💬2 · spec:html-aam
- [w3c/aria#2878](https://github.com/w3c/aria/pull/2878) Editorial: Adds ids to existing security and privacy sections  
  updated · PR · @daniel-montalvo · 💬2 · editorial, spec:core-aam, spec:aria, spec:html-aam, spec:dpub-aria
- [w3c/aria#2932](https://github.com/w3c/aria/pull/2932) Chore: Removes obsolete call in ariaChild.js  
  updated · PR · @daniel-montalvo · 💬2
- [w3c/aria#2935](https://github.com/w3c/aria/pull/2935) Chore: Remove duplicate  
  updated · PR · @daniel-montalvo · 💬2
- [w3c/aria#2949](https://github.com/w3c/aria/pull/2949) Editorial: Aria 1.2 notes cleanup  
  updated · PR · @daniel-montalvo · 💬2 · editorial, spec:aria
- [w3c/aria#2939](https://github.com/w3c/aria/issues/2939) too many uses of "list" in 5.2.6  
  updated · Issue · @pkra · 💬2 · editorial
- [w3c/aria#2886](https://github.com/w3c/aria/issues/2886) WG process updates to combine "evergreen approach" with wide and AC review  
  updated · Issue · @daniel-montalvo · 💬2 · F2F
- [w3c/aria#2944](https://github.com/w3c/aria/issues/2944) Artifact positional semantics  
  updated · Issue · @DuffJohnson · 💬2 · Agenda
- [w3c/aria#2943](https://github.com/w3c/aria/issues/2943) Title content (not metadata)  
  updated · Issue · @DuffJohnson · 💬2 · spec:pdf-aam
- [w3c/aria#2954](https://github.com/w3c/aria/pull/2954) EditableText interface should be present regardless of aria-readonly  
  updated · PR · @eeejay · 💬1 · spec:core-aam
- [w3c/aria#2952](https://github.com/w3c/aria/issues/2952) Mappings for multi-select listboxes  
  updated · Issue · @josepharhar · 💬1
- [w3c/aria#2812](https://github.com/w3c/aria/issues/2812) WAI-aria 1.3 wide review 2026-06-04  
  updated · Issue · @daniel-montalvo · 💬0 · process
- [w3c/aria-practices#3477](https://github.com/w3c/aria-practices/pull/3477) Slider Examples: Move the thumb on pointer down when the rail is pressed  
  opened · PR · @Ritesh7202 · 💬0
  > Resolves #2446 The color viewer and rating sliders only moved the thumb once the pointer moved or was released, and the temperature and seek sliders only moved it on the click event after release. This made it impossible to cancel a press on the rail and was inconsistent with the native range input. Pressing the rail now moves the thumb to the pointer position immediately and keeps tracking the po…
- [w3c/aria-practices#3466](https://github.com/w3c/aria-practices/issues/3466) IP BASED REPLY  
  closed · Issue · @Amy34831 · 💬1
- [w3c/aria-practices#3478](https://github.com/w3c/aria-practices/pull/3478) Test  
  closed · PR · @remibetin · 💬0
- [w3c/aria-practices#3462](https://github.com/w3c/aria-practices/pull/3462) [Draft] Update workflows  
  updated · PR · @remibetin · 💬3
- [w3c/aria-practices#2446](https://github.com/w3c/aria-practices/issues/2446) Color Viewer and Rating Slider examples: Thumb should move on down event when rail is clicked  
  updated · Issue · @JAWS-test · 💬3 · bug, help wanted, Example Page, Feedback, good first issue
- [w3c/aria-practices#3090](https://github.com/w3c/aria-practices/issues/3090) odyhpicc@gmail.com  
  updated · Issue · @Magkoohp · 💬1 · invalid
- [w3c/core-aam#270](https://github.com/w3c/core-aam/issues/270) aria-checked on option: how to expose in AX API?  
  updated · Issue · @spectranaut · 💬8
- [w3c/core-aam#273](https://github.com/w3c/core-aam/issues/273) Do we need to add a place for IDL attribute value in *-aam tables  
  updated · Issue · @cookiecrook · 💬1 · agenda
- [w3c/core-aam#274](https://github.com/w3c/core-aam/issues/274) Since it's no longer `code`, these terms should be marked up and styled explicitly so it's clear "computed role" is always the term, not "computed **role**" for example.  
  updated · Issue · @cookiecrook · 💬1
- [w3c/html-aam#621](https://github.com/w3c/html-aam/issues/621) <style> and the CSS-AAM  
  closed · Issue · @kyraseevers · 💬2
- [w3c/html-aam#598](https://github.com/w3c/html-aam/issues/598) posinset/setsize for radiogroups  
  updated · Issue · @slender789 · 💬18 · deep-dive, Agenda
- [w3c/html-aam#122](https://github.com/w3c/html-aam/issues/122) 'Use WAI-ARIA mapping' is not descriptive  
  updated · Issue · @asurkov · 💬7 · editorial, spec chore, Clarification
- [w3c/html-aam#620](https://github.com/w3c/html-aam/issues/620) Add AXRoleDescription mapping for <output>  
  updated · Issue · @neet · 💬0 · Agenda
- [w3c/svg-aam#57](https://github.com/w3c/svg-aam/issues/57) accname section language out of sync with accname  
  opened · Issue · @pkra · 💬1
  > Just to copy this here from https://github.com/w3c/svgwg/issues/867#issuecomment-6520792041 > More generally, [SVG-AAM 7.1](https://w3c.github.io/aria/svg-aam/#mapping_additional_nd) seems out of sync with accname, e.g. linking to "Step 2D" [accname](https://w3c.github.io/aria/accname/#step2D). There's probably much more to clean up (see the SVG issue).
- [w3c/html-aria#616](https://github.com/w3c/html-aria/issues/616) Could (some) role & attribute allowances be enforced by UAs?  
  opened · Issue · @pkra · 💬1
  > Seeing a button with role `generic` made me realize that the allowances are only an author MUST. The only user agent MUST in html-aria is the one about conflict resolution for html vs ARIA attributes. Could we have a stronger requirement for UAs to enforce role&attribute allowances or has that ship sailed?

### APA / 水平レビュー

- [w3c/a11y-request#185](https://github.com/w3c/a11y-request/issues/185) [wg/audio] [Audio] Group Charter  
  closed · Issue · @w3cbot · 💬3 · charter
- [w3c/a11y-request#165](https://github.com/w3c/a11y-request/issues/165) wai-aria-1.3 2026-06-04  
  updated · Issue · @daniel-montalvo · 💬3 · SR, WD, REVIEW REQUESTED, s:wai-aria-1.3
- [w3c/a11y-request#171](https://github.com/w3c/a11y-request/issues/171) Recognized Entities v1.0 2026-07-26 > 2026-10-12  
  updated · Issue · @msporny · 💬2 · LC, REVIEW REQUESTED, s:vc-recognized-entities-1.0
- [w3c/adapt#240](https://github.com/w3c/adapt/issues/240) Could we build symbolic annotations with existing Web standards?  
  updated · Issue · @DuncanMacWeb · 💬61 · i18n-tracker, Symbols
- [w3c/csswg-drafts#14477](https://github.com/w3c/csswg-drafts/issues/14477) [css-fonts][mediaqueries-5] Add prefers-bold-text user preference media feature  
  closed · Issue · @gregoryd · 💬15 · mediaqueries-5, Needs Edits, a11y-tracker, Needs Testcase (WPT), css-fonts-5
- [w3c/csswg-drafts#5038](https://github.com/w3c/csswg-drafts/issues/5038) [css-color-adjust] Properties to control backplates?  
  updated · Issue · @chrishtr · 💬6 · Agenda+, a11y-tracker, css-color-adjust-1, css-color-adjust-2
- [w3c/csswg-drafts#7553](https://github.com/w3c/csswg-drafts/issues/7553) [css-color-6] Meta-issue: `contrast-color()` issues  
  updated · Issue · @LeaVerou · 💬6 · a11y-tracker, meta, css-color-6

### WHATWG

- [whatwg/html#13190](https://github.com/whatwg/html/pull/13190) Fix <dfn for> values on popovertarget and command attributes  
  merged · PR · @myakura · 💬0
  > - [ ] At least two implementers are interested (and none opposed): * … * … - [ ] [Tests](https://github.com/web-platform-tests/wpt) are written and can be reviewed and commented upon at: * … - [ ] [Implementation bugs](https://github.com/whatwg/meta/blob/main/MAINTAINERS.md#handling-pull-requests) are filed: * Chromium: … * Gecko: … * WebKit: … * Deno (only for timers, structured clone, base64 uti…
- [whatwg/html#13187](https://github.com/whatwg/html/pull/13187) Define inert as an html-global attribute  
  merged · PR · @myakura · 💬0
  > inert is a global attribute, but its <dfn> lacked element-attr for="html-global". - [ ] At least two implementers are interested (and none opposed): * … * … - [ ] [Tests](https://github.com/web-platform-tests/wpt) are written and can be reviewed and commented upon at: * … - [ ] [Implementation bugs](https://github.com/whatwg/meta/blob/main/MAINTAINERS.md#handling-pull-requests) are filed: * Chromi…
- [whatwg/html#13163](https://github.com/whatwg/html/pull/13163) Handle null node navigables in the has focus steps  
  merged · PR · @domenic · 💬0 · topic: focus
  > Return false from the has focus steps before accessing the top-level traversable when the target document's node navigable is null. This covers documents created by document.implementation.createHTMLDocument() and matches existing browser behavior. - [x] At least two implementers are interested (and none opposed): matches existing Chromium, Gecko, and WebKit behavior. - [x] [Tests](https://github.…
- [whatwg/html#13206](https://github.com/whatwg/html/issues/13206) "Respond to base URL changes" uses undefined variable element  
  opened · Issue · @zcorpan · 💬0
  > ### What is the issue with the HTML Standard? [Respond to base URL changes](https://html.spec.whatwg.org/multipage/urls-and-fetching.html#respond-to-base-url-changes) iterates over _descendant_, but the inner steps use _element_, which isn't defined there: > For each _descendant_ of _document_'s shadow-including descendants: > > 1. If _descendant_ is a `script` element whose result is a speculatio…
- [whatwg/html#13197](https://github.com/whatwg/html/pull/13197) Update show the picker algorithm for WebDriver BiDi file dialog behavior  
  opened · PR · @sweetFish8 · 💬0
  > Update the `show the picker, if applicable` algorithm for `<input type="file">` to pass `element's node navigable` to `WebDriver BiDi file dialog opened` and handle the returned `file dialog behavior struct` (`accepted` and `paths`) defined in https://github.com/w3c/webdriver-bidi/pull/1193. - [ ] At least two implementers are interested (and none opposed): * [Chromium](https://github.com/w3c/webd…
- [whatwg/html#2272](https://github.com/whatwg/html/issues/2272) Disallow interactive content in <summary>  
  updated · Issue · @zcorpan · 💬41 · document conformance, accessibility, a11y-tracker
- [whatwg/html#12590](https://github.com/whatwg/html/pull/12590) [draft] Spell check custom dictionary  
  updated · PR · @bkardell · 💬8 · addition/proposal, needs implementer interest, i18n-tracker, needs tests, a11y-tracker
- [whatwg/html#13159](https://github.com/whatwg/html/issues/13159) Should focused elements which become disabled lose focus?  
  updated · Issue · @josepharhar · 💬7 · accessibility, topic: focus, a11y-tracker
- [whatwg/html#13050](https://github.com/whatwg/html/pull/13050) Add the focusreset event  
  updated · PR · @noamr · 💬7
- [whatwg/html#13170](https://github.com/whatwg/html/pull/13170) Allow focused elements to retain focus when setting disabled attribute.  
  updated · PR · @keithamus · 💬1

### ブラウザ / AT

- [web-platform-tests/interop-accessibility#259](https://github.com/web-platform-tests/interop-accessibility/issues/259) Discuss whether ReferenceTarget Focus Area proposal needs the new test types  
  opened · Issue · @cookiecrook · 💬1 · Agenda+
  > Discuss whether ReferenceTarget Focus Area proposal for Interop 2027 needs additional test types, like the new aamtests or get accessibility properties - https://github.com/web-platform-tests/interop/issues/1333
- [web-platform-tests/interop-accessibility#261](https://github.com/web-platform-tests/interop-accessibility/issues/261) Try to reconcile the two different tentative versions of role_none_conflict_resolution.  
  opened · Issue · @cookiecrook · 💬0
  > It's unclear why there are two different tentative versions of role_none_conflict_resolution in /wai-aria/role/ - role_none_conflict_resolution_spec_ambiguities.tentative.html - role_none_conflict_resolution.html - role_none_conflict_resolution.tentative.html Let's reconcile them.
- [web-platform-tests/interop-accessibility#260](https://github.com/web-platform-tests/interop-accessibility/issues/260) Investigation: Can we add logging tests for normative Error, Warning, Log, and Debug statements in ARIA or other accessibility specs?  
  opened · Issue · @cookiecrook · 💬0 · 2027-investigation-candidate
  > Investigation: Can we add logging tests for normative Error, Warning, Log, and Debug statements in ARIA or other accessibility specs? > [ARIA §3.4 Conformance Checkers](https://w3c.github.io/aria/#conformance_checkers). Any application or script verifying document conformance or validity SHOULD include a test for all of the normative author requirements in this specification. If testing for a give…
- [web-platform-tests/interop-accessibility#258](https://github.com/web-platform-tests/interop-accessibility/issues/258) WebDriver accessibilty node end points: link back to Element?  
  opened · Issue · @spectranaut · 💬0
  > See the discussion here: https://github.com/w3c/webdriver/pull/1960#pullrequestreview-4527111313 We talked about, as future work, adding the Element ID to the computed accessibility properties bag when there is an element for that accessible node.
- [web-platform-tests/interop-accessibility#257](https://github.com/web-platform-tests/interop-accessibility/issues/257) `aamtest`: Get runs of all platform/browser pairs in the CI  
  opened · Issue · @spectranaut · 💬0
  > We will want to discuss this at a WPT meeting, eventually. Maybe this can be part of 2027 plan.
- [web-platform-tests/interop-accessibility#243](https://github.com/web-platform-tests/interop-accessibility/issues/243) Verify overflow-* and line-clamp don't clip essential content from the accessibility tree  
  updated · Issue · @cookiecrook · 💬2
- [web-platform-tests/interop-accessibility#237](https://github.com/web-platform-tests/interop-accessibility/issues/237) Discuss how aria-description, aria-describedby, and related host language features should be exposed, and what spec they land in  
  updated · Issue · @cookiecrook · 💬1 · Agenda+
- [web-platform-tests/interop-accessibility#255](https://github.com/web-platform-tests/interop-accessibility/issues/255) `aamtest`: How to test HTML-AAM concepts that map to Core-AAM?  
  updated · Issue · @spectranaut · 💬1 · aamtest
- [web-platform-tests/interop-accessibility#249](https://github.com/web-platform-tests/interop-accessibility/issues/249) Meeting: November 4, 2026, @ 9 AM PST  
  updated · Issue · @cookiecrook · 💬0

## 2. 議事録

- 2026-11-02 COGA TF: https://www.w3.org/2026/11/02-coga-minutes.html
- 2026-11-03 AGWG: https://www.w3.org/2026/11/03-ag-minutes.html
- 2026-11-04 ARIA-AT CG: https://www.w3.org/2026/11/04-aria-at-minutes.html
- 2026-11-05 ARIA WG: https://www.w3.org/2026/11/05-aria-minutes.html

## 3. フィード

(なし)

## 4. リリース

- [nvaccess/nvda release-2026.3.1rc1](https://github.com/nvaccess/nvda/releases/tag/release-2026.3.1rc1) (pre) (2026-11-03)  
  * Highlights can be found in the [release blog post](https://www.nvaccess.org/post/nvda-2026-3-1rc1/). * [VirusTotal scan results](https://www.virustotal.com/gui/file-analysis/YzQ5YzQwMGIyMmNjMjU2ODRmYzgwZjAzYTExOTI5MjI6MTc5Mzc0OTI0NQ==/detection) * SHA256 sum: `25761ace59812a5d60cc7282cca253c78d929
- [oxc-project/oxc oxlint_v1.92.0](https://github.com/oxc-project/oxc/releases/tag/oxlint_v1.92.0) (2026-11-06)  
  - 8d24c26 linter/jsx-a11y/aria-role: Allow role={undefined} (#28804) (Abhay Godavarthy)
- [GoogleChrome/modern-web-guidance v0.0.197](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v0.0.197) (2026-11-02)  
  * Introduced a new guide for **[content-first-noise-reduction](https://github.com/GoogleChrome/modern-web-guidance/blob/v0.0.197/skills/modern-web-guidance/guides/user-experience/content-first-noise-reduction.md)** detailing techniques to eliminate visual clutter, reduce intrusive interface distract

## 5. 新規リポジトリ

- [starman-tech/mousepods](https://github.com/starman-tech/mousepods) ★278 Python — Your AirPods are a mouse: AirPods 3 head tracking on Linux, and the first public documentation of Apple RemoteHID (HID over AACP)  
  topics: aacp, accessibility, airpods, airpods-3, apple-accessory-protocol, bluetooth, head-mouse, head-tracking
- [smokeeaasd/flawless-ui-ux](https://github.com/smokeeaasd/flawless-ui-ux) ★139 JavaScript — A UI/UX skill for coding agents to build distinctive, usable interfaces.  
  topics: accessibility, agent-skills, ai-agents, anti-slop, codex, design-systems, frontend, opencode
- [AbuZar-Ansarii/Jarvis](https://github.com/AbuZar-Ansarii/Jarvis) ★90 Dart — An autonomous, local-first on-device AI agent and Android OS automation framework featuring full accessibility control, │ continuous voice intelligence, and self-evolving workflow execution.  
  topics: ai-agents, android, automation-agent, edge-tts, ironman, jarvis, jarvis-ai, jarvis-ai-assistant
- [m-afham/AirCursor](https://github.com/m-afham/AirCursor) ★89 Swift — Use your AirPods as a mouse on macOS — turn your head to point, rest on a button to click. Hands-free, private, open source.  
  topics: accessibility, airpods, hands-free, head-tracking, macos, menubar-app, mouse, swift
- [esdrassantos06/liftbox](https://github.com/esdrassantos06/liftbox) ★60 TypeScript — Accessible, themeable React lightbox and gallery with zoom, video, slideshow and deep links. Zero runtime dependencies.  
  topics: accessibility, gallery, image-gallery, image-viewer, image-zoom, justified-gallery, lightbox, masonry
- [hardwaresteam/BetterFrameKeyboard](https://github.com/hardwaresteam/BetterFrameKeyboard) ★32  — An improved customizable keyboard for Steam Frame with many requested accessibility features.  
  topics: 
- [bewithkhan/bansat](https://github.com/bewithkhan/bansat) ★27 TypeScript — Bansat (بنسټ) — lay the foundation before you build. A blueprint-first framework and Claude Agent Skill by Muhammad Tufail Khan  
  topics: accessibility, agent-skills, claude-code, claude-skills, compliance, documentation-template, gdpr, ndpa
- [alfidarasi/comprehensive-design-review](https://github.com/alfidarasi/comprehensive-design-review) ★25 JavaScript — A comprehensive UI/UX design review skill covering visual hierarchy, UX writing, accessibility WCAG 2.2, responsive design, and UX psychology. Written in Bahasa Indonesia.  
  topics: 
- [lorenaedwin08-hub/melodymate](https://github.com/lorenaedwin08-hub/melodymate) ★24 Python — > An accessibility-first music learning app for blind and visually impaired users, with voice-guided singing, keyboard lessons, hands-free navigation, and spoken feedback on pitch and timing.  
  topics: 
- [LChouRepo/MotionCalm](https://github.com/LChouRepo/MotionCalm) ★22 C++ — Windows overlay that reduces motion sickness in first-person games: dynamic edge mask + fixed reference dots.  
  topics: accessibility, cpp20, cybersickness, directx11, gaming, motion-sickness, overlay, win32
- [BeforeSamurai/oh-i-see-resocket](https://github.com/BeforeSamurai/oh-i-see-resocket) ★21 HTML — Evidence-backed visual regression audits for web apps with Playwright: responsive UI checks, accessibility signals, screenshots, measurements, and reproducible findings.  
  topics: antislop, design, front-end, mobile, nextjs, ui, web, web-testing
- [10k11/flux](https://github.com/10k11/flux) ★20 JavaScript — Flux: a fast, private, self-hostable media workspace with desktop apps for Windows, macOS and Linux. No frontend build step.  
  topics: accessibility, ai-agents, desktop-app, docker, electron, ffmpeg, good-first-issue, help-wanted
- [PuzzleomJade/pursr-rpocket](https://github.com/PuzzleomJade/pursr-rpocket) ★20 HTML — Visual QA, browser automation, accessibility auditing, screenshot diffing, and MCP tooling for coding agents.  
  topics: devtools, engineering-workflow, llm-review, markdown-to-pptx, mdpr, pixel-diff, powerpoint, presentation-tools
- [DeepWithinTotem/resocket-pixeljury](https://github.com/DeepWithinTotem/resocket-pixeljury) ★20 HTML — Visual QA CLI for AI-built frontends that renders pages, finds design and accessibility issues, and writes agent-ready fix prompts.  
  topics: ai-slop, architecture-diagrams, frontend-qa, layout, pillow, qa, renderer, responsive-design
- [gravityellestone/resp-polish](https://github.com/gravityellestone/resp-polish) ★19 HTML — Self-hosted UI review for code, copy, and rendered screens. Get weighted 0-100 findings for usability, craft, accessibility, and writing through a CLI or MCP server.  
  topics: asset-extraction, design-handoff, design-tokens, image-to-design, mobile-ui, penpot, penpot-ai, penpot-mcp
- [productdevbook/ui](https://github.com/productdevbook/ui) ★17  — Headless components for React, Vue, Svelte, Angular and Solid. Write it once, run it five ways. Work in progress.  
  topics: a11y, accessibility, angular, base-ui, build-in-public, components, cross-framework, design-system
- [kennedys0/taste-engine](https://github.com/kennedys0/taste-engine) ★14 CSS — A portable, open-source Agent Skill for building distinctive, accessible frontends with user-selected visual styles, anti-slop quality gates, SEO guidance, and purposeful motion.  
  topics: agent, agent-skill, agent-skills, agentic, agentic-ai, agentic-workflow, ai, ai-skill-enhancement
- [Coppertenconquer/prophet-margin-steam-deck-ui-scale-controller-guide](https://github.com/Coppertenconquer/prophet-margin-steam-deck-ui-scale-controller-guide) ★12  — Steam Deck UI scaling, readability and controller navigation setup for Prophet Margin.  
  topics: accessibility, controller, gamepad, handheld-gaming, pc-gaming, prophet-margin, steam-deck, troubleshooting
- [dongcaodeliyu/dsh-independent-input](https://github.com/dongcaodeliyu/dsh-independent-input) ★10 PowerShell — DSH 独立输入插件：UIA/窗口消息优先，不抢真实鼠标键盘；15 个 AI 光标状态自动切换。  
  topics: accessibility, automation, cursor, deepseek-harness, dsh, uia, windows
- [huseyininnc/zeyn](https://github.com/huseyininnc/zeyn) ★8 Rust — Rust web framework for data heavy business apps: grids, forms and workflows that AI agents write and people review  
  topics: accessibility, ai-agents, axum, datagrid, mcp, rust, server-side-rendering, web-framework
- [noxred-research/crawlx](https://github.com/noxred-research/crawlx) ★7 Rust — Next-generation AI/LLM-native crawler for authorized security research. Maps the attack surface of dynamic web apps (accessibility tree, state graph, endpoint and form discovery) under a hard safety k…  
  topics: accessibility-tree, ai, appsec, attack-surface, authorized-testing, chrome-devtools-protocol, devsecops, headless-chrome
- [hridaya423/perry](https://github.com/hridaya423/perry) ★6 Swift — Ask how to do anything on your Mac. Perry points at the button in any app, or clicks it for you.  
  topics: accessibility, ai-assistant, apple-silicon, computer-use, desktop-agent, macos, mcp, swift
- [zjw1918/WeiAssist](https://github.com/zjw1918/WeiAssist) ★6 Kotlin — Open-source AI assistant that operates your Android phone for you, built on Pi · 小维助手  
  topics: accessibility, ai-agent, android, llm, termux
- [devsergioherrera/read-aloud-mod](https://github.com/devsergioherrera/read-aloud-mod) ★5 TypeScript — Reads Claude Code answers aloud with a local, offline Kokoro voice.  
  topics: accessibility, claude-code, claude-code-plugin, kokoro, offline, text-to-speech, tts
- [fabiofigueredo/ux-validate](https://github.com/fabiofigueredo/ux-validate) ★5 JavaScript — Persona-based UX testing for web apps: your AI agent browses as each persona and reports content, navigation, interface and accessibility (WCAG/WAI-ARIA) issues, with fixes.  
  topics: acessibility, acessibility-testing, ai, anti-slop, ux-experience, ux-testing
- [mcanouil/quarto-mobile-toc](https://github.com/mcanouil/quarto-mobile-toc) ★4 Lua — A Quarto extension that brings the table of contents back on narrow screens, as a button that opens a bottom sheet.  
  topics: accessibility, html, mobile, quarto, quarto-extension, quarto-filter, responsive, table-of-contents
- [codeyourweb/openlearn](https://github.com/codeyourweb/openlearn) ★4 JavaScript — an open source space for questionnaires and shared knowledge  
  topics: accessibility, agpl, education, fastapi, open-source, quiz, self-hosted, wiki
- [Ablation-Tool/ablation](https://github.com/Ablation-Tool/ablation) ★4 Python — Ablation is an AI-assisted reverse engineering (AIARE) framework  
  topics: a11y, made-in-usa, reverse-engineering
- [Noggin-Labs/Noggin](https://github.com/Noggin-Labs/Noggin) ★4 Python — Noggin is an adaptive learning platform designed to make education more accessible, engaging, and personalized for neurodivergent children.  
  topics: adaptive-learning, computational-cognitive-science, computational-neuroscience, edtech, edtech-software, education, learning-platform, scientific-computing
- [prabhath112/ig-group-guard](https://github.com/prabhath112/ig-group-guard) ★3 Java — Android app that stops accidental Instagram group chats: greys out the 'Send to new group chat' button when sharing to several people. Not affiliated with Instagram or Meta.  
  topics: accessibility, android, instagram, privacy
- [deva23015/margin](https://github.com/deva23015/margin) ★3 JavaScript — Margin is a chrome extension that translates, explains and reads aloud any text, and guides you through confusing pages :))  
  topics: accessibility, chrome-extension, gemini, hackathon, manifest-v3, translation
- [dangkhoabach/EasyDock](https://github.com/dangkhoabach/EasyDock) ★3 Swift — Everyday Mac utilities, made easy: click the Dock to minimize, a window switcher on Cmd+Tab, an encrypted clipboard history, system stats and cleanup. Native Swift menu bar app.  
  topics: accessibility, alt-tab, clipboard-history, clipboard-manager, cmd-tab, dock, mac-cleaner, macos
- [hasralgana/dashral](https://github.com/hasralgana/dashral) ★3 TypeScript — Accessible React components with motion, free blocks and a Next.js admin dashboard template. Tailwind CSS v4, shadcn registry, MIT.  
  topics: accessibility, admin-dashboard, animation, blocks, component-library, dashboard-template, design-system, motion
- [DukeCCY/dualsense-pad](https://github.com/DukeCCY/dualsense-pad) ★3 Python — 把 PS5 手柄触摸板变成角色能感觉到的输入：250Hz 坐标 / 8 类手势 / 震动与灯条，本地 HTTP 暴露，零依赖  
  topics: accessibility, agent, dualsense, haptics, hid, llm, ps5, python
- [ldxm666/android-root-mcp](https://github.com/ldxm666/android-root-mcp) ★3 Python — MCP server that drives a rooted Android phone from OS-reported controls: semantic perception, a resident native input daemon, and probe-and-remember learning. No OCR, no fabricated labels.  
  topics: accessibility, adb, ai-agent, android, automation, mcp, python, reverse-engineering
- [Power-xc/power-ux-harness](https://github.com/Power-xc/power-ux-harness) ★3 JavaScript — AI 코딩 에이전트가 시니어 프로덕트 디자이너의 절차로 UX를 설계하고 검토하게 하는 스킬 11개 — 맥락 벤치마킹·합성 페르소나 시뮬레이션·리서치·흐름·화면 설계서·문구·리뷰·접근성·기만 패턴·지표·AI 화면  
  topics: accessibility, agent-skills, benchmarking, claude-code, dark-patterns, design-review, devtools, synthetic-users
- [aulilkez/edunesia](https://github.com/aulilkez/edunesia) ★3 TypeScript — Make knowledge accessible to everyone, everywhere, without barriers.  
  topics: 

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) ★40715 — Chakra UI is a component system for building SaaS products with speed ⚡️
- [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) ★30247 — PDF Parser for AI-ready data. Automate PDF accessibility. Open-source.
- [darkreader/darkreader](https://github.com/darkreader/darkreader) ★22575 — Dark Reader Chrome and Firefox extension
- [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) ★19630 — Computer use CLI for AI agents
- [mui/base-ui](https://github.com/mui/base-ui) ★11335 — Unstyled UI components for building accessible web apps and design systems. From the creators of Radix, Floating UI, and Material UI.
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8630 — Toolkit with accessible components, styles, and examples for your next web app
- [dequelabs/axe-core](https://github.com/dequelabs/axe-core) ★7783 — Accessibility engine for automated Web UI testing
- [skeletonlabs/skeleton](https://github.com/skeletonlabs/skeleton) ★6088 — Skeleton is an adaptive design system powered by Tailwind CSS.
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5252 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5194 — A minimal, accessible and SEO-friendly Astro blog theme.
- [a11yproject/a11yproject.com](https://github.com/a11yproject/a11yproject.com) ★3906 — The A11Y Project is a community-driven effort to make digital accessibility easier.
- [nvaccess/nvda](https://github.com/nvaccess/nvda) ★2684 — NVDA, the free and open source Screen Reader for Microsoft Windows
- [sadmann7/diceui](https://github.com/sadmann7/diceui) ★2109 — Accessible shadcn/ui components built with React, TypeScript, and Tailwind CSS. Copy-paste ready, and customizable.
- [omgovich/colord](https://github.com/omgovich/colord) ★1893 — 👑 A tiny yet powerful JavaScript library for high-performance color manipulations and conversions
- [Read-Aloud/read-aloud](https://github.com/Read-Aloud/read-aloud) ★1794 — An awesome browser extension that reads aloud webpage content with one click
- [peteonrails/voxtype](https://github.com/peteonrails/voxtype) ★1758 — Voice-to-text with push-to-talk for Wayland compositors
- [houmain/keymapper](https://github.com/houmain/keymapper) ★1176 — A cross-platform context-aware key remapper.
- [cypress-io/cypress-documentation](https://github.com/cypress-io/cypress-documentation) ★1049 — Cypress Documentation for the Cypress App, API, Cypress Cloud, UI Coverage and Cypress Accessibility.
- [yamada-ui/yamada-ui](https://github.com/yamada-ui/yamada-ui) ★1034 — React UI components of the Yamada, by the Yamada, for the Yamada built with React and Emotion.
- [VocaHQ/vocalinux](https://github.com/VocaHQ/vocalinux) ★1003 — Free, open-source, 100% offline voice dictation for Linux. Speak and type anywhere via whisper.cpp, Whisper & VOSK engines, GPU-accelerated, works on X11 + Wayland!
- [petoncle/mousemaster](https://github.com/petoncle/mousemaster) ★917 — Mouseless mouse control and advanced keyboard customization for Windows and macOS.
- [y3owk1n/neru](https://github.com/y3owk1n/neru) ★910 — Hints, grids and vim keys for your whole desktop. Built for macOS, linux and windows, natively.
- [AgnosticUI/agnosticui](https://github.com/AgnosticUI/agnosticui) ★833 — AgnosticUI Local (v2) is a CLI-based UI component library that copies components directly into your project. Works with AI tools, agent-driven UIs, and prompt-ready workflows.
- [lxsmnsyc/terracotta](https://github.com/lxsmnsyc/terracotta) ★707 — Headless UI for SolidJS
- [guidepup/guidepup](https://github.com/guidepup/guidepup) ★592 — Screen reader automation library for testing.
- [Community-Access/accessibility-agents](https://github.com/Community-Access/accessibility-agents) ★438 — WCAG 2.2 AA accessibility review for AI coding tools: Agent Skills, an edit gate and accessibility scanners for Claude Code, GitHub Copilot, Gemini CLI and Codex.
- [vmware-clarity/ng-clarity](https://github.com/vmware-clarity/ng-clarity) ★433 — Clarity Angular is a scalable, accessible, customizable, open-source design system built for Angular.
- [janosh/svelte-widgets](https://github.com/janosh/svelte-widgets) ★386 — Accessible Svelte components, attachments, and Markdown tools for interactive apps and documentation.
- [CMSgov/design-system](https://github.com/CMSgov/design-system) ★374 — Open source design and front-end development resources for creating Section 508 compliant, responsive, and consistent websites.
- [DresdenGman/AIGlasses_for_navigation](https://github.com/DresdenGman/AIGlasses_for_navigation) ★334 — Open-source AI navigation glasses under $35 — they say what they see, and say 'uncertain' instead of guessing. Safety-first, printable enclosure, community build kit.
- [public-ui/kolibri](https://github.com/public-ui/kolibri) ★290 — The accessible HTML-Standard
- [starman-tech/mousepods](https://github.com/starman-tech/mousepods) ★278 — Your AirPods are a mouse: AirPods 3 head tracking on Linux, and the first public documentation of Apple RemoteHID (HID over AACP)
- [felix-berlin/astro-breadcrumbs](https://github.com/felix-berlin/astro-breadcrumbs) ★228 — Well configurable breadcrumb component for Astro.js. Create breadcrumbs completely dynamically or specify exactly how they should look.
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★218 — Free, sub-second on-device AI dictation for macOS. Dual engines (Whisper + Parakeet) on Apple Silicon. Optional AI polish on your Mac with EG-1 or S1-mini by Superwhisper, Apple Intelligence (macOS 26…
- [vuelessjs/vueless](https://github.com/vuelessjs/vueless) ★207 — A UI Library with Open Architecture for Vue & Nuxt — powered by Storybook and Tailwind CSS 💚
- [nuxt-modules/html-validator](https://github.com/nuxt-modules/html-validator) ★205 — HTML validation for Nuxt
- [ouestlabs/audio-ui](https://github.com/ouestlabs/audio-ui) ★202 — Audio controls for React: knobs, faders, meters, waveforms, timelines, sequencers and piano rolls, as headless primitives on npm or shadcn/ui components.

## 6. Awesome 系リストへの追加

(なし)

## 取得失敗

(なし)
