# AI AWS Security Guard 🚀

A hands-on project to build an **AI-powered security guard** for AWS that scans and protects AWS S3 buckets from misconfigurations and vulnerabilities.
+-------------------------+             +--------------------------+
| Programmatic Workflow   |             | Conversational Workflow  |
|                         |             |                          |
|   +----------------+    |             |   +-----------------+    |
|   | Python Scanner |    |             |   | Cursor AI (Chat)|    |
|   | (scanner.py)   |    |             |   +-----------------+    |
|   +----------------+    |             |           |              |
|           |             |             |           | natural      |
|           v             |             |           v language     |
|   +----------------+    |             |   +-----------------+    |
|   |   boto3 SDK    |    |             |   | AWS MCP (Bridge)|    |
|   +----------------+    |             |   +-----------------+    |
|           |             |             |           |              |
|           |             |             |           | API calls    |
|           v             |             |           v              |
|   +------------------------------------------------------+       |
|   |                   AWS S3 Buckets                     |       |
|   +------------------------------------------------------+       |
+------------------------------------------------------------------+

This project teaches how to combine **Python**, **AWS SDK (boto3)**, and an **AI assistant** to:  
✔️ detect insecure S3 settings  
✔️ report severity issues  
✔️ automate fixes using AI workflows

---

## 🧠 What You'll Build

- A **Python scanner** that inspects S3 buckets for insecure settings  
- AI-powered guidance and detection enhancements  
- Automated remediation support for high-risk findings  
- (Optional) Integration with tools like AWS MCP & Cursor 

---

## 🔧 Tech Stack

| Technology | Purpose |
|------------|---------|
| Python      | Core scripting |
| boto3       | AWS API access |
| AWS S3      | Target for security scanning |
| AI Assistance | Help analyze and fix issues |
| AWS MCP / Cursor (Optional) | AI client automation |

---

## 🛠️ Features

- Scans all AWS S3 buckets in your account  
- Detects misconfigurations (e.g., public access settings)  
- Prints severity-rated security findings  
- Optional: AI-assisted fixes for flagged issues

---

## 🚀 How to Run

Follow the steps below to set up and run the AWS S3 AI Security Guard project.

### ✅ Prerequisites

Make sure you have the following installed:

- Python 3.12+
- AWS CLI
- Git

You can verify installations:

```bash
python3 --version
aws --version
git --version
```

### 📥 1. Clone the Repository

```bash
git clone git@github.com:iam-mukul/aws-s3-ai-security-guard.git
cd aws-s3-ai-security-guard
```

### 🐍 2. Create Virtual Environment (Recommended)

```bash
python3 -m venv venv
source venv/bin/activate
```

### 📦 3. Install Dependencies

```bash
pip install boto3
```

If you're using `uv`:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
```

### 🔐 4. Configure AWS Credentials

Check if credentials are already configured:

```bash
aws sts get-caller-identity
```

If not configured, run:

```bash
aws configure
```

Provide:

- AWS Access Key
- AWS Secret Key
- Default Region
- Output format (json recommended)

Verify again:

```bash
aws sts get-caller-identity
```

---

## 🤖 Connect Cursor to AWS (MCP Setup)

This step allows AI tools (like Cursor) to interact with AWS securely.

### ⚙️ 5. Configure AWS MCP in Cursor

In Cursor:

1. Click the Settings (⚙️) icon in the top-right corner
2. Select MCP
3. Click Add Custom MCP
4. Open your `mcp.json`
5. Add the mcp.json configuration
6. Replace `your-region` with your AWS region
7. Restart Cursor completely (not just reload)

After restarting Cursor, verify the MCP connection inside the MCP panel.

### 🔍 6. Run the Scanner

Once everything is configured:

```bash
python3 scanner.py
```

You should see output like:

```
Scanning S3 buckets for public access...
Found X buckets to scan

CRITICAL: [bucket-name] No public access block configured

Scan complete. Found X issues.
```

If everything is secure:

```
Scan complete. Found 0 issues.
```

---

## 🛡️ What This Script Checks

For each S3 bucket, it verifies these 4 critical Public Access Block settings:

- `BlockPublicAcls`
- `IgnorePublicAcls`
- `BlockPublicPolicy`
- `RestrictPublicBuckets`

If any of them are disabled → it flags the bucket as **CRITICAL**.

---

## 🏁 You're Ready
