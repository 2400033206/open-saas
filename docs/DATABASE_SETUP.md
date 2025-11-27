# PostgreSQL Database Setup and Configuration

## Installation

### macOS
```bash
brew install postgresql@15
brew services start postgresql@15
```

### Ubuntu/Debian
```bash
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql
```

### Windows
Download installer from [postgresql.org](https://www.postgresql.org/download/windows/)

## Create Database and User

```bash
# Connect to PostgreSQL
sudo -u postgres psql

# Create user
CREATE USER opensaas_user WITH PASSWORD 'secure_password';

# Create database
CREATE DATABASE opensaas_dev OWNER opensaas_user;

# Grant privileges
GRANT ALL PRIVILEGES ON DATABASE opensaas_dev TO opensaas_user;

# Quit
\q
```

## Environment Variables

Set DATABASE_URL in .env.server:
```
DATABASE_URL=postgresql://opensaas_user:secure_password@localhost:5432/opensaas_dev
```

## Migrations

```bash
# Run migrations
wasp db migrate-dev

# Reset database
wasp db reset
```

## Backup and Restore

```bash
# Backup
pg_dump -U opensaas_user opensaas_dev > backup.sql

# Restore
psql -U opensaas_user opensaas_dev < backup.sql
```
