# 🤖 N8N SAP Workflow Automations Collection

🚀 Ready-to-use n8n workflow templates for SAP integration and business automation

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![n8n](https://img.shields.io/badge/n8n-Compatible-orange.svg)](https://n8n.io)
[![SAP](https://img.shields.io/badge/SAP-Integration-blue.svg)](https://www.sap.com)

## 🎯 What's This About?

This repository contains 2 production-ready n8n workflow templates designed for SAP integration and business automation. Each workflow is battle-tested and ready to import into your n8n instance.

Perfect for:
- SAP administrators looking to automate reporting tasks
- Developers integrating SAP with other systems
- Teams needing real-time SAP data processing with AI capabilities
- Anyone looking to streamline SAP operations with natural language interfaces

## 📋 Available Workflows

| Workflow | Description | Type | Key Features | Tags |
|----------|-------------|------|--------------|------|
| [SAP Material Type & Stock Report (Agent Tool)](workflows/SAP%20Material%20Type%20%26%20Stock%20Report%20(Agent%20Tool).json) | AI-powered agent for material type queries and stock information with natural language processing and multi-tool orchestration | Agent-Based | OpenAI GPT-4.1, Multi-tool SAP integration, Conversation memory, Intelligent data extraction | n8n, SAP |
| [SAP Material Type Report (Node)](workflows/SAP%20Material%20Type%20Report%20(Node).json) | Direct node-based workflow for streamlined material type reporting with AI-powered analysis | Node-Based | Quick reporting, Structured data extraction, AI-driven insights | n8n, SAP |

## ✨ What These Workflows Can Do

### 🤖 AI-Powered SAP Integration
- **Natural Language Queries**: Ask questions in plain English to retrieve SAP data
- **Intelligent Data Extraction**: Automatically parse dates and material types from user input
- **AI-Driven Analysis**: Generate insightful reports with pattern recognition and recommendations

### 📊 SAP Reporting & Analytics
- **Material Type Reports**: Automated extraction of material information by type
- **Stock Information**: Real-time stock queries by material number
- **Structured Data Output**: ISO 8601 formatted dates and clean data structures
- **Conversation Memory**: Maintains context across multiple queries

### 🔄 Flexible Architecture
- **Agent-Based Approach**: Autonomous AI agent with multiple SAP tools (MaterialType & MaterialStock)
- **Node-Based Approach**: Direct workflow execution for simpler use cases
- **Webhook Integration**: Public-facing chat interface for easy integration
- **Streaming Responses**: Real-time AI responses for better user experience

## 🚀 How to Use These Workflows

### Step 1: Prerequisites
Ensure you have:
- n8n instance (cloud or self-hosted) - version 1.0.0 or higher
- OpenAI API key for AI-powered features
- SAP NeKu.AI credentials for SAP integration
- Basic understanding of n8n workflows

### Step 2: Download & Import
1. Download the desired `.json` file from the `workflows/` directory
2. Open your n8n instance
3. Go to "Workflows" → "Import from File"
4. Select the downloaded `.json` file
5. The workflow will be imported with all node configurations

### Step 3: Configure Credentials
Set up the required credentials in n8n:

**OpenAI API:**
- Navigate to "Credentials" → "Create New"
- Select "OpenAI API"
- Enter your OpenAI API key
- Save as "OpenAi account"

**SAP NeKu.AI:**
- Navigate to "Credentials" → "Create New"
- Select "SAP Basic Authentication NeKu.AI"
- Enter your SAP NeKu.AI credentials
- Save as "SAP Basic Authentication NeKu.AI account"

### Step 4: Test & Activate
1. Open the imported workflow
2. Click "Test Workflow" or "Execute Workflow"
3. Use the webhook URL to send test queries
4. Verify the output meets your requirements
5. Click "Activate" to enable the workflow for production use

### Example Queries
Try these sample questions with the Agent Tool workflow:
- "Show me all FERT materials"
- "Get material type HALB created between 2025-01-01 and 2025-11-15"
- "What's the stock for material number 123456?"

## 🔧 Prerequisites

### Required Software
- **n8n version**: 1.0.0 or higher
- **Node.js**: 18.x or higher (for self-hosted installations)

### Required n8n Nodes
- `@n8n/n8n-nodes-langchain` (pre-installed in n8n)
- `n8n-nodes-sap` (custom node) - [Installation guide](https://www.npmjs.com/package/n8n-nodes-sap)

### API Services
- **OpenAI API**: For GPT-4.1-mini model access
- **SAP NeKu.AI**: For SAP system integration

### Installation of Custom SAP Node
For self-hosted n8n instances:
```bash
cd ~/.n8n/nodes
npm install n8n-nodes-sap
# Restart your n8n instance
```

For n8n Cloud, contact support to enable custom nodes.

## 📚 Documentation

### Agent Tool Workflow
The **SAP Material Type & Stock Report (Agent Tool)** uses an AI agent architecture:
- **Chat Trigger**: Webhook-based chat interface with session memory
- **LLM Chain**: Extracts structured data (material_type, dates) from natural language
- **AI Agent**: Orchestrates multiple SAP tools based on user intent
- **SAP Tools**: MaterialType and MaterialStock tools for data retrieval
- **Report Writer**: Generates narrative insights from SAP data

### Node-Based Workflow
The **SAP Material Type Report (Node)** uses a simpler linear flow:
- **Chat Trigger**: Webhook-based chat interface
- **LLM Chain**: Extracts material type and date range
- **SAP Connector**: Direct call to MaterialType report
- **AI Agent**: Analyzes and presents the data in narrative format

### Workflow Components
Each workflow includes:
- Detailed node configurations
- AI prompt engineering templates
- Structured output parsers (JSON schema validation)
- Error handling and data validation
- Credential management
- Webhook security settings

## 🛠️ Troubleshooting

### Common Issues

**Workflow returns empty results:**
- Verify SAP credentials are correctly configured
- Check if the material type exists in your SAP system
- Ensure date format is ISO 8601 (YYYY-MM-DD)

**OpenAI API errors:**
- Verify your API key is valid and has sufficient credits
- Check if GPT-4.1-mini model is accessible with your account
- Review rate limits on your OpenAI account

**Custom node not found:**
- Install `n8n-nodes-sap` package in your n8n instance
- Restart n8n after installation
- Check n8n logs for installation errors

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-workflow`)
3. Add your workflow to the `workflows/` directory
4. Test your workflow thoroughly
5. Update the README with your workflow details
6. Commit your changes (`git commit -m 'Add amazing SAP workflow'`)
7. Push to the branch (`git push origin feature/amazing-workflow`)
8. Submit a pull request

### Contribution Guidelines
- Workflows must be production-ready and tested
- Include clear descriptions and use case documentation
- Follow existing naming conventions
- Add appropriate tags (n8n, SAP, etc.)
- Ensure credentials are not included in exported JSON

## 👨‍💻 Author

**Serkan Özcan**
- GitHub: [@serkanozcan](https://github.com/serkanozcan)
- LinkedIn: [serkan-ozcan](https://www.linkedin.com/in/serkan-ozcan)
- Website: [neku.ai](https://neku.ai)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⭐ Support

If these workflows helped automate your SAP operations:
- ⭐ Star this repository
- 🔄 Share with your team and SAP community
- 💬 Join the [n8n community discussions](https://community.n8n.io)
- 🐛 [Report issues](https://github.com/serkanozcan/nekuai-n8n-sap-workflows/issues) or request features
- 📝 Contribute your own SAP workflows

## 🔗 Related Resources

- [n8n Documentation](https://docs.n8n.io)
- [n8n Community](https://community.n8n.io)
- [n8n-nodes-sap Package](https://www.npmjs.com/package/n8n-nodes-sap)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [NeKu.AI Platform](https://neku.ai)

---

Made with ❤️ for the n8n and SAP automation community
