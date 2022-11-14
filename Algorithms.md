## Comparing two arrays

This comes up a lot, especially in the case of bulk state changes where we need to know which IDs have been removed and which IDs have been added. Some fundamentals to consider:

### Does a bulk change make sense?

List updates will often persist immediately in the case of additions and removals. This means an add or remove operation is limited to one ID at a time. However, sometimes it makes more sense to defer persistence until a "Save" button is clicked. In this case, the operation is "bulk" in nature.