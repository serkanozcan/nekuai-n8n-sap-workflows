---
description: Instructions for creating README.md files for n8n workflow repositories
applyTo: '**/README.md'
---

# README Creation Guidelines for n8n Workflow Repositories

When creating or updating README.md files for this n8n workflow repository, follow these comprehensive guidelines to ensure consistency and professionalism.

## Core Principles

1. **Language**: All README content MUST be written in English
2. **Format**: Use proper Markdown formatting throughout
3. **Structure**: Follow the template structure from the reference repository
4. **Workflow List**: Automatically extract workflow names from `.json` files in the `workflows/` directory
5. **File Names**: Include the exact filename of each workflow in the documentation

## README Structure Template

### 1. Header Section
```markdown
# 🤖 N8N SAP Workflow Automations Collection

🚀 Ready-to-use n8n workflow templates for SAP integration and business automation

```

### 2. Badges Section (Optional)
Include relevant badges such as:
- License badge
- n8n version compatibility
- Technology stack badges

### 3. Introduction Section
```markdown
## 🎯 What's This About?

[Provide a clear, concise description of the repository's purpose]
This repository contains [X] production-ready n8n workflow templates designed for SAP integration and business automation. Each workflow is battle-tested and ready to import into your n8n instance.

Perfect for:
- SAP administrators looking to automate reporting tasks
- Developers integrating SAP with other systems
- Teams needing real-time SAP data processing
- Anyone looking to streamline SAP operations
```

### 4. Available Workflows Section (CRITICAL)

**IMPORTANT**: This section MUST be automatically generated from the `workflows/` directory and displayed in table format.

For each `.json` file in the workflows folder:
1. Extract the workflow name from the filename (remove `.json` extension)
2. Read the JSON content to extract metadata (name, tags, node types)
3. Create a table row with clickable workflow name linking to the JSON file
4. Include description and additional useful columns

Example format:
```markdown
## 📋 Available Workflows

| Workflow | Description | Type | Key Features | Tags |
|----------|-------------|------|--------------|------|
| [SAP Material Type & Stock Report (Agent Tool)](workflows/SAP%20Material%20Type%20%26%20Stock%20Report%20(Agent%20Tool).json) | AI-powered agent for material type queries and stock information with natural language processing | Agent-Based | OpenAI GPT-4.1, Multi-tool SAP integration, Conversation memory | n8n, SAP |
| [SAP Material Type Report (Node)](workflows/SAP%20Material%20Type%20Report%20(Node).json) | Direct node-based workflow for streamlined material type reporting | Node-Based | Quick reporting, Structured data extraction | n8n, SAP |
```

### 5. Features Section
```markdown
## ✨ What These Workflows Can Do

[Group workflows by category with emojis for visual appeal]

### 📊 SAP Reporting & Analytics
- Generate automated material type reports
- Extract stock information in real-time
- Create customized data views

### 🤖 AI-Powered SAP Integration
- Natural language queries to SAP systems
- Intelligent data extraction and formatting
- Automated report generation with AI insights
```

### 6. Usage Instructions
```markdown
## 🚀 How to Use These Workflows

### Step 1: Prerequisites
Ensure you have:
- n8n instance (cloud or self-hosted)
- Required API credentials (OpenAI, SAP, etc.)
- Basic understanding of n8n workflows

### Step 2: Download & Import
1. Download the desired `.json` file from the `workflows/` directory
2. Open your n8n instance
3. Go to "Workflows" → "Import from File"
4. Select the downloaded `.json` file

### Step 3: Configure Credentials
Set up the required credentials:
- OpenAI API key (for AI-powered workflows)
- SAP NeKu.AI credentials
- Any other service-specific credentials

### Step 4: Test & Activate
1. Test the workflow with sample data
2. Verify the output meets your requirements
3. Activate the workflow for production use
```

### 7. Technical Requirements
```markdown
## 🔧 Prerequisites

- **n8n version**: [Specify minimum version]
- **Required nodes**: 
  - @n8n/n8n-nodes-langchain
  - n8n-nodes-sap (custom) - Installation guide: https://www.npmjs.com/package/n8n-nodes-sap
- **API Services**:
  - OpenAI API access
  - SAP NeKu.AI credentials
- **Basic knowledge**: n8n workflows, SAP systems
```

### 8. Documentation Section
```markdown
## 📚 Documentation

Each workflow includes:
- Detailed node configurations
- Step-by-step setup instructions
- Example use cases
- Troubleshooting tips
- Credential requirements
```

### 9. Contributing Guidelines
```markdown
## 🤝 Contributing

Contributions are welcome! To contribute:
1. Fork this repository
2. Create a feature branch
3. Add your workflow to the `workflows/` directory
4. Update the README with your workflow details
5. Submit a pull request
```

### 10. Author & Contact
```markdown
## 👨‍💻 Author

Serkan Özcan
- GitHub: [@serkanozcan](https://github.com/serkanozcan)
- LinkedIn: [serkan-ozcan](https://www.linkedin.com/in/serkan-ozcan)
- Website: [neku.ai](https://neku.ai)
```

### 11. License & Support
```markdown
## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## ⭐ Support

If these workflows helped automate your SAP operations:
- ⭐ Star this repository
- 🔄 Share with your team
- 💬 Join the n8n community discussions
- 🐛 Report issues or request features

---

Made with ❤️ for the n8n and SAP automation community
```

## Automation Rules for Copilot

When asked to create or update a README:

1. **ALWAYS scan the `workflows/` directory** to get the current list of workflow files
2. **Extract workflow names** from the `.json` filenames
3. **Read the JSON content** to extract additional metadata if available:
   - Workflow description from the `name` field
   - Tags for categorization
   - Node types used (for technical documentation)
4. **Organize workflows** into logical categories based on their purpose
5. **Use emojis** consistently for visual hierarchy and appeal
6. **Maintain proper Markdown formatting** with headers, lists, and code blocks
7. **Keep descriptions concise** but informative
8. **Include exact filenames** so users know which file to download
9. **Ensure all content is in English**
10. **Follow the template structure** but adapt content to match the actual workflows

## Example Workflow List Generation

When generating the workflow list in table format:

```markdown
## 📋 Available Workflows

| Workflow | Description | Type | Key Features | Tags |
|----------|-------------|------|--------------|------|
| [Workflow Name](workflows/Workflow%20Name.json) | Brief description of what the workflow does | Agent-Based / Node-Based | Key capabilities, AI model used, Integration points | tag1, tag2 |
```

**Column Guidelines:**
- **Workflow**: Clickable workflow name linking to the JSON file in workflows/ directory (URL-encode the filename)
- **Description**: 1-2 sentence summary of workflow purpose and capabilities
- **Type**: Agent-Based (for AI agent workflows) or Node-Based (for direct node workflows)
- **Key Features**: Comma-separated list of main capabilities (e.g., "GPT-4.1, Multi-tool SAP, Memory")
- **Tags**: Extract from JSON tags field, comma-separated

## Quality Checklist

Before finalizing the README, ensure:
- [ ] All workflows from `workflows/` directory are listed
- [ ] Exact filenames are included
- [ ] All content is in English
- [ ] Markdown formatting is correct
- [ ] Emojis are used consistently
- [ ] Links are valid (if any)
- [ ] Code blocks are properly formatted
- [ ] Sections follow the logical flow
- [ ] Technical requirements are accurate
- [ ] Contact information is up-to-date

## Special Instructions

1. **Dynamic Content**: The workflow list MUST be dynamic - always check the current state of the `workflows/` directory
2. **Categorization**: Group similar workflows together under appropriate category headings
3. **Consistency**: Use the same emoji set and formatting style throughout
4. **Clarity**: Prioritize clarity over cleverness - users should immediately understand what each workflow does
5. **Completeness**: Don't skip sections - if a section doesn't apply, adapt it rather than removing it

---

Remember: The goal is to create a professional, informative README that helps users quickly understand what workflows are available and how to use them.
