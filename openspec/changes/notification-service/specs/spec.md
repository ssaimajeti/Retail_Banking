```markdown
# Technical Specification: Notification Service

## Purpose
Provide notifications to users for account-related activities.

### Requirements
#### Scenario 1: Sending Notifications
- **Given** a user activity occurs,
- **When** it requires notifying the user,
- **Then** the service SHALL send a notification via the configured channels.

#### Scenario 2: User Preference Configuration
- **Given** a user wishes to update notification preferences,
- **When** they submit updates via the API,
- **Then** the service SHALL save these preferences.

### Technologies & Runtime
- Node.js for service execution.
- RabbitMQ for messaging and queuing.

### APIs
- **GET /api/notifications**: Fetch notifications.
- **POST /api/notifications**: Send a new notification.
- **GET /api/notifications/preferences**: Retrieve user preferences.
- **PUT /api/notifications/preferences**: Update preferences.

### Components
- Notification Manager: Handles dispatching notifications.
- Preference Manager: Manages user settings.
- Message Queue Interface: Interacts with RabbitMQ.

### Data Models
- **Notification**: includes fields like `id`, `message`, `timestamp`, `userId`.
- **UserPreferences**: includes fields `userId`, `preferenceType`, `isEnabled`.

### Interactions with Dependencies
- Communicates with User Preference Service over RabbitMQ to fetch and update preferences.
```