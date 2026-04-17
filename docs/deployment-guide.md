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

---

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

---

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

---

## Step 4: Upload Knowledge Base Documents to S3

Upload the FAQ documents that the AI agent will use to answer general questions.

```bash
aws s3 cp knowledge-base/ s3://my-ai-agent-data-ACCOUNT_ID/knowledge-base/ --recursive
```

---

## Step 5: Create API Key in AgentCore Identity

![Create API Key](images/createApiKey.png)
*Create an API key credential in AgentCore Identity. This key will be used by the gateway to authenticate with your API Gateway.*

1. Open the **AWS Console** → search for **Amazon Bedrock** → in the left navigation, find **AgentCore**
2. Click **Identity** in the left sidebar
3. Click **Add API key**
4. Configure:

| Field | Value |
|-------|-------|
| Name | `my-ai-agent-api-key` |
| Value | Paste the API key value from Step 3 |

5. Click **Create**

---

## Step 6: Create AgentCore Gateway

![AgentCore Gateway Configuration](images/agentCoreConfig.png)
*The AgentCore Gateway creation form. You configure inbound auth, target, and outbound auth all in one step before clicking Create.*

1. Go to **AgentCore** → **Gateways**
2. Click **Create gateway**
3. **Basic Configuration:**

| Field | Value |
|-------|-------|
| Name | `my-ai-agent-gateway` |
| Description | `MCP server for AI agent backend API` |

4. **Inbound Authentication:**
   - Select **Use JWT**
   - Select **Use existing identity provider configurations**
   - **Discovery URL:** `https://YOUR_CONNECT_INSTANCE.my.connect.aws/.well-known/openid-configuration`
     - Replace `YOUR_CONNECT_INSTANCE` with your Connect instance alias
   - **Allowed audiences:** Enter `placeholder` (you'll update this with the Gateway ID after creation)
   - **Uncheck** "Allowed clients"
   - Select **Create new service role**

5. **Target Configuration (configure this BEFORE clicking Create):**

> ⚠️ **IMPORTANT:** The AWS console requires you to configure the target as part of the gateway creation — you cannot create the gateway without a target. Configure the target now following Step 7 below, then click **Create gateway** once everything is filled in.

---

## Step 7: Add API Gateway Target

> 🚨 **CRITICAL — READ THIS CAREFULLY**
>
> Our CloudFormation template embeds the OpenAPI spec directly into API Gateway using the `Body:` property with `x-amazon-apigateway-integration` extensions. This means the Lambda integrations are already wired into the deployed API Gateway itself.
>
> You **MUST** select **API Gateway** as the target type — **NOT** "REST API" with an OpenAPI schema from S3.
>
> **What happens if you use the wrong target type:**
> We spent days debugging "Unauthorized" errors because we initially used the "REST API" / "OpenAPI schema from S3" approach (which is what the original workshop uses). With our CloudFormation-deployed API, this approach fails because AgentCore creates its own routing that doesn't have the Lambda integrations. The requests never reach your Lambda functions.
>
> **What works:** The "API Gateway" target type tells AgentCore to discover endpoints directly from the already-deployed API Gateway, which has everything correctly wired via CloudFormation.

In the Target section of the gateway creation form:

1. Select **API Gateway** as the target type
2. **API:** Select your REST API from the dropdown (the one created by CloudFormation, named "Nubity Bank API" or similar)
3. **Stage:** Select `prod`
4. All 6 API operations should appear with their Operation IDs (`getAccountBalance`, `getRecentTransactions`, etc.) — select all of them
5. **Outbound Auth:** Select **API key**
6. **API Key provider:** Select the API key you created in Step 5 (`my-ai-agent-api-key`)
7. **Do NOT** expand "Additional configurations" — the OpenAPI `securitySchemes` handles the header name automatically

8. Now click **Create gateway**

![API Gateway Target](images/backendDetail.png)
*After creation, your target should show status "Ready" with target type "API Gateway" and your API ID and stage listed.*

---

## Step 8: Update Allowed Audiences

Now that the gateway is created, you need to replace the `placeholder` audience with the actual Gateway ID:

1. Go to your AgentCore Gateway details page
2. **Copy the Gateway ID** from the top of the page
3. Click **Edit** on the Inbound Identity section
4. Replace `placeholder` in the **Allowed audiences** field with the **Gateway ID**
5. Click **Save**

> **Why this step?** The Gateway ID is used as the JWT audience claim. This ensures only your Connect instance can invoke this specific MCP server.

---

## Step 9: Associate MCP Server with Connect Instance

![Add Integration Path](images/addIntegrationPath.png)
*Navigate to the Third-party applications section in the Amazon Connect console to associate your MCP server.*

1. Open the **Amazon Connect Console** in the AWS Console (search for "Amazon Connect")
2. Select your Connect instance
3. Click **Integrations** in the left sidebar
4. Click **Add application**
5. Configure:

| Field | Value |
|-------|-------|
| Display name | `my-ai-agent-mcp` |
| Description | `MCP server for AI agent backend` |
| Integration type | **MCP server** |

6. In the **Instance association** section, select your Amazon Connect instance
7. Click **Add application**

After adding, you should see your MCP server listed with status **Active**.

---

## Step 10: Create Security Profile for AI Agent

Before creating the AI agent, you need a security profile that grants it access to the tools.

1. In the **Connect admin website** (https://YOUR_INSTANCE.my.connect.aws), go to **Users** → **Security profiles**
2. Click **Add new security profile**
3. Configure:

| Field | Value |
|-------|-------|
| Name | `AI-Agent-Profile` |
| Description | `Security profile for AI agents with tool access` |

4. Under **Agent Applications**, check:
   - ✅ **Connect assistant** — View
   - ✅ **CCP Access**

5. Under **Tools**, check all 6 MCP tools:
   - ✅ `getAccountBalance`
   - ✅ `getRecentTransactions`
   - ✅ `getCardStatus`
   - ✅ `blockCard`
   - ✅ `simulateLoan`
   - ✅ `getExchangeRate`

6. Click **Save**

> **Note:** The tool names will appear with the MCP server namespace prefix. Check all of them.

---

## Step 11: Create AI Agent

1. In the Connect admin website, go to **AI Agent designer** → **AI Agents**
2. Click **Create AI agent**
3. Configure:

| Field | Value |
|-------|-------|
| Name | `my-ai-agent` |
| Type | Orchestration |
| Copy from | **SelfServiceOrchestrator** |
| Description | `AI agent for customer self-service` |

4. Click **Create**
5. Set **Locale** to **English (US)**
6. Add **Spanish (US)** as an additional language (optional but recommended)
7. Select the **AI-Agent-Profile** security profile you created in Step 10
8. Click **Save**

---

## Step 12: Add MCP Tools to Agent

![Adding Tools](images/aiToolAdding.png)
*Add tools from your MCP server namespace. Each tool should show "Sufficient" permissions.*

1. In your AI Agent configuration, go to the **Tools** section
2. Click **Add tool**
3. Select the namespace that matches your MCP server (it will look like `gateway_my-ai-agent-gateway-XXXXX`)
4. Add all 6 banking tools:

| Tool | User Confirmation |
|------|------------------|
| `getAccountBalance` | OFF |
| `getRecentTransactions` | OFF |
| `getCardStatus` | OFF |
| `blockCard` | **ON** ✅ |
| `simulateLoan` | OFF |
| `getExchangeRate` | OFF |

> **Why User Confirmation for blockCard?** The agent will ask the customer to confirm before blocking a card. This prevents accidental card blocks.

5. Click **Save**

---

## Step 13: Add Retrieve Tool for Knowledge Base

1. In the AI Agent tools section, click **Add tool**
2. Configure:

| Field | Value |
|-------|-------|
| Namespace | **Amazon Connect** |
| Tool | **Retrieve** |
| Assistant association | Select your knowledge base association |
| Tool name | `Retrieve` |

3. Add **Instructions** for the tool:

```
Search the knowledge base to find relevant information about bank products, policies, fees, and services. When using this tool, ONLY provide the retrievalQuery parameter with your search text. Do NOT provide assistantId, retrievalConfiguration, or any other parameters. The system handles those automatically.
```

4. Add examples (see the [connect-flows README](../connect-flows/README.md) for example formats)
5. Click **Save**

> **Note:** After uploading documents to S3, the knowledge base needs 5-10 minutes to index them. If queries return empty results, wait and try again. See [Troubleshooting](troubleshooting.md#9-knowledge-base-sync-timing) for details.

---

## Step 14: Create and Configure the Orchestration Prompt

1. In the AI Agent designer, go to **Prompts**
2. Click **Add prompt** → **Create new AI Prompt**
3. Configure:

| Field | Value |
|-------|-------|
| Name | `my-ai-agent-prompt` |
| Type | Orchestration |

4. Copy the contents of `prompt/orchestration-prompt.yaml` from this repository
5. Paste it into the prompt editor
6. Select the model:

| Field | Value |
|-------|-------|
| Model | `us.anthropic.claude-haiku-4-5-20251001-v1:0` |
| Inference profile | Cross Region |

7. Click **Publish**
8. Go back to **AI agents** → select your agent → in the **Prompts** section, select the prompt you just created
9. Click **Save**
10. Set your agent as the **Default AI Agent** for self-service

> 🚨 **CRITICAL:** The prompt MUST include the `<system_variables>` section with `{{$.assistantId}}`. Without it, the Retrieve tool will fail with "Unauthorized" errors because the LLM invents fake assistant IDs. See [Architecture](architecture.md#the-system_variables-section--why-its-critical) for details.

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

Each variable can only appear once in the prompt. Connect will reject prompts with duplicate variables.

---

## Step 15: Create Lex Bot

![Amazon Lex Screen](images/amazonLexScreen.png)
*The Amazon Lex console where you create the bot that bridges Connect voice to the AI Agent.*

1. Go to the **Amazon Lex** console
2. Click **Create bot**
3. Select **Create a blank bot**
4. Configure:

| Field | Value |
|-------|-------|
| Bot name | `my-ai-agent-lex-bot` |
| IAM role | Create a new role |
| COPPA | No |

5. Add languages:
   - **English (US)** — primary language
   - **Spanish (US)** — optional but recommended (the AI agent handles language detection well even with English-only Lex)

6. Click **Create**
7. In the bot editor, add the **Amazon Connect AI agent in Connect** intent
   - This is a built-in intent that bridges Lex to the Connect AI Agent
   - You do NOT need to create custom intents or a FallbackIntent
8. Click **Build** to compile the bot
9. The `TestBotAlias` is created automatically — you'll use this alias in the Contact Flow

> **Note:** You do NOT need to create a separate alias. The `TestBotAlias` works for both testing and production with Connect.

---

## Step 16: Import and Configure Contact Flows

See [connect-flows/README.md](../connect-flows/README.md) for detailed instructions on the three flows:

1. **Basic Settings Module** — Enables logging, creates AI session, starts recording
   - Configure the **Connect Assistant session** block with your Assistant ARN
   - Select your AI Agent in the agent selection

2. **Customer Profile Lookup Module** — Identifies caller by phone number
   - Configure the **UpdateSessionData Lambda** function
   - **CRITICAL:** Add the phone number as a parameter to the Lambda invocation

3. **Main Flow (Gen AI Bot)** — Connects to Lex Bot
   - Configure the **Get customer input** block with your Lex Bot and `TestBotAlias`

Each flow needs specific ARNs configured. Publish each module/flow after configuring.

---

## Step 17: Deploy UpdateSessionData Lambda

The Customer Profile Lookup flow invokes a Lambda to pass session data to the AI agent. This Lambda must include the customer's phone number.

1. Deploy the UpdateSessionData CloudFormation template (provided in the original workshop)
2. Ensure the Lambda extracts the phone number from the Connect event and passes it as a session attribute
3. In the Customer Profile Lookup flow module, add the phone number as a parameter to the Lambda invocation:
   - Key: `phone`
   - Value: Set dynamically from the customer's phone number

> **Why:** Without the phone number in the session, the AI agent has no way to identify the customer. The prompt reads `{{$.Custom.phone}}` which must be populated by this Lambda. See [Troubleshooting](troubleshooting.md#6-phone-number-not-in-ai-session) for details.

---

## Step 18: Configure Customer Profiles

1. In the **Amazon Connect console** (AWS Console), select your instance
2. Click **Customer profiles** in the left sidebar
3. Enable Customer Profiles if not already enabled
4. Create profiles for your test customers (at minimum, create one with a phone number you can call from)
5. The profile should include:
   - **Phone number** (matching the seed data format, e.g., `+5491155001234`)
   - **First name**, **Last name**, **Email** (these populate the prompt's `customer_info` section)

---

## Step 19: Claim a Phone Number

1. In the Connect admin website, go to **Channels** → **Phone numbers**
2. Click **Claim a number**
3. Select **Toll free** or **DID** (Direct Inward Dial)
4. Choose any available number
5. In the **Contact flow** dropdown, select your **Main Flow**
6. Click **Save**

Save this phone number — this is what you'll call to test.

---

## Step 20: Set Up CloudWatch Monitoring

Enable AI Agent logging to see exactly what the agent is thinking and doing:

1. Get your Assistant ARN from the Connect console
2. Use the CloudWatch API to set up delivery:

```bash
# Create delivery source
aws logs put-delivery-source \
  --name my-ai-agent-source \
  --resource-arn "arn:aws:wisdom:us-east-1:ACCOUNT_ID:assistant/ASSISTANT_ID" \
  --log-type EVENT_LOGS \
  --region us-east-1

# Create delivery destination
aws logs put-delivery-destination \
  --name my-ai-agent-destination \
  --delivery-destination-configuration '{"destinationResourceArn":"arn:aws:logs:us-east-1:ACCOUNT_ID:log-group:/aws/connect/ai-agent-logs:*"}' \
  --output-format json \
  --region us-east-1

# Link source to destination
aws logs create-delivery \
  --delivery-source-name my-ai-agent-source \
  --delivery-destination-arn "arn:aws:logs:us-east-1:ACCOUNT_ID:delivery-destination:my-ai-agent-destination" \
  --region us-east-1
```

This gives you visibility into every LLM invocation, tool call, and response.

---

## Step 21: Test

1. Call the phone number you claimed in Step 19
2. You should hear a greeting from the AI agent
3. Test these scenarios:

| Test | What it validates |
|------|-------------------|
| "What's my balance?" | `getAccountBalance` + phone number resolution |
| "Show me my recent transactions" | `getRecentTransactions` |
| "What are your branch hours?" | Knowledge base Retrieve tool |
| "I lost my card" | `getCardStatus` + `blockCard` with confirmation |
| "How much would a ten thousand dollar loan cost for 3 years?" | `simulateLoan` |
| "What's the dollar to peso rate?" | `getExchangeRate` |
| "Hola, quiero saber mi saldo" | Bilingual support (Spanish) |

If something doesn't work, check [Troubleshooting](troubleshooting.md) — we've documented every issue we encountered during development.
