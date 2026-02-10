## Product Choice
- **Product name:** Telegram
- **Link:** https://telegram.org
- **Short description:** Secure messaging app with cloud storage, channels, and bots.

## Main components
![Telegram Component Diagram](../../../docs/diagrams/out/telegram/component-diagram/Component%20Diagram.svg)

[Telegram Component Diagram Code](../../../docs/diagrams/src/telegram/component-diagram/component-diagram.puml)

### Selected components:

1. **MTProto Server** - Handles encrypted message transmission between clients and servers.
2. **Storage Service** - Manages cloud storage for media files and documents.
3. **Contact Sync Service** - Synchronizes user contacts across devices.
4. **Message Queue** - Handles asynchronous processing of messages and notifications.
5. **Bot API** - Provides interface for third-party bot developers.

## Data flow
![Telegram Sequence Diagram](../../../docs/diagrams/out/telegram/sequence-diagram/Sequence%20Diagram.svg)

[Telegram Sequence Diagram Code](../../../docs/diagrams/src/telegram/sequence-diagram/sequence-diagram.puml)

### Group: Message Sending Flow
1. User sends message from client app
2. MTProto encrypts message and sends to server
3. Server validates user session
4. Message stored in database
5. Notification sent to recipient via push service
6. Recipient receives and decrypts message

**Components interaction:** Client → MTProto Server → Database → Push Service → Recipient Client  
**Data exchanged:** Encrypted message, user session tokens, message metadata.

## Deployment
![Telegram Deployment Diagram](../../../docs/diagrams/out/telegram/deployment-diagram/Deployment%20Diagram.svg)

[Telegram Deployment Diagram Code](../../../docs/diagrams/src/telegram/deployment-diagram/deployment-diagram.puml)

### Deployment description:
MTProto servers are deployed globally across multiple data centers for low latency. Storage services use distributed databases. Load balancers distribute traffic across instances.

## Assumptions
1. I assume Telegram uses end-to-end encryption for secret chats but not for regular cloud chats.
2. I assume the storage system implements deduplication for media files to save space.
3. I assume there's a geo-distributed cache layer for frequently accessed data.

## Open questions
1. How does Telegram handle data consistency across multiple data centers?
2. What specific database technology is used for message storage?
3. How does the bot API scale to handle millions of requests?
