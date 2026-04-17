# Customization Guide

How to adapt this accelerator for your industry, add new tools, modify the AI personality, and integrate with external systems.

---

## Adapting for Different Industries

The architecture is industry-agnostic. Replace the seed data, knowledge base, Lambda functions, and prompt to match your domain.

### Insurance

| Banking Component | Insurance Equivalent |
|-------------------|---------------------|
| `getAccountBalance` | `getPolicyDetails` — Policy number, coverage, premium |
| `getRecentTransactions` | `getClaimHistory` — Recent claims with status |
| `getCardStatus` | `getCoverageStatus` — Active/lapsed/pending |
| `blockCard` | `fileClaim` — Initiate a new claim |
| `simulateLoan` | `getQuote` — Premium estimate for new coverage |
| `getExchangeRate` | `getDeductibleInfo` — Deductible amounts by plan |
| Knowledge base | FAQs about coverage types, filing claims, policy changes |

### Telecom

| Banking Component | Telecom Equivalent |
|-------------------|-------------------|
| `getAccountBalance` | `getAccountSummary` — Plan, data usage, billing |
| `getRecentTransactions` | `getBillingHistory` — Recent charges |
| `getCardStatus` | `getLineStatus` — Active/suspended lines |
| `blockCard` | `suspendLine` — Temporarily suspend a line |
| `simulateLoan` | `comparePlans` — Plan comparison calculator |
| `getExchangeRate` | `getRoamingRates` — International roaming costs |
| Knowledge base | FAQs about plans, coverage, device support, troubleshooting |

### Retail

| Banking Component | Retail Equivalent |
|-------------------|------------------|
| `getAccountBalance` | `getLoyaltyPoints` — Points balance and tier |
| `getRecentTransactions` | `getOrderHistory` — Recent orders with tracking |
| `getCardStatus` | `getOrderStatus` — Specific order tracking |
| `blockCard` | `initiateReturn` — Start a return process |
| `simulateLoan` | `checkAvailability` — Product stock check |
| `getExchangeRate` | `getShippingEstimate` — Delivery time and cost |
| Knowledge base | FAQs about returns, shipping, warranties, promotions |

### Healthcare

| Banking Component | Healthcare Equivalent |
|-------------------|----------------------|
| `getAccountBalance` | `getBenefitsSummary` — Coverage remaining, deductible |
| `getRecentTransactions` | `getVisitHistory` — Recent appointments and claims |
| `getCardStatus` | `getMemberStatus` — Enrollment status |
| `blockCard` | `requestReferral` — Initiate a specialist referral |
| `simulateLoan` | `estimateCost` — Out-of-pocket cost estimator |
| `getExchangeRate` | `findProvider` — In-network provider lookup |
| Knowledge base | FAQs about coverage, prescriptions, appointments, billing |

---

## Adding New Tools

To add a new tool, you need to:

![Backend API Structure](images/backendDetail.png)
*Current tool structure: API Gateway routes requests to individual Lambda functions, each backed by DynamoDB tables.*

### 1. Create the Lambda Function

Add a new Lambda resource in `cloudformation/stack.yaml`:

```yaml
MyNewFunction:
  Type: AWS::Lambda::Function
  Properties:
    FunctionName: !Sub '${AWS::StackName}-myNewTool'
    Runtime: python3.12
    Handler: index.handler
    Role: !GetAtt LambdaExecutionRole.Arn
    Timeout: 10
    Environment:
      Variables:
        CUSTOMERS_TABLE: !Ref CustomersTable
    Code:
      ZipFile: |
        import json, os, boto3
        # Your Lambda code here
        def handler(event, context):
            body = json.loads(event.get('body', '{}'))
            # Process request
            return {
                'statusCode': 200,
                'body': json.dumps({'result': 'success'}),
                'headers': {'Content-Type': 'application/json'}
            }
```

### 2. Add the API Gateway Endpoint

In the `Body:` section of the `NubityBankApi` resource, add a new path:

```yaml
/my-new-endpoint:
  post:
    operationId: 'myNewTool'
    summary: 'Description of what this tool does'
    description: 'Detailed description for the AI agent'
    security:
      - api_key: []
    requestBody:
      required: true
      content:
        application/json:
          schema:
            type: 'object'
            required:
              - customerId
            properties:
              customerId:
                type: 'string'
                description: 'Unique customer identifier'
    responses:
      '200':
        description: 'Success'
    x-amazon-apigateway-integration:
      type: 'aws_proxy'
      httpMethod: 'POST'
      uri: !Sub 'arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/${MyNewFunction.Arn}/invocations'
```

### 3. Add Lambda Permission

```yaml
MyNewFunctionPerm:
  Type: AWS::Lambda::Permission
  Properties:
    FunctionName: !Ref MyNewFunction
    Action: lambda:InvokeFunction
    Principal: apigateway.amazonaws.com
    SourceArn: !Sub "arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${NubityBankApi}/*"
```

### 4. Redeploy and Add Tool to Agent

```bash
aws cloudformation deploy --template-file cloudformation/stack.yaml --stack-name my-ai-agent ...
```

Then add the new tool in the AI Agent configuration in Connect admin.

---

## Modifying the Prompt

### Changing Personality

Edit `prompt/orchestration-prompt.yaml`. The first paragraph defines the persona:

```yaml
system: |
  You are Joaquin, the digital banking assistant for Nubity Bank.
  You are professional, warm, and efficient.
```

Change the name, tone, and personality to match your brand. Examples:

- **Formal corporate:** "You are Alex, the customer service representative for Acme Insurance. You are professional, precise, and empathetic."
- **Casual startup:** "You are Sam, the support buddy for QuickShip. You're friendly, casual, and always ready to help."
- **Multilingual:** The current prompt already supports English/Spanish detection. Add more languages by extending the language detection instruction.

### Changing Language

The prompt includes language detection logic:

```
Detect the customer language from their first message.
If they speak Spanish, respond entirely in Spanish.
```

To add more languages, extend this section and add response examples in the new language.

### Adjusting Response Length

For voice optimization, the prompt limits responses to 2-3 sentences. For chat-only deployments, you can increase this:

```
MUST keep message content under 3 sentences for voice optimization.
```

Change to 5-6 sentences for chat, or remove the limit entirely.

---

## Changing Knowledge Base Content

### Adding New Documents

1. Create a new `.txt` file following the naming convention: `XX-topic-name.txt`
2. Write in plain text, using clear headings and short paragraphs
3. Upload to S3:

```bash
aws s3 cp knowledge-base/16-new-topic.txt s3://YOUR-BUCKET/knowledge-base/
```

4. Wait 5-10 minutes for the knowledge base to index the new document
5. If it doesn't appear, delete and recreate the knowledge base integration

### Document Format Best Practices

- Use a clear title on the first line
- Break content into short, scannable sections
- Use specific terms the customer might ask about
- Keep each document focused on one topic
- Avoid jargon — write as if explaining to a customer

---

## Adding More Customers to Seed Data

Edit `seed-data/customers.json` and add new customer objects following the existing schema:

```json
{
  "customerId": "NB-033",
  "firstName": "New",
  "lastName": "Customer",
  "email": "new.customer@email.com",
  "phone": "+15551234567",
  "segment": "Standard",
  "accounts": [
    {
      "accountId": "ACC-1046",
      "accountType": "checking",
      "currency": "USD",
      "availableBalance": 5000.00,
      "totalBalance": 5000.00
    }
  ],
  "cards": [
    {
      "cardId": "CARD-2041",
      "lastFourDigits": "1234",
      "cardType": "debit",
      "brand": "Visa",
      "status": "active",
      "expirationDate": "12/28"
    }
  ],
  "transactions": [
    {
      "transactionId": "TXN-37001",
      "accountId": "ACC-1046",
      "date": "2026-03-25",
      "description": "Coffee Shop",
      "merchant": "Starbucks",
      "amount": -5.50,
      "currency": "USD",
      "type": "debit",
      "status": "completed"
    }
  ]
}
```

After updating, re-upload to S3 and redeploy the stack (or delete and recreate the `SeedDataTrigger` custom resource).

---

## Phone Number Resolution Pattern

Every customer-facing Lambda includes a `resolve()` function:

```python
def resolve(raw):
    if not raw: return None
    if raw.startswith('NB-'): return raw  # Already a customer ID
    if raw.startswith('+'):
        # Try the phone number as-is, then with +54/+549 variations
        for p in [raw, raw.replace('+549','+54'), raw.replace('+54','+549')]:
            r = cust_table.query(
                IndexName='phone-index',
                KeyConditionExpression=Key('phone').eq(p)
            )
            if r.get('Items'): return r['Items'][0]['customerId']
    return None
```

**Why this exists:**
- The AI agent sends the phone number as the `customerId` parameter (because that's what's available in the session)
- The Lambda resolves the phone number to the actual customer ID using the `phone-index` GSI
- The `+54` vs `+549` handling is specific to Argentine phone numbers — adapt this for your country's format

**To adapt for your country:**
- If your phone numbers have consistent formatting, you can simplify the resolve function
- If you have multiple phone formats, add more variations to the loop
- If you use a different identifier (e.g., email, member ID), modify the GSI and resolve function accordingly

---

## Integrating with External Systems

### Salesforce CRM

Replace the DynamoDB lookups with Salesforce API calls in your Lambda functions:

```python
import requests

def get_customer_from_salesforce(phone):
    # Use Salesforce REST API
    response = requests.get(
        f"{SF_INSTANCE_URL}/services/data/v58.0/query",
        params={"q": f"SELECT Id, Name FROM Contact WHERE Phone = '{phone}'"},
        headers={"Authorization": f"Bearer {SF_ACCESS_TOKEN}"}
    )
    return response.json()
```

Store Salesforce credentials in AWS Secrets Manager and reference them in the Lambda environment variables.

### Generic REST API Integration

For any external system with a REST API:

1. Create a Lambda that calls the external API
2. Store API credentials in Secrets Manager
3. Add the endpoint to the CloudFormation OpenAPI spec
4. Add the tool to the AI Agent

### Database Integration

For direct database access (RDS, Aurora):

1. Place the Lambda in a VPC with access to the database
2. Use the appropriate database driver (psycopg2 for PostgreSQL, pymysql for MySQL)
3. Add VPC configuration to the Lambda resource in CloudFormation
