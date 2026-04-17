# Troubleshooting

Every issue we encountered during development and deployment, with root causes and fixes.

![Call Flow Overview](images/callFlow.png)
*Use this call flow diagram to identify where in the pipeline an issue might be occurring — from Connect inbound, through AgentCore, to the backend API and data layer.*

---

## 1. AgentCore Gateway — OpenAPI Spec Must Have `servers` Section

**Symptoms:**
- Error: `"Server URL must not be empty"`
- Error: `"Server URL must use HTTPS protocol"`
- AgentCore Gateway creation or target addition fails

**Root Cause:**
The OpenAPI spec used by AgentCore requires a `servers` section with a valid HTTPS URL. If the spec is missing this section or has an HTTP URL, the gateway rejects it.

**Fix:**
Ensure your OpenAPI spec includes:

```yaml
servers:
  - url: https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/prod
    description: AWS API Gateway endpoint
```

> **Note:** If you're using the API Gateway target type (recommended), this is handled automatically. This issue only affects the OpenAPI schema from S3 approach.

---

## 2. API Gateway Target Type vs OpenAPI Schema Target

**Symptoms:**
- Persistent `"Unauthorized"` errors when the AI agent calls tools
- Tools appear correctly in the agent configuration but fail at runtime
- CloudWatch logs show the request never reaches your Lambda functions

**Root Cause:**
The CloudFormation template embeds the OpenAPI spec directly into API Gateway using the `Body:` property with `x-amazon-apigateway-integration` extensions. This means the Lambda integrations are wired into the deployed API Gateway itself.

If you upload a separate OpenAPI file to S3 and use it as an "OpenAPI schema from S3" target in AgentCore, AgentCore creates its own routing that doesn't have the Lambda integrations. Requests go to AgentCore's routes instead of your API Gateway, resulting in "Unauthorized" errors.

**Fix:**
Use the **API Gateway target type** in AgentCore, not the "OpenAPI schema from S3" option:

1. In your AgentCore Gateway, click **Add target**
2. Select **API Gateway** as the target type
3. Select your REST API and `prod` stage
4. Configure the API key credential

This tells AgentCore to discover endpoints from the already-deployed API Gateway, which has everything correctly wired.

---

## 3. AgentCore API Key Header Not Configured

**Symptoms:**
- `"Unauthorized"` errors even with the correct API key value
- API Gateway returns 403 Forbidden
- The `credentialParameterName` field is blank in AgentCore

**Root Cause:**
When creating the API key credential via CLI, the `credentialParameterName` (which specifies the HTTP header name) may not be set. The API Gateway expects the key in the `X-API-Key` header.

**Fix:**
Either:
- Let the OpenAPI `securitySchemes` define the header name (it specifies `X-API-Key` in the `name` field)
- Or explicitly set the credential parameter name to `X-API-Key` when creating the credential in AgentCore Identity

Verify in the AgentCore console that the credential shows `X-API-Key` as the header name.

---

## 4. Prompt Missing `<system_variables>` Section

**Symptoms:**
- Knowledge base (Retrieve tool) queries fail with `"Unauthorized"`
- Error: `"MCP tool execution failed"`
- The AI agent invents fake assistant IDs in its tool calls
- MCP tools work fine, but the Retrieve tool specifically fails

**Root Cause:**
The Retrieve tool requires the `assistantId` to authenticate with the knowledge base. This value comes from the `{{$.assistantId}}` template variable, which is only available if the prompt includes the `<system_variables>` section.

Without it, the LLM generates a fake assistant ID (often a UUID it picks up from the conversation context), and the knowledge base rejects the request.

**Fix:**
ALWAYS include this section in your orchestration prompt:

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

Place it near the end of the `system:` block, before the `<instructions>` section.

---

## 5. Customer ID Resolution — LLM Sends Wrong IDs

**Symptoms:**
- Tool calls return `"Customer not found"` even for valid customers
- The AI agent sends UUIDs like `a1b2c3d4-...` as the customerId
- The AI agent sends the Connect Contact ID or Session ID as the customerId

**Root Cause:**
Connect's Customer Profiles returns a hex Profile ID (e.g., `a1b2c3d4e5f6...`), not a usable customer ID like `NB-001`. The LLM sees multiple UUID-like strings in the conversation context (Contact ID, Session ID, Profile ID) and picks one at random to use as the customerId.

**Fix:**
The solution has two parts:

1. **Pass the phone number via session data** — The UpdateSessionData Lambda extracts the customer's phone number and passes it as a session attribute. The prompt reads it via `{{$.Custom.phone}}`.

2. **Instruct the LLM to use the phone number** — The prompt includes:
   ```
   CRITICAL: When calling any tool that requires customerId, you MUST use EXACTLY
   the phone number value shown in customer_info above. It starts with a plus sign.
   ```

3. **Lambda resolves phone → customer ID** — Each Lambda has a `resolve()` function that queries the `phone-index` GSI to convert the phone number to the actual customer ID.

---

## 6. Phone Number Not in AI Session

**Symptoms:**
- The `{{$.Custom.phone}}` variable in the prompt is empty
- The AI agent doesn't know the customer's phone number
- Customer identification fails even though Customer Profiles found the caller

**Root Cause:**
The UpdateSessionData Lambda doesn't pass the phone number by default. It needs to be explicitly configured in the Customer Profile Lookup flow module.

**Fix:**
In the Customer Profile Lookup contact flow module:

1. Find the **Invoke AWS Lambda function** block that calls UpdateSessionData
2. Add a function input parameter:
   - Key: `phone`
   - Value: The customer's phone number attribute (from the Customer Profile lookup result)
3. Ensure the Lambda reads this parameter and includes it in the session data it returns

---

## 7. ElevenLabs + Nova Sonic Conflict

**Symptoms:**
- Error: `"TTS Engine elevenlabs:eleven_flash_v2_5 is unsupported for Nova Sonic Bots"`
- The contact flow fails when trying to use both ElevenLabs TTS and Nova Sonic

**Root Cause:**
Nova Sonic (Amazon's speech-to-speech model) has its own built-in TTS engine. It cannot be combined with third-party TTS engines like ElevenLabs.

**Fix:**
Use one or the other:
- **ElevenLabs TTS** with a standard Lex bot (speech-to-text → LLM → text-to-speech)
- **Nova Sonic** for end-to-end speech processing (no separate TTS needed)

Do not configure both in the same contact flow.

---

## 8. CloudFormation `cfnresponse` Module Missing

**Symptoms:**
- Custom resource Lambda fails with: `"No module named 'cfnresponse'"`
- Stack creation hangs for 1 hour then rolls back
- The seed data Lambda never executes

**Root Cause:**
The `cfnresponse` module is not available in Python 3.12 Lambda runtime when using inline code (`ZipFile:`). It was previously bundled automatically but is no longer included.

**Fix:**
Use `urllib.request` to send the custom resource response instead of `cfnresponse`:

```python
import urllib.request

def send_response(event, context, status, data={}):
    body = json.dumps({
        'Status': status,
        'Reason': str(data),
        'PhysicalResourceId': context.log_stream_name,
        'StackId': event['StackId'],
        'RequestId': event['RequestId'],
        'LogicalResourceId': event['LogicalResourceId'],
        'Data': data
    })
    req = urllib.request.Request(
        event['ResponseURL'],
        data=body.encode('utf-8'),
        headers={'Content-Type': ''},
        method='PUT'
    )
    urllib.request.urlopen(req)
```

The CloudFormation template in this accelerator already uses this pattern.

---

## 9. Knowledge Base Sync Timing

**Symptoms:**
- Knowledge base queries return empty results
- The Retrieve tool succeeds but finds no relevant documents
- Documents were just uploaded to S3

**Root Cause:**
After uploading documents to S3, the knowledge base needs time to index them. There's no manual "sync now" button in the Connect console for knowledge base integrations.

**Fix:**
- Wait 5-10 minutes after uploading documents
- If documents still don't appear, delete the knowledge base integration and recreate it
- Verify the S3 path is correct and the documents are in `.txt` format
- Check that the knowledge base integration has the correct S3 bucket and prefix

---

## 10. DynamoDB Tables Not Deleted on Stack Deletion

**Symptoms:**
- After deleting the CloudFormation stack, DynamoDB tables persist
- Redeploying the stack fails with "Table already exists"
- Manual cleanup required between deployments

**Root Cause:**
By default, CloudFormation retains DynamoDB tables on stack deletion (`DeletionPolicy: Retain`). This is a safety feature to prevent accidental data loss, but it causes issues during development.

**Fix:**
All DynamoDB tables in this accelerator include `DeletionPolicy: Delete`:

```yaml
CustomersTable:
  Type: AWS::DynamoDB::Table
  DeletionPolicy: Delete
  Properties:
    ...
```

> **Warning:** For production deployments, you may want to change this back to `Retain` to protect customer data.

---

## 11. Prompt YAML Format for Connect

**Symptoms:**
- Connect rejects the prompt with a validation error
- Variables like `{{$.contactId}}` don't resolve
- The AI agent sees literal `{{$.contactId}}` text instead of actual values

**Root Cause:**
Connect expects a specific YAML format for orchestration prompts:
- The `system:` key must use a block scalar (`|`) for multi-line content
- The `messages:` section must be a list with `{{$.conversationHistory}}`
- Each template variable can only appear once in the entire prompt

**Fix:**
Use this exact format:

```yaml
system: |
  Your prompt content here...

  <customer_info>
  Customer locale: {{$.locale}}
  First name: {{$.Custom.firstName}}
  </customer_info>

  <system_variables>
  - assistantId: {{$.assistantId}}
  </system_variables>

messages:
  - "{{$.conversationHistory}}"
```

Do NOT:
- Use `{{$.assistantId}}` more than once
- Put the `messages:` section inside the `system: |` block
- Use YAML anchors or aliases

---

## 12. Argentine Phone Number Format (+54 vs +549)

**Symptoms:**
- Customer lookup works for some phone numbers but not others
- The `phone-index` GSI query returns no results
- Phone numbers stored as `+5491155001234` don't match queries for `+541155001234`

**Root Cause:**
Argentine mobile phone numbers can be formatted two ways:
- `+54 9 11 5500 1234` (with the `9` mobile prefix) → `+5491155001234`
- `+54 11 5500 1234` (without the `9`) → `+541155001234`

Connect may pass the number in either format depending on the carrier and how the call originates.

**Fix:**
The `resolve()` function in each Lambda tries both formats:

```python
for p in [raw, raw.replace('+549','+54'), raw.replace('+54','+549')]:
    r = cust_table.query(
        IndexName='phone-index',
        KeyConditionExpression=Key('phone').eq(p)
    )
    if r.get('Items'): return r['Items'][0]['customerId']
```

If you're deploying in a different country, adapt this logic for your local phone number format variations.
