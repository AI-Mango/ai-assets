# AI Assets — AWS Bedrock RAG Platform

A monorepo for the AWS Bedrock Knowledge Base platform with intelligent chunking, MCP server deployment, and automated RAG evaluation.

## Structure

```
/terraform        — Infrastructure as Code (HCL)
/scripts/analyzer — Document strategy analyzer (chunking logic)
/mcp-server       — MCP server for AgentCore deployment
```

## Operational Roadmap

Follow the Linear Dependency Path:

1. **Issue #1** — Security Baseline: IAM & Secrets (SharePoint & S3)
2. **Issue #2** — Advanced Chunking Strategy Logic (Analyzer)
3. **Issue #3** — MCP Server Deployment on AWS AgentCore
4. **Issue #4** — RAG Evaluation with LLM-as-a-Judge

## Epics

- **Epic 1:** Knowledge Base & Ingestion (The Foundation)
- **Epic 2:** Connectivity & Agentic Layer
- **Epic 3:** Evaluation & CI/CD (The Reliability Layer)
