# pg-backup-kit

A reusable PostgreSQL backup and restore toolkit with compression, checksum verification, automatic retention, and S3-compatible remote storage support.

## Features

- **Backup** - Creates `pg_dump` custom-format backups
- **Gzip compression** - Compresses dumps to save storage space
- **SHA-256 checksums** - Generates checksums for backup integrity
- **Verification** - Optionally restores to a temporary database to verify the backup is valid
- **Retention** - Automatically deletes old backups, keeping only the N most recent
- **Local or remote storage** - Store backups on disk or upload to Supabase Storage (S3-compatible)
- **Restore** - Restore from local files or download and restore from remote storage
- **CLI and programmatic** - Use as a CLI tool or import the services in your own code

## Prerequisites

- Node.js >= 20
- `pg_dump` and `pg_restore` available in your PATH (ships with PostgreSQL)

## Installation

```bash
npm install pg-backup-kit
```

## Quick Start

### 1. Set environment variables

Create a `.env` file or export the variables:

```bash
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
```

### 2. Run a backup

```bash
npx pg-backup-kit backup
```

### 3. Restore a backup

```bash
npx pg-backup-kit restore backup-2026-10-05T12-00-00-000Z.tar.gz
```

## Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DATABASE_URL` | Yes | - | PostgreSQL connection string |
| `BACKUP_DIRECTORY` | No | `backups` | Directory for local backup storage |
| `TEMPORARY_DIRECTORY` | No | `tmp` | Directory for temporary files during backup/restore |
| `RETENTION_COUNT` | No | `7` | Number of recent backups to keep |
| `VERIFICATION_DATABASE_URL` | No | - | Connection string for a temporary database used to verify backups |
| `BACKUP_STORAGE` | No | - | Set to any value to enable Supabase S3 storage (omit for local) |
| `SUPABASE_S3_ENDPOINT` | When using Supabase | - | S3 endpoint URL |
| `SUPABASE_S3_REGION` | When using Supabase | - | S3 region |
| `SUPABASE_S3_ACCESS_KEY` | When using Supabase | - | S3 access key |
| `SUPABASE_S3_SECRET_KEY` | When using Supabase | - | S3 secret key |
| `SUPABASE_S3_BUCKET` | When using Supabase | - | S3 bucket name |

## CLI Usage

```bash
# Create a backup
npx pg-backup-kit backup

# Restore from remote storage
npx pg-backup-kit restore <backup-filename>
```

## Programmatic Usage

```typescript
import { BackupService } from "pg-backup-kit/dist/backup/service";
import { RestoreService } from "pg-backup-kit/dist/restore/service";

// Backup
const backupService = new BackupService({
  databaseUrl: "postgresql://user:pass@localhost:5432/mydb",
  backupDirectory: "./backups",
  temporaryDirectory: "./tmp",
  retentionCount: 7,
  storage: "local",
});

const result = await backupService.run();
console.log(result.artifact);
// { id, database, filePath, sizeBytes, checksum, verified, createdAt }

// Restore
const restoreService = new RestoreService({
  databaseUrl: "postgresql://user:pass@localhost:5432/mydb",
  temporaryDirectory: "./tmp",
  storage: "local",
});

await restoreService.restoreLocal("./backups/backup-2026-10-05.tar.gz");
```

## How It Works

1. **Dump** - Runs `pg_dump -Fc` to create a custom-format dump
2. **Compress** - Gzip compresses the dump file
3. **Checksum** - Calculates a SHA-256 checksum of the compressed file
4. **Verify** (optional) - Decompresses and restores to a temporary database to confirm the backup is valid
5. **Store** - Moves the file to the backup directory (local) or uploads to S3 (Supabase)
6. **Retention** - Removes old backups beyond the configured `RETENTION_COUNT`

## Backup Verification

To verify that backups are restorable, provide a temporary database connection:

```bash
VERIFICATION_DATABASE_URL=postgresql://user:pass@localhost:5432/temp_verify_db
```

The verification step will decompress the backup and restore it to this database. Use a disposable database for this purpose.

## Remote Storage (Supabase)

To upload backups to Supabase Storage via the S3 protocol:

```bash
BACKUP_STORAGE=supabase
SUPABASE_S3_ENDPOINT=https://your-project.supabase.co/storage/v1/s3
SUPABASE_S3_REGION=us-east-1
SUPABASE_S3_ACCESS_KEY=your-access-key
SUPABASE_S3_SECRET_KEY=your-secret-key
SUPABASE_S3_BUCKET=backups
```

Retention is also applied to remote backups, keeping only the most recent N files in the bucket.

## Testing

```bash
# Unit tests
npm test

# Integration tests (requires a running PostgreSQL instance)
RUN_INTEGRATION_TESTS=true npm run test:integration

# All tests
npm run test:all
```

## License

MIT
