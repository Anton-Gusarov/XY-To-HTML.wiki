## Introduction
This code is a modified part of the online application for constructing websites. Considering WIX as this application this code corresponding for a rendering HTML from a page which a user has created at this application. That is given an array of absolute positioned elements - buttons, pictures create HTML output which can be used as a normal HTML page. Important constraint here is that the page must look like a result of hand crafted work without any absolute positioned elements but only normal layout.
## Main parts
1. Produce a data structure that is passed to the second part which is rendering
2. Render given data structure as HTML and get a string output. (React component can be used)
3. Feature. Text elements may change their heights if a user changes font size in settings in the app. So that a system must adjust a page and extend or push all required elements in order to fit Text elements within given widths.
## Pseudo code for part 1
    cols = {"1": {minX, minY, maxX...}} // Elements. Format is specific
    layers = getLayers(cols) // Produce groups where some elements are nesting others
    forEach group // for each group produce a grid structure
        Identify overlapping components and filter them out. Render them later
        rows = produceRows(group) // Horizontal part of a grid
        rows = mergeRows(rows) // Separate function for merging rows wherever possible in order to make columns higher
        Here goes some logic to adjust data structure