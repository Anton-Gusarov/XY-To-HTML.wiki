Check out [Video](https://youtu.be/QpLER7wC8X4)

## Introduction
This code is a modified part of the existing online application for constructing websites. If you recall WIX then we can say that this code corresponds for rendering final HTML from a page with absolute positioned elements how it is out there. In other words given an array of absolute positioned elements - buttons, pictures - create HTML output which can be used as a normal HTML page. Important constraint here is that the page must look like a result of hand crafted work without any absolute positioned elements but only normal layout.

All the unknown functions are explained via links in the menu to the right ------------>

## Main parts
1. Produce a required data structure from absolute positioned elements.
2. Render given data structure as HTML and get a string output. (React component can be used instead)
3. Feature. Text elements may change their heights due to if a user decides to change a font size in settings. In response to that a system must adjust a page: extend containers and push all below placed elements in order to fit Text elements within its containers.
## Pseudo code for part 1
Before reading pseudo code I remind that every unfamiliar function can be found in the menu on the right

    cols = { "1": { minX: 0, minY:0, maxX:100, maxY:100... }} // Absolute elements.
    layers = getLayers(cols) // Produce groups where containers are nesting other elements. See docs.
    sort layers where the most nested layer/element appears first
    forEach layer // Every layer will have own grid structure
        Identify components which stacked onto each other (overlapping) and filter them out. Render them later
        rows = produceRows(layer) // First stage of making a grid. See docs
        rows = mergeRows(rows) // Merge rows wherever it's possible in order to make columns higher. See docs
        Here goes some logic to adjust data structure
    end forEach
Part 2 is easy

## Pseudo code for part 3
Text elements are increasing. They are called extending elements. In order to preserve page looking good we must adjust all the elements, i.e. the elements which contain Texts (containers) and some buttons below Texts. These elements must be either increased in height (containers) or pushed down. Such elements called affected. The feature works as follows:
1. Produce the grid for the entire page
1. Find all the extending Text elements and their paths inside the grid data structure.
1. Collect the elements affected by those extending Text elements i.e. which contained below them down through the data structure. It means we parse data structure down the path and collect them all together.
1. Produce directed graph
1. Apply Dijkstra's algorithm to find out all the maximum changes for Y coordinate for affected elements. See docs for more details.
1. Calculate new heights starting form the most nested element up to entire page and eventually getting new positions and sizes for all elements. 

Pseudo code

    cols = { "1": { minX: 0, minY:0, maxX:100, ... }} // Elements. Format is specific
    layers = getLayers(cols) // Produce groups where some elements are nesting others
    sort layers where the most nested layer appears first
    produce grid structure from Part1
    // Below: collect all the changes of non-Text elements caused by Text elements. Below comes the function getPushdownChanges from Code.
    forEach layer
        get layer's element from grid structure
        find inside the layer all the elements that being extended. It can be either Text or a some picture containing Text
        append inside the layer a special measure element that will show us a height by which the layer's main element (container) will extend
        calculate "Y" changes for all elements below every changing element (Text or a container). It is the function calcNewTopPositions. See docs
        calculate height changes based on yielded Y changes
        remove measure element
        calcNewTopPositions doesn't give changes for those elements which are inbound to containers of the current layer. So that we must calculate "Y" changes for them too.
    end forEach
