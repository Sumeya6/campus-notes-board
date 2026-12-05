# Campus Notes Board — AWS Deployment

AWS deployment case study demonstrating the deployment, configuration, security, and operation of a Flask application using AWS cloud infrastructure.

## 1. Overview and Architecture

### Project Overview

Campus Notes Board is a Flask-based academic notes-sharing application deployed on Amazon Web Services (AWS). The project focuses on deploying an existing application using AWS compute, networking, database, and storage services.

The deployment uses Amazon EC2 to host the application, Amazon RDS for MySQL to manage note metadata, and Amazon S3 to store uploaded PDF files. A custom Amazon VPC provides network isolation, while IAM roles and security groups control access between services.

### Architecture Diagram

![Campus Notes Board AWS Architecture](screenshots/architecture.png)

### Application Request Flow

1. A student accesses the application through a web browser using the EC2 public IP address.
2. Nginx receives incoming HTTP requests on port 80.
3. Nginx forwards requests to Gunicorn running on localhost port 8000.
4. Gunicorn serves the Flask application.
5. Flask communicates with Amazon RDS MySQL over port 3306 to store and retrieve note metadata.
6. Flask uploads and retrieves PDF files from a private Amazon S3 bucket.
7. The EC2 instance uses an attached IAM role to obtain temporary AWS credentials for S3 access.

### AWS Network Configuration

| Resource | Configuration |
|---|---|
| AWS Region | `eu-north-1` |
| VPC | `CampusNotes-VPC` |
| VPC CIDR | `10.20.0.0/16` |
| Public Subnet | `10.20.1.0/24` |
| Private Subnet A | `10.20.2.0/24` |
| Private Subnet B | `10.20.3.0/24` |
| EC2 Security Group | `CampusNotes-EC2-SG` |
| RDS Security Group | `CampusNotes-RDS-SG` |
| RDS Subnet Group | `campus-notes-db` |
| S3 Bucket | `campus-notes-board` |

The public subnet hosts the application server. The two private subnets, located in separate Availability Zones, are associated with the RDS DB subnet group. The database is deployed without public accessibility.

---

## 2. Prerequisites

The following resources, tools, and permissions are required to reproduce the deployment.

### AWS Account Requirements

- An active AWS account.
- Access to the AWS Management Console.
- An authorized IAM identity with permissions to manage the required AWS services.
- Selected AWS Region: `eu-north-1` (Europe – Stockholm).

### AWS Services

- Amazon VPC
- Amazon EC2
- Amazon RDS
- Amazon S3
- AWS IAM
- AWS Systems Manager
- Amazon CloudWatch
- AWS CloudTrail

### Software and Tools

- Ubuntu-based EC2 instance.
- Python 3 and pip.
- Git.
- MySQL client.
- Nginx.
- Gunicorn.
- Flask application dependencies.

---

## 3. Deployment Steps

The deployment followed a sequence from infrastructure preparation to application testing.

### 3.1 Network Infrastructure Setup

A custom VPC was created with the CIDR block `10.20.0.0/16`.

Three subnets were configured:

- One public subnet for the EC2 application server.
- Two private subnets in separate Availability Zones for the RDS DB subnet group.

An Internet Gateway was attached to the VPC, and the public route table was configured to route internet-bound traffic through the gateway.

The private subnets were associated with private routing and were not configured for direct public database access.

### 3.2 EC2 Instance Provisioning

An Ubuntu EC2 instance was launched in the public subnet.

The instance was configured with:

- The `CampusNotes-EC2-SG` security group.
- A public IPv4 address for application access.
- An attached IAM instance role.
- An appropriate EBS root volume.

The application server was prepared using the following commands:

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
    python3 \
    python3-pip \
    python3-venv \
    git \
    nginx \
    mysql-client
```

### 3.3 Application Deployment

The application repository was cloned from GitHub:

```bash
git clone https://github.com/Sumeya6/campus-notes-board.git
cd campus-notes-board
```

A dedicated Linux service account was created:

```bash
sudo useradd --system \
    --create-home \
    --shell /usr/sbin/nologin campusnotes
```

The application was placed in:

```text
/opt/campus-notes
```

A Python virtual environment was created and dependencies were installed:

```bash
cd /opt/campus-notes

sudo python3 -m venv venv

sudo /opt/campus-notes/venv/bin/pip install --upgrade pip

sudo /opt/campus-notes/venv/bin/pip install -r requirements.txt

sudo chown -R campusnotes:campusnotes /opt/campus-notes
```

### 3.4 Environment Configuration

Production configuration variables were stored outside the Git repository in:

```text
/etc/campus-notes.env
```

The file permissions were restricted:

```bash
sudo chown root:campusnotes /etc/campus-notes.env
sudo chmod 640 /etc/campus-notes.env
```

This prevents ordinary users from accessing production credentials.

### 3.5 Gunicorn and systemd Configuration

Gunicorn was configured to serve the Flask application locally:

```text
127.0.0.1:8000
```

A systemd service named `campus-notes.service` manages the application process.

The service configuration uses:

- The dedicated `campusnotes` Linux account.
- The application working directory.
- The production environment file.
- Gunicorn as the application server.
- Automatic startup after system reboot.

The service can be managed using:

```bash
sudo systemctl daemon-reload

sudo systemctl enable campus-notes

sudo systemctl start campus-notes

sudo systemctl status campus-notes
```

### 3.6 Nginx Configuration

Nginx was configured as a reverse proxy.

It listens on HTTP port 80 and forwards application requests to Gunicorn at `127.0.0.1:8000`.

After configuration, Nginx was tested and restarted:

```bash
sudo nginx -t

sudo systemctl enable nginx

sudo systemctl restart nginx
```

### 3.7 Application Verification

The application was accessed through the EC2 instance's public IPv4 address.

Deployment verification included:

- Confirming that the application page loads.
- Checking the Gunicorn and Nginx services.
- Testing database connectivity.
- Testing PDF uploads to Amazon S3.
- Testing PDF retrieval and downloads.

---

## 4. Configuration Variables

The application uses environment variables to separate production configuration from application source code.

| Variable | Meaning |
|---|---|
| `DB_HOST` | Amazon RDS endpoint |
| `DB_PORT` | Database connection port |
| `DB_NAME` | Database name |
| `DB_USER` | Application database username |
| `DB_PASSWORD` | Application database password |
| `S3_BUCKET` | Amazon S3 bucket for PDF files |
| `AWS_REGION` | AWS Region |
| `MAX_UPLOAD_MB` | Maximum accepted PDF upload size (optional) |

### Environment File Security

The production environment file is located at:

```text
/etc/campus-notes.env
```

Ownership:

```text
root:campusnotes
```

Permissions:

```text
640
```

The file is stored outside the application repository and excluded from version control. No real credentials or passwords are included in this README.

---

## 5. Database and S3 Setup

### 5.1 Amazon RDS — MySQL

Amazon RDS was configured to provide managed relational database storage for the application.

| Setting | Configuration |
|---|---|
| Database Engine | MySQL |
| Database Name | `campusnotes` |
| Database Port | `3306` |
| Instance Class | `db.t3.micro` |
| Public Accessibility | Disabled |
| DB Subnet Group | `campus-notes-db` |
| Network Placement | Two private subnets |
| Deployment Type | Single-AZ |

The database stores note metadata, while the actual PDF files are stored in Amazon S3.

### Database Schema

The database schema is defined in the repository's `schema.sql` file.

The schema is applied to the RDS database after establishing a connection from the EC2 instance.

The application database user should be configured with only the privileges required for the application to operate on the `campusnotes` database.

Database credentials are provided through the environment configuration file rather than hardcoded in the application.

### 5.2 Amazon S3 — PDF Storage

Amazon S3 provides object storage for uploaded PDF documents.

The bucket is configured with the following security settings:

| Setting | Configuration |
|---|---|
| Bucket | `campus-notes-board` |
| Block Public Access | Enabled |
| Object Ownership | Bucket owner enforced |
| ACLs | Disabled |
| Server-Side Encryption | SSE-S3 |
| Object Prefix | `notes/` |
| Public Object Access | Disabled |

The application accesses S3 through its EC2 IAM instance role.

This allows the application to upload and retrieve objects without storing long-term AWS access keys.

---

## 6. Security

Security was implemented at the network, database, storage, and identity levels.

### 6.1 Security Groups

**CampusNotes-EC2-SG**

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 80 | `0.0.0.0/0` |

The EC2 instance accepts HTTP traffic from users. Public SSH access is not configured. Administrative access is handled through AWS Systems Manager.

**CampusNotes-RDS-SG**

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 3306 | `CampusNotes-EC2-SG` |

Only resources associated with the application server's security group can initiate MySQL connections to the database.

The database is not publicly accessible.

### 6.2 IAM Instance Role

The EC2 instance uses the IAM role:

```text
CampusNotes-EC2-Role
```

The role provides the application server with temporary AWS credentials.

Its permissions include:

**AmazonSSMManagedInstanceCore**

Allows the EC2 instance to communicate with AWS Systems Manager for administrative management without requiring unrestricted inbound SSH access.

**Custom S3 Access Policy**

The custom policy grants the application the following permissions:

| Permission | Resource | Purpose |
|---|---|---|
| `s3:ListBucket` | Application bucket | List bucket contents |
| `s3:GetObject` | `notes/*` objects | Retrieve PDF files |
| `s3:PutObject` | `notes/*` objects | Upload PDF files |

The policy follows the principle of least privilege by limiting application access to the required bucket and object prefix.

### 6.3 Credential Protection

- No AWS access keys are hardcoded in the application.
- EC2 uses its attached IAM instance role.
- Database credentials are stored in an environment file outside Git.
- The environment file has restricted ownership and permissions.
- S3 objects are not publicly accessible.
- RDS does not have public accessibility enabled.

---

## 7. Deployment Evidence and Testing

Screenshots are maintained in the repository's `screenshots/` directory to demonstrate the actual AWS configuration and deployment results.

| Screenshot | Evidence |
|---|---|
| `architecture.png` | Overall AWS architecture |
| `vpc-subnets.png` | VPC CIDR and subnet configuration |
| `route-tables.png` | Public and private routing |
| `security-groups.png` | EC2 and RDS security rules |
| `ec2-instance.png` | Running EC2 instance |
| `rds-connectivity.png` | RDS configuration and private networking |
| `s3-security.png` | S3 Block Public Access and encryption |
| `iam-role.png` | EC2 IAM role and permissions |
| `application-test.png` | Application access and PDF upload/download |
| `cloudtrail-event.png` | CloudTrail event history |
| `alarm-triggered.png` | CloudWatch alarm and triggered condition |
| `s3-private-access.png` | Direct S3 object URL returning HTTP 403 |

### 7.1 End-to-End Testing

The application was tested to verify communication between the deployed AWS services.

The main test scenarios include:

1. Accessing the application through the EC2 public IP.
2. Uploading a PDF document.
3. Saving the corresponding metadata in RDS.
4. Retrieving the PDF from S3.
5. Downloading the document through the application.
6. Confirming that direct public access to a private S3 object is denied.

### 7.2 Monitoring and Auditing

**Amazon CloudWatch**

CloudWatch is used to monitor the EC2 instance and demonstrate alarm configuration and alarm-state changes.

**AWS CloudTrail**

CloudTrail records AWS account activity and provides an audit trail of supported API operations performed on project resources.

### 7.3 Failure Testing

The following failure scenarios should be demonstrated and documented with actual test results:

| Scenario | Expected Result |
|---|---|
| Stop the application service | Application becomes unavailable until the service is restarted |
| Block EC2-to-RDS MySQL connectivity | Database-dependent operations fail |
| Attempt direct access to a private S3 object | Access is denied with HTTP 403 |

Each scenario should include the failure condition, observed result, corrective action, and recovery evidence.

**Security note:** Screenshots must not expose passwords, private keys, access tokens, or other sensitive credentials.

---

## 8. Known Limitations, Cost and Cleanup

### 8.1 Known Application Limitations

The deployed starter application has the following limitations:

- No user authentication or role-based access control.
- Users who can access the application can attempt to upload or download notes.
- No note editing or deletion functionality.
- No built-in rate limiting or CSRF protection.
- A failed database insertion after an S3 upload may leave an orphaned S3 object.
- The application uses HTTP rather than HTTPS.
- The application runs on a single EC2 instance and does not provide high availability.

These limitations belong to the starter application's scope and are separate from the AWS infrastructure configuration.

### 8.2 AWS Cost Estimation

The following estimate uses the hourly and storage prices considered during deployment planning.

Assumption: 730 hours per month.

| Resource | Configuration | Unit Price | Monthly Estimate |
|---|---|---:|---:|
| Amazon EC2 | Selected instance | $0.0104/hour | $7.592 |
| Public IPv4 | One address | $0.005/hour | $3.650 |
| Amazon RDS | `db.t3.micro` | $0.017/hour | $12.410 |
| Amazon EBS | 8 GiB gp3 | $0.0836/GB-month | $0.669 |
| **Total** | | | **$20.711** |

**Estimated baseline monthly cost: approximately $20.71 USD.**

This is a planning estimate, not an actual AWS billing statement.

### EBS Configuration

The EC2 root volume uses:

| Setting | Configuration |
|---|---|
| Volume Type | General Purpose SSD (`gp3`) |
| Storage | 8 GiB |
| Baseline IOPS | 3,000 |
| Baseline Throughput | 125 MB/s |

### Cost Assumptions and Exclusions

The estimate does not include:

- RDS allocated database storage.
- S3 storage and request charges.
- Internet data transfer.
- Additional backup costs.
- Additional CloudWatch monitoring charges.
- Other services or resources not listed above.

Actual charges depend on resource usage, deployment duration, AWS pricing, and applicable free-tier or credit benefits.

**Actual project cost:** To be reported using the AWS Billing and Cost Management console after reviewing the project's usage.

### 8.3 Resource Cleanup

After completing the demonstration, project resources should be reviewed and removed when they are no longer required.

The cleanup process includes:

1. Stop and terminate the EC2 instance.
2. Delete the RDS database after confirming that its data is no longer required.
3. Empty the S3 bucket and delete it.
4. Remove unused security groups.
5. Delete the DB subnet group.
6. Remove unused subnets and route tables.
7. Detach and delete the Internet Gateway.
8. Delete the VPC.
9. Remove unused IAM roles and policies.
10. Review CloudWatch alarms and other remaining billable resources.

Resources should be deleted in dependency order, and required project evidence should be saved before cleanup.

---

## Project Repository

**GitHub:** https://github.com/Sumeya6/campus-notes-board

**AWS Region:** `eu-north-1`

**Project Type:** Individual Cloud Computing and DevOps Deployment Project