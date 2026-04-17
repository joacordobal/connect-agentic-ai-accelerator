# Amazon Connect Agentic AI Accelerator

**Build AI-powered customer service agents with Amazon Connect, Bedrock AgentCore, and MCP**

---

## Why This Repo Exists

This project is a modified and extended version of the AWS workshop [**"Building Intelligent Customer Service with Agentic AI on Amazon Connect"**](https://catalog.us-east-1.prod.workshops.aws/workshops/f77f49a2-1eae-4223-a9da-7044d6da51f8/en-US).

The original workshop is excellent — it's well-structured, covers a lot of ground, and teaches you the fundamentals of building agentic AI on Amazon Connect. However, I found that it doesn't leave much room for customization or adaptation to real-world use cases beyond the hotel booking scenario it demonstrates.

So after a lot of study, late-night troubleshooting, and hands-on experimentation, I built this repo to:

- **Share what I learned** — including every obstacle I hit and how I solved it (there were many)
- **Make it replicable** — so you can deploy the same architecture in your own AWS account
- **Make it adaptable** — so you can apply this solution to different industries (banking, insurance, telecom, retail, healthcare) without starting from scratch
- **Document the gotchas** — the workshop doesn't cover things like prompt system variables, API Gateway target types, phone number resolution, or knowledge base authorization — all of which are critical to making it work

The banking use case (Nubity Bank) is just the starting point. The architecture, patterns, and lessons learned apply to any industry where you want an AI agent handling customer calls autonomously.

---

## Architecture Overview

![Architecture Overview](docs/images/index.png)
*High-level landscape view of the entire solution: from customer phone call through Amazon Connect, AgentCore, and the backend API layer.*

---

## How It Works

![Call Flow](docs/images/callFlow.png)
*End-to-end call flow: customer dials in → Connect routes through contact flows → Lex bridges to the AI Agent → tools execute via MCP → response is spoken back.*

1. **Customer calls in** — Amazon Connect receives the call and runs contact flows
2. **Identity resolution** — Customer Profiles + session data pass the caller's phone number to the AI agent
3. **AI orchestration** — Bedrock AgentCore processes the request using the orchestration prompt and available tools
4. **Tool execution** — MCP server routes tool calls through AgentCore Gateway → API Gateway → Lambda → DynamoDB
5. **Natural response** — The LLM formulates a conversational answer, spoken back via Connect's TTS engine

---

## What's Included

| Component | Description |
|-----------|-------------|
| `cloudformation/stack.yaml` | Full backend: DynamoDB tables, Lambda functions, API Gateway with embedded OpenAPI spec, seed data loader |
| `seed-data/` | 32 sample customers with accounts, cards, and transactions; exchange rates; loan rates |
| `knowledge-base/` | 15 FAQ documents covering account types, credit cards, fees, loans, security, mobile app, and more |
| `prompt/orchestration-prompt.yaml` | Production-ready orchestration prompt with `<system_variables>` section (critical for AgentCore) |
| `connect-flows/` | Guide for importing and configuring the three required Contact Flows |
| `docs/` | Architecture deep-dive, step-by-step deployment guide, customization guide, and troubleshooting |

---

## Diagrams

Detailed architecture views are available in `docs/images/`. Click any thumbnail to see the full diagram.

| Diagram | Description |
|---------|-------------|
| ![Landscape](docs/images/index.png) | **Landscape View** — Full solution overview showing all layers |
| ![Connect Detail](docs/images/connectDetail.png) | **Connect Detail** — Amazon Connect contact flows, Customer Profiles, and Lex integration |
| ![Agent Runtime](docs/images/agentDetail.png) | **Agent Runtime** — Bedrock AgentCore, AI Agent, MCP Server, and Knowledge Base |
| ![Backend API](docs/images/backendDetail.png) | **Backend API** — API Gateway, Lambda functions, and DynamoDB tables |
| ![Data Layer](docs/images/dataDetail.png) | **Data Layer** — DynamoDB table design, GSIs, and seed data structure |
| ![Call Flow](docs/images/callFlow.png) | **Call Flow** — End-to-end request path from customer to backend and back |

---

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/your-org/connect-agentic-ai-accelerator.git
cd connect-agentic-ai-accelerator

# 2. Upload seed data to S3
aws s3 cp seed-data/ s3://YOUR-BUCKET/seed-data/ --recursive

# 3. Deploy the CloudFormation stack
aws cloudformation deploy \
  --template-file cloudformation/stack.yaml \
  --stack-name my-ai-agent \
  --parameter-overrides SeedDataS3Bucket=YOUR-BUCKET \
  --capabilities CAPABILITY_IAM

# 4. Follow the deployment guide for AgentCore, Connect, and Lex setup
#    See docs/deployment-guide.md
```

---

## AWS Services Used

| Service | Purpose | Estimated Cost |
|---------|---------|----------------|
| Amazon Connect | Contact center platform, voice channel | Pay-per-minute (~$0.018/min inbound) |
| Bedrock AgentCore | AI agent orchestration, MCP server | Pay-per-invocation |
| Amazon Lex | Speech-to-text bridge for Connect | $0.004/voice request |
| API Gateway | REST API with API key auth | $3.50/million requests |
| Lambda | 6 business logic functions + seed loader | Free tier covers most dev usage |
| DynamoDB | 6 tables (customers, accounts, cards, transactions, rates) | Pay-per-request, ~$0 at low volume |
| S3 | Seed data storage, knowledge base documents | ~$0.023/GB |
| Amazon Bedrock | Foundation model (Claude/Nova) for AI responses | Pay-per-token |
| CloudWatch | Monitoring and logging for AI agent | $0.50/GB ingested |

**Estimated monthly cost for development/testing:** $5–$20 (excluding Connect telephony minutes).

---

## Prerequisites

- AWS Account with admin access
- Amazon Connect instance (created in the same region)
- AWS CLI v2 configured
- S3 bucket for seed data
- Region: `us-east-1` recommended (full service availability)

---

## Documentation

- [Architecture Deep-Dive](docs/architecture.md) — How all the pieces fit together
- [Deployment Guide](docs/deployment-guide.md) — Step-by-step from zero to working agent
- [Customization Guide](docs/customization-guide.md) — Adapt for your industry and use case
- [Troubleshooting](docs/troubleshooting.md) — Every issue we hit and how to fix it

---

## Adapting for Your Industry

This accelerator uses a banking use case, but the architecture is industry-agnostic. See the [Customization Guide](docs/customization-guide.md) for detailed instructions on adapting it for:

- **Insurance** — Claims status, policy lookup, coverage questions
- **Telecom** — Plan details, usage, billing, service tickets
- **Retail** — Order tracking, returns, product availability
- **Healthcare** — Appointment scheduling, prescription status, provider lookup

---

## Based On

This project is based on the AWS workshop **"Building Intelligent Customer Service with Agentic AI on Amazon Connect"**. It extends the workshop with production-hardened patterns, comprehensive troubleshooting, and a replicable accelerator structure.

---

## License

MIT

## Contributing

Contributions welcome. Please open an issue first to discuss proposed changes.
