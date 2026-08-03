# Caching

## Source Notes

- Flow
- User
- ↓
- Redis
- ↓
- Hit?
- ↓
- Yes
- ↓
- Return
- ↓
- No
- ↓
- DB
- ↓
- Save Redis
- ↓
- Return

### Cache Hit

- Data found in Redis.

### Cache Miss

- Data not found.
- Fetch from DB.

### Cache Stampede

- Cache Expired
- ↓
- 10000 Requests
- ↓
- 10000 DB Queries
- Solution
- Redis Lock
- Refresh before expiry
- Stale Cache

### Redis Lock

- Only one request rebuilds cache.
- Others wait.
