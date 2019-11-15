## Introduction
This code is a modified part of the online application for constructing websites. Considering WIX as this application this code corresponding for a rendering HTML from a page which a user has created at this application. That is given an array of absolute positioned elements - buttons, pictures create HTML output which can be used as a normal HTML page. Important constraint here is that the page must look like a result of hand crafted work without any absolute positioned elements but only normal layout.
## Main parts
1. Produce a data structure that is passed to the second part which is rendering
2. Render given data structure as HTML and get a string output. (React component can be used)
3. Feature. Text elements may change their heights if a user changes font size in settings. So that a system must adjust a page and extend or push all required elements in order to fit Texts within given widths.