Optimises rows structure when columns must be as higher as possible. That means the algorithm must split rows one by one and merge adjacent rows if possible. The exact logic what it does: suppose symbol 0 is an element
### Case 1.
0 0 0

0 0 0

6 elements and according to produceRows we have 2 rows with 3 elements each. But we need 1 row and 3 columns containing 2 elements.
### Case 2.
0   0

  0

3 elements and according to produceRows we have 2 rows. Instead we must have 1 row and 3 columns.

### Case 3
0 | 0

0 0 |

| | 0

Here it also must be 1 row and 3 columns

### Case 4
0 0 0

00| 0

0 0 0

Here it is 1 row and 2 columns.

Finally, we can say that the function merges all possible rows and creates new columns if two rows can be united into single.
 * @param rowsOriginal row-column grid structure for merging
 * @param nestedColumnsData map of complex columns containing array of its nested columns
 * @param allColumnsMap all the columns at a time

### Pseudo code

    rowSet = []
    forEach row in @rowsOriginal (i)
        rowSet.push(row)
        IF next row exists
            add the next row for checking
            find vertically mutually projected columns and group them. They will form new columns for further splitting.
            Keep adding rows until number of groups more than 1. Continue loop.
        End IF
        create groups from the yielded row set
        sameRowColumns = []
        forEach groups
            create a column for this group
            update links and include this column to all necessary registers
            sameRowColumns.push(column)
            // The below loop is interesting. We produce rows from the given group and then recursively call mergeRows on that row set and compare number of rows before and after. Do this until algorithm stuck and cannot compress further. 
            while diff is present
                before = produceRows(group)
                after = mergeRows(before)
                diff = before.length - after.length
            end while
            Include in the column this new row set
        end forEach
        finalRows.push(sameRowColumns)
    end forEach