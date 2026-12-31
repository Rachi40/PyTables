Select nothing with empty lists, masks and slices

Selecting columns or rows with a mask fails if the mask happens to have no `True`:

```python
>>> array.shape
(5, 3)
>>> array[:, column_sums > 100]
IndexError: Empty selections are not allowed (axis 1)
```

The same happens with an empty list of indices, and if a slice next to a list is empty (`array[[0, 2], 5:]`). So code that works with most data fails when nothing matches, both for reading and for writing. A regular selection such as `array[5:, 0]` and a mask of the full shape already work.

An empty selection now gives an empty array with the same shape as in NumPy, and assigning to it does nothing. `array[[]]` on an array with several dimensions already worked, but the result had the shape `(0,)` instead of `(0, 3)`.

These keys were in the tests as "Valid selections for NumPy, but not for PyTables (yet)". I moved them to the keys that work, which are compared with NumPy for reading and writing, and added some more. An index that is out of bounds is still an error, also next to an empty list.

Assisted by Claude Code
