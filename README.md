# Coral Cloud Resorts Sample App
![Image Alt](https://github.com/Mutahar1/Coral-Cloud-Resorts-Sample-App/blob/ae4617d990cd08fe662c3275b4f8f114dec1a813/app-logo.png)

## Tech Stack

![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![Data Cloud](https://img.shields.io/badge/Data_Cloud-FF9800?style=for-the-badge)
![AI Agents](https://img.shields.io/badge/Agentforce-AI%20Agents-4B8BBE?style=for-the-badge)
![CLI](https://img.shields.io/badge/Salesforce_CLI-2C3E50?style=for-the-badge)
![CC0-1.0 License](https://img.shields.io/badge/License-CC0--1.0-lightgrey?style=for-the-badge)

## Overview

**Coral Cloud Resorts** is a sample hospitality application that showcases how to build highly personalized guest experiences on the Salesforce Platform using **Data Cloud**, **Agents (Agentforce)**, and **Prompts**. This app is **fictional** and designed to demonstrate modern Salesforce capabilities including smart automation, content generation, and workflow summarization. :contentReference[oaicite:1]{index=1}

## Problems It Helps Address

Salesforce developers often face challenges such as:

- Integrating **AI Agents** into business workflows
- Unifying data across systems for personalized experiences
- Configuring **Data Cloud** components and large metadata deployments
- Deploying complex multi-part org metadata consistently

**Coral Cloud Resorts** provides a working example that addresses these by demonstrating a full end-to-end setup in a clean, modular way. :contentReference[oaicite:2]{index=2}

## Features
![Image Alt](https://github.com/Mutahar1/Coral-Cloud-Resorts-Sample-App/blob/ae4617d990cd08fe662c3275b4f8f114dec1a813/dc-setup-provisioning.png)

- Realistic sample data and resort guest model
- Agentforce Agent definitions and prompt templates
- Data Cloud setup examples
- Metadata deployment patterns using Salesforce CLI
- Sample data import scripts
- LWC, Apex Scripts, and Lightning UI integration
- Optional code formatting and linting configuration

## Installation Instructions

### Requirements

Before installing, ensure you have:

- A Salesforce org **with Data Cloud, Agentforce, and Prompt Builder enabled**
- Salesforce CLI installed (`sf -v` should be ≥ 2.56.7)
- A **fresh, empty org** to avoid conflicts with existing metadata :contentReference[oaicite:3]{index=3}

# Clone the repository
git clone https://github.com/trailheadapps/coral-cloud
cd coral-cloud

# Authenticate org and set alias
sf org login web -s -a coral-cloud

# Deploy base app
sf project deploy start -d cc-base-app

# Assign Prompt Template Manager permission set
sf org assign permset -n EinsteinGPTPromptTemplateManager

# Deploy employee agent app
sf project deploy start -d cc-employee-app

# Assign Coral Cloud permission sets
sf org assign permset -n Coral_Cloud_Admin
sf org assign permset -n Coral_Cloud_Employee_Agent_Access

# Import sample data
sf data tree import -p ./data/data-plan.json

# Run Apex setup script
sf apex run -f apex-scripts/setup.apex

# Install Data Kit (Data Cloud components)
sf package install -p 04tHr000000ku4k -w 10

# Open the org
sf org open

# Optional Setup – Code Quality Tooling

# Prettier (Formatting)
# Install Prettier in your IDE (e.g., VS Code) and use the provided
# .prettierrc and .prettierignore files for consistent formatting.

# ESLint (Linting)
# Install Node.js, then run:
npm install
npm run lint
npm run prettier

# (Optional) Set up pre-commit hooks to run formatting and linting automatically.

# Troubleshooting
# Salesforce CLI Data Plan Import fails with STORAGE_LIMIT_EXCEEDED
# Possible causes:
# - Org already contains data
# - Previous import failed part-way through
# Solution: clear org data and retry:
sf apex run -f apex-scripts/wipe-data.apex

# License
# This project is released under the CC0-1.0 License (free for use and reuse).
