# Comparing two arrays — primitive element values

## Retrieving diff — adds(+) and deletes(-)

This comes up a lot, especially in the case of bulk state changes where we need to know which IDs have been removed and/or added. Some fundamentals to consider:

### Does a bulk change make sense?

List updates will often persist immediately in the case of additions and removals. This means an add or remove operation is limited to one ID at a time. However, sometimes it makes sense to defer persistence until a "Save" or "Apply" button is clicked. In this case, the operation is "bulk" in nature. Whether or not to do this may depend on:

* Whether the interface still indicates an edit state (text input adds vs. string adds)
* Whether performance/waste occurs as a result of one-at-a-time operations (user can't see the results of a search until they select "Apply")

### Option 1: Use a set

```js
const incomingValues = new Set(v)
const currValues = [...currPersistedValues]

let i = currentValues.length

// Handle deletions between current and new
while (i--) {
  let existingValue = currentValues[i]

  // Can this existing value be deleted from the new value set? If not,
  // the existing value has been deleted in this change. This also takes
  // care of values that have not changed.
  if (!incomingValues.delete(existingValue)) {
    currentValues.splice(i, 1)
  }
}

// Handle additions: only added values remain at this point
this.internalValue.push(...incomingValues)
```

🟢 Use of set/map lookup is performant
🟢 Decently concise
🟡 Duplicates might need removal?
🟡 Provides merged output, but could be changed to provide adds and deletes