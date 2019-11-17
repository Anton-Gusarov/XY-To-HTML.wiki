
    @rows Grid structure of a particular layer
    @heightChanged Elements with changed height
    @components All the elements of a particular layer. A layer may include other layers
    @val Basic change in pixels
    @heightChanges Already collected + given changes which the algorithm should be considering
    calcNewTopPositions(rows, heightChanged, components, val, heightChanges)

This function calculates all the changes for Y coordinate caused by @heightChanged elements within a particular layer presented by @components.
We use graph algorithm in this function. We produce a graph with vertices which are all elements and edges from an extending element to affected. Note that a single element can be affected by many other elements (Texts and containers). This algorithm let us calculate Y differences easy and efficiently by calculating the longest path for affected element from each element that caused its movement. Text element can also be affect by another Text element so that some button below can be affected twice. We calculate the longest path consisting of all possible chains.

    Collecting affected elements by every given @heightChanged with the help of specific functions crawling the grid structure
    Produce a graph
    forEach @heightChanged
        Dijkstra from all vertices
        Take the longest from the current @heightChanged item
    end forEach
    return all elements with modified Ys