The [Functional Accessibility Evaluator](https://fae.disability.illinois.edu) (FAE) and [AInspector WCAG for Firefox](https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/) are open source web accessibility evaluation and inspection tools developed by [DRES Accessible IT Group](https://accessibleit.disability.illinois.edu/) at the University of Illinois in Urbana/Champaign. The new version of FAE and AInspector WCAG are using the new version of the [OpenAjax Evaluation Library 1.2](https://github.com/ainspector/a11y-evaluation-library) that supports the requirements of [ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/) and [ARIA in HTML](https://www.w3.org/TR/html-aria/) specifications.

## Open Source Tools (Free to use)
* [Functional Accessibility Evaluator 2.2](https://fae.disability.illinois.edu) for spidering websites for accessibility features and issues.<br/>URL: https://fae.disability.illinois.edu
* [Functional Accessibility Evaluator 2.2 (Institutional Version)](https://fae.illinois.edu) for spidering websites for accessibility features and issues.<br/>URL: https://fae.illinois.edu
* [AInspector WCAG 1.1 for Firefox](https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/) browser extension to evaluate individual pages.<br/>URL: https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/

## Major Changes OpenAjax Library 1.2
* Updated Widget rule references to use W3C WCAG 2.1 specification, W3C ARIA 1.2 specification, W3C ARIA Authoring Practices, MDN resources for ARIA and Web Foundation references for ARIA.
* Updated references to remove references to iCITA website.
* Updated references to include W3C WAI Web Accessibility Tutorials.
* Updated regression tests based on ARIA 1.2 changes.
* Fixed bugs in CONTROL 11 rule on unique names for submit and reset buttons when there are multiple forms.
* Fixed bugs in WIDGET 7 rule on owned elements.
* Fixed bugs in WIDGET 8 rule related to being owned by another element.
* Fixed bugs in WIDGET 9 rule related to having required parent roles.
* Fixed bugs in WIDGET 10 rule related to range control attributes.
* Changed WIDGET 13 to test for name prohibited requirement (from prohibiting any ARIA markup and this original rule was not included in any rulesets).
* Added HTML 3 rule to support W3C ARIA in HTML specification.
* Added WIDGET 15 rule to test for use of deprecated ARIA states and properties on selected roles.
* Added WIDGET 16 rule to raise awareness of web components being used on a page and the need for manual checking.





