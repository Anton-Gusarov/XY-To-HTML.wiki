
    @rows Grid structure of a particular layer
    @heightChanged Elements with changed height
    @components All the elements of a particular layer. A layer may include other layers
    @val Basic change in pixels
    @heightChanges Already collected + given changes which the algorithm should be considering
    calcNewTopPositions(rows, heightChanged, components, val, heightChanges)

This function calculates all the changes for Y coordinate caused by @heightChanged elements within a particular layer presented by @components.

Collecting affected elements by every given @heightChanged with the help of specific functions crawling the grid structure
