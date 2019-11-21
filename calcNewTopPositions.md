
    @rows Grid structure for a particular layer
    @heightChanged Elements with changed height
    @components All the elements of a particular layer. A layer may include other layers
    @val Basic change in pixels which a user made
    @heightChanges Already collected + given changes which the algorithm should be aware of
    
    calcNewTopPositions(rows, heightChanged, components, val, heightChanges)

This function calculates all the Y changes caused by @heightChanged elements within a particular layer presented by a list @components.

We use graph algorithm in this function. We produce a graph where vertices are the all @components and edges come from an @heightChanges elements down to affected ones (so that direction is down). Note that a single element can be affected by many other elements (Texts and containers) from above. This algorithm let us calculate Y differences for affected elements easy and efficiently. It calculates the longest path to affected element from every @heightChanges elements. Text element can also be affected by another Text element so that some button below can be affected twice. This function calculates the longest path by making all possible chains that affected every single element.

    Collect elements which are affected by every given @heightChanged elements with the help of specific functions which are crawling the grid structure
    Produce a graph
    forEach @heightChanged
        Dijkstra from all vertices
        Take the longest from the current @heightChanged item
    end forEach
    return all elements with modified Ys