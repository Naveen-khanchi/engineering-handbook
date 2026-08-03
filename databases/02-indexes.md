# Indexes

## Source Notes

### What is an Index?

- An index is a data structure that helps the database locate rows quickly without scanning the entire table.
### Types

- Primary Index
- Unique Index
- Composite Index
- Full Text Index
### Why indexes improve reads?

- Instead of scanning every row, the database directly locates the required data.
### Why inserts become slower?

- Whenever data is inserted/updated/deleted, indexes must also be updated.
