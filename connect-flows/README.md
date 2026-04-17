# Connect Contact Flows

This directory documents the three Contact Flows required for the AI agent to work with Amazon Connect.

## Overview

The AI agent requires three flows that execute in sequence when a customer calls:

```
Incoming Call
    │
    ▼
┌─────────────────────────┐
│  1. Basic Settings      │  Sets language, voice, logging defaults
│     (Flow Module)       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  2. Customer Profile    │  Looks up caller, passes phone number
│     Lookup (Module)     │  to AI session via UpdateSessionData
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  3. Main Flow           │  Connects to Lex Bot → AI Agent
│     (Gen AI Bot)        │  Handles the full conversation
└─────────────────────────┘
```

## Flow Templates

The workshop provides flow templates that you can import into Connect. Download them from the AWS workshop or create them manually following the instructions below.

### Where to Get Templates

- The workshop provides JSON exports for each flow
- Import them via Connect admin: **Routing** → **Contact flows** → **Create contact flow** → **Import (arrow icon)**
- After importing, you must update the ARNs and references for your environment

---

## Flow 1: Basic Settings Module

**Type:** Contact Flow Module

**Purpose:** Sets default configuration for all calls.

**What to configure:**
- Default language (English US or Spanish US)
- Voice settings (Polly voice or default)
- Logging: Enable contact flow logs
- Any default contact attributes

**No ARNs needed** — this is a configuration-only module.

---

## Flow 2: Customer Profile Lookup Module

**Type:** Contact Flow Module

**Purpose:** Identifies the caller using Customer Profiles and passes their information to the AI agent session.

**What to configure:**

1. **Customer Profile lookup block** — This is usually pre-configured to look up by phone number

2. **Invoke AWS Lambda function block** — This calls the UpdateSessionData Lambda
   - **Lambda function ARN:** Select the UpdateSessionData Lambda from your Connect instance
   - **CRITICAL: Add phone number parameter**
     - Click "Add a parameter"
     - Key: `phone`
     - Value: Use the customer's phone number from the profile lookup result
     - This is what populates `{{$.Custom.phone}}` in the AI agent prompt

3. **Set contact attributes** — Optionally set attributes for:
   - `firstName` → `{{$.Custom.firstName}}`
   - `lastName` → `{{$.Custom.lastName}}`
   - `email` → `{{$.Custom.email}}`

### Why the Phone Number Parameter Matters

Without explicitly passing the phone number to the UpdateSessionData Lambda:
- The AI agent won't know who the customer is
- The `{{$.Custom.phone}}` variable in the prompt will be empty
- All tool calls will fail because the agent can't identify the customer
- The LLM will pick up random UUIDs from context and use them as customer IDs

---

## Flow 3: Main Flow (Gen AI Bot)

**Type:** Contact Flow

**Purpose:** The main conversation flow that connects the customer to the AI agent via Lex.

**What to configure:**

1. **Get customer input block** (Lex Bot integration)
   - **Lex bot:** Select your Lex bot and alias (e.g., `my-ai-agent-lex-bot`, alias `prod`)
   - **SSML/Text prompt:** Optional greeting before the bot takes over

2. **AI Agent association** — The Lex bot alias should already be associated with your AI Agent (configured in Step 14 of the deployment guide)

3. **Error handling:**
   - Add a "Play prompt" block for errors: "I'm sorry, I'm having trouble right now. Let me transfer you to an agent."
   - Add a "Transfer to queue" block as fallback

4. **Disconnect block** — End the call when the AI agent completes the conversation

### Flow Structure

```
Start
  │
  ▼
Invoke Module: Basic Settings
  │
  ▼
Invoke Module: Customer Profile Lookup
  │
  ▼
Get Customer Input (Lex Bot)
  ├── Intent matched → (handled by AI Agent)
  ├── Error → Play error prompt → Transfer to queue
  └── Timeout → Play timeout prompt → Disconnect
```

---

## Configuring the UpdateSessionData Lambda

The UpdateSessionData Lambda is responsible for passing customer context to the AI agent session. It must:

1. **Read the phone number** from the Lambda event (passed by the Customer Profile Lookup flow)
2. **Return session attributes** that the AI agent prompt can access via `{{$.Custom.*}}` variables

Example Lambda response structure:

```json
{
  "sessionAttributes": {
    "phone": "+5491155001234",
    "firstName": "Carlos",
    "lastName": "Martinez",
    "email": "carlos.martinez@email.com"
  }
}
```

The prompt accesses these as:
- `{{$.Custom.phone}}` → `+5491155001234`
- `{{$.Custom.firstName}}` → `Carlos`
- `{{$.Custom.lastName}}` → `Martinez`
- `{{$.Custom.email}}` → `carlos.martinez@email.com`

---

## Testing the Flows

After importing and configuring all three flows:

1. Assign a phone number to the Main Flow
2. Call the number from a phone whose number matches a Customer Profile
3. Verify in CloudWatch logs that:
   - The Customer Profile Lookup found the caller
   - The UpdateSessionData Lambda received the phone number
   - The AI agent session has the correct customer attributes
4. Test a simple query like "What's my balance?" to verify end-to-end flow
