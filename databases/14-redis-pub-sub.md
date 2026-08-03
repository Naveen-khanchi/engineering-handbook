# Redis Pub/Sub

## Source Notes

### Redis Lock

- Publisher sends message.
- Subscribers receive instantly.
- Publisher
- ↓
- Redis Channel
- ↓
- Subscriber A
- Subscriber B
- Subscriber C
### Good for

- Chat
- Notifications
- Live Dashboard
### Not for

- Payments
- Banking
- Orders
- Because messages are not stored.
