# Deployment Guide

Step-by-step instructions to deploy the AI-powered customer service agent from scratch.

![Solution Landscape](images/index.png)
*What we're building: the complete solution spans Amazon Connect, Bedrock AgentCore, API Gateway, Lambda, and DynamoDB.*

---

## Prerequisites

- **AWS Account** with admin-level IAM permissions
- **Amazon Connect instance** already created (same region as deployment)
- **AWS CLI v2** installed and configured (`aws configure`)
- **S3 bucket** for seed data (or create one)
- **Region:** `us-east-1` recommended for full service availability
- **Browser:** Chrome or Firefox for the AWS Console steps

---

## Step 1: Upload Seed Data to S3

Upload the seed data files that the CloudFormation stack will use to populate DynamoDB.

```bash
# Create a bucket (or use an existing one)
aws s3 mb s3://my-ai-agent-data-ACCOUNT_ID --region us-east-1

# Upload seed data
aws s3 cp seed-data/customers.json s3://my-ai-agent-data-ACCOUNT_ID/seed-data/
aws s3 cp seed-data/exchange-rates.json s3://my-ai-agent-data-ACCOUNT_ID/seed-data/
aws s3 cp seed-data/loan-rates.json s3://my-ai-agent-data-ACCOUNT_ID/seed-data/
```

## Step 2: Deploy the CloudFormation Stack

```bash
aws cloudformation deploy \
  --template-file cloudformation/stack.yaml \
  --stack-name my-ai-agent \
  --parameter-overrides SeedDataS3Bucket=my-ai-agent-data-ACCOUNT_ID SeedDataS3Prefix=seed-data \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

Wait for the stack to complete (~3-5 minutes). The custom resource Lambda will automatically seed all DynamoDB tables.

## Step 3: Get Stack Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name my-ai-agent \
  --query 'Stacks[0].Outputs' \
  --output table
```

Note these values — you'll need them throughout the setup:
- **NubityBankApiUrl** — The API Gateway base URL (e.g., `https://abc123.execute-api.us-east-1.amazonaws.com/prod`)
- **ApiKeyId** — The API Key ID (you'll retrieve the actual key value next)
- **RestApiId** — The API Gateway REST API ID

Retrieve the actual API key value:

```bash
aws apigateway get-api-key --api-key API_KEY_ID --include-value --query 'value' --output text
```

Save this key value securely — you'll need it for AgentCore.

## Step 4: Upload Knowledge Base Documents to S3

Upload the FAQ documents that the AI agent will use to answer general questions.

```bash
aws s3 cp knowledge-base/ s3://my-ai-agent-data-ACCOUNT_ID/knowledge-base/ --recursive
```

## Step 5: Create API Key in AgentCore Identity

![Agent Runtime Detail](images/agentDetail.png)
*The AgentCore layer: this is where you'll configure the AI Agent, MCP Server, and Gateway in the next steps.*

1. Open the **Amazon Bedrock** console → **AgentCore** → **Identity**
2. Click **Create credential**
3. Name: `my-ai-agent-api-key`
4. Type: **API Key**
5. Paste the API key value from Step 3
6. For the credential parameter name (header), enter: `X-API-Key`
7. Save the credential ARN

## Step 6: Create AgentCore Gateway

1. Go to **AgentCore** → **Gateways**
2. Click **Create gateway**
3. Name: `my-ai-agent-gateway`
4. **Inbound authentication:** JWT
5. **OIDC discovery URL:** `https://YOUR_CONNECT_INSTANCE.my.connect.aws/.well-known/openid-configuration`
   - Replace `YOUR_CONNECT_INSTANCE` with your Connect instance alias
6. **Allowed audiences:** Leave empty for now (you'll update this after getting the Gateway ID)
7. Create the gateway and note the **Gateway ID**

## Step 7: Add API Gateway Target (IMPORTANT)

![Backend API Detail](images/backendDetail.png)
*The backend layer: API Gateway with embedded OpenAPI spec routes requests to Lambda functions. Use the API Gateway target type in AgentCore.*

> **CRITICAL:** The CloudFormation template embeds the OpenAPI spec directly into API Gateway using the `Body:` property with `x-amazon-apigateway-integration` extensions. This means the Lambda integrations are already wired into the deployed API Gateway. You MUST use the **API Gateway target type** in AgentCore — NOT the "OpenAPI schema from S3" option.
>
> **Why this matters:** If you upload a separate OpenAPI file to S3 and use it as the target, AgentCore will try to create its own API routes without the Lambda integrations. This causes persistent "Unauthorized" errors because the requests never reach your Lambda functions. The API Gateway target type tells AgentCore to discover endpoints from the already-deployed API Gateway, which has everything correctly wired.

1. In your AgentCore Gateway, click **Add target**
2. Select **API Gateway** as the target type
3. Select your REST API from the dropdown (the one created by CloudFormation)
4. Select the `prod` stage
5. For authentication, select the API key credential you created in Step 5
6. Save the target

## Step 8: Update Allowed Audiences

Now that you have the Gateway ID:

1. Go back to your AgentCore Gateway settings
2. Edit the **Allowed audiences** field
3. Add the Gateway ID as an allowed audience
4. Save

## Step 9: Associate MCP Server with Connect Instance

1. Open the **Amazon Connect** console (not the admin website)
2. Select your Connect instance
3. Go to **Agentic AI**
4. Click **Associate MCP server**
5. Select the AgentCore Gateway you created
6. Save

## Step 10: Create AI Agent

1. Open the **Connect admin website** (https://YOUR_INSTANCE.my.connect.aws)
2. Go to **Agentic AI** → **AI Agents**
3. Click **Create agent**
4. Select the **SelfServiceOrchestrator** template
5. Name: `my-ai-agent`
6. Select a foundation model (Claude 3.5 Sonnet or Amazon Nova recommended)
7. Create the agent

## Step 11: Add MCP Tools to Agent

1. In your AI Agent configuration, go to **Tools**
2. Click **Add tool** and add all 6 banking tools from the MCP server:
   - `getAccountBalance`
   - `getRecentTransactions`
   - `getCardStatus`
   - `blockCard`
   - `simulateLoan`
   - `getExchangeRate`
3. Each tool should appear with its description from the OpenAPI spec

## Step 12: Add Retrieve Tool for Knowledge Base

1. In the AI Agent tools section, click **Add tool**
2. Select the **Retrieve** tool (built-in)
3. Configure it to point to your knowledge base:
   - Create a knowledge base integration in Connect if you haven't already
   - Point it to the S3 bucket/prefix where you uploaded the FAQ documents
4. Name the tool `RetrieveBankInfo` (or match whatever name you use in the prompt)

> **Note:** After uploading documents to S3, the knowledge base needs 5-10 minutes to index them. If queries return empty results, wait and try again. See [Troubleshooting](troubleshooting.md#9-knowledge-base-sync-timing) for details.

## Step 13: Create and Configure the Orchestration Prompt

1. In the AI Agent, go to **Prompts**
2. Click **Create prompt**
3. Copy the contents of `prompt/orchestration-prompt.yaml` from this repository
4. Paste it into the prompt editor

> **CRITICAL:** The prompt MUST include the `<system_variables>` section with `{{$.assistantId}}`. Without it, the Retrieve tool will fail with "Unauthorized" errors. See [Architecture](architecture.md#the-system_variables-section--why-its-critical) for details.

The prompt uses YAML format with `system: |` block scalar and a `messages:` section:

```yaml
system: |
  Your prompt content here...

  <system_variables>
  Current conversation details:
  - contactId: {{$.contactId}}
  - instanceId: {{$.instanceId}}
  - sessionId: {{$.sessionId}}
  - assistantId: {{$.assistantId}}
  - dateTime: {{$.dateTime}}
  </system_variables>

messages:
  - "{{$.conversationHistory}}"
```

Each variable can only appear once in the prompt. Connect will reject prompts with duplicate variables.

## Step 14: Create Lex Bot

1. Go to **Amazon Lex** console
2. Click **Create bot**
3. Select **Create a blank bot**
4. Name: `my-ai-agent-lex-bot`
5. IAM role: Create a new role
6. Language: English (US) — add Spanish (US) if needed
7. Create the bot
8. Add a simple intent (e.g., `FallbackIntent`) — the Lex bot acts as a speech-to-text bridge; the AI Agent handles all logic
9. Build the bot
10. Create an alias (e.g., `prod`)
11. In the alias, associate the AI Agent under **Generative AI**

## Step 15: Import and Configure Contact Flows

See [connect-flows/README.md](../connect-flows/README.md) for detailed instructions on the three flows:

1. **Basic Settings Module** — Language, voice, and logging defaults
2. **Customer Profile Lookup Module** — Resolves caller identity and passes phone number to session
3. **Main Flow (Gen AI Bot)** — Connects to Lex Bot and handles the conversation

Each flow needs specific ARNs configured (Lambda function, Lex Bot, AI Agent).

## Step 16: Deploy UpdateSessionData Lambda

The Customer Profile Lookup flow invokes a Lambda to pass session data to the AI agent. This Lambda must include the customer's phone number.

1. The Lambda is typically created as part of the Connect setup
2. Ensure it extracts the phone number from the Connect event and passes it as a session attribute
3. In the Customer Profile Lookup flow module, add the phone number as a parameter to the UpdateSessionData invocation

> **Why:** Without the phone number in the session, the AI agent has no way to identify the customer. The prompt reads `{{$.Custom.phone}}` which must be populated by this Lambda.

## Step 17: Configure Customer Profiles

1. In the Connect admin website, go to **Customer Profiles**
2. Enable Customer Profiles for your instance
3. Create profiles for your test customers (at minimum, create one with a phone number you can call from)
4. The profile should include:
   - Phone number (matching the seed data format, e.g., `+5491155001234`)
   - First name, last name, email (these populate the prompt's `customer_info` section)

## Step 18: Claim a Phone Number

1. In Connect admin, go to **Channels** → **Phone numbers**
2. Claim a new phone number (or use an existing one)
3. Associate it with the **Main Flow** contact flow
4. Note the phone number — this is what you'll call to test

## Step 19: Set Up CloudWatch Monitoring

1. In the Connect admin website, go to **Agentic AI** → **AI Agents**
2. Select your agent → **Monitoring**
3. Enable CloudWatch logging
4. Set log level to **INFO** (or **DEBUG** for troubleshooting)
5. Create a CloudWatch dashboard with:
   - AI Agent invocation count
   - Tool execution success/failure rates
   - Average response latency
   - Error logs filtered by `MCP tool execution failed`

## Step 20: Test

1. Call the phone number you claimed in Step 18
2. You should hear a greeting from the AI agent
3. Test these scenarios:
   - "What's my balance?" — Tests getAccountBalance + phone resolution
   - "Show me my recent transactions" — Tests getRecentTransactions
   - "What are your branch hours?" — Tests knowledge base Retrieve tool
   - "I lost my card" — Tests getCardStatus + blockCard with confirmation
   - "How much would a ten thousand dollar loan cost for 3 years?" — Tests simulateLoan
   - "What's the dollar to peso rate?" — Tests getExchangeRate

If something doesn't work, check [Troubleshooting](troubleshooting.md) — we've documented every issue we encountered.
