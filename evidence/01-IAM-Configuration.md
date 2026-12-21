# AWS IAM Configuration

## 1. Objective
To understand AWS Identity and Access Management (IAM) and its role in securing AWS resources.

## 2. Introduction
AWS IAM is a service that helps manage users, groups, roles, and permissions securely.

## 3. IAM Components

### IAM Users
IAM users represent individual identities that can access AWS resources.

### IAM Groups
IAM groups allow administrators to manage permissions for multiple users.

### IAM Roles
IAM roles provide temporary permissions to trusted entities such as EC2 instances.

### IAM Policies
IAM policies define which actions are allowed or denied on AWS resources.

### IAM Permissions
Permissions control access to AWS services and resources.

## 4. Principle of Least Privilege
The principle of least privilege means granting only the minimum permissions required to perform a task.

## 5. EC2 IAM Role
An IAM role can be attached to an EC2 instance to provide secure access to required AWS services without storing access keys.

## 6. Security Best Practices
- Use strong authentication.
- Avoid sharing AWS credentials.
- Apply least-privilege permissions.
- Review IAM permissions regularly.
- Never upload secret keys to GitHub.

## 7. Evidence
Documentation prepared for the AWS IAM configuration task.

Actual AWS configuration and verification screenshots: Pending.

## 8. Conclusion
AWS IAM helps manage access securely and protects cloud resources through users, groups, roles, policies, and permissions.
