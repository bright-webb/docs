# Notification Tasks

Send multi-channel notifications to users or external platforms.

## Overview

The `notification` task supports sending messages through multiple channels simultaneously, including Email, SMS, Push (WebSocket), and more.

## Configuration

The task kind is `notification`.

### Core Parameters

| Parameter        | Type   | Required | Description                                                    |
| :--------------- | :----- | :------- | :------------------------------------------------------------- |
| `channels`       | array  | Yes      | List of channels to notify (e.g., `["email", "sms", "push"]`). |
| `[channel_name]` | object | Yes      | Configuration block for each channel listed in `channels`.     |

---

### Channel Configurations

Each channel requires specific parameters within its configuration block.

#### Email Channel (`email`)

| Parameter     | Type   | Required | Description                                  |
| :------------ | :----- | :------- | :------------------------------------------- |
| `config_ref`  | string | Yes      | Reference to an SMTP config workflow.        |
| `to`          | string | Yes      | Recipient email address.                     |
| `subject`     | string | Yes      | Email subject line.                          |
| `message`     | string | No       | Plain text body (optional if template used). |
| `template_id` | string | No       | ID of a template to use.                     |
| `variables`   | map    | No       | Variables for template substitution.         |

#### SMS Channel (`sms`)

| Parameter    | Type   | Required | Description                                      |
| :----------- | :----- | :------- | :----------------------------------------------- |
| `config_ref` | string | Yes      | Reference to SMS provider config (e.g., Twilio). |
| `to`         | string | Yes      | Recipient phone number (E.164 format).           |
| `message`    | string | Yes      | SMS text content.                                |

#### Push Channel (`push`)

Uses the WebSocket server to push real-time updates.

| Parameter | Type       | Required | Description                                |
| :-------- | :--------- | :------- | :----------------------------------------- |
| `channel` | string     | Yes      | WebSocket channel name (e.g., `user.123`). |
| `message` | string/obj | Yes      | The payload to send.                       |
| `event`   | string     | No       | Event type (default: `notification`).      |

---

## Examples

### Multi-Channel Alert

Send an email and a real-time push notification simultaneously.

```yaml
- name: "notify_user"
  kind: "notification"
  params:
    channels: ["email", "push"]

    email:
      config_ref: "smtp-config"
      to: "{{input.email}}"
      subject: "Important System Alert"
      message: "Your job #{{input.job_id}} has failed."

    push:
      channel: "user.{{input.user_id}}"
      event: "job.failed"
      message:
        job_id: "{{input.job_id}}"
        status: "failed"
        timestamp: "{{now()}}"
```

### SMS Verification

```yaml
- name: "send_otp"
  kind: "notification"
  params:
    channels: ["sms"]

    sms:
      config_ref: "twilio-config"
      to: "{{input.phone}}"
      message: "Your verification code is {{tasks.generate_otp.output.code}}"
```

### Response

The task output contains the status for each channel:

```json
{
  "success": true,
  "output": {
    "email": { "success": true, "message_id": "..." },
    "push": { "success": true }
  }
}
```
