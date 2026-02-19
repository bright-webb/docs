# WebSocket Tasks

OpsNode allows for real-time communication within workflows via WebSockets.

## Configuration

The task kind is `websocket`.

### Parameters

| Parameter | Type    | Required | Description                                      |
| :-------- | :------ | :------- | :----------------------------------------------- |
| `event`   | string  | Yes      | The event name to broadcast.                     |
| `channel` | string  | No       | The channel to broadcast on. Default: `default`. |
| `data`    | object  | No       | The payload to send.                             |
| `persist` | boolean | No       | Whether to persist the message in history.       |

## Examples

### Broadcasting a Status Update

```yaml
- name: broadcast_status
  kind: websocket
  params:
    event: "workflow.processing"
    channel: "user_${input.user_id}"
    data:
      progress: 50
      message: "Processing data..."
```

## Output

- `success`: Boolean indicating if the broadcast was successful.
- `client_count`: The number of clients currently subscribed to the channel.
