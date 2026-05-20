#  CSPM Tool — Cloud Security Posture Management

A hybrid Python + Java tool that scans AWS cloud environments for security misconfigurations, evaluates compliance posture, and presents findings through a web dashboard.

---

## Tech Stack

 Scanner & API :- Python 3.x, Flask, Boto3 |
 Compliance Engine :- Java (JDK 11+) |
 Database :- PostgreSQL 
 Frontend Dashboard :- Flask (Jinja2) |

---

## Features

- **AWS Configuration Scanning** — Detects misconfigurations across IAM, S3, EC2, and Security Groups via Boto3.
- **Compliance Analysis** — Java-based engine evaluates AWS findings against security benchmarks (CIS, NIST).
- **Scan History** — All scan results are stored in PostgreSQL for trend tracking and historical analysis.
- **Web Dashboard** — Clean Flask-served UI to visualize findings, assets, and vulnerability severity levels.
- **User Management** — Secure authentication and session tracking with per-user scan histories.

---

## Prerequisites

- Python 3.8+
- Java JDK 11+
- PostgreSQL 13+
- AWS credentials configured (`~/.aws/credentials` or local environment variables)

---

## Project Structure

```
CSPM_Project/
├── backend/
│   ├── app.py                 # Flask app entry point
│   ├── scanner.py             # Boto3 AWS scanning logic
│   ├── requirements.txt
│   └── templates/             # Dashboard HTML templates
├── java_engine/
│   └── ComplianceEngine.java  # Compliance analysis engine
├── database/
│   └── schema.sql             # PostgreSQL schema
└── README.md
```

---

## Setup & Installation

### 1. Clone the Repository

```bash
https://github.com/sidd33/Enterprise-AWS-Security-Compliance-Scanner.git
cd Enterprise-AWS-Security-Compliance-Scanner
```

### 2. Python Environment Setup

```bash
python -m venv venv

# Windows
.\venv\Scripts\Activate.ps1

# Linux / macOS
source venv/bin/activate

pip install -r backend/requirements.txt
```

### 3. Configure AWS Credentials

```bash
aws configure

# Alternatively, export environment variables directly:
export AWS_ACCESS_KEY_ID=your_key
export AWS_SECRET_ACCESS_KEY=your_secret
export AWS_DEFAULT_REGION=us-east-1
```

> The IAM user/role used should strictly follow least-privilege principles. The AWS-managed `SecurityAudit` policy is recommended for read-only scanning access.

### 4. Database Setup

```bash
sudo -u postgres psql
```

Inside the psql prompt:

```sql
CREATE DATABASE cspm_db;
\c cspm_db
\i database/schema.sql
```

### 5. Environment Variables

Create a `.env` file inside the `/backend` directory:

```env
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/cspm_db
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_DEFAULT_REGION=us-east-1
SECRET_KEY=your_flask_secret_key
```

### 6. Compile & Run the Java Compliance Engine

> Ensure the PostgreSQL JDBC driver `.jar` is present in `java_engine/libs/` before compiling.

```bash
cd java_engine

# Windows
javac -cp ".;libs/*" ComplianceEngine.java
java -cp ".;libs/*" ComplianceEngine

# Linux / macOS
javac -cp ".:libs/*" ComplianceEngine.java
java -cp ".:libs/*" ComplianceEngine
```

### 7. Run the Flask App

```bash
cd ../backend
python app.py
```

Visit [http://127.0.0.1:5000](http://127.0.0.1:5000) to access the dashboard.

---

## Security Notes

- Never commit `.env` files or hardcode AWS credentials — add both to `.gitignore`
- Use read-only IAM roles scoped to only the services being scanned
- This tool is intended for auditing your own AWS environments only

---

## Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request