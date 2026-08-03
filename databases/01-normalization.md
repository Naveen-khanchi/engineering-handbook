# Normalization

## Source Notes

### What is it?

- Normalization is the process of organizing database tables to reduce data redundancy and maintain data integrity.
### Types

- 1NF
- Atomic values
- No repeating groups
- 2NF
- Remove partial dependency
- Every non-key column depends on the whole primary key
- 3NF
- Remove transitive dependency
- Non-key columns depend only on the primary key
### Advantages

- Less duplicate data
- Better consistency
- Easier maintenance
### Disadvantages

- More JOINs
- More complex queries
- Sometimes slower reads
