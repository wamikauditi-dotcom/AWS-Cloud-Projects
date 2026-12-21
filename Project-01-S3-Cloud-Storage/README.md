# Project 01: Personal Cloud Storage System using Amazon S3

## Project Overview
Built a private cloud storage system using Amazon Web Services (AWS) and Amazon S3.

The project demonstrates how files can be stored, protected, downloaded, and versioned using cloud storage.

## AWS Services Used
- Amazon S3

## AWS Configuration
- **Bucket Name:** `wamika-cloud-storage-2026`
- **AWS Region:** Mumbai (`ap-south-1`)
- **Storage Class:** S3 Standard
- **Encryption:** Server-Side Encryption with Amazon S3 Managed Keys (SSE-S3)
- **Bucket Versioning:** Enabled
- **Block Public Access:** Enabled

## Folder Structure
```text
wamika-cloud-storage-2026/
├── photos/
│   └── Wamika image.jpeg
└── personal/
```

## Tasks Completed
1. Created an Amazon S3 bucket.
2. Created folder-like prefixes for organising files.
3. Uploaded and downloaded a photo.
4. Enabled Block Public Access.
5. Verified default encryption using SSE-S3.
6. Enabled bucket versioning.
7. Uploaded a second version of the same photo.
8. Downloaded the older version.
9. Tested the object URL and verified that public access was denied.

## Key Concepts Learned
- Cloud computing
- AWS Regions and Availability Zones
- Amazon S3 buckets and objects
- Object keys and folder-like prefixes
- Cloud storage security
- Server-side encryption
- Bucket versioning
- Public and private access

## Project Outcome
Successfully created and tested a private cloud storage system using Amazon S3.

## Future Improvements
- Explore S3 lifecycle policies.
- Learn IAM-based access control.
- Understand S3 storage costs and optimisation.

## Project Screenshots

### 1. S3 Bucket Created
![Bucket Created](./bucket-created%20.png)

### 2. File Uploaded
![File Uploaded](./file%20uploaded.png)

### 3. Security Settings
![Security Settings](./security%20settings.png)

### 4. Bucket Versioning
![Versioning Enabled](./bucket%20versioning.png)

### 5. Private Access Verification
![Access Denied](./access-denied.png)
