# WAL (PostgreSQL)

## Source Notes

- WAL = Write Ahead Log
- Flow
- INSERT
- ↓
- Write WAL
- ↓
- Update Database
- ↓
- Replica receives WAL
- ↓
- Replay WAL
