# Campus Notes Board

A Flask-based academic notes sharing application deployed on AWS. Students can upload PDF notes, view available notes, and download shared materials. The application uses Amazon EC2 to host Flask, Amazon RDS for MySQL database storage, and Amazon S3 for PDF file storage.

## 1. Overview and Architecture

### Project architecture

The application runs on an Ubuntu EC2 instance inside a public subnet. Nginx receives HTTP requests and forwards them to Gunicorn, which runs the Flask application.

The Flask application connects to a private Amazon RDS MySQL database for note metadata and uses Amazon S3 to store PDF files. EC2 accesses S3 through an attached IAM role rather than hardcoded AWS access keys.

```mermaid
flowchart TD
    U[Student Browser] -->|HTTP port 80| N[Nginx]
    N --> G[Gunicorn]
    G --> F[Flask Application]

    F -->|MySQL port 3306| R[(Amazon RDS MySQL)]
    F -->|Upload and download| S[(Private Amazon S3 Bucket)]

    I[EC2 IAM Role] -.->|Temporary AWS credentials| F
```

### AWS network design

| Resource | Configuration |
|---|---|
| VPC | `CampusNotes-VPC` |
| VPC CIDR | `10.20.0.0/16` |
| Public subnet | `10.20.1.0/24` |
| Private subnet A | `10.20.2.0/24` |
| Private subnet B | `10.20.3.0/24` |
| EC2 security group | `CampusNotes-EC2-SG` |
| RDS security group | `CampusNotes-RDS-SG` |
| AWS Region | `eu-north-1` |
| S3 bucket | `campus-notes-board`` |

The public subnet hosts the application server. The two private subnets are used by the RDS DB subnet group. The database is configured without public access.

## 2. Prerequisites

To reproduce the deployment, you need:

- An AWS account with access to EC2, VPC, IAM, RDS, S3, and Systems Manager.
- An AWS Region: `eu-north-1`.
- An authorized AWS identity with permission to create and manage the required resources.
- Git and a GitHub account.
- An Ubuntu EC2 instance.
- Python 3, pip, and a virtual environment.
- Nginx and Gunicorn.
- A MySQL-compatible database client for database testing.

## 3. Deployment Steps

### 3.1 Prepare the application

Clone the repository:

```bash
git clone https://github.com/Sumeya6/campus-notes-board.git
cd campus-notes-board
```

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 3.2 Prepare the EC2 application directory

The application is deployed under:

```text
/opt/campus-notes
```

A dedicated Linux service user named `campusnotes` runs the application.

### 3.3 Configure environment variables

Production environment variables are stored outside the Git repository at:

```text
/etc/campus-notes.env
```

The file is owned by `root:campusnotes` and has permission mode `640`.

### 3.4 Run the application with Gunicorn

The application uses Gunicorn on:

```text
127.0.0.1:8000
```

### 3.5 Configure systemd

A systemd service named `campus-notes.service` manages the Gunicorn process and enables automatic startup after reboot.

### 3.6 Configure Nginx

Nginx listens on port 80 and forwards requests to Gunicorn on `127.0.0.1:8000`.

## 4. Configuration Variables

The following variables are required by the application. Never place real credentials in this README.

| Variable | Meaning |
|---|---|
| `DB_HOST` | RDS database endpoint |
| `DB_PORT` | Database port |
| `DB_NAME` | Database name |
| `DB_USER` | Application database username |
| `DB_PASSWORD` | Password for the application database user |
| `S3_BUCKET` | Bucket used to store PDF files |
| `AWS_REGION` | AWS Region of the S3 bucket |
| `MAX_UPLOAD_MB` | Maximum accepted PDF upload size |

The production environment file is `/etc/campus-notes.env`. It is not committed to Git.

## 5. Database and S3 Setup

### Amazon RDS

The application uses Amazon RDS for MySQL.

| Setting | Configuration |
|---|---|
| Database engine | MySQL |
| Database name | `campusnotes` |
| Database port | `3306` |
| Instance class | `db.t3.micro` |
| Public accessibility | Disabled |
| DB subnet group | `campus-notes-db-subnet-group` |
| Subnets | Both private subnets |
| Deployment | Single-AZ |

The database schema is defined in `schema.sql`.

The application database user should have only the privileges needed by the application on the `campusnotes` database. Document the actual user and grants used in the deployment.

### Amazon S3

Amazon S3 stores the uploaded PDF files.

The bucket configuration uses:

- Block Public Access enabled.
- ACLs disabled.
- Server-side encryption using SSE-S3.
- Objects stored under the `notes/` prefix.
- No public bucket access.

## 6. Security

### Security groups

**CampusNotes-EC2-SG**

- Inbound HTTP: TCP port 80 from `0.0.0.0/0`.
- No unrestricted public SSH access.
- Outbound access: Default outbound rule, unless changed during deployment.

**CampusNotes-RDS-SG**

- Inbound MySQL: TCP port 3306.
- Source: `CampusNotes-EC2-SG`.
- No public database access.

### IAM role

The EC2 instance uses the IAM role:

`CampusNotes-EC2-Role`

Its permissions include:

- `AmazonSSMManagedInstanceCore` for Systems Manager access.
- A custom S3 policy allowing `s3:ListBucket` on the application bucket and `s3:GetObject` and `s3:PutObject` under `notes/*`.

The application obtains temporary AWS credentials through the EC2 instance role. No long-term AWS access keys are stored in the application code.

### Environment file protection

Production secrets are stored in `/etc/campus-notes.env`, outside the Git repository, with restricted permissions.

## 7. Evidence

Screenshots are stored in the repository under the `screenshots/` directory.

| Screenshot | Evidence |
|---|---|
| `architecture.png` | Overall application and AWS architecture |
| `vpc-subnets.png` | VPC CIDR and three subnet configurations |
| `route-tables.png` | Public and private route table configuration |
| `security-groups.png` | EC2 HTTP and RDS MySQL security group rules |
| `ec2-instance.png` | Running EC2 instance and instance configuration |
| `rds-connectivity.png` | RDS engine, endpoint, private connectivity and subnet group |
| `s3-security.png` | S3 Block Public Access and encryption configuration |
| `iam-role.png` | EC2 IAM role and attached permissions |
| `application-test.png` | Successful application access and end-to-end upload/download |
| `cloudtrail-event.png` | CloudTrail event history for a project resource |
| `alarm-triggered.png` | CloudWatch alarm showing an actual triggered condition |
| `s3-private-access.png` | Direct S3 object URL returning HTTP 403 Access Denied |

Evidence should be captured after the corresponding resource or test is completed. Screenshots must not expose passwords, private keys, access tokens, or other credentials.

## 8. Known Limitations, Cost and Cleanup

### Known limitations

- The starter application does not implement user authentication.
- Anyone who can access the application can attempt to upload or download notes.
- The application does not provide note editing or deletion.
- There is no rate limiting or CSRF protection in the starter implementation.
- A database insertion failure after an S3 upload may leave an orphaned S3 object.
- The application currently uses HTTP rather than HTTPS.
- The application is deployed on a single EC2 instance and does not provide high availability.

### Cost estimation

The following estimate uses the supplied hourly and storage prices and assumes 730 hours in a month.

| Resource | Configuration | Price | Monthly estimate |
|---|---|---:|---:|
| EC2 | Selected instance | $0.0104/hour | $7.592 |
| Public IPv4 | One address | $0.005/hour | $3.650 |
| RDS | `db.t3.micro` | $0.017/hour | $12.410 |
| EBS | 8 GiB gp3 | $0.0836/GB-month | $0.669 |
| **Total** | | | **$20.711** |

Estimated baseline monthly infrastructure cost: **approximately $20.71 USD**.

### EBS configuration

The EC2 root volume uses:

- Volume type: General Purpose SSD (`gp3`).
- Allocated storage: 8 GiB.
- Included baseline performance: 3,000 IOPS.
- Included baseline throughput: 125 MB/s.

### Cost assumptions and exclusions

This estimate is not the complete AWS bill. It excludes:

- RDS allocated database storage.
- S3 storage, requests, and data transfer.
- Internet data transfer charges.
- Additional backups and monitoring charges.
- Other services or resources not listed above.

### Cost summary

- AWS Region: `eu-north-1`
- Estimated monthly baseline: `$20.71 USD`
- Actual project cost:

### Cleanup

After the project demonstration, review and remove resources that are no longer needed. This includes the EC2 instance, RDS database, S3 objects and bucket, and networking resources when safe to delete.

---

**Repository:** https://github.com/Sumeya6/campus-notes-board
