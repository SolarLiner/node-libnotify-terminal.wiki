This page shows common use cases of the module, written in TypeScript.

## Simple "fire and forget" notification
```typescript
import { Notification } from "node-libnotify-terminal";
Notification.fire("Application title", "Notification body", "Notification title");
```

Note that the body is before the title, as only the body is required to fire a notification.

## Adding a button to the notification
