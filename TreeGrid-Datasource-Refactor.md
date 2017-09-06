h1. Problematic

The current tree grid implementation is married to the idea that the source is a flat list of rows with a parent/child relationship defined in the data using a parentId property. This translates poorly to a situation where the contents of any parent are fetched asynchronously. 

h1. Components and Responsibilities

A tree grid requires three components:
- TreeGrid extension, that takes care of the view side of things (expand/collapse toggles...)
- TreeGridDataSource, which transforms the tree into a flat structure, taking into consideration which treenodes are expanded or collapsed
- TreeSource, which represents the hierarchical data

h2. TreeSource

The TreeSource is the interface between the actual data source and the TreeGridDataSource. If necessary, this TreeSource needs to be aware of sorting and filtering. It needs to communicate changes to its data through events to the TreeGridDataSource.

It has the following methods:
- getRecordCount(): number // returns the total number of rows in the grid (optional)
- getRootNodes(): Promise<any[]> // returns the root nodes
- hasChildren(parent: any) // returns whether the given node has children
- getChildren(parent: any): Promise<any[]> // returns child nodes
- getChildCount(parent: any): number // returns the number of children in the given node (optional)
- filter(predicate: function) // tells the treesource to apply the filter and trigger any data change events (optional, only required if filtering is enabled on the grid)
- sort(comparator: function) // tells the treesource to apply the sorting and trigger any data change events (optional, only required if sorting is enabled on the grid)
- getStatistics(): object // return the grid statistics
- getRecordById(id: any): any // return the record with the given id; this id will already have been known so retrieve from a cache (no Promise return value allowed here)