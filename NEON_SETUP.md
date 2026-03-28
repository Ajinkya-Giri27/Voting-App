# Neon DB Setup Guide

This project is configured to use Neon DB, a serverless PostgreSQL database. Follow these steps to connect your application to Neon.

## Step 1: Create a Neon Account

1. Go to [https://console.neon.tech/](https://console.neon.tech/)
2. Sign up with your email or GitHub account
3. Create a new project

## Step 2: Get Your Connection String

1. In the Neon Console, select your project
2. Click on "Connection string" 
3. Copy the connection string (it looks like: `postgresql://username:password@host.neon.tech/database?sslmode=require`)

## Step 3: Update Environment Variables

### For Local Development

Edit the `.env` file and replace the placeholder with your Neon connection string:

```env
NEON_DATABASE_URL=postgresql://your_username:your_password@host.neon.tech/your_database?sslmode=require
DATABASE_URL=${NEON_DATABASE_URL}
```

## Step 4: Create Database Tables

The voting application needs a `votes` table. Run this SQL query in Neon Console:

```sql
CREATE TABLE IF NOT EXISTS votes (
    id SERIAL PRIMARY KEY,
    vote VARCHAR(255) NOT NULL,
    voter_id VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Or use the Neon SQL editor:

1. Go to the "SQL Editor" tab in Neon Console
2. Run the above SQL query

## Step 5: Run the Application

```bash
docker-compose up --build
```

## Important Notes

- **SSL Connection**: Neon requires SSL. The connection string already includes `?sslmode=require`
- **Keep Credentials Secure**: Never commit `.env` with actual credentials. Use `.env.example` as template.
- **Connection Pooling**: Neon provides connection pooling for better performance
- **Autosuspend**: Neon automatically suspends idle projects. Check pricing details for your use case

## Troubleshooting

### Connection Timeout
- Verify your connection string is correct
- Check that your IP is whitelisted (Neon allows all IPs by default)
- Ensure SSL is enabled in connection string

### Table Not Found
- Run the SQL script mentioned in Step 4
- Verify you're connecting to the correct database

### Access Denied
- Double-check your username and password
- Ensure the connection string format is correct
- Try regenerating credentials in Neon Console

## Connection String Format

```
postgresql://[user]:[password]@[host]/[database]?sslmode=require
```

Example:
```
postgresql://neondb_owner:abcdef123@ep-tiny-wood-12345.regions.neon.tech/neondb?sslmode=require
```
