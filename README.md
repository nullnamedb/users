# NullName DB

**No brand. No name. No payment. — The simplest database in the universe**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/nullnamedb/system)
[![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-green.svg)](https://nodejs.org)

---

## 📖 Table of Contents

- [What is NullName DB?](#what-is-nullname-db)
- [Quick Start](#quick-start)
- [CLI Guide](#cli-guide)
- [API Guide](#api-guide)
- [SQL Guide](#sql-guide)
- [NoSQL Guide](#nosql-guide)
- [FileBase Guide](#filebase-guide)
- [Time Travel Guide](#time-travel-guide)
- [Version Control Guide](#version-control-guide)
- [Session Management](#session-management)
- [User Management](#user-management)
- [Backup & Restore](#backup--restore)
- [Response Formats](#response-formats)
- [Error Codes](#error-codes)
- [Examples](#examples)
- [FAQ](#faq)
- [License](#license)

---

## What is NullName DB?

**NullName DB is a unified database** that combines:

| From | Feature |
| :--- | :--- |
| **SQLite** | Zero-configuration, embedded |
| **PostgreSQL** | Full SQL, ACID transactions |
| **MongoDB** | NoSQL document store |
| **Firebase** | Real-time, API-first |
| **Git** | Version control (commits, branches, merge) |
| **S3** | File storage with public/private access |

**All accessible via:**
- 🖥️ **CLI** - `nullname` command
- 🌐 **API** - `/q?q=command`
- 🔌 **WebSocket** - Real-time subscriptions
- 📁 **FileBase** - File upload with 3 columns

---

## Quick Start

### Installation

```bash
# Clone and install
git clone https://github.com/nullnamedb/system.git
cd system
sudo ./install.sh
```

### First Commands

```bash
# Save data
nullname set score 100

# Get data
nullname get score
# Returns: 100

# Create database
nullname create shop

# Add record
nullname add shop users name John

# Get all users
nullname get shop users
```

---

## CLI Guide

### Installation

```bash
# Install globally
npm install -g nullname-cli

# First time setup
nullname setup
```

### CLI Commands

#### Connection Management

| Command | Description | Example |
| :--- | :--- | :--- |
| `connect <server> <session>` | Connect to remote server | `connect db.xibs.space aQx2n` |
| `disconnect` | Disconnect from current server | `disconnect` |
| `servers` | List known servers | `servers` |
| `server add <name> --session <id>` | Add server | `server add prod --session aQx2n` |
| `server remove <name>` | Remove server | `server remove staging` |
| `server default <name>` | Set default server | `server default prod` |
| `status` | Show connection status | `status` |

#### Session Management

| Command | Description | Example |
| :--- | :--- | :--- |
| `session.create <user> <pass> <time>` | Create session | `session.create xibs pass123 30d` |
| `session.list` | List all sessions | `session.list` |
| `session.revoke <id>` | Revoke session | `session.revoke aQx2n` |
| `session.extend <id> <time>` | Extend session | `session.extend aQx2n 15d` |
| `session.configure <id>` | Set access rules | `session.configure aQx2n` |
| `whoami` | Show current user | `whoami` |
| `my session` | Show your session | `my session` |
| `my permissions` | Show your permissions | `my permissions` |

#### Database Operations

| Command | Description | Example |
| :--- | :--- | :--- |
| `create <db>` | Create database | `create shop` |
| `drop <db>` | Delete database | `drop shop` |
| `use <db>` | Switch database | `use shop` |
| `ls` | List databases | `ls` |
| `tables` | List tables | `tables` |

#### CRUD Operations (Easy SQL)

| Command | Description | Example |
| :--- | :--- | :--- |
| `add <db> <table> <col> <value>` | Add record | `add shop users name John` |
| `get <db> <table>` | Get all records | `get shop users` |
| `get <db> <table> <id>` | Get by ID | `get shop users 1` |
| `update <db> <table> <id> <col> <value>` | Update record | `update shop users 1 name Johnny` |
| `delete <db> <table> <id>` | Delete record | `delete shop users 3` |

#### SQL Mode

```bash
nullname> sql

Choose SQL type:
  1) Standard SQL (SELECT, INSERT, UPDATE, DELETE)
  2) NullName SQL (add, get, update, delete)

[1/2]> 1

nullname/sql> SELECT * FROM users WHERE age > 18
nullname/sql> INSERT INTO users (name, email) VALUES ('John', 'john@email.com')
nullname/sql> UPDATE users SET age = 26 WHERE id = 1
nullname/sql> DELETE FROM users WHERE id = 3
nullname/sql> q
```

#### FileBase Mode

```bash
nullname> filebase

filebase> list
filebase> upload ./image.jpg "Profile picture" public
filebase> download image.jpg
filebase> delete image.jpg
filebase> info image.jpg
filebase> whitelist 192.168.1.100
filebase> exit
```

#### Version Control

| Command | Description | Example |
| :--- | :--- | :--- |
| `commit "message"` | Create commit | `commit "Added users table"` |
| `commits` | View history | `commits` |
| `branch <name>` | Create branch | `branch feature` |
| `branches` | List branches | `branches` |
| `merge <source> <target>` | Merge branches | `merge feature main` |
| `undo` | Undo last change | `undo` |
| `redo` | Redo undone change | `redo` |
| `checkout <commit>` | Restore to commit | `checkout a3f2b1c` |

#### Time Travel

| Command | Description | Example |
| :--- | :--- | :--- |
| `travel <date>` | View past data | `travel 2026-05-20` |
| `travel <relative>` | Relative time | `travel 2h ago` |
| `back` | Return to present | `back` |
| `restore <date>` | Restore to past | `restore 2026-05-20` |

#### System Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `status` | System status | `status` |
| `stats` | Statistics | `stats` |
| `backup` | Create backup | `backup` |
| `backups` | List backups | `backups` |
| `restore <name>` | Restore backup | `restore backup_20260520` |
| `help` | Show help | `help` |
| `exit` | Exit CLI | `exit` |

---

## API Guide

### Base URL

```
https://your-server.com:3000
```

### Authentication

```bash
# Login (returns session)
curl "https://db.xibs.space:3000/q?q=login.xibs.mypassword"

# Response: {"success":true,"session":"aQx2n","user":{"username":"xibs","role":"admin"}}

# Use session in all queries
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"
```

### Data Operations

| Operation | Method | Example |
| :--- | :--- | :--- |
| **Create DB** | GET | `/q?q=create.mydb&ses=aQx2n` |
| **Add record** | GET | `/q?q=add.mydb.users.name.John&ses=aQx2n` |
| **Get records** | GET | `/q?q=get.mydb.users&ses=aQx2n&format=table` |
| **Update** | GET | `/q?q=update.mydb.users.1.name=Johnny&ses=aQx2n` |
| **Delete** | GET | `/q?q=delete.mydb.users.1&ses=aQx2n` |
| **SQL query** | GET | `/q?q=sql SELECT * FROM users&ses=aQx2n` |

### File Upload

```bash
# Upload file
curl -X POST "https://db.xibs.space:3000/upload?ses=aQx2n" \
  -F "file=@image.jpg" \
  -F "description=Profile picture" \
  -F "visibility=public"

# Upload from URL
curl -X POST "https://db.xibs.space:3000/upload/url?ses=aQx2n" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/image.jpg"}'
```

### Response Formats

| Format | Parameter | Example |
| :--- | :--- | :--- |
| JSON | `&format=json` | Default |
| Table | `&format=table` | ASCII table |
| CSV | `&format=csv` | Comma-separated |
| Markdown | `&format=markdown` | GitHub style |
| YAML | `&format=yaml` | YAML format |
| XML | `&format=xml` | XML format |
| Plain Text | `&format=text` | Plain text |

---

## SQL Guide

### Data Types

| Type | Description | Example |
| :--- | :--- | :--- |
| `INT` | Integer | `42` |
| `BIGINT` | Large integer | `9999999999` |
| `VARCHAR(n)` | Variable text | `'John'` |
| `TEXT` | Long text | `'Description...'` |
| `DECIMAL(p,s)` | Decimal number | `99.99` |
| `DATE` | Date | `'2026-05-20'` |
| `DATETIME` | Date and time | `'2026-05-20 14:30:00'` |
| `BOOLEAN` | True/false | `true` |
| `JSON` | JSON object | `'{"key":"value"}'` |

### SQL Commands

#### Database Level

```sql
CREATE DATABASE database_name;
DROP DATABASE database_name;
USE database_name;
SHOW DATABASES;
```

#### Table Level

```sql
CREATE TABLE table_name (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

DROP TABLE table_name;
ALTER TABLE table_name ADD COLUMN phone VARCHAR(20);
ALTER TABLE table_name DROP COLUMN phone;
TRUNCATE TABLE table_name;
```

#### CRUD Operations

```sql
-- INSERT
INSERT INTO users (name, email, age) VALUES ('John', 'john@email.com', 25);

-- SELECT
SELECT * FROM users;
SELECT name, email FROM users WHERE age > 18;
SELECT * FROM users ORDER BY age DESC;
SELECT COUNT(*) FROM users;
SELECT AVG(age) FROM users;

-- UPDATE
UPDATE users SET age = 26 WHERE id = 1;

-- DELETE
DELETE FROM users WHERE id = 3;
```

#### Joins

```sql
SELECT u.name, o.total 
FROM users u 
JOIN orders o ON u.id = o.user_id 
WHERE o.total > 100;
```

#### Aggregations

```sql
SELECT category, SUM(amount), COUNT(*), AVG(price)
FROM products
GROUP BY category
HAVING COUNT(*) > 5
ORDER BY SUM(amount) DESC;
```

---

## NoSQL Guide

### Collections & Documents

```javascript
// Collection: users
{
  "_id": "user1",
  "name": "John",
  "email": "john@email.com",
  "age": 25,
  "address": {
    "city": "NYC",
    "zip": 10001
  }
}
```

### NoSQL Commands

| Command | Example |
| :--- | :--- |
| **Create collection** | `nosql create users` |
| **Insert document** | `nosql insert users {"name":"John","age":25}` |
| **Find documents** | `nosql find users {age: {$gt: 18}}` |
| **Find one** | `nosql findOne users {name:"John"}` |
| **Update** | `nosql update users {name:"John"} {$set:{age:26}}` |
| **Delete** | `nosql delete users {name:"John"}` |
| **Count** | `nosql count users {age:{$gt:18}}` |

### Query Operators

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `$eq` | Equal | `{age: {$eq: 25}}` |
| `$gt` | Greater than | `{age: {$gt: 18}}` |
| `$gte` | Greater or equal | `{age: {$gte: 18}}` |
| `$lt` | Less than | `{age: {$lt: 30}}` |
| `$lte` | Less or equal | `{age: {$lte: 30}}` |
| `$ne` | Not equal | `{age: {$ne: 25}}` |
| `$in` | In array | `{name: {$in: ["John","Mary"]}}` |
| `$regex` | Pattern match | `{name: {$regex: "^Jo"}}` |
| `$and` | Logical AND | `{$and: [{age:{$gt:18}}, {age:{$lt:30}}]}` |
| `$or` | Logical OR | `{$or: [{name:"John"}, {name:"Mary"}]}` |

---

## FileBase Guide

### File Structure (3 Fixed Columns)

| Column | Description | Required |
| :--- | :--- | :--- |
| **name** | Original filename | Yes |
| **link** | Storage location / URL | Yes (auto-generated) |
| **description** | User notes | No (can be null) |

### Visibility

| Visibility | Access |
| :--- | :--- |
| **public** | Anyone can download (no authentication) |
| **private** | Only whitelisted IPs + domain can access |

### FileBase Commands

#### CLI

```bash
filebase> list
filebase> upload ./report.pdf "Q2 Report" private
filebase> download report.pdf
filebase> delete report.pdf
filebase> info report.pdf
filebase> whitelist 192.168.1.100
filebase> whitelist list
filebase> whitelist remove 192.168.1.100
```

#### API

```bash
# List files
curl "https://db.xibs.space:3000/q?q=filebase.list&ses=aQx2n"

# Upload
curl -X POST "https://db.xibs.space:3000/upload?ses=aQx2n" \
  -F "file=@image.jpg" \
  -F "description=Profile" \
  -F "visibility=public"

# Download public file (no session needed)
curl "https://db.xibs.space:3000/files/image_123.jpg"

# Download private file (session required)
curl "https://db.xibs.space:3000/files/secret.pdf?ses=aQx2n"
```

---

## Time Travel Guide

### Travel to Past

```bash
# Absolute date
nullname> travel 2026-05-20

# Relative time
nullname> travel 2h ago
nullname> travel 7d ago
nullname> travel 30m ago

# To specific commit
nullname> travel commit a3f2b1c

# View table as it was
nullname> travel get shop users 2026-05-20

# View single record
nullname> travel get shop users 5 2026-05-20
```

### Restore from Past

```bash
# Restore entire database
nullname> restore 2026-05-20

# Restore single table
nullname> restore shop users 2026-05-20

# Restore single record
nullname> restore shop users 5 2026-05-20

# Restore single cell
nullname> restore shop users 5 email 2026-05-20
```

### Timeline View

```bash
nullname> timeline shop

📅 Timeline for database 'shop'
┌─────────────────────────────────────────────────────────────────┐
│ ●─────●─────●─────●─────●─────●─────●                           │
│ │     │     │     │     │     │     │                           │
│ May1  May5  May10 May15 May20 May25 May30                       │
│                    ▲                                            │
│              [You are here]                                     │
└─────────────────────────────────────────────────────────────────┘

nullname> diff 2026-05-20 now

📊 Changes between 2026-05-20 and now:
   Added: 3 records
   Modified: 2 records
   Deleted: 1 record
```

---

## Version Control Guide

### Git-like Commands

```bash
# Create commit
nullname> commit "Added user authentication"

# View history
nullname> commits

┌─────────────────────────────────────────────────────────────────┐
│ Commit: a3f2b1c                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-29 14:30:00                                      │
│ Message: Added user authentication                             │
│ Changes: +3 records, -0 records                                │
└─────────────────────────────────────────────────────────────────┘

# Create branch
nullname> branch feature/payments

# List branches
nullname> branches
  ▶ main
    feature/payments
    experimental

# Switch branch
nullname> checkout feature/payments

# Merge branches
nullname> merge feature/payments main

# Undo last change
nullname> undo

# Redo undone change
nullname> redo

# Force recovery (admin only)
nullname> f1  # 1 commit back
nullname> f2  # 2 commits back
nullname> f3  # 3 commits back
```

---

## Session Management

### Create Session

```bash
# Create session (1 hour)
nullname> session.create xibs mypassword 1h
✓ Session created: aQx2n (expires in 1 hour)

# Create session (1 day)
nullname> session.create xibs mypassword 1d
✓ Session created: bR3p9 (expires in 1 day)

# Create session (30 days)
nullname> session.create xibs mypassword 30d
✓ Session created: cS4q0 (expires in 30 days)

# Create session (1 year)
nullname> session.create xibs mypassword 1y
✓ Session created: dT5r1 (expires in 1 year)

# Create session (10 minutes)
nullname> session.create guest mypassword 10min
✓ Session created: eU6s2 (expires in 10 minutes)
```

### Session Access Control

```bash
# Configure session
nullname> session.configure aQx2n

⚙️ Session: aQx2n

Access Type:
  1) Public - Anyone with session can connect
  2) Whitelist - Only specific IPs/domains

Select [1/2]: 2

Enter allowed IPs/domains: 192.168.1.100, db.xibs.space, 10.0.0.5

✓ Whitelist updated
```

### External Access

```bash
# From anywhere (if public)
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"

# From whitelisted IP only
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"

# From another server
ssh server2
curl "https://db.xibs.space:3000/q?q=status&ses=aQx2n"
```

---

## User Management

### Admin Commands

```bash
# List users
nullname@admin:~> user list

👥 Users on db.xibs.space
┌──────────┬─────────────┬──────────────┬─────────────────────┐
│ Username │ Role        │ Session      │ Last Active         │
├──────────┼─────────────┼──────────────┼─────────────────────┤
│ xibs     │ admin       │ aQx2n        │ 2026-05-29 14:30:00 │
│ john     │ user        │ bR3p9        │ 2026-05-29 13:00:00 │
│ mary     │ viewer      │ cS4q0        │ Never               │
└──────────┴─────────────┴──────────────┴─────────────────────┘

# Create user
nullname@admin:~> user create john --password john123 --role user
✓ User 'john' created
   Session: bR3p9

# Delete user
nullname@admin:~> user delete mary
⚠ Confirm delete user 'mary'? (y/n): y
✓ User 'mary' deleted

# Change role
nullname@admin:~> user role john admin
✓ User 'john' is now admin

# Revoke session
nullname@admin:~> user revoke bR3p9
✓ Session revoked

# Extend session
nullname@admin:~> user extend bR3p9 30d
✓ Session extended to 30 days
```

### User Roles

| Role | Permissions |
| :--- | :--- |
| **admin** | Read, Write, Delete, Create, Manage Users, Manage Sessions |
| **user** | Read, Write, Update (own data only) |
| **viewer** | Read only |

---

## Backup & Restore

### Commands

```bash
# Create backup
nullname> backup
✓ Backup created: backup_20260529_143000

# List backups
nullname> backups

┌─────────────────────────┬─────────────────────┬──────────┐
│ Name                    │ Created             │ Size     │
├─────────────────────────┼─────────────────────┼──────────┤
│ backup_20260529_143000  │ 2026-05-29 14:30:00 │ 2.4 MB   │
│ backup_20260528_120000  │ 2026-05-28 12:00:00 │ 2.3 MB   │
└─────────────────────────┴─────────────────────┴──────────┘

# Restore backup
nullname> restore backup_20260529_143000
⚠ This will overwrite current data. Continue? (y/n): y
✓ Database restored

# Schedule automatic backups
nullname> backup schedule --interval 24h
✓ Automatic backups scheduled every 24 hours
```

---

## Response Formats

### JSON (Default)

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"
```

```json
{
  "data": [
    {"id": 1, "name": "John", "email": "john@email.com"},
    {"id": 2, "name": "Mary", "email": "mary@email.com"}
  ],
  "count": 2,
  "time_ms": 12
}
```

### Table (ASCII)

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=table"
```

```
┌────┬─────────┬───────────────────┐
│ id │ name    │ email             │
├────┼─────────┼───────────────────┤
│ 1  │ John    │ john@email.com    │
│ 2  │ Mary    │ mary@email.com    │
└────┴─────────┴───────────────────┘
```

### CSV

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=csv"
```

```csv
id,name,email
1,John,john@email.com
2,Mary,mary@email.com
```

### Markdown

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=markdown"
```

```markdown
| id | name | email |
|----|------|-------|
| 1  | John | john@email.com |
| 2  | Mary | mary@email.com |
```

---

## Error Codes

| Code | Meaning | Solution |
| :--- | :--- | :--- |
| 200 | Success | - |
| 400 | Bad Request | Check query syntax |
| 401 | Unauthorized | Login first or provide valid session |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Database/table/record doesn't exist |
| 429 | Too Many Requests | Slow down, rate limit exceeded |
| 500 | Internal Server Error | Check server logs |

---

## Examples

### Complete Workflow

```bash
# 1. Start CLI
$ nullname

# 2. Login
nullname> login xibs mypassword
✅ Connected as xibs (admin)

# 3. Create database
nullname> create ecommerce

# 4. Create table
nullname> sql
Choose SQL type: 2 (NullName SQL)
nullname/sql> add ecommerce users name John
nullname/sql> add ecommerce users email john@email.com
nullname/sql> add ecommerce users age 25

# 5. Query data
nullname/sql> get ecommerce users
┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
└────┴─────────┴───────────────────┴─────┘

# 6. Commit changes
nullname/sql> commit "Initial setup"
✓ Commit created: a3f2b1c

# 7. Create backup
nullname/sql> backup
✓ Backup created

# 8. Exit
nullname/sql> q
nullname> exit
👋 Goodbye!
```

### API Workflow

```bash
# 1. Login
curl "https://db.xibs.space:3000/q?q=login.xibs.mypassword"
# Response: {"success":true,"session":"aQx2n"}

# 2. Create database
curl "https://db.xibs.space:3000/q?q=create.ecommerce&ses=aQx2n"

# 3. Add data
curl "https://db.xibs.space:3000/q?q=add.ecommerce.users.name.John&ses=aQx2n"
curl "https://db.xibs.space:3000/q?q=add.ecommerce.users.email.john@email.com&ses=aQx2n"

# 4. Get data as table
curl "https://db.xibs.space:3000/q?q=get.ecommerce.users&ses=aQx2n&format=table"

# 5. SQL query
curl "https://db.xibs.space:3000/q?q=sql SELECT * FROM users&ses=aQx2n"
```

### FileBase Workflow

```bash
# 1. Enter FileBase mode
nullname> filebase

# 2. Upload public file
filebase> upload ./avatar.jpg "Profile picture" public
✓ Uploaded: avatar.jpg (public)

# 3. Upload private file
filebase> upload ./report.pdf "Q2 Report" private
✓ Uploaded: report.pdf (private)

# 4. Add whitelist IP for private files
filebase> whitelist 203.0.113.50
✓ IP added to whitelist

# 5. List all files
filebase> list
┌─────────────┬────────────────────────┬─────────────────┬────────────┐
│ name        │ link                   │ description     │ visibility │
├─────────────┼────────────────────────┼─────────────────┼────────────┤
│ avatar.jpg  │ /files/avatar_123.jpg  │ Profile picture │ public     │
│ report.pdf  │ /files/report_456.pdf  │ Q2 Report       │ private    │
└─────────────┴────────────────────────┴─────────────────┴────────────┘

# 6. Exit
filebase> exit
```

---

## FAQ

### Is it really free?

**Yes.** Completely free. No premium tiers. No payment. Forever.

### Where is my data stored?

As JSON files in `/opt/nullname/database/` on your VPS. You own the data.

### How is this different from other databases?

| Feature | NullName DB | Others |
| :--- | :--- | :--- |
| SQL + NoSQL | ✅ | ❌ (usually one or the other) |
| Version control | ✅ | ❌ |
| Time travel | ✅ | ❌ |
| FileBase (3 columns) | ✅ | ❌ |
| Built-in CLI | ✅ | ❌ |
| Zero config | ✅ | ❌ |
| Free forever | ✅ | ❌ (most have paid tiers) |

### Can I use SQL?

**Yes.** Full SQL support (SELECT, INSERT, UPDATE, DELETE, JOIN, GROUP BY, etc.)

### Can I use NoSQL?

**Yes.** MongoDB-like document database with JSON queries.

### Can I upload files?

**Yes.** FileBase with public/private visibility and IP whitelisting.

### Can I version control my data?

**Yes.** Git-like commits, branches, merge, undo, redo.

### Can I time travel?

**Yes.** View and restore data from any point in time.

### How do I get support?

- GitHub Issues: https://github.com/nullnamedb/system/issues
- Documentation: https://github.com/nullnamedb/system/docs
- Discord: https://discord.gg/nullname

---

## License

**MIT License** — Free forever. No restrictions. No payment.

Copyright (c) 2026 NullName DB Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

**NullName DB — No brand. No name. No payment. Just works.**

```bash
nullname set hello world
nullname get hello
# Returns: world
```

**Start building. Now.**

---

*Made with ❤️ for developers who want simplicity without sacrifice.*
