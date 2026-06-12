```markdown
# Design: Notification Service

## Technical Approach
The Notification Service uses Node.js for application server logic with RabbitMQ to ensure reliable message queuing and delivery of notifications. Interaction with user preferences is handled by querying the User Preference Service.

## Architecture Decisions
- Use RabbitMQ for message brokering.
- Implement RESTful APIs to manage notifications and preferences.

## Data Flow
1. Receive notification trigger.
2. Retrieve relevant user preferences.
3. Queue message in RabbitMQ.
4. Deliver notification.

## Components
- **Notification Manager**: Processes and dispatches notifications.
- **Preference Manager**: Handles CRUD operations on user preferences.
- **Queue Interface**: Ensures all messages are processed and delivered reliably.

## External Service Interactions
- User Preference Service for managing and retrieving user preferences via RabbitMQ.
```