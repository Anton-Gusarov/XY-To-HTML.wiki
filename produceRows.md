Instead of a word **_elements_** which means ordinary elements on a web page there will be used word **_columns_**. Columns can be the same as elements but on other hand they contain rows in form of nested **_grids_** or tables.

 * Splits into rows and columns from the set of @columns which are absolutely positioned
 * @param columns array of columns which needs to be split into rows. Assorted columns.
 * @param nestedColumnsData The map which elements are complex columns. Complex columns contain an array of other columns which are nested into it. Initially this param has only 1 complex column which is all the elements.
 * @param allColumnsMap all columns at a time
 * @param columnId tells which id to use for newly created columns. Can be optimized.

function produceRows(columns, nestedColumnsData, allColumnsMap, columnId = 0)

Here goes the pseudo code

    produce a major column from all @columns
    create complexColumnQeueue with that element
    while (complexColumnQeueue.length)
        take column (i) from queue;
        find columns which are included in the current one
        make a copy from this column (currentComplexColToCheck). It will be used below to avoid unwanted patterns
        rows = []
        FOR how many columns (j) inside the current one
            Retrieve columns which are on a same row with @currentCol (kept as sameRowColumns)
             Find vertically mutually projected columns and group them. They will form new columns for further splitting
            IF not found any groups then add this new row set to the layer's grid and go to the start of loop
            ForEach groups
                Create a column from the current group
                IF the group equals currentComplexColToCheck then 
                    it is the case when 4 or more columns produce unsplittable rectangular and columns with absolute position appear. Some required actions.
                EndIf
                push the column to the complexColumnQeueue
                update several links and arrays to make this loop go on properly
                exclude obsolete columns from sameRowColumns
                sameRowColumns.push(the current column)
                rows.push(sameRowColumns)
            End forEach
        End FOR
        sort rows by top in order they to appear correctly in rendering
    End while