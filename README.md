# MCP-Server
# MCP Cloud Automation Server

A production-style **Model Context Protocol (MCP)** server built in Python that exposes cloud automation tools for AWS, Terraform, and system operations.

---

## 🚀 Features

### MCP Tools
- hello(name)
- add(a, b)

### Cloud Tools
- AWS EC2 instance listing (boto3)
- Terraform plan execution
- Shell command execution

---

## 🧠 Architecture

MCP Client (Claude Desktop)
        ↓
MCP Server (Python FastMCP)
        ↓
AWS SDK | Terraform CLI | System Shell

---

## 📁 Setup

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
