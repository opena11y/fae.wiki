New versions of [AInspector for Firefox](https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/) and the [Functional Accessibility Evaluator](https://fae.disability.illinois.edu) (FAE) are now available. These open source web accessibility evaluation and inspection tools were developed by the [DRES Accessible IT Group](https://accessibleit.disability.illinois.edu/) at the University of Illinois Urbana-Champaign. The new versions of AInspector (2.0) and FAE (2.3) utilize the new version of the [OpenAjax Evaluation Library](https://github.com/opena11y/evaluation-library) (1.3) that supports the requirements of the [ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/) and [ARIA in HTML](https://www.w3.org/TR/html-aria/) specifications.

## Open Source Tools (Free to use)
* [AInspector for Firefox 2.0](https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/): a browser extension for evaluating individual pages.<br/>URL: https://addons.mozilla.org/en-US/firefox/addon/ainspector-wcag/
* [Functional Accessibility Evaluator 2.3](https://fae.disability.illinois.edu): a web application for evaluating pages in a website.<br/>URL: https://fae.disability.illinois.edu

## AInspector for Firefox 2.0

### Importance of Sidebar
The use of the *Firefox Sidebar* is an important feature not available in the Chrome browser.  Once the sidebar is open, it remains open, automatically updating the evaluation as you select links or move to other tabs.   The evaluation can optionally be delayed to allow you to change the state of a web application (e.g. open a menu) and get an evaluation on the new state of the page.
 
### Major New Features 
* Export button in all views (Summary, Rule Results, Element Results) for saving evaluation results in either CSV or JSON file formats.
* Element results view now provides significantly more detailed information on a particular element result.
* Copy button for copying information in the Rule or Element views to the clipboard.
* Keyboard shortcuts for Back, View, Export, Rerun and Copy buttons.
* Text in the Rule or Element views is now "selectable" for copying to the clipboard.

*Try them out and let us know what you think*

### Other Changes
* Improved element highlight feature in rule result view.
* Improved keyboard focus styling indicator to supprt high contrast modes.
* Renamed extension from "AInspector WCAG" to "AInspector", since most people just call it AInspector
* Removed ARIA Transitional ruleset from the options, since the reduced requirements are no relevant to modern web design. This change simplifies the user interface.

## Major Changes OpenA11y Evaluation Library 1.3
1. Added methods ElementResult object for use in AInspector Element Results view:
    * getTagName
    * getHTMLAttributes
    * getAriaAttributes
    * getAccessibleNameInfo
    * getColorContrastInfo
    * getVisibilityInfo
2. Added support for analyzing custom elements with "open" shadow DOM.
3. Added support for analaying SLOT element content.
4. Updated WIDGET 16 to only require manual checking of custom elements with closed shadow DOMs.
5. Fixed bugs with landmark rules related to header and footer elements.
6. Removed ROLE_* rules from strict ruleset on role restrictions for certain HTML elements. The requirements are now part of the new HTML_3 rule which is more robust and is based on the ARIA in HTML specification requirements.




