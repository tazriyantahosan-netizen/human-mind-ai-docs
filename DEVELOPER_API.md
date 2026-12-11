# HUMAN MIND AI (HMX-1)

## Developer API — Setup & Usage Instructions

Created by TAZRIXA | Developed by TAZRIAN | Bangladesh

### 1. Introduction

HUMAN MIND AI provides Developer API access for eligible Standard and Premium subscribers.

Developers can connect their applications, websites, and software to HUMAN MIND AI using a secure API key.

The system includes:

- One-Time Account Linking Code
- Developer Account Connection
- Subscription Verification
- API Key Generation
- API Key Management
- Daily API Usage Tracking
- Secure API Authentication
- HUMAN MIND AI Model Access

### 2. Subscription Requirements

Developer API access is available to:

- Standard Users
- Premium Users

Free and Basic users cannot access the Developer API.

An active eligible subscription is required.

### 3. Account Linking Instructions

4. Sign in to your HUMAN MIND AI account.

5. Open the Developer API section.

6. Generate a One-Time Linking Code.

7. Sign in to your TAZRIXA Official Website account.

8. Enter the generated code.

9. Complete the account-linking process.

Important: The linking code is temporary, expires after 10 minutes, and can only be used once.

### 4. API Key Setup

After successfully linking both accounts:

1. Open the Developer API dashboard.
2. Select Create API Key.
3. Enter an application or project name.
4. Generate your API key.
5. Copy and securely save the key.

The complete API key is displayed only during creation. Keep it private.

### 5. API Configuration

API Endpoint:

"https://qbmfjsxcbribayaphysp.supabase.co/functions/v1/super-task/v1/chat/completions"

Model:

"hmx-1"

Authentication:

Authorization: Bearer YOUR_HMX_API_KEY
Content-Type: application/json

### 6. Example API Request

```json
{
  "model": "hmx-1",
  "messages": [
    {
      "role": "user",
      "content": "Hello, HUMAN MIND AI!"
    }
  ]
}
```

Send the request using HTTP POST.

The API returns a JSON response containing the AI-generated answer.

### 7. API Key Management

Developers can:

- Create API keys.
- View existing API key information.
- Revoke API keys.
- Delete revoked API keys.

Never share your API key publicly or include it in publicly accessible frontend code.

### 8. Subscription and Usage Rules

- Only eligible Standard and Premium accounts can use the Developer API.
- Subscription validity is checked by the backend.
- API access depends on the linked HUMAN MIND AI account.
- Daily API usage is tracked.
- Usage limits are enforced by the backend.
- Expired or ineligible subscriptions cannot continue authorized API access.

### 9. Security

The Developer API uses secure authentication and server-side API key verification.

API keys are stored as cryptographic hashes rather than readable secrets.

One-time linking codes are also securely hashed and cannot be reused after successful redemption.

Developers are responsible for protecting their API keys.

### 10. System Architecture

The connection process follows this sequence:

HUMAN MIND AI Account → One-Time Code → TAZRIXA Account Linking → Subscription Verification → API Key Generation → Developer Application → HUMAN MIND AI API

### 11. Support and Platform

Platform: HUMAN MIND AI (HMX-1)
Developer Platform: TAZRIXA
API Model: HUMAN MIND AI Model
API Access: Standard and Premium Subscribers

All API authentication, subscription verification, and request processing are managed through the HUMAN MIND AI backend.
