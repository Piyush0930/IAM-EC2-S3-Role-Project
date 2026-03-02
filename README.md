Project Title

Secure EC2 to S3 Access Using IAM Role (No Access Keys)

🔐 Problem Statement

Allow EC2 to access S3 securely without storing access keys, using IAM Role and least privilege.

🏗 Architecture

(Insert architecture.png)

Flow:

IAM User → PassRole → EC2 → IAM Role → S3

🛠 Implementation Steps

Created S3 bucket and uploaded test file

Created IAM Role with EC2 trust policy

Attached S3 permission policy to role

Created IAM user with:

EC2 permissions

iam:PassRole permission

Launched EC2 with role attached

Verified access using:

aws s3 ls
💣 Failure Testing

Removed S3 permission from role.

Result:

AccessDenied error.

🧠 IAM Evaluation Logic

Explicit Deny overrides everything

Explicit Allow grants access

If no Allow → Default Deny

🔒 Security Improvements

Replaced S3 Full Access with least privilege

Restricted iam:PassRole to specific role

Added iam:PassedToService condition

💰 Cost Consideration

Used t2.micro

Terminated instance after testing
