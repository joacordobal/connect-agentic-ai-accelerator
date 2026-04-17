# Architecture Deep-Dive

This document explains how every component in the accelerator works together to deliver an AI-powered customer service agent on Amazon Connect.

## High-Level Architecture

![Landscape](images/index.png)
*Complete landscape view showing all four layers: Customer Experience, Agent Runtime, Backend, and Data.*

---

## Amazon Connect Layer

![Connect Detail](images/connectDetail.png)
*Detail view of the Amazon Connect layer: contact flows, Customer Profiles, session data, and Lex Bot integration.*

### Customer Calls In

```
Customer ──(dials phone number)──▶ Amazon Connect
```

Connect receives the call and routes it through the configured Contact Flows.

### Contact Flow Execution

Three flows execute in sequence:

```
Basic Settings Module
    └──▶ Sets default language, logging, and voice settings

Customer Profile Lookup Module
    └──▶ Looks up caller by phone number in Customer Profiles
    └──▶ Invokes UpdateSessionData Lambda
    └──▶ Passes phone number as session parameter to AI agent

Main Flow (Gen AI Bot)
    └──▶ Connects to Lex Bot
    └──▶ Lex Bot bridges to AI Agent in AgentCore
    └──▶ AI Agent processes conversation using prompt + tools
```

---

## Agent Runtime (AgentCore)

![Agent Runtime](images/agentDetail.png)
*Detail view of the AgentCore layer: AI Agent with orchestration prompt, MCP Server, AgentCore Gateway (JWT auth), and Knowledge Base.*

### AI Agent Processing

When the AI Agent receives a customer message:

1. The orchestration prompt provides context: customer name, phone, locale, and system variables
2. The LLM decides which tool(s) to call based on the customer's request
3. Tools execute via MCP → AgentCore Gateway → API Gateway → Lambda → DynamoDB
4. Results flow back to the LLM, which formulates a natural language response
5. The response is spoken to the customer via Connect's TTS engine

### The `<system_variables>` Section — Why It's Critical

The orchestration prompt MUST include this section:

```yaml
<system_variables>
Current conversation details:
- contactId: {{$.contactId}}
- instanceId: {{$.instanceId}}
- sessionId: {{$.sessionId}}
- assistantId: {{$.assistantId}}
- dateTime: {{$.dateTime}}
</system_variables>
```

**What happens without it:**
- The `{{$.assistantId}}` variable is required by the Retrieve (knowledge base) tool
- Without it, the LLM invents a fake assistant ID
- The Retrieve tool fails with "Unauthorized" or "MCP tool execution failed"
- Knowledge base queries silently break

**What each variable provides:**
- `contactId` — Unique ID for this phone call
- `instanceId` — Your Connect instance ID
- `sessionId` — The AI agent session ID
- `assistantId` — The AI agent's ARN (required for knowledge base auth)
- `dateTime` — Current timestamp for time-aware responses

### Knowledge Base Retrieval

```
Customer asks general question (e.g., "What are your branch hours?")
    │
    ▼
AI Agent calls Retrieve tool with:
    - query: "branch hours"
    - assistantId: {{$.assistantId}}  ◀── FROM system_variables section
    │
    ▼
AgentCore retrieves from S3-backed knowledge base
    │
    ▼
AI Agent rephrases results in conversational language
```

---

## Backend (CloudFormation)

![Backend API](images/backendDetail.png)
*Detail view of the backend layer: API Gateway (REST + API Key), Lambda functions, and their integration pattern.*

### API Gateway Integration Pattern

The CloudFormation template embeds the OpenAPI spec directly into API Gateway using the `Body:` property with `x-amazon-apigateway-integration` extensions:

```yaml
NubityBankApi:
  Type: AWS::ApiGateway::RestApi
  Properties:
    Body:
      openapi: '3.0.1'
      paths:
        /accounts/balance:
          post:
            x-amazon-apigateway-integration:
              type: 'aws_proxy'
              httpMethod: 'POST'
              uri: !Sub 'arn:aws:apigateway:${AWS::Region}:lambda:path/...'
```

**Why this matters for AgentCore:**
- The API Gateway already has Lambda integrations wired in via CloudFormation
- In AgentCore, you add this as an **API Gateway target** (not an OpenAPI schema from S3)
- Using a separate OpenAPI file in S3 causes "Unauthorized" errors because it lacks the `x-amazon-apigateway-integration` extensions
- The API Gateway target type lets AgentCore discover the endpoints directly from the deployed API

### Security Model

```
Customer ──▶ Connect (authenticated by phone number)
    │
    ▼
Connect ──▶ AgentCore (JWT token via OIDC discovery URL)
    │
    ▼
AgentCore Gateway ──▶ API Gateway (API Key in X-API-Key header)
    │
    ▼
API Gateway ──▶ Lambda (IAM role with least-privilege DynamoDB access)
```

- Connect authenticates to AgentCore using JWT tokens issued via the Connect OIDC discovery URL
- AgentCore Gateway authenticates to API Gateway using an API key stored in AgentCore Identity
- Lambda functions have IAM roles scoped to only the DynamoDB tables they need
- Customer data isolation is enforced at the Lambda level (phone → customer ID resolution)

---

## Data Layer

![Data Layer](images/dataDetail.png)
*Detail view of the data layer: DynamoDB table design, Global Secondary Indexes, and seed data structure.*

### DynamoDB Table Design

| Table | Partition Key | Sort Key | GSI |
|-------|--------------|----------|-----|
| Customers | customerId (S) | — | phone-index (phone → all) |
| Accounts | accountId (S) | — | customerId-index |
| Transactions | transactionId (S) | — | customerId-date-index (customerId + date) |
| Cards | cardId (S) | — | customerId-index |
| ExchangeRates | currencyPair (S) | — | — |
| LoanRates | termMonths (N) | — | — |

All tables use PAY_PER_REQUEST billing and have `DeletionPolicy: Delete` to avoid orphaned resources on stack deletion.

### Customer Identification Pattern

This is one of the most critical patterns in the architecture:

```
Connect passes phone number ──▶ Session Data ──▶ Prompt (customer_info section)
                                                        │
AI Agent reads phone from prompt ──▶ Sends as customerId in tool calls
                                                        │
Lambda receives phone number ──▶ Queries phone-index GSI ──▶ Resolves to NB-XXX
                                                        │
Lambda uses resolved customerId ──▶ Queries business data ──▶ Returns results
```

**Why this pattern exists:**
- Connect's Customer Profiles returns a hex Profile ID, not a usable customer ID
- The LLM will pick up random UUIDs from context (Contact ID, Session ID) if not given a clear identifier
- Phone numbers are the most reliable identifier available in the session
- Each Lambda has a `resolve()` function that handles `+54` vs `+549` phone format variations

---

## Call Flow: End to End

![Call Flow](images/callFlow.png)
*Complete end-to-end call flow showing every step from the customer dialing in to receiving a spoken response.*
