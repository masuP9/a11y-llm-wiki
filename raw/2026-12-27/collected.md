# Collected: 2026-12-20 〜 2026-12-27

> scripts/collect.py の自動出力。/weekly コマンドの入力。

## 1. 標準リポジトリの動き

### AGWG / WCAG

- [w3c/wcag#5524](https://github.com/w3c/wcag/issues/5524) PDF22 Example 2 misses letters inside a numeric date  
  opened · Issue · @mettavector · 💬0
  > [PDF22 Example 2](https://www.w3.org/WAI/WCAG22/Techniques/pdf/PDF22) shows how to warn someone when a date has the wrong format. **Why this matters** A form author copying the example could leave a reader unaware that they typed a letter in a date. **How to reproduce** 1. Run Example 2 with `event.value` set to `01/2d/2027`. 2. Check for an alert. None appears. Changing the d to x produces the ex…
- [w3c/wcag#5523](https://github.com/w3c/wcag/pull/5523) Remove "human language" part from glossary definition for "text"  
  opened · PR · @patrickhlauke · 💬0 · WCAG 2.3, Substantive, Glossary
  > WCAG 2.3 change: the "human language" stipulation in the definition of "text" causes issues, as it appears to unintentionally exclude things like visible code samples (which are not "human language") from various SCs, like the text contrast ones. See https://github.com/w3c/wcag/discussions/5368#discussioncomment-18542667 This proposed change would be backwards-compatible, as it essentially widens …
- [w3c/wcag#5522](https://github.com/w3c/wcag/pull/5522) Replace first note for flash thresholds term  
  opened · PR · @patrickhlauke · 💬0 · Errata, WCAG 2.2, Glossary
  > Translates 0.006 steradians / 25% / 10 degree visual field into CSS pixels Drops the original note which is outdated (mentions 1024 x 768 and 15-17 inch screens etc) Closes https://github.com/w3c/wcag/issues/4943
- [w3c/wcag#5519](https://github.com/w3c/wcag/pull/5519) Label in name: add whitespace explanation, reorder explanatory sections  
  opened · PR · @patrickhlauke · 💬0 · Understanding, 2.5.3 Label in Name, Substantive
  > Closes #5507
- [w3c/wcag#5521](https://github.com/w3c/wcag/pull/5521) Label in Name: expand the concept of "contain" rather than "match"  
  opened · PR · @patrickhlauke · 💬0 · Understanding, 2.5.3 Label in Name, Substantive
  > Currently, the understanding falls back into just talking mostly about "matches" rather than "contains". This evens it out, and provides some examples of "contains".
- [w3c/wcag#4216](https://github.com/w3c/wcag/issues/4216) Clarification requested for 3.2.4 Consistent Identification  
  closed · Issue · @jamieherrera · 💬12 · 3.2.4 Consistent Identification
- [w3c/wcag#1133](https://github.com/w3c/wcag/issues/1133) Fail 2.5.3 Label in Name when visible label, but no accName of field is present?  
  closed · Issue · @detlevhfischer · 💬7 · Discussion, Techniques, 2.5.3 Label in Name
- [w3c/wcag#4651](https://github.com/w3c/wcag/issues/4651) Understanding Doc for SC 3.2.4 Adds a Requirement for two components on the same page, which is not always beneficial  
  closed · Issue · @SuzanneTaylor · 💬6 · Understanding, Response-Only, 3.2.4 Consistent Identification
- [w3c/wcag#1778](https://github.com/w3c/wcag/issues/1778) Why does 3.2.4: Consistent Identification has the "AND" in the technique?  
  closed · Issue · @jake-abma · 💬5 · Discussion, Understanding, WCAG 2.0
- [w3c/wcag#3269](https://github.com/w3c/wcag/issues/3269) Editorial issues in "assistive technology" definition  
  closed · Issue · @maryjom · 💬3 · Editorial, Survey - Ready for, WCAG 2.1, ErratumRaised, WCAG 2.0
- [w3c/wcag#4562](https://github.com/w3c/wcag/issues/4562) Understanding for 3.2.4 Consistent Identification needs a rewrite/refocusing  
  closed · Issue · @Neil-Evinced · 💬2
- [w3c/wcag#5520](https://github.com/w3c/wcag/issues/5520) [spam]  
  closed · Issue · @jayblncs86-ctrl · 💬1
- [w3c/wcag#5517](https://github.com/w3c/wcag/issues/5517) Understanding SC 2.5.7 "In Brief" typo  
  closed · Issue · @mariokaffa · 💬1
- [w3c/wcag#5225](https://github.com/w3c/wcag/issues/5225) 3.2.4 Consistent Identification: ambiguities in the Understanding document require clarification  
  closed · Issue · @giacomo-petri · 💬1 · 3.2.4 Consistent Identification
- [w3c/wcag#5518](https://github.com/w3c/wcag/issues/5518) [spam]  
  closed · Issue · @mauriciojhon89-ux · 💬0
- [w3c/wcag#5516](https://github.com/w3c/wcag/issues/5516) [spam]  
  closed · Issue · @IsmailKhan12162 · 💬0
- [w3c/wcag#2889](https://github.com/w3c/wcag/issues/2889) Is dark mode / alternative themes a consideration for auditing against WCAG contrast criterion  
  updated · Issue · @dashouse · 💬47 · WCAG 2.1, 1.4.3 Contrast (Minimum), Conformance WCAG 2.x
- [w3c/wcag#975](https://github.com/w3c/wcag/issues/975) Text spacing: does it require compatibility with one or all methods?  
  updated · Issue · @JAWS-test · 💬31 · Discussion, WCAG 2.1, 1.4.12 Text Spacing
- [w3c/wcag#1788](https://github.com/w3c/wcag/pull/1788) Changes to 1.4.1 Use of Color understanding  
  updated · PR · @patrickhlauke · 💬30 · WCAG 2.1, Understanding, WCAG 2.0, 1.4.1 Use of Color, Substantive
- [w3c/wcag#3539](https://github.com/w3c/wcag/pull/3539) Update Input Purposes list to remove `transaction-amount`  
  updated · PR · @patrickhlauke · 💬30 · 1.3.5 Identify Input Purpose, WCAG 2.3
- [w3c/wcag#1149](https://github.com/w3c/wcag/issues/1149) Link purpose (2.4.4 and 2.4.9) "ambiguous to users in general" is self-defeating  
  updated · Issue · @patrickhlauke · 💬19 · Understanding, WCAG 2.0, 2.4.4 Link Purpose (In Context)
- [w3c/wcag#1570](https://github.com/w3c/wcag/pull/1570) Add clarification in 2.4.4 and 2.4.9 understanding that link text is/includes accessible name  
  updated · PR · @patrickhlauke · 💬14 · Discussion, WCAG 2.1, Understanding, WCAG 2.0, 2.4.9 Link Purpose (Link Only)
- [w3c/wcag#1476](https://github.com/w3c/wcag/issues/1476) Definition and example for 'role' are confusing  
  updated · Issue · @36degrees · 💬11 · WCAG 2.1, Errata, WCAG 2.0
- [w3c/wcag#2509](https://github.com/w3c/wcag/issues/2509) 3.3.2: provide failure examples/techniques for `placeholder` and `<select>` relying on default `<option>` only  
  updated · Issue · @patrickhlauke · 💬10 · WCAG 2.1, Techniques, Understanding, 3.3.2 Labels or instructions
- [w3c/wcag#809](https://github.com/w3c/wcag/pull/809) Expand/clarify "single pointer" definition  
  updated · PR · @patrickhlauke · 💬10 · WCAG 2.1, Errata, 2.5.1 Pointer Gestures
- [w3c/wcag#4117](https://github.com/w3c/wcag/issues/4117) Definition of 'user inactivity' seems to include a Note that isn't marked up as a note  
  updated · Issue · @maryjom · 💬10 · Normative, WCAG 2.3, 2.2.6 Timeouts, Response-Only
- [w3c/wcag#2495](https://github.com/w3c/wcag/issues/2495) 1.4.12 Text Spacing and scoped styles with shadow dom  
  updated · Issue · @scottaohara · 💬8 · WCAG 2.1, Understanding, 1.4.12 Text Spacing
- [w3c/wcag#5236](https://github.com/w3c/wcag/pull/5236) Add extra (non-normative) note to the definition of "conforming alternate version"  
  updated · PR · @patrickhlauke · 💬8 · WCAG 2.3, Substantive
- [w3c/wcag#5119](https://github.com/w3c/wcag/pull/5119) Change 'serialize' to 'linearize' in Note 2 of Consistent Help  
  updated · PR · @bruce-usab · 💬7 · Errata, 3.2.6 Consistent Help
- [w3c/wcag#739](https://github.com/w3c/wcag/issues/739) Draft technique "Not relying on path or multipoint gestures for operation"  
  updated · Issue · @detlevhfischer · 💬6 · Techniques
- [w3c/wcag#3001](https://github.com/w3c/wcag/issues/3001) Programmatically Determined example describes outdated direct parsing of markup  
  updated · Issue · @mitchellevan · 💬6 · Understanding, Errata, WCAG 2.0
- [w3c/wcag#5263](https://github.com/w3c/wcag/issues/5263) Section 5.4 Third Party Content is missnamed  
  updated · Issue · @bruce-usab · 💬6 · Conformance WCAG 2.x
- [w3c/wcag#4943](https://github.com/w3c/wcag/issues/4943) Translate view area (steradians) into CSS pixels  
  updated · Issue · @patrickhlauke · 💬5 · 2.3.2 Three Flashes, 2.3.1 Three Flashes or Below Threshold
- [w3c/wcag#1485](https://github.com/w3c/wcag/pull/1485) Change `touch target` to just `target`  
  updated · PR · @patrickhlauke · 💬5 · WCAG 2.1, Errata, 2.5.8 Target Size (Minimum), 2.5.5 Target size (Enhanced)
- [w3c/wcag#2532](https://github.com/w3c/wcag/pull/2532) Update 3.3.2 Labels or Instructions understanding - add requirement for permanently available labels  
  updated · PR · @detlevhfischer · 💬5 · Understanding, 3.3.2 Labels or instructions, Substantive
- [w3c/wcag#5396](https://github.com/w3c/wcag/pull/5396) Add map and third party guidance to Understanding 1.4.11  
  updated · PR · @jsabutis · 💬5
- [w3c/wcag#1252](https://github.com/w3c/wcag/pull/1252) Understanding 1.4.11 - clarify what does _not_ need such contrast  
  updated · PR · @fstrr · 💬4 · WCAG 2.1, Understanding
- [w3c/wcag#1941](https://github.com/w3c/wcag/pull/1941) Consistency: "Resize text" > "Resize Text"  
  updated · PR · @patrickhlauke · 💬4 · Editorial, WCAG 2.1, Errata, WCAG 2.2, WCAG 2.0
- [w3c/wcag#1106](https://github.com/w3c/wcag/issues/1106) Challenges with Conformance: Goals section point #1 needs breaking down for readability  
  updated · Issue · @maryjom · 💬4 · Challenges with Conformance
- [w3c/wcag#5403](https://github.com/w3c/wcag/pull/5403) Tweak "programmatically determined" definition example  
  updated · PR · @patrickhlauke · 💬2 · Errata, Normative
- [w3c/wcag#5404](https://github.com/w3c/wcag/pull/5404) Make the example for the `role` definition feel more current/relevant  
  updated · PR · @patrickhlauke · 💬1 · Errata, Normative
- [w3c/wcag#5255](https://github.com/w3c/wcag/pull/5255) Add `one-time-code` to list of input purposes  
  updated · PR · @patrickhlauke · 💬1 · Normative, WCAG 2.3
- [w3c/wcag#5507](https://github.com/w3c/wcag/issues/5507) 2.5.7 and whitespace differences  
  updated · Issue · @patrickhlauke · 💬1 · Understanding, 2.5.7 Dragging Movements
- [w3c/wcag#5417](https://github.com/w3c/wcag/issues/5417) Section 5.5 Statement of Partial Conformance - Language is ... unclear  
  updated · Issue · @patrickhlauke · 💬0 · Conformance WCAG 2.x
- [w3c/wcag#5324](https://github.com/w3c/wcag/issues/5324) ISO does not require abbreviation/initialism expansion  
  updated · Issue · @daniel-montalvo · 💬0 · Errata
- [w3c/wcag#4933](https://github.com/w3c/wcag/issues/4933) [spam]  
  updated · Issue · @tomritzow · 💬0
- [w3c/wcag#5360](https://github.com/w3c/wcag/issues/5360) [spam]  
  updated · Issue · @rydell803-svg · 💬0
- [w3c/wcag#5366](https://github.com/w3c/wcag/issues/5366) [spam]  
  updated · Issue · @valeriekilgore1971-eng · 💬0
- [w3c/wcag#5380](https://github.com/w3c/wcag/issues/5380) [spam]  
  updated · Issue · @g2240992-bot · 💬0
- [w3c/wcag#5398](https://github.com/w3c/wcag/issues/5398) [spam]  
  updated · Issue · @ccgxcjig-create · 💬0
- [w3c/wcag3#1015](https://github.com/w3c/wcag3/issues/1015) [spam]  
  closed · Issue · @truistaphogheeeitaliaa3a1a2-create · 💬0
- [w3c/wcag3#744](https://github.com/w3c/wcag3/issues/744) Update the definition of text  
  updated · Issue · @alastc · 💬21 · Path: Text and wording, Other: Definitions & Terminology, P - Text contrast sufficient (minimum), P - Text detectable
- [w3c/wcag3#923](https://github.com/w3c/wcag3/pull/923) Refactors glossary to use headings instead of definition list  
  updated · PR · @adampage · 💬11
- [w3c/wcag3#1011](https://github.com/w3c/wcag3/issues/1011) Aim of Orientation requirements  
  updated · Issue · @alastc · 💬9 · Path: User control and prevent harm, P - Orientation supported (minimum)
- [w3c/wcag3#1010](https://github.com/w3c/wcag3/issues/1010) Heading structure available and Relationships detectable are Supplemental  
  updated · Issue · @Rajkumarnunna · 💬3
- [w3c/wcag3#35](https://github.com/w3c/wcag3/issues/35) [spam]  
  updated · Issue · @2021119 · 💬3
- [w3c/wcag3#59](https://github.com/w3c/wcag3/issues/59) [spam]  
  updated · Issue · @ImperatorKonstantin · 💬1
- [w3c/wcag3#36](https://github.com/w3c/wcag3/issues/36) [spam]  
  updated · Issue · @2021119 · 💬0
- [w3c/wcag3#48](https://github.com/w3c/wcag3/issues/48) [spam]  
  updated · Issue · @2021119 · 💬0
- [w3c/wcag3#57](https://github.com/w3c/wcag3/issues/57) [spam]  
  updated · Issue · @ImperatorKonstantin · 💬0
- [w3c/wcag3#58](https://github.com/w3c/wcag3/issues/58) [spam]  
  updated · Issue · @Ramirodiegolandscape · 💬0
- [w3c/wcag3#79](https://github.com/w3c/wcag3/issues/79) [spam]  
  updated · Issue · @kingsleyblakQstar · 💬0
- [w3c/wcag3#108](https://github.com/w3c/wcag3/issues/108) [spam]  
  updated · Issue · @LadyE215 · 💬0
- [w3c/wcag3#203](https://github.com/w3c/wcag3/issues/203) [spam]  
  updated · Issue · @Bennyenassi · 💬0
- [w3c/wcag3#228](https://github.com/w3c/wcag3/issues/228) [spam]  
  updated · Issue · @Alicewisden · 💬0
- [act-rules/act-rules.github.io#2491](https://github.com/act-rules/act-rules.github.io/pull/2491) Bump axios from 1.20.0 to 1.23.0  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [axios](https://github.com/axios/axios) from 1.20.0 to 1.23.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/axios/axios/releases">axios's releases</a>.</em></p> <blockquote> <h2>v1.23.0 - December 21, 2026</h2> <p>This release adds an opt-in response snapshot to <code>AxiosError#toJSON()</code>, fixes several fetch, XHR and Node HTTP adapter issu…
- [act-rules/act-rules.github.io#2472](https://github.com/act-rules/act-rules.github.io/issues/2472) WCAG Understanding docs, "Test Rules" section, "Test Rules are Partial Checks"  
  updated · Issue · @dan-tripp-siteimprove · 💬5

### ARIA WG

- [w3c/aria#3026](https://github.com/w3c/aria/pull/3026) Editorial: Correct the blocking and form attribute references in HTML-AAM  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > In the `blocking` table, the `script` link leads to `defer` and the `style` link leads to `media`. Point both to the corresponding `blocking` definitions. Remove `label` from the list of elements with a `form` content attribute. [HTML explicitly distinguishes](https://html.spec.whatwg.org/multipage/forms.html#dom-label-form) the read-only `HTMLLabelElement.form` IDL attribute from a `form` content…
- [w3c/aria#3027](https://github.com/w3c/aria/pull/3027) Editorial: Correct two xml-roles tokens in the DPUB-AAM ATK/AT-SPI mappings  
  opened · PR · @JinDX · 💬0 · spec:dpub-aam
  > The ATK/AT-SPI rows spell `doc-biblioentry` as `doc-bilioentry` and omit the `doc-` prefix from `doc-chapter`. Use the tokens shown in the corresponding computed role and IAccessible2 rows. Checked the 82 `xml-roles` entries in the role tables against their section identifiers. These were the two mismatches.
- [w3c/aria#3025](https://github.com/w3c/aria/pull/3025) Editorial: Map the ARIA integer type to HTML signed integers  
  opened · PR · @JinDX · 💬0 · spec:aria
  > The advisory type mapping labels the HTML counterpart of `integer` as “Non-negative integer” and links to floating-point numbers. ARIA permits `-1` when the total is unknown for `aria-colcount`, `aria-rowcount` and `aria-setsize`. Use the [Signed integers](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#signed-integers) heading and link for this row. The restrictions on individual…
- [w3c/aria#3024](https://github.com/w3c/aria/pull/3024) Editorial: Link SVG-AAM to the WAI-ARIA definition of assistive technology  
  opened · PR · @JinDX · 💬0 · spec:svg-aam
  > Four `specref` links use `#dfn-assistive-technologies`. The WAI-ARIA definition now has the ID [`assistive-technology`](https://www.w3.org/TR/wai-aria-1.3/#assistive-technology). Update just the fragments and retain the existing cross-reference handling. Checked all 26 SVG-AAM `specref` targets against the Editor’s Draft and published WAI-ARIA 1.3 IDs. All resolve after the change.
- [w3c/aria#3023](https://github.com/w3c/aria/pull/3023) Editorial: Link the Core-AAM ariaNotify table to the WAI-ARIA method  
  opened · PR · @JinDX · 💬0 · spec:core-aam
  > The “ARIA Specification” cell in the `ariaNotify` table links back to the surrounding Core-AAM section. `linkCrossReferences()` does not handle `a.method-reference`, so `#arianotify` stays local. Use the existing `specref` class to link to the [WAI-ARIA method](https://www.w3.org/TR/wai-aria-1.3/#dom-arianotifymixin-arianotify), with the method spelling as the label. No mapping steps change. Exerc…
- [w3c/aria#3022](https://github.com/w3c/aria/pull/3022) Editorial: Fix the input state links in the HTML-AAM value mappings  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > The `value` mappings for `datetime-local`, `search`, `tel`, `text`, and `radio` use fragments that do not exist in the HTML Standard. Reuse the state links from the corresponding element mappings. Text and Search share one section. Checked all 49 input-state citations against [Webref’s HTML IDs](https://github.com/w3c/webref/blob/main/ed/ids/html.json). All resolve after this change. No mapping te…
- [w3c/aria#3020](https://github.com/w3c/aria/pull/3020) Editorial: Remove the extra rect end tag from the annotated gradient example  
  opened · PR · @JinDX · 💬0 · spec:graphics-aria
  > The `rect` for the reflected gradient is already self-closing. The following `</rect>` has no matching start tag. Remove it to match the working example in `graphics-aria/img/figure-graphics-doc.html`. Checked the decoded fragment with the XLink namespace declared. It parses with one rectangle followed by four `use` elements in the reflected-gradient group.
- [w3c/aria#3021](https://github.com/w3c/aria/pull/3021) Editorial: Label the CSS-AAM table for other display values with its own heading  
  opened · PR · @JinDX · 💬0 · spec:css-aam
  > The third `display` table takes its name from the heading for the entire property, so its label omits the “any other value” qualification. Reference `prop-display-other` to use the table’s own heading, as the `none` and `contents` tables do. Verified that all three `aria-labelledby` references now resolve to the heading immediately before the corresponding table. No mapping changes.
- [w3c/aria#3019](https://github.com/w3c/aria/pull/3019) Editorial: Match ARIA reference markup to the role and property definitions  
  opened · PR · @JinDX · 💬0 · spec:aria
  > The reference generator derives `role-reference`, `state-reference`, or `property-reference` from the source tag. Several references to properties use `sref` or `rref`, while `heading` uses `pref` despite being a role. Use `pref` for `aria-errormessage`, `aria-level`, `aria-posinset`, `aria-setsize`, and `aria-describedby`, and `rref` for `heading`. The text and target fragments stay the same. Che…
- [w3c/aria#3018](https://github.com/w3c/aria/pull/3018) Editorial: Close the list role attribute in the DPUB-ARIA endnotes example  
  opened · PR · @JinDX · 💬0 · spec:dpub-aria
  > In the second `doc-endnotes` example, the opening tag of the `listitem` is consumed as part of the preceding `role` value. Close the quote after `list` so that the example actually creates a list containing a list item. Parsed the decoded example and checked that the list now contains one direct `listitem` child.
- [w3c/aria#3017](https://github.com/w3c/aria/pull/3017) Editorial: Correct the element and state references for indeterminate in HTML-AAM  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > The `indeterminate` IDL attribute is defined on [HTMLInputElement](https://html.spec.whatwg.org/multipage/input.html#dom-input-indeterminate). Remove the extra “HTML elements” entry from its `Element(s)` row. The same table specifies `aria-checked="mixed"` but links to the `true` mapping. Use `#ariaCheckedMixed`, as the checkbox input table already does.
- [w3c/aria#3016](https://github.com/w3c/aria/pull/3016) Editorial: Identify microdata attributes as global in HTML-AAM  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > The `Element(s)` rows for `itemid`, `itemprop`, `itemref`, `itemscope`, and `itemtype` list only `img`. HTML lists all five among its [global attributes](https://html.spec.whatwg.org/multipage/dom.html#global-attributes). Use “HTML elements” as in the rows for `id` and `lang`. Keep each link to the specific attribute so its usage requirements remain available. The platform mappings are unchanged.
- [w3c/aria#3015](https://github.com/w3c/aria/pull/3015) Editorial: Link the HTML-AAM button command mappings to their HTML definitions  
  opened · PR · @JinDX · 💬0 · spec:html-aam
  > The `command` and `commandfor` rows point to `button.html` with `attr-input-*` fragments. The five command state links point to `input.html`. The [button element section](https://html.spec.whatwg.org/multipage/form-elements.html#attr-button-command) defines both attributes and all five states in `form-elements.html`. Update the eight citations without changing the mappings.
- [w3c/aria#3014](https://github.com/w3c/aria/pull/3014) Editorial: Link aria-colindextext and aria-rowindextext to the string value type  
  opened · PR · @JinDX · 💬0 · spec:aria
  > The Value rows for `aria-colindextext` and `aria-rowindextext` both say `string` but link to the definition of `integer`. Point them to `#valuetype_string`, matching the same two properties in the ARIA Attribute Correspondence table. The numeric index properties are unchanged.
- [w3c/aria#2956](https://github.com/w3c/aria/issues/2956) Improving mappings for multi-select dropdowns  
  updated · Issue · @josepharhar · 💬8 · Agenda
- [w3c/aria#2328](https://github.com/w3c/aria/pull/2328) Add listview and listviewitem roles to support interactive lists of interactive widgets, cards, tiles, etc.  
  updated · PR · @mcking65 · 💬6 · spec:aria
- [w3c/aria#3002](https://github.com/w3c/aria/pull/3002) WIP: Add mappings for CSS display-visibility property  
  updated · PR · @ZoeBijl · 💬4 · spec:css-aam
- [w3c/aria#3003](https://github.com/w3c/aria/issues/3003) should role none allow aria-hidden (and maybe other ARIA attributes)?  
  updated · Issue · @pkra · 💬1
- [w3c/aria-practices#3535](https://github.com/w3c/aria-practices/pull/3535) Initial draft of experimental example of a multi-select combobox  
  opened · PR · @mcking65 · 💬1
- [w3c/aria-practices#3536](https://github.com/w3c/aria-practices/issues/3536) Puppies  
  opened · Issue · @sierraaquino2214-dev · 💬0
  > Iwnhf bajito w8neu de Ksif is mm dineDuplicate of #3516 - [ ] idn****__idn****__
- [w3c/aria-practices#1203](https://github.com/w3c/aria-practices/issues/1203) examples.js: When formatting HTML source, the script truncates javascript in script tag  
  updated · Issue · @fengdetiankong6 · 💬8 · bug, help wanted, Infrastructure, good first issue
- [w3c/aria-practices#2646](https://github.com/w3c/aria-practices/issues/2646) Datepicker Example : Confusion about which day is selected  
  updated · Issue · @nicolasbocquet · 💬3 · bug, help wanted, Example Page, Feedback
- [w3c/aria-practices#3516](https://github.com/w3c/aria-practices/issues/3516) Modal Dialog Example: aria-modal="true" does not automatically imply underlying content is inert - Mismatch with ARIA spec  
  updated · Issue · @ivnc · 💬2
- [w3c/aria-practices#3534](https://github.com/w3c/aria-practices/pull/3534) Preserve Enter activation for treegrid links  
  updated · PR · @karanbaghele · 💬1
- [w3c/accname#255](https://github.com/w3c/accname/issues/255) Inappropriate example in Text Equivalent Computation 2.1.2  
  updated · Issue · @neet · 💬12 · Agenda
- [w3c/core-aam#278](https://github.com/w3c/core-aam/issues/278) gridcell probably shouldn't expose the UIA SelectionItem pattern unless aria-selected is set  
  opened · Issue · @jcsteh · 💬1
  > Spun off https://github.com/web-platform-tests/wpt/pull/67008#discussion_r5012532893. 1. [Core AAM says that gridcell](https://w3c.github.io/aria/core-aam/#role-map-gridcell) should expose the UIA SelectionItem pattern. 2. However, there is no default or implicit aria-selected value for gridcell. 3. [Core AAM says that aria-selected undefined](https://w3c.github.io/aria/core-aam/#ariaSelectedUndef…
- [w3c/html-aria#621](https://github.com/w3c/html-aria/pull/621) Editorial: Link aria-valuemin to its definition in the min row  
  opened · PR · @JinDX · 💬0
  > The `min` row labels its WAI-ARIA link `aria-valuemin`, but the citation points to `aria-valuemax`. Point it to [the corresponding minimum value property](https://www.w3.org/TR/wai-aria-1.2/#aria-valuemin). The `max` row and all conformance text are unchanged. *** ### :boom: Error: 503 :boom: ### [PR Preview](https://github.com/tobie/pr-preview#pr-preview) failed to build. _(Last tried on Dec 27, …
- [w3c/html-aria#620](https://github.com/w3c/html-aria/pull/620) Editorial: Close span and code elements in the naming examples  
  opened · PR · @JinDX · 💬0
  > Three opening tags appear where closing tags are intended in the implicit and explicit role examples. In the second example this places the `article` inside the `button` instead of alongside it. Close the two spans and the code element. This keeps the deliberately prohibited names in the first example and leaves all roles and ARIA attributes unchanged. Parsed the examples and verified that the fou…
- [w3c/aria-at#1434](https://github.com/w3c-cg/aria-at/pull/1434) Bump glob and rimraf  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [glob](https://github.com/isaacs/node-glob) to 15.0.15 and updates ancestor dependency [rimraf](https://github.com/isaacs/rimraf). These dependencies need to be updated together. Updates `glob` from 11.0.0 to 15.0.15 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/isaacs/node-glob/releases">glob's releases</a>.</em></p> <blockquote> <h2>v15.0.15</h2…
- [w3c/aria-at#1433](https://github.com/w3c-cg/aria-at/pull/1433) Bump domutils and node-html-parser  
  opened · PR · @dependabot[bot] · 💬1 · dependencies, javascript
  > Bumps [domutils](https://github.com/fb55/domutils) to 4.1.2 and updates ancestor dependency [node-html-parser](https://github.com/taoqf/node-html-parser). These dependencies need to be updated together. Updates `domutils` from 3.0.1 to 4.1.2 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/fb55/domutils/releases">domutils's releases</a>.</em></p> <blockquo…
- [w3c/aria-at#1350](https://github.com/w3c-cg/aria-at/pull/1350) Bump glob from 11.0.0 to 11.1.0  
  closed · PR · @dependabot[bot] · 💬1 · dependencies, javascript

### WHATWG

- [whatwg/html#13523](https://github.com/whatwg/html/pull/13523) Correct the image map and editable div in the focus examples  
  opened · PR · @JinDX · 💬0
  > The [example with two images](https://html.spec.whatwg.org/multipage/interaction.html#td-fa-2) using `#wallmap` only gives the `map` an `id`. The parser accepts this, but [a valid hash-name reference](https://html.spec.whatwg.org/multipage/common-microsyntaxes.html#valid-hash-name-reference) requires a matching `name`, and `map` requires that attribute. Use `name=wallmap` so both images still refe…
- [whatwg/html#13504](https://github.com/whatwg/html/issues/13504) "topmost popover ancestor" should include source when computing sourceAncestorIndex  
  opened · Issue · @skyz1 · 💬0
  > ### What is the issue with the HTML Standard? #12345 rewrote step 7 [topmost popover ancestor](https://html.spec.whatwg.org/multipage/#topmost-popover-ancestor) to look for popovers of which source is a flat tree descendant. This excludes source itself when source is a showing popover, so a showing popover that is also invoking the new popover is not included. Before #12345, the algorithm used "ne…
- [whatwg/html#13498](https://github.com/whatwg/html/issues/13498) Access keys fire on `hidden` and inert elements in all three engines, contrary to the processing model  
  opened · Issue · @karlgroves · 💬0
  > ### What is the issue with the HTML Standard? The [access key processing model](https://html.spec.whatwg.org/multipage/interaction.html#keyboard-shortcuts-processing-model) says the user agent triggers the element's command when the key combination is pressed only if, among other conditions, the command's Disabled State facet is false and neither the element nor any of its ancestors has a `hidden`…
- [whatwg/html#13050](https://github.com/whatwg/html/pull/13050) Add the focusreset event  
  updated · PR · @noamr · 💬10 · topic: focus
- [whatwg/html#13360](https://github.com/whatwg/html/issues/13360) Calls to "hide popovers until" need to consider DOM mutation in the beforetoggle event  
  updated · Issue · @foolip · 💬5 · topic: popover
- [whatwg/html#13138](https://github.com/whatwg/html/pull/13138) Recheck document activity after the dialog beforetoggle event  
  updated · PR · @JinDX · 💬4 · topic: dialog

## 2. 議事録

- 2026-12-21 COGA TF: https://www.w3.org/2026/12/21-coga-minutes.html

## 3. フィード

(なし)

## 4. リリース

(なし)

## 5. 新規リポジトリ

- [canaone-ca/canada-one](https://github.com/canaone-ca/canada-one) ★1043 JavaScript — Explore nine mini apps for life in Canada, with English and Russian guides to transit, weather and local services.  
  topics: accessibility, canada, city-guide, classifieds, english-language, local-news, newcomers, offline-first
- [ken-0819/GVoice-Air](https://github.com/ken-0819/GVoice-Air) ★264 Java — GVoice Air｜全品牌 Android（Android 8–17）免 Root / Root 多 AI 语音快捷唤起、官方助手拦截与无障碍保活工具  
  topics: accessibility, android, chatgpt, circle-to-search, gemini, google-assistant, root, shizuku
- [yyexee/android-unseen-remote](https://github.com/yyexee/android-unseen-remote) ★208 Python — Android无感远控（无障碍覆盖层点击穿透 / GHOSTTAP 类）的防御向研究：记录 AOSP InputDispatcher 机制、可观测特征、修复建议，并附基于 adb 的只读检测脚本 check_a11y_abuse.py。  
  topics: accessibility, android, android-13, android-14, android-15, android-security, aosp, detection
- [Anamulhaque82/ms-word-cesaren](https://github.com/Anamulhaque82/ms-word-cesaren) ★132 HTML — Ms Word Cesaren formats documents — tracks revisions and flags accessibility issues.  
  topics: doc, document-editing, document-generation, docx, docx-template, docx-to-markdown, microsoft-word, ms-word
- [FangKuaiAAA/DSDiveX](https://github.com/FangKuaiAAA/DSDiveX) ★64 JavaScript — a voice-driven GUI computer-use agent. It drives your computer through rapid, thinking-disabled LLM rounds comparing and contrasting screenshots, with an observed action-to-action interval as low as 0…  
  topics: agentic-ai, agentic-workflow, agents, aiagent, aiagentic, aiagents, computer-use, deepseek
- [robzilla1738/blood-computer-use](https://github.com/robzilla1738/blood-computer-use) ★49 Objective-C — Let AI agents use the apps on your Mac in the background. MCP server, CLI, C library and Blood package.  
  topics: accessibility, ai-agents, blood-lang, computer-use, macos, mcp
- [benhsara1-cpu/vega-x-executor](https://github.com/benhsara1-cpu/vega-x-executor) ★49 HTML — Vega X Executor runs custom Luau scripts and decompiles accessible Roblox scripts.  
  topics: executor, keyless, luau-executor, roblox, script-executor, vega, vega-executor, vega-x
- [krishbuilds01/skyglide](https://github.com/krishbuilds01/skyglide) ★36 Swift — Free, open-source voice control for your computer. Talk and Skyglide clicks, types and opens apps on Mac, Windows and Linux. Powered by Gemini Live free tier. A free alternative to OpenAI Skydive.  
  topics: accessibility, ai-agent, computer-use, gemini, hands-free, macos, open-source, skydive-alternative
- [luizsdev/mindsurf](https://github.com/luizsdev/mindsurf) ★24 Swift — Open-source voice assistant for macOS. Talk, and it uses your Mac. On-device speech, your choice of AI model.  
  topics: accessibility, ai-agent, apple-silicon, computer-use, desktop-automation, macos, swift, voice-assistant
- [HS1CMU/SkySilent](https://github.com/HS1CMU/SkySilent) ★20 Python — The world’s first open-source silent speech interface for OpenAI Skydive. Talk to your Mac without talking to everyone else.  
  topics: accessibility, ai-agent, apple-silicon, computer-use, computer-vision, desktop-agent, dictation, lip-reading
- [velofy/fastdive](https://github.com/velofy/fastdive) ★19 Swift — Talk to your Mac and watch it work, through your own Claude Code. Free, for macOS, with an engine written in Rattle.  
  topics: accessibility, claude-code, macos, rattle, voice-assistant
- [DragOOneD01/TRIL-Nexus](https://github.com/DragOOneD01/TRIL-Nexus) ★18 Python — Open-source cognitive architecture for independent intelligence, continuous learning and reasoning on accessible hardware.  
  topics: 
- [cagoooo/tw-school-gongwen-autofill](https://github.com/cagoooo/tw-school-gongwen-autofill) ★17 JavaScript — 台灣學校行政公文自動化 Chrome 擴充功能（桃園市 ODIS／EDMS 與 XOOPS／NSS 實戰・MIT 開源）：一鍵簽辦、批次歸檔、PDF 轉 WCAG 2.2 無障礙校網公告與純本機轉寄，100% 本機運行、不接外部 AI、絕不碰自然人憑證 PIN 碼，附免安裝練習場與外縣市改造手冊  
  topics: accessibility, akai-edu-tools, automation, browser-extension, chrome-extension, civic-tech, edtech, education
- [FW1201/Visual-Design-for-Google-Workspace](https://github.com/FW1201/Visual-Design-for-Google-Workspace) ★17 Python — 專為 Google Slides、Docs、Sheets 打造的體系級 AI 視覺設計與內容轉譯插件（v2.4）：整合一級來源調查與三載體內容蒸餾、開屏適配排版、Nano Banana 3 原生透明 RGBA 直出與四大資產（素材圖／配圖／背景圖／邊框）管線、像素級 Copy Pocket 對比檢測（WCAG 2.1 AA）及 52 款純向量 SVG 圖示庫。  
  topics: ai-agent, antigravity, google-docs, google-sheets, google-slides, google-workspace, visual-design
- [snugui/snugui](https://github.com/snugui/snugui) ★16 TypeScript — 140 free React components for Tailwind CSS. Charts, forms, date pickers, sidebars, AI chat and more, with dark mode, keyboard and phones done. Works with shadcn/ui, Next.js and Vite.  
  topics: accessibility, base-ui, charts, claude-code, component-library, dark-mode, date-picker, design-system
- [caiovicentino/oculos-ia](https://github.com/caiovicentino/oculos-ia) ★14 C++ — Óculos com IA para pessoas com deficiência visual: sensor ultrassônico + câmera + voz em ESP32-S3 e hub em Python (protótipo open source)  
  topics: accessibility, blind, camera, esp32, esp32-s3, hc-sr04, open-source, platformio
- [rishibalanp12-cmyk/Local-Language-Accessibility](https://github.com/rishibalanp12-cmyk/Local-Language-Accessibility) ★13 Python — A Streamlit app that translates spoken or uploaded English audio into Tamil, Hindi, Telugu and Malayalam, with text and speech output.  
  topics: 
- [dazacode/bloodcn](https://github.com/dazacode/bloodcn) ★11 Shell — shadcn/ui for the Blood programming language: 61 native, accessible UI components, 8 themes in light/dark, zero-allocation frames, headless tests.  
  topics: blood, blood-lang, blood-language, command-palette, component-library, dark-mode, design-system, desktop-app
- [eonurk/hand-control](https://github.com/eonurk/hand-control) ★10 Swift — Control your Mac with your hand through the camera: point, click, drag, scroll and zoom without a mouse  
  topics: accessibility, gesture-control, hand-tracking, macos, menubar-app, swift
- [zeeekh35k/agent-browser](https://github.com/zeeekh35k/agent-browser) ★10 Python — What is agent-browser?  
  topics: accessibility, agent-browser, ai-agents, browser, cli, llm
- [mzsan/ethilume](https://github.com/mzsan/ethilume) ★9 Python — A behavioural design reviewer for AI tools. It explains why people act as they do, spots where design turns harmful, and gives you a fair version to build: 25 patterns with working code, labelled evid…  
  topics: accessibility, accessibility-testing, agent-skill, agent-skills, agent-skills-tools, agentic-ai, aiagent, aiagents
- [Abhijeet-ist/WindowFlow](https://github.com/Abhijeet-ist/WindowFlow) ★8 Swift — WindowFlow is a lightweight, native Swift menu bar app for macOS 14+. It raises and focuses the window under your pointer after a configurable dwell time, while safety guards prevent unintended switch…  
  topics: accessibility, appkit, hover-to-focus, macos, menu-bar-app, swift, swiftui, window-management
- [aladdinmhir/Bloopy-ui](https://github.com/aladdinmhir/Bloopy-ui) ★7 TypeScript — Accessible React components, charts and blocks. Copy them into your project and make them your own.  
  topics: accessibility, base-ui, charts, components, design-system, react, shadcn, shadcn-registry
- [ItzPhantomm/FluentFlow](https://github.com/ItzPhantomm/FluentFlow) ★7 Kotlin — Open-source Android AI voice dictation (Wispr Flow alternative) & Flow assistant: live voice-reactive pill, Termux Voice Keyboard, Accessibility guard, Rust core, whisper.cpp, Whisper Turbo, live mode…  
  topics: accessibility, ai-dictation, android, cloudflare-workers, gemma, input-method, jetpack-compose, kotlin
- [sazid63/ViLok](https://github.com/sazid63/ViLok) ★7 Rust — ViLok (Vibe-Locker) is my own lightweight, security-first programming language designed for vibe coders and beginners. With intuitive, English-like syntax, it aims to make software development accessi…  
  topics: ai-assisted-development, beginner-friendly, cross-platform, interpreter, language-design, looking-for-contributors, programming-language, rust
- [haider0072/Speck](https://github.com/haider0072/Speck) ★6 C# — Speck — Smooth, full-screen zoom for Windows. Hold Left Ctrl and scroll. Pin the view for precise screenshots.  
  topics: accessibility, csharp, mouse-wheel, screen-magnifier, screenshots, system-tray, trackpad, windows-11
- [buuzzy/Qura](https://github.com/buuzzy/Qura) ★5 Swift — Qura · macOS 原生实时视听桌面助手（Apple Silicon）· 实时看屏幕、听语音，直接操作电脑  
  topics: accessibility, ai-agent, computer-use, desktop-automation, gemini-live, macos, python, realtime
- [Nikhil-Vzo/perch](https://github.com/Nikhil-Vzo/perch) ★5 Java — Lightweight pure Java OpenGL ES 2.0 3D anime VRM companion for Android 56 bone rig with 30 articulated fingers, live wallpaper, custom 3D keyboard typing animation, zero bloat. Smooth on 2 GB RAM.  
  topics: 3d-character, 3d-companion, accessibility, android, anime, cel-shading, desktop-pet, gles2
- [kowinhtike/realtime-myanmar-subtitle-vision](https://github.com/kowinhtike/realtime-myanmar-subtitle-vision) ★5 Python — Realtime Myanmar Subtitle Vision (RMSV) — realtime screen subtitles read aloud in Burmese on macOS: overlay OCR → Text Tank → VoxNexus-MT → Nara Mini v1 TTS, with a web control panel.  
  topics: accessibility, apple-silicon, apple-vision, burmese, desktop-app, machine-translation, macos, myanmar
- [Harrypatria/ui-medic-skill](https://github.com/Harrypatria/ui-medic-skill) ★5 Python — AI-powered UI auditor and application doctor for vibe-coded and production web apps. Detect UX bugs, visual issues, broken interactions, accessibility gaps, and performance problems. Diagnose root cau…  
  topics: ai-agents, ai-coding, bug-detection, bug-detection-tools, claude-code, codex, design-system, front-end
- [Utkarsh-Sinha0/noca-desktop-mcp](https://github.com/Utkarsh-Sinha0/noca-desktop-mcp) ★4 Python — Open-source (Apache-2.0), local-first, cross-OS MCP server for NVIDIA NOCA. Unifies Desktop (:8000), Browser CDP (:8001), and Terminal (:8002) with focusless semantic actions, local OCR, DLP redaction…  
  topics: accessibility, ai-agents, browser-automation, cdp, claude-code, computer-use, computer-use-agent, cua
- [AliBakhshandeh/pulsewharf](https://github.com/AliBakhshandeh/pulsewharf) ★4 TypeScript — Finds why a web page is slow and how to fix it: web vitals, SEO, accessibility, network and errors in one dev widget and CLI, for any framework or none.  
  topics: accessibility, core-web-vitals, devtools, lighthouse, nextjs, performance, performance-budget, react
- [GaboGomezT/claryfyr](https://github.com/GaboGomezT/claryfyr) ★4 JavaScript — Understand, annotate and approve your coding agent's plans: guided read, animated diagrams, natural local voice, margin notes.  
  topics: accessibility, adhd, ai-agents, developer-tools, markdown, text-to-speech
- [avifenesh/softfall](https://github.com/avifenesh/softfall) ★4 Python — Tell your computer what to do and watch it happen. A voice orb for Linux and Mac that works with any model.  
  topics: accessibility, computer-use, gnome, linux, local-first, macos, mcp, voice
- [mutex-solutions/parachute](https://github.com/mutex-solutions/parachute) ★4 Rust — Open-source alternative to OpenAI Skydive for Linux (Omarchy/Hyprland) and Android, in Rust. Talk or type, and it uses your apps for you; on Android it runs on the phone itself.  
  topics: accessibility, agent, android, computer-use, hyprland, linux, mcp, omarchy
- [omarourrami0-droid/skypilot-android](https://github.com/omarourrami0-droid/skypilot-android) ★4 Kotlin — Talk to your Android phone and it does the tapping, in your real apps. Free Gemini key, OpenAI, Claude or your own model. MCP server for Claude Code and Cursor. No PC, no root.  
  topics: accessibility, ai-agent, ai-agents, android, android-agent, claude-code, computer-use, gemini
- [jvermaa/Lara](https://github.com/jvermaa/Lara) ★4 Swift — Lara: Local Agent that Runs and Acts. On-device voice assistant for macOS  
  topics: accessibility, apple-silicon, computer-use, llama-cpp, local-llm, macos, on-device-ai, privacy
- [Eagalon/nvidiator](https://github.com/Eagalon/nvidiator) ★4 Python — Nvidiator Android: an unofficial port of NVDA's sound, wording and add-on support to Android as an accessibility service.  
  topics: 
- [krnmsaikrishna/seo-breadcrumbs](https://github.com/krnmsaikrishna/seo-breadcrumbs) ★4 PHP — Responsive, accessible WordPress breadcrumb plugin with Schema.org BreadcrumbList JSON-LD, 8 visual styles, shortcode & widget. Published on WordPress.org.  
  topics: breadcrumbs, schema-org, seo, wordpress, wordpress-plugin
- [Trueamin/QRSmith](https://github.com/Trueamin/QRSmith) ★4 Python — Zero-dependency ISO/IEC 18004 QR Code studio & CLI with custom module shapes, gradients, center emblems, WCAG contrast auditing, batch CSV-to-ZIP export, and bilingual EN/FA RTL support.  
  topics: 
- [Yuzu482/freedive](https://github.com/Yuzu482/freedive) ★3 TypeScript — A computer-use assistant for DSH NEXT and DeepSeek. Approve each desktop action and verify the result with macOS Accessibility or Windows UI Automation (experimental). Source-only preview with an offl…  
  topics: accessibility, ai-agent, computer-use, deepseek, desktop-assistant, desktop-automation, dsh-next, dsh-plugin
- [cloudy-wong/lilac-ui-kit](https://github.com/cloudy-wong/lilac-ui-kit) ★3 TypeScript — Lilac UI Kit — 面向学习与项目管理工作台的开源 UI Kit：40 个原生 Web Components、3 套主题、4 个页面模板，框架无关，零运行时依赖。  
  topics: a11y, accessibility, component-library, css-variables, dark-mode, design-system, design-tokens, education
- [npitre/mixlab](https://github.com/npitre/mixlab) ★3 Python — Accessible digital audio workstation for the terminal  
  topics: 
- [itechmeat/typescript-fullstack-developer](https://github.com/itechmeat/typescript-fullstack-developer) ★3 TypeScript — Agent skill for full-stack TypeScript with Formal Verification: rules, templates and check scripts for Bun, React, Hono, Vite, Vitest, databases, auth, accessibility, security and more  
  topics: agent-skills, ai-agents, bun, claude-code, coding-agents, developer-tools, formal-verification, hono

### 活発な既存リポジトリ (stars≥200, 期間内に push)

- [chakra-ui/chakra-ui](https://github.com/chakra-ui/chakra-ui) ★40842 — Chakra UI is a component system for building SaaS products with speed ⚡️
- [radix-ui/primitives](https://github.com/radix-ui/primitives) ★19884 — Radix Primitives is an open-source UI component library for building high-quality, accessible design systems and web apps. Maintained by @workos.
- [mui/base-ui](https://github.com/mui/base-ui) ★11765 — Unstyled UI components for building accessible web apps and design systems. From the creators of Radix, Floating UI, and Material UI.
- [vercel-labs/ui](https://github.com/vercel-labs/ui) ★9300 — A library of behaviors for agents to build and drive the next generation of user interfaces.
- [webstudio-is/webstudio](https://github.com/webstudio-is/webstudio) ★9265 — Open source website builder and Webflow alternative. Webstudio is an advanced visual builder that connects to any headless CMS, supports all CSS properties, and can be hosted anywhere, including with …
- [ariakit/ariakit](https://github.com/ariakit/ariakit) ★8691 — Toolkit with accessible components, styles, and examples for your next web app
- [dequelabs/axe-core](https://github.com/dequelabs/axe-core) ★8091 — Accessibility engine for automated Web UI testing
- [skeletonlabs/skeleton](https://github.com/skeletonlabs/skeleton) ★6106 — Skeleton is an adaptive design system powered by Tailwind CSS.
- [chakra-ui/zag](https://github.com/chakra-ui/zag) ★5336 — Build your design system in React, Solid, Vue, Svelte or Vanilla. Powered by finite state machines
- [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) ★5325 — Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.
- [satnaing/astro-paper](https://github.com/satnaing/astro-paper) ★5266 — A minimal, accessible and SEO-friendly Astro blog theme.
- [pa11y/pa11y](https://github.com/pa11y/pa11y) ★4618 — Pa11y is your automated accessibility testing pal
- [britecharts/britecharts](https://github.com/britecharts/britecharts) ★3724 — Finished, accessible charts that any page, and any agent, can add with one script tag or one validated JSON config.
- [omgovich/react-colorful](https://github.com/omgovich/react-colorful) ★3578 — 🎨 A tiny (3,1 KB) color picker component for React and Preact apps
- [mathjax/MathJax-src](https://github.com/mathjax/MathJax-src) ★2421 — MathJax source code for version 3 and beyond
- [sadmann7/diceui](https://github.com/sadmann7/diceui) ★2149 — Accessible shadcn/ui components built with React, TypeScript, and Tailwind CSS. Copy-paste ready, and customizable.
- [peteonrails/voxtype](https://github.com/peteonrails/voxtype) ★1935 — Voice-to-text with push-to-talk for Wayland compositors
- [omgovich/colord](https://github.com/omgovich/colord) ★1914 — 👑 A tiny yet powerful JavaScript library for high-performance color manipulations and conversions
- [Read-Aloud/read-aloud](https://github.com/Read-Aloud/read-aloud) ★1814 — An awesome browser extension that reads aloud webpage content with one click
- [nimbra-mail/desktop](https://github.com/nimbra-mail/desktop) ★1581 — Blazing fast mail. No bloat. A native email client written in Rust.
- [cypress-io/cypress-documentation](https://github.com/cypress-io/cypress-documentation) ★1052 — Cypress Documentation for the Cypress App, API, Cypress Cloud, UI Coverage and Cypress Accessibility.
- [DresdenGman/QuietFrame](https://github.com/DresdenGman/QuietFrame) ★772 — QuietFrame — open-source AI glasses that stay quiet until they're sure.
- [qwikifiers/qwik-ui](https://github.com/qwikifiers/qwik-ui) ★695 — Qwik's Headless and styled component library
- [ng-primitives/ng-primitives](https://github.com/ng-primitives/ng-primitives) ★623 — Headless, composable primitives for building accessible UI components in Angular.
- [McShelby/hugo-theme-relearn](https://github.com/McShelby/hugo-theme-relearn) ★618 — Relearn the joy of building websites with Hugo
- [appica-dev/appica-ui](https://github.com/appica-dev/appica-ui) ★511 — Open-source React UI library with 75+ beautiful, accessible, themeable components for modern web apps and scalable design systems. Built on Base UI, Tailwind CSS and Motion.
- [Community-Access/accessibility-agents](https://github.com/Community-Access/accessibility-agents) ★482 — WCAG 2.2 AA accessibility review for AI coding tools: Agent Skills, an edit gate and accessibility scanners for Claude Code, GitHub Copilot, Gemini CLI and Codex.
- [qpst4/XGesture](https://github.com/qpst4/XGesture) ★480 — The ultimate open-source Android gesture & one-hand navigation suite. An all-in-one OHO+ (One Hand Operation+), FooView & Quick Cursor alternative with offline OCR and Shizuku.
- [qeude/Defi](https://github.com/qeude/Defi) ★435 — Scrolling tiling window manager for macOS, inspired by Niri and PaperWM. Free, native, keeps SIP on.
- [OskarGroth/ZeroKit](https://github.com/OskarGroth/ZeroKit) ★327 — An exploration of direct-to-Metal UI for Apple platforms in the agentic era.
- [public-ui/kolibri](https://github.com/public-ui/kolibri) ★295 — The accessible HTML-Standard
- [haxtheweb/webcomponents](https://github.com/haxtheweb/webcomponents) ★281 — Monorepo of HAX web components built with Lit and the DDD design system, published to npm as @haxtheweb/*
- [dembrandt/dembrandt-skills](https://github.com/dembrandt/dembrandt-skills) ★269 — Senior-level UX and design-system knowledge, packaged so your AI agent applies it automatically.
- [saurabhav88/EnviousWispr](https://github.com/saurabhav88/EnviousWispr) ★268 — Free, open-source macOS dictation and bot-free meeting notes on Apple Silicon, with sub-second local transcription and no subscription.
- [Access4all/adg](https://github.com/Access4all/adg) ★218 — Accessibility Developer Guide
- [nuxt-modules/html-validator](https://github.com/nuxt-modules/html-validator) ★205 — HTML validation for Nuxt

## 6. Awesome 系リストへの追加

(なし)

## 取得失敗

(なし)
