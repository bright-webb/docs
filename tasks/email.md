# Email Tasks

The Email task enables automated email sending using SMTP with support for dynamic templates, variable substitution, and multiple recipients.

<Note>
Email tasks require either a `config_ref` pointing to an SMTP configuration workflow or inline SMTP settings. All email content supports variable substitution using `{{variable}}` syntax.
</Note>

## Basic Configuration

```yaml
- name: "send_email"
  kind: "email"
  config_ref: "smtp-config"  # Reference to SMTP configuration
  params:
    to: "{{input.email}}"
    subject: "Welcome to OpsNode"
    path: "https://templates.example.com/welcome.html"
```

## Parameters Reference

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `to` | string/array | Yes | Recipient email address(es) |
| `subject` | string | Yes | Email subject line |
| `path` | string | Yes | URL to email template (HTML or text) |
| `config_ref` | string | Yes* | Reference to SMTP configuration workflow |
| `smtp` | object | Yes* | Inline SMTP configuration (alternative to config_ref) |
| `from` | string | No | Sender email (overrides config default) |
| `cc` | array | No | CC recipients |
| `bcc` | array | No | BCC recipients |

*Either `config_ref` or `smtp` is required.

## SMTP Configuration

### Using Config Reference (Recommended)

```yaml
# SMTP Configuration Workflow (smtp-config.yaml)
name: "smtp-config"
type: "config"
version: "1.0"
description: "SMTP email server configuration"

definition:
  service: "smtp"
  host: "smtp.gmail.com"
  port: 587
  username: "{{secrets.SMTP_USER}}"
  password: "{{secrets.SMTP_PASS}}"
  encryption: "starttls"  # starttls, tls, or none
  from_email: "noreply@company.com"
  from_name: "Company Name"
```

### Inline SMTP Configuration

```yaml
- name: "send_email_inline"
  kind: "email"
  params:
    to: "{{input.email}}"
    subject: "Test Email"
    path: "https://templates.example.com/test.html"
    smtp:
      host: "smtp.mailtrap.io"
      port: 587
      username: "{{secrets.MAILTRAP_USER}}"
      password: "{{secrets.MAILTRAP_PASS}}"
      use_tls: true
```

## Email Examples

### Welcome Email

```yaml
- name: "send_welcome_email"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "Welcome to {{input.company_name}}, {{input.name}}!"
    path: "https://templates.example.com/welcome.html"
    # Template variables
    name: "{{input.name}}"
    company_name: "{{input.company_name}}"
    activation_link: "https://app.example.com/activate?token={{input.activation_token}}"
    support_email: "support@company.com"
```

### Order Confirmation Email

```yaml
- name: "send_order_confirmation"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.customer_email}}"
    subject: "Order Confirmation #{{input.order_id}}"
    path: "https://templates.example.com/order-confirmation.html"
    # Template variables
    customer_name: "{{input.customer_name}}"
    order_id: "{{input.order_id}}"
    order_total: "{{input.total}}"
    items: "{{input.items}}"
    shipping_address: "{{input.shipping_address}}"
    estimated_delivery: "{{date_add(now(), '3 days')}}"
    tracking_url: "https://tracking.example.com/{{input.tracking_number}}"
```

### Password Reset Email

```yaml
- name: "send_password_reset"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "Reset your password"
    path: "https://templates.example.com/password-reset.html"
    name: "{{input.name}}"
    reset_link: "https://app.example.com/reset?token={{input.reset_token}}"
    expiry_time: "{{date_add(now(), '1 hour')}}"
```

### Multiple Recipients

```yaml
- name: "send_team_notification"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: ["team@company.com", "manager@company.com"]
    cc: ["admin@company.com"]
    bcc: ["audit@company.com"]
    subject: "System Alert: {{input.alert_type}}"
    path: "https://templates.example.com/system-alert.html"
    alert_type: "{{input.alert_type}}"
    message: "{{input.message}}"
    timestamp: "{{now()}}"
    severity: "{{input.severity}}"
```

### Bulk Email with Loop

```yaml
- name: "send_bulk_newsletter"
  kind: "loop"
  params:
    type: "foreach"
    items: "{{input.subscribers}}"
    concurrency: 10  # Send 10 emails at a time
    task:
      name: "send_individual_newsletter"
      kind: "email"
      config_ref: "smtp-config"
      params:
        to: "{{item.email}}"
        subject: "{{input.newsletter_subject}}"
        path: "https://templates.example.com/newsletter.html"
        subscriber_name: "{{item.name}}"
        unsubscribe_link: "https://app.example.com/unsubscribe?token={{item.unsubscribe_token}}"
        newsletter_content: "{{input.content}}"
```

## Template Integration

### HTML Email Template

Email templates support variable substitution and can be hosted anywhere accessible via HTTPS:

```html
<!-- welcome.html template -->
<!DOCTYPE html>
<html>
<head>
    <title>Welcome Email</title>
</head>
<body>
    <h1>Welcome {{name}}!</h1>
    <p>Thank you for joining {{company_name}}.</p>
    <p>Click the link below to activate your account:</p>
    <a href="{{activation_link}}">Activate Account</a>
    <p>If you have any questions, contact us at {{support_email}}</p>
</body>
</html>
```

### Dynamic Template Variables

```yaml
- name: "send_dynamic_email"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "{{input.subject_template}}"
    path: "{{input.template_url}}"
    # All input variables are available in template
    user_name: "{{input.name}}"
    account_balance: "{{input.balance | currency}}"
    last_login: "{{input.last_login | date_format('F j, Y')}}"
    is_premium: "{{input.subscription_type == 'premium'}}"
```

## Error Handling

### Email Delivery Validation

```yaml
- name: "send_email_with_validation"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "Important Notification"
    path: "https://templates.example.com/notification.html"
  on_success: "log_email_sent"
  on_failure: "handle_email_failure"

- name: "log_email_sent"
  kind: "log"
  params:
    level: "info"
    message: "Email sent successfully to {{input.email}}"
    context:
      recipient: "{{input.email}}"
      message_id: "{{tasks.send_email_with_validation.output.message_id}}"

- name: "handle_email_failure"
  kind: "log"
  params:
    level: "error"
    message: "Failed to send email to {{input.email}}"
    context:
      recipient: "{{input.email}}"
      error: "{{tasks.send_email_with_validation.output.error}}"
```

### Retry Logic for Failed Emails

```yaml
- name: "send_email_with_retry"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "Critical Update"
    path: "https://templates.example.com/critical.html"
    max_retries: 3
    retry_delay: "30s"
  on_failure: "queue_for_manual_review"

- name: "queue_for_manual_review"
  kind: "db_insert"
  config_ref: "mysql-config"
  params:
    table: "failed_emails"
    data:
      recipient: "{{input.email}}"
      subject: "Critical Update"
      template_url: "https://templates.example.com/critical.html"
      failure_reason: "{{tasks.send_email_with_retry.output.error}}"
      created_at: "{{now()}}"
```

## Email Output

### Successful Email Response

```json
{
  "message_id": "msg_1234567890",
  "to": ["user@example.com"],
  "subject": "Welcome to OpsNode",
  "sent_at": "2024-01-15T10:30:00Z",
  "template_url": "https://templates.example.com/welcome.html"
}
```

### Using Email Output in Subsequent Tasks

```yaml
- name: "send_confirmation"
  kind: "email"
  config_ref: "smtp-config"
  params:
    to: "{{input.email}}"
    subject: "Account Created"
    path: "https://templates.example.com/account-created.html"

- name: "log_email_activity"
  kind: "db_insert"
  config_ref: "mysql-config"
  params:
    table: "email_logs"
    data:
      user_id: "{{input.user_id}}"
      email_type: "account_created"
      recipient: "{{input.email}}"
      message_id: "{{tasks.send_confirmation.output.message_id}}"
      sent_at: "{{tasks.send_confirmation.output.sent_at}}"
      template_used: "account-created"
```

## SMTP Provider Examples

### Gmail SMTP

```yaml
name: "gmail-smtp"
type: "config"
version: "1.0"

definition:
  service: "smtp"
  host: "smtp.gmail.com"
  port: 587
  username: "{{secrets.GMAIL_EMAIL}}"
  password: "{{secrets.GMAIL_APP_PASSWORD}}"  # Use app password, not regular password
  encryption: "starttls"
```

### SendGrid SMTP

```yaml
name: "sendgrid-smtp"
type: "config"
version: "1.0"

definition:
  service: "smtp"
  host: "smtp.sendgrid.net"
  port: 587
  username: "apikey"
  password: "{{secrets.SENDGRID_API_KEY}}"
  encryption: "starttls"
```

### Mailgun SMTP

```yaml
name: "mailgun-smtp"
type: "config"
version: "1.0"

definition:
  service: "smtp"
  host: "smtp.mailgun.org"
  port: 587
  username: "{{secrets.MAILGUN_SMTP_LOGIN}}"
  password: "{{secrets.MAILGUN_SMTP_PASSWORD}}"
  encryption: "starttls"
```

### Amazon SES SMTP

```yaml
name: "ses-smtp"
type: "config"
version: "1.0"

definition:
  service: "smtp"
  host: "email-smtp.us-east-1.amazonaws.com"
  port: 587
  username: "{{secrets.SES_SMTP_USERNAME}}"
  password: "{{secrets.SES_SMTP_PASSWORD}}"
  encryption: "starttls"
```

## Best Practices

### Security
-  Store SMTP credentials in secrets, never in YAML files
-  Use app passwords or API keys instead of regular passwords
-  Enable TLS/STARTTLS encryption for all SMTP connections
-  Validate email addresses before sending

### Performance
-  Use connection pooling for bulk email sending
-  Implement rate limiting to respect provider limits
-  Use concurrency control in loops for bulk emails
-  Cache email templates when possible

### Deliverability
-  Use proper from addresses and names
-  Include unsubscribe links in marketing emails
-  Monitor bounce rates and delivery failures
-  Implement proper SPF, DKIM, and DMARC records

### Monitoring
-  Log all email sending attempts and results
-  Track email delivery status and failures
-  Monitor SMTP connection health
-  Set up alerts for high failure rates

---

*Email tasks provide reliable, scalable email delivery with comprehensive template support and error handling.*
