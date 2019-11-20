## Introduction
This code is a modified part of the online application for constructing websites. Considering WIX as this application this code corresponding for a rendering HTML from a page which a user has created at this application. That is given an array of absolute positioned elements - buttons, pictures create HTML output which can be used as a normal HTML page. Important constraint here is that the page must look like a result of hand crafted work without any absolute positioned elements but only normal layout.

The functions in which you may be interested are listed in the menu to the right ------------------->
Seems like this github wiki is not the best way to document the code
## Main parts
1. Produce a data structure that is passed to the second part which is rendering
2. Render given data structure as HTML and get a string output. (React component can be used)
3. Feature. Text elements may change their heights if a user changes font size in settings in the app. So that a system must adjust a page and extend or push all required elements in order to fit Text elements within given widths.
## Pseudo code for part 1
Before reading pseudo code note that every unfamiliar function can be found in the menu on the right

    cols = {"1": {minX, minY, maxX...}} // Elements. Format is specific
    layers = getLayers(cols) // Produce groups where some elements are nesting others
    sort layers with the most nested coming first
    forEach layer // for each layer we produce a grid structure
        Identify overlapping components and filter them out. Render them later
        rows = produceRows(layer) // Horizontal part of a grid
        rows = mergeRows(rows) // Separate function for merging rows wherever possible in order to make columns higher
        Here goes some logic to adjust data structure
    end forEach
Part 2 is easy
## Pseudo code for part 3
    cols = {"1": {minX, minY, maxX...}} // Elements. Format is specific
    layers = getLayers(cols) // Produce groups where some elements are nesting others
    sort layers with the most nested one coming first
    produce grid structure from Part1
    // Below: collect all the changes of non-Text elements caused by Text elements. It is function getPushdownChanges
    forEach layer
        get layer's element from grid structure
        find inside the layer all the elements that extend. It can be either Text or a some picture containing Text
        append inside the layer a special measure element that will show us a height by which the layer's main element (container) was extended
        calculate changes for all elements below every changing element (Text or a container). It is the function calcNewTopPositions
        remove measure element
        calcNewTopPositions doesn't give changes for those elements which are inbound to containers of the current layer. So that we must calculate changes for them too.
    end forEach