# Backup & Restore

The **Backup Manager** page lets you back up your AzerothCore config files, databases, and server binaries to multiple storage destinations, and restore from any saved backup.

---

## Overview

AzerothPanel's backup system supports five storage providers and archives up to three types of content:

| Content type | What is backed up |
|---|---|
| **Config files** | `worldserver.conf`, `authserver.conf`, and all module configs |
| **Databases** | `mysqldump` of auth, world, and characters databases |
| **Server files** | AzerothCore binaries and data directory |

Archives are stored as `.tar.gz` files.

---

## Storage Destinations

AzerothPanel supports the following storage providers:

| Provider | Type key | Notes |
|---|---|---|
| Local filesystem | `local` | Saved to a path on the host |
| SFTP | `sftp` | SSH file transfer |
| FTP / FTPS | `ftp` | Classic FTP with optional TLS |
| AWS S3 | `s3` | S3-compatible (also works with MinIO, Wasabi, etc.) |
| Google Drive | `gdrive` | Requires OAuth credentials |
| Microsoft OneDrive | `onedrive` | Requires Azure app credentials |

---

## Adding a Destination

1. Navigate to **Backup Manager → Destinations**.
2. Click **Add Destination**.
3. Enter a name and select the provider type.
4. Fill in the provider-specific configuration:

### Local

| Field | Description |
|---|---|
| Path | Absolute path on the host to store archives |

### SFTP

| Field | Description |
|---|---|
| Host | SFTP server hostname |
| Port | SSH port (default `22`) |
| Username | SSH username |
| Password / Key | Password or path to private key |
| Remote Path | Directory to upload archives to |

### FTP / FTPS

| Field | Description |
|---|---|
| Host | FTP server hostname |
| Port | FTP port (default `21`) |
| Username | FTP username |
| Password | FTP password |
| Remote Path | Remote directory |
| Use TLS | Enable FTPS (implicit TLS) |

### AWS S3

| Field | Description |
|---|---|
| Bucket | S3 bucket name |
| Region | AWS region (e.g. `us-east-1`) |
| Access Key ID | AWS access key |
| Secret Access Key | AWS secret key |
| Endpoint URL | Optional — for S3-compatible storage (MinIO, Wasabi, etc.) |
| Prefix | Optional key prefix / folder path within the bucket |

### Google Drive

| Field | Description |
|---|---|
| Client ID | From Google Cloud Console OAuth 2.0 client |
| Client Secret | OAuth client secret |
| Refresh Token | OAuth refresh token (obtained via OAuth flow) |
| Folder ID | Google Drive folder ID to upload into |

### OneDrive

| Field | Description |
|---|---|
| Client ID | Azure app (application) ID |
| Client Secret | Azure app secret |
| Tenant ID | Azure tenant ID |
| Folder Path | OneDrive folder path to upload into |

### Testing a destination

Click **Test** on any configured destination to verify credentials and connectivity before running a backup.

---

## Running a Backup

1. Navigate to **Backup Manager → Run Backup**.
2. Select the destination.
3. Check the content types you want to include.
4. Click **Start Backup**.

Backup progress streams in real time via SSE. When complete, the archive is saved to the destination and a job record is created.

---

## Viewing Backup Jobs

Navigate to **Backup Manager → Jobs** to see the history of all backup runs:

| Column | Description |
|---|---|
| ID | Job identifier |
| Status | `pending` / `running` / `completed` / `failed` |
| Destination | Where the backup was stored |
| Filename | Archive filename |
| Size | Archive size in bytes |
| Started / Completed | Timestamps |

Click a job to see its associated archive files.

---

## Restoring from a Backup

1. Open a completed backup job.
2. Click **Restore**.
3. Confirm the operation.

Restore streams progress via SSE. Config files are written back to their original paths. Database dumps are re-imported via `mysql`. Server files are extracted in-place.

> **Warning**: Restoring overwrites existing files. Stop servers before restoring. Use [[Server-Control]] to stop worldserver and authserver first.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v1/backup/destinations` | List all backup destinations |
| `POST` | `/api/v1/backup/destinations` | Create a new destination |
| `GET` | `/api/v1/backup/destinations/{id}` | Get a single destination |
| `PUT` | `/api/v1/backup/destinations/{id}` | Update a destination |
| `DELETE` | `/api/v1/backup/destinations/{id}` | Delete a destination |
| `POST` | `/api/v1/backup/destinations/{id}/test` | Test connectivity |
| `GET` | `/api/v1/backup/destinations/{id}/files` | List archive files at a destination |
| `GET` | `/api/v1/backup/jobs` | List all backup jobs |
| `GET` | `/api/v1/backup/jobs/{id}` | Get a single job |
| `DELETE` | `/api/v1/backup/jobs/{id}` | Delete a job record |
| `GET` | `/api/v1/backup/jobs/{id}/files` | List files for a job |
| `DELETE` | `/api/v1/backup/jobs/{id}/files/{filename}` | Delete a specific archive file |
| `POST` | `/api/v1/backup/run` | Start a backup (SSE stream) |
| `POST` | `/api/v1/backup/restore` | Restore from a backup (SSE stream) |

---

## Troubleshooting

**Backup fails with "mysqldump: command not found"**
- `mysqldump` must be installed on the host (usually part of `mysql-client` or `mariadb-client`).

**S3 upload fails with permission error**
- Ensure the IAM policy attached to the access key includes `s3:PutObject`, `s3:GetObject`, and `s3:ListBucket` for the target bucket.

**Google Drive: token expired / authentication error**
- Refresh tokens can expire if not used. Re-run the OAuth flow to generate a new refresh token.
