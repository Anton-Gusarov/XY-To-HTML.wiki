The purpose of this function is to transform input of absolute positioned elements into the data looking as below.

    [
        {
            block: {id: 1, minX:0, minY: 0, ..., zIndex: 100 },
            items: [{id: 2, minX:10, minY: 10, ... }, {id: 3, minX:10, minY: 100, ... }] 
        },
        {
            block: {id: 1, minX:0, minY: 0, ..., zIndex: 90 },
            items: [{id: 2, minX:10, minY: 10, ... }, {id: 3, minX:10, minY: 100, ... }] 
        },
        ...
    ]

The block means a container which has other elements in it like if it would be a picture with some text inside. The function identifies these containers and their internal elements out from a given array of elements. Then it sorts these blocks by zIndex, starting with the most nested (higher zIndex) block.
We produce grid for every layer independently. Elements on the page without block will also produce a grid.

The implementation may seem not straightforward but in case any interest it is possible to understand.