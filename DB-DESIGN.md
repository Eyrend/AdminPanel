# Database Design

## 1. User

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique user identifier |
| `first_name` | VARCHAR | User's first name |
| `last_name` | VARCHAR | User's last name |
| `email` | VARCHAR | User's email address |
| `password_hash` | VARCHAR | Hashed user password |
| `created_at` | TIMESTAMP | Account creation timestamp |
| `is_banned` | BOOLEAN | Whether the account is permanently banned |
| `ban_reason` | TEXT | Reason for the ban |

- User IDs use UUID
- Passwords are stored as hashes


## 2. Role

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique role identifier |
| `name` | VARCHAR | Role name |

### Predefined Roles

- Owner
- Administrator Level 2
- Administrator Level 1
- User

## 3. Permissions

| Permission | Description |
|---|---|
| `manage_users` | Manage user accounts |
| `assign_admin_l1` | Assign Administrator Level 1 |
| `assign_admin_l2` | Assign Administrator Level 2 |
| `send_mass_email` | Use mass email distribution |
| `view_users` | View the list of users and their email addresses |

## 3. RefreshToken

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique token record identifier |
| `token_hash` | VARCHAR | Hashed refresh token |
| `expires_at` | TIMESTAMP | Token expiration timestamp |
| `revoked_at` | TIMESTAMP | Token revocation timestamp |

## 4. LoginAttempt

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique login attempt identifier |
| `email` | VARCHAR | Email address used during the login attempt |
| `ip_address` | VARCHAR | IP address from which the attempt was made |
| `attempted_at` | TIMESTAMP | Date and time of the attempt |
| `success` | BOOLEAN | Whether authentication was successful |


- Login attempts are tracked by email address and IP address.
- Failed attempts are used for brute-force protection.
- Successful authentication resets the failed-attempt counter.

## 5. EmailCampaign

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique email campaign identifier |
| `subject` | VARCHAR | Email subject |
| `body` | TEXT | Email message content |
| `created_at` | TIMESTAMP | Campaign creation timestamp |
| `status` | VARCHAR | Current campaign status |


- Email campaigns support plain-text messages in the first version.

## 6. EmailRecipient

| Attribute | Data Type | Description |
|---|---|---|
| `id` | UUID | Unique recipient record identifier |
| `email` | VARCHAR | Recipient's email address |
| `status` | VARCHAR | Current delivery status |
| `sent_at` | TIMESTAMP | Date and time the email was sent |

