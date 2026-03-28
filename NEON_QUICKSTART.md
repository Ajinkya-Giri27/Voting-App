# Quick Start: Connecting to Neon DB

## 5-Minute Setup

### 1. Get Your Neon Connection String
```
1. Go to https://console.neon.tech/
2. Create a project (or use existing)
3. Click "Connection string"
4. Copy the PostgreSQL connection string
```

### 2. Update Your .env File
```bash
# Edit .env and replace the placeholder:
NEON_DATABASE_URL=postgresql://your_username:your_password@ep-xxxxx.neon.tech/neondb?sslmode=require
```

### 3. Create the votes Table in Neon
Run this SQL in the Neon Console SQL Editor:
```sql
CREATE TABLE IF NOT EXISTS votes (
    id SERIAL PRIMARY KEY,
    vote VARCHAR(255) NOT NULL,
    voter_id VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Start the Application
```bash
docker-compose down
docker-compose up --build
```

## Connection String Example

```
postgresql://neondb_owner:abcdef1234567890@ep-tiny-wood-123456.us-east-1.neon.tech/neondb?sslmode=require
├─ user: neondb_owner
├─ password: abcdef1234567890
├─ host: ep-tiny-wood-123456.us-east-1.neon.tech
└─ database: neondb
```

## Key Points

✓ Neon is serverless - no container needed
✓ Uses PostgreSQL protocol - fully compatible
✓ Includes SSL by default
✓ Auto-suspends idle projects (saves cost)
✓ Free tier available

## Verify Connection

After starting containers:
```bash
docker-compose logs worker
docker-compose logs result
```

Look for "Connected to db" to confirm success.

## Need Help?

See [NEON_SETUP.md](./NEON_SETUP.md) for detailed setup instructions.