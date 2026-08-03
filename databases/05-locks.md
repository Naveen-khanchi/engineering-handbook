# Locks

## Source Notes

### Why?

- Prevent race conditions.
- Example
- Stock = 1
- ↓
- Two users buy simultaneously
- ↓
- Without Lock
- ↓
- Stock = -1
### Types

- Shared Lock
- Multiple reads
- Exclusive Lock
- One write
- Others wait
- Laravel
- lockForUpdate()
