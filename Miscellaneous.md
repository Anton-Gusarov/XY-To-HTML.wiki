## createVerticalSaturatedGraph
It is a graph with vertices of all the elements and edges from every element down to other element which intersects projectile of the first element. The projectile heads down to the bottom of page.

## Convenient search for overlapped elements
    
    createVerticalSaturatedGraph(elements)
    Find strongly connected components.

## Convenient search for mutually projecting elements by X. Needed to produce columns inside a row.

    createVerticalSaturatedGraph(elements)
    Find connected components.

## findPathToComponent. Crawl for particular column number inside recursive data structure and return the path

    forEach row (i)
        forEach column (j)
            IF column id equals to required return [i, j]
            IF column.rows.length > 0
                nestedPath = findPathToComponent(column.rows, componentId)
                IF nestedPath && nestedPath.length > 0 return [i, j, 'rows'].concat(nestedPath)
            EndIF
        end forEach
    end forEach
    return []

## findComponentsFurtherInPath. Collect all the elements down the way after a specified element

    // Takes path to current component's column. Shifts to the next row. Collects components inside those rows traversing further within group.
    // Structure of the path is ['rows', i, 'columns', j, ['rows', i, 'columns', j]]
        path = [...pathInitial] // with this array we will gradually access data inside entire given data
        components = []
        while path.length > 0
            rowCounter is an increment like rows[rowCounter]
            extract row from entire _path_
            while row // while there are rows in the column
                columnCounter starts with 0 always
                modify path with columnCounter
                extract column
                while column // while there are columns
                    collect all the elements inside this column
                    increase columnCounter and extract column
                end while
                reset column to 0 in path
                increase rowCounter and extract row from new path
            end while
            make level up in path, i.e. we need to collect all elements below the initial path
        end while