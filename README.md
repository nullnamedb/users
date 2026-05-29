
# NullName DB

**No brand. No name. No payment. — The simplest database in the universe**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/nullnamedb/system)
[![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-green.svg)](https://nodejs.org)

---

## 📖 Table of Contents

- [What is NullName DB?](#what-is-nullname-db)
- [Quick Start](#quick-start)
- [NullName SQL Format](#nullname-sql-format)
- [Standard SQL Format](#standard-sql-format)
- [CLI Guide](#cli-guide)
- [API Guide](#api-guide)
- [NoSQL Guide](#nosql-guide)
- [FileBase Guide](#filebase-guide)
- [Time Travel Guide](#time-travel-guide)
- [Version Control Guide](#version-control-guide)
- [Session Management](#session-management)
- [User Management](#user-management)
- [Backup & Restore](#backup--restore)
- [Response Formats](#response-formats)
- [Error Codes](#error-codes)
- [Complete Examples](#complete-examples)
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

## NullName SQL Format

**The simplest SQL syntax in the universe.** No complex keywords. Just dots and equals.

### Syntax Pattern

```
command.database.table.column.value
```

### Core Commands

| Command | Pattern | Example |
| :--- | :--- | :--- |
| **ADD** | `add.db.table.column.value` | `add.shop.users.name.John` |
| **GET** | `get.db.table` | `get.shop.users` |
| **GET by ID** | `get.db.table.id` | `get.shop.users.1` |
| **GET column** | `get.db.table.column` | `get.shop.users.name` |
| **UPDATE** | `update.db.table.id.column=value` | `update.shop.users.1.name=Johnny` |
| **DELETE** | `delete.db.table.id` | `delete.shop.users.3` |
| **DELETE table** | `delete.db.table` | `delete.shop.users` |
| **DELETE database** | `delete.db` | `delete.shop` |

### Filtering

| Pattern | Example | Result |
| :--- | :--- | :--- |
| `table[column=value]` | `users[age=25]` | Age equals 25 |
| `table[column>value]` | `users[age>18]` | Age greater than 18 |
| `table[column<value]` | `users[age<30]` | Age less than 30 |
| `table[column>=value]` | `users[age>=18]` | Age greater or equal |
| `table[column<=value]` | `users[age<=30]` | Age less or equal |
| `table[column~keyword]` | `users[name~Jo]` | Name contains "Jo" |
| `table[column=value AND column2=value2]` | `users[age>18 AND city=NYC]` | Multiple conditions |

### Complete NullName SQL Examples

```bash
# DATABASE OPERATIONS
nullname> create.shop                    # Create database
nullname> get.                           # List all databases
nullname> get.shop                       # Get database info
nullname> delete.shop                    # Delete database

# TABLE OPERATIONS
nullname> create.shop.users              # Create table
nullname> get.shop.users                 # Get all users
nullname> delete.shop.users              # Delete table

# RECORD OPERATIONS
nullname> add.shop.users.name.John       # Add name
nullname> add.shop.users.email.john@email.com  # Add email
nullname> add.shop.users.age.25          # Add age
nullname> get.shop.users.1               # Get user by ID
nullname> update.shop.users.1.name=Johnny  # Update name
nullname> delete.shop.users.1            # Delete user

# BATCH INSERT (comma separated)
nullname> add.shop.users.name.John,Mary,Tom
nullname> add.shop.users.age.25,30,22

# FILTERING
nullname> get.shop.users[age>18]         # Adults only
nullname> get.shop.users[age>18 AND city=NYC]  # Adults in NYC
nullname> get.shop.users[name~Jo]        # Names starting with Jo

# GET SPECIFIC COLUMNS
nullname> get.shop.users.name            # Get only names
nullname> get.shop.users[age>18].name,email  # Get name and email of adults

# AGGREGATIONS (NullName style)
nullname> count.shop.users[age>18]       # Count adults
nullname> sum.shop.orders.amount         # Sum of all orders
nullname> avg.shop.products.price        # Average price
nullname> max.shop.scores.value          # Maximum score
nullname> min.shop.scores.value          # Minimum score

# GROUP BY
nullname> group.shop.users.by.city.count  # Count users by city
nullname> group.shop.orders.by.product.sum.amount  # Sum by product

# JOINS (dot notation)
nullname> get.shop.users.orders[users.id=orders.user_id].name,total
```

### NullName SQL Shortcuts (Aliases)

| Full Command | Shortcut | Example |
| :--- | :--- | :--- |
| `add.` | `a.` | `a.shop.users.name.John` |
| `get.` | `g.` | `g.shop.users` |
| `update.` | `u.` | `u.shop.users.1.name=Johnny` |
| `delete.` | `d.` | `d.shop.users.1` |
| `create.` | `c.` | `c.shop` |
| `commit` | `cm` | `cm "message"` |
| `undo` | `un` | `un` |
| `redo` | `re` | `re` |

---

## Standard SQL Format

For users who prefer traditional SQL syntax.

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

### Database Commands

```sql
CREATE DATABASE database_name;
DROP DATABASE database_name;
USE database_name;
SHOW DATABASES;
```

### Table Commands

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
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
TRUNCATE TABLE table_name;
SHOW TABLES;
DESCRIBE table_name;
```

### INSERT

```sql
-- Single row
INSERT INTO users (name, email, age) VALUES ('John', 'john@email.com', 25);

-- Multiple rows
INSERT INTO users (name, email, age) VALUES 
    ('John', 'john@email.com', 25),
    ('Mary', 'mary@email.com', 30),
    ('Tom', 'tom@email.com', 22);

-- Insert without column names
INSERT INTO users VALUES (1, 'John', 'john@email.com', 25);
```

### SELECT

```sql
-- Basic SELECT
SELECT * FROM users;
SELECT name, email FROM users;
SELECT DISTINCT city FROM users;

-- WHERE conditions
SELECT * FROM users WHERE age > 18;
SELECT * FROM users WHERE age >= 18 AND city = 'NYC';
SELECT * FROM users WHERE name LIKE 'J%';
SELECT * FROM users WHERE email IN ('john@email.com', 'mary@email.com');
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
SELECT * FROM users WHERE email IS NOT NULL;

-- ORDER BY
SELECT * FROM users ORDER BY age DESC;
SELECT * FROM users ORDER BY age DESC, name ASC;

-- LIMIT & OFFSET
SELECT * FROM users LIMIT 10;
SELECT * FROM users LIMIT 10 OFFSET 20;

-- AGGREGATIONS
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM users WHERE age > 18;
SELECT AVG(age) FROM users;
SELECT SUM(amount) FROM orders;
SELECT MAX(age) FROM users;
SELECT MIN(age) FROM users;

-- GROUP BY
SELECT city, COUNT(*) FROM users GROUP BY city;
SELECT category, SUM(amount), AVG(price), COUNT(*) 
FROM products 
GROUP BY category;

-- HAVING
SELECT category, COUNT(*) 
FROM products 
GROUP BY category 
HAVING COUNT(*) > 5;

-- JOINS
SELECT u.name, o.total 
FROM users u 
INNER JOIN orders o ON u.id = o.user_id;

SELECT u.name, o.total 
FROM users u 
LEFT JOIN orders o ON u.id = o.user_id;

SELECT u.name, o.total 
FROM users u 
RIGHT JOIN orders o ON u.id = o.user_id;

-- Subqueries
SELECT * FROM users WHERE age > (SELECT AVG(age) FROM users);

-- UNION
SELECT name FROM users UNION SELECT product FROM orders;
```

### UPDATE

```sql
UPDATE users SET age = 26 WHERE id = 1;
UPDATE users SET age = 26, city = 'NYC' WHERE id = 1;
UPDATE users SET age = age + 1 WHERE age < 30;
```

### DELETE

```sql
DELETE FROM users WHERE id = 3;
DELETE FROM users WHERE age < 18;
DELETE FROM users;  -- Deletes all rows
```

### Constraints

```sql
PRIMARY KEY (id)
FOREIGN KEY (user_id) REFERENCES users(id)
UNIQUE (email)
NOT NULL
DEFAULT CURRENT_TIMESTAMP
CHECK (age >= 0)
INDEX (email)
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

#### Time Values for Sessions

| Value | Meaning |
| :--- | :--- |
| `10min` | 10 minutes |
| `1h` | 1 hour |
| `1d` | 1 day |
| `7d` | 7 days |
| `30d` | 30 days |
| `1y` | 1 year |

#### Database Operations

| Command | Description | Example |
| :--- | :--- | :--- |
| `create <db>` | Create database | `create shop` |
| `drop <db>` | Delete database | `drop shop` |
| `use <db>` | Switch database | `use shop` |
| `ls` | List databases | `ls` |
| `tables` | List tables | `tables` |

#### CRUD Operations (NullName SQL)

| Command | Description | Example |
| :--- | :--- | :--- |
| `add <db> <table> <col> <value>` | Add record | `add shop users name John` |
| `get <db> <table>` | Get all records | `get shop users` |
| `get <db> <table> <id>` | Get by ID | `get shop users 1` |
| `update <db> <table> <id> <col> <value>` | Update record | `update shop users 1 name Johnny` |
| `delete <db> <table> <id>` | Delete record | `delete shop users 3` |

#### SQL Mode Selection

```bash
nullname> sql

╔══════════════════════════════════════════════════════════════╗
║                     SQL Mode Selection                       ║
╚══════════════════════════════════════════════════════════════╝

  [1] Standard SQL (complex)
      - SELECT, INSERT INTO, UPDATE, DELETE
      - Full SQL syntax with JOINs, GROUP BY, subqueries

  [2] NullName SQL (easy)
      - add, get, update, delete
      - Dot notation: add.db.table.col.value
      - No complex syntax, just dots and equals

Select [1/2]: 
```

#### FileBase Mode

```bash
nullname> filebase

📁 FileBase Mode - Files have 3 columns: name, link, description

filebase> help

Commands:
  list                              List all files
  upload <path> [desc] [public/private]  Upload file
  download <name>                   Download file
  delete <name>                     Delete file
  info <name>                       File information
  whitelist <ip>                    Add IP to whitelist
  whitelist list                    Show whitelisted IPs
  whitelist remove <ip>             Remove IP from whitelist
  exit                              Exit FileBase mode

Examples:
  filebase> upload ./image.jpg "Profile picture" public
  filebase> upload ./report.pdf "Q2 Report" private
  filebase> whitelist 192.168.1.100
  filebase> list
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
| `timeline <db>` | Show timeline | `timeline shop` |
| `diff <date1> <date2>` | Compare two points | `diff 2026-05-20 now` |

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
| `q` | Quick exit | `q` |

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

# Response
{"success":true,"session":"aQx2n","user":{"username":"xibs","role":"admin"}}

# Use session in all queries
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"
```

### API Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/q?q=command` | GET/POST | Main query endpoint |
| `/upload` | POST | File upload |
| `/upload/url` | POST | Upload from URL |
| `/health` | GET | Health check |
| `/studio` | GET | Web GUI |
| `/cli` | GET | Web CLI |

### Data Operations (API)

| Operation | Example |
| :--- | :--- |
| **Create DB** | `/q?q=create.mydb&ses=aQx2n` |
| **Add record** | `/q?q=add.mydb.users.name.John&ses=aQx2n` |
| **Get records** | `/q?q=get.mydb.users&ses=aQx2n&format=table` |
| **Get by ID** | `/q?q=get.mydb.users.1&ses=aQx2n` |
| **Update** | `/q?q=update.mydb.users.1.name=Johnny&ses=aQx2n` |
| **Delete** | `/q?q=delete.mydb.users.1&ses=aQx2n` |
| **SQL query** | `/q?q=sql SELECT * FROM users&ses=aQx2n` |
| **NoSQL find** | `/q?q=nosql.find.users {age:{$gt:18}}&ses=aQx2n` |
| **Commit** | `/q?q=commit "first version"&ses=aQx2n` |
| **Undo** | `/q?q=undo&ses=aQx2n` |
| **Backup** | `/q?q=backup&ses=aQx2n` |
| **Status** | `/q?q=status&ses=aQx2n` |
| **Stats** | `/q?q=stats&ses=aQx2n` |

### File Upload API

```bash
# Upload local file
curl -X POST "https://db.xibs.space:3000/upload?ses=aQx2n" \
  -F "file=@image.jpg" \
  -F "description=Profile picture" \
  -F "visibility=public"

# Upload from URL
curl -X POST "https://db.xibs.space:3000/upload/url?ses=aQx2n" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/image.jpg","description":"Remote image","visibility":"public"}'

# Upload base64
curl -X POST "https://db.xibs.space:3000/upload/base64?ses=aQx2n" \
  -H "Content-Type: application/json" \
  -d '{"base64":"data:image/png;base64,iVBOR...","filename":"image.png"}'
```

### Response Formats

| Format | Parameter | Content-Type |
| :--- | :--- | :--- |
| JSON | `&format=json` | `application/json` |
| Table | `&format=table` | `text/plain` |
| CSV | `&format=csv` | `text/csv` |
| Markdown | `&format=markdown` | `text/markdown` |
| YAML | `&format=yaml` | `text/yaml` |
| XML | `&format=xml` | `application/xml` |
| Plain Text | `&format=text` | `text/plain` |
| Vertical | `&format=vertical` | `text/plain` |
| AI-Friendly | `&format=ai` | `application/json` |

```bash
# Examples
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=table"
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=csv"
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=markdown"
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=yaml"
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=ai"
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
  },
  "tags": ["premium", "active"]
}
```

### NoSQL Commands (CLI)

```bash
# Enter NoSQL mode
nullname> nosql

# Create collection
nosql> create users

# Insert document
nosql> insert users {"name":"John","age":25,"email":"john@email.com"}

# Find documents
nosql> find users {age: {$gt: 18}}
nosql> find users {name: "John"}
nosql> find users {tags: {$in: ["premium"]}}

# Find one
nosql> findOne users {name: "John"}

# Update
nosql> update users {name:"John"} {$set:{age:26}}
nosql> update users {name:"John"} {$inc:{age:1}}
nosql> update users {name:"John"} {$push:{tags:"vip"}}

# Delete
nosql> delete users {name:"John"}
nosql> deleteOne users {name:"John"}

# Count
nosql> count users
nosql> count users {age: {$gt: 18}}

# Aggregate
nosql> aggregate users [{$group:{_id:"$city", count:{$sum:1}}}]

# List collections
nosql> list

# Drop collection
nosql> drop users

# Exit
nosql> exit
```

### NoSQL Query Operators

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `$eq` | Equal | `{age: {$eq: 25}}` |
| `$ne` | Not equal | `{age: {$ne: 25}}` |
| `$gt` | Greater than | `{age: {$gt: 18}}` |
| `$gte` | Greater or equal | `{age: {$gte: 18}}` |
| `$lt` | Less than | `{age: {$lt: 30}}` |
| `$lte` | Less or equal | `{age: {$lte: 30}}` |
| `$in` | In array | `{name: {$in: ["John","Mary"]}}` |
| `$nin` | Not in array | `{name: {$nin: ["Tom"]}}` |
| `$exists` | Field exists | `{phone: {$exists: true}}` |
| `$regex` | Pattern match | `{name: {$regex: "^Jo"}}` |
| `$type` | Type check | `{age: {$type: "number"}}` |
| `$and` | Logical AND | `{$and: [{age:{$gt:18}}, {age:{$lt:30}}]}` |
| `$or` | Logical OR | `{$or: [{name:"John"}, {name:"Mary"}]}` |
| `$not` | Logical NOT | `{name: {$not: {$eq: "John"}}}` |

### NoSQL Update Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| `$set` | Set field value | `{$set: {age: 26}}` |
| `$unset` | Remove field | `{$unset: {phone: ""}}` |
| `$inc` | Increment number | `{$inc: {age: 1}}` |
| `$push` | Add to array | `{$push: {tags: "vip"}}` |
| `$pull` | Remove from array | `{$pull: {tags: "old"}}` |

---

## FileBase Guide

### File Structure (3 Fixed Columns)

| Column | Description | Required | Auto-generated |
| :--- | :--- | :--- | :--- |
| **name** | Original filename | Yes | No |
| **link** | Storage location / URL | Yes | Yes |
| **description** | User notes | No | No |

### Visibility Options

| Visibility | Access | Use Case |
| :--- | :--- | :--- |
| **public** | Anyone can download (no authentication) | Profile pictures, public documents |
| **private** | Only whitelisted IPs + domain can access | Confidential reports, internal files |

### FileBase Commands (CLI)

```bash
# Enter FileBase mode
nullname> filebase

# List all files
filebase> list

┌─────────────┬────────────────────────┬─────────────────┬────────────┐
│ name        │ link                   │ description     │ visibility │
├─────────────┼────────────────────────┼─────────────────┼────────────┤
│ invoice.pdf │ /files/invoice_123.pdf │ Monthly bill    │ private    │
│ avatar.jpg  │ /files/avatar_456.jpg  │ Profile picture │ public     │
└─────────────┴────────────────────────┴─────────────────┴────────────┘

# Upload file
filebase> upload ./image.jpg "Profile picture" public
✓ Uploaded: image.jpg (public)

filebase> upload ./report.pdf "Q2 Report" private
✓ Uploaded: report.pdf (private)

# Download file
filebase> download image.jpg
✓ Downloading image.jpg...

# Get file info
filebase> info report.pdf

📄 File: report.pdf
   Link: /files/report_456.pdf
   Description: Q2 Report
   Visibility: private
   Whitelist IPs: 192.168.1.100, 10.0.0.5
   Uploaded by: xibs
   Size: 2.4 MB
   Uploaded: 2026-05-29 14:30:00

# Delete file
filebase> delete report.pdf
⚠ Confirm delete? (y/n): y
✓ Deleted: report.pdf

# Whitelist management (for private files)
filebase> whitelist 192.168.1.100
✓ IP added to whitelist

filebase> whitelist list
📋 Whitelisted IPs:
   192.168.1.100
   10.0.0.5
   203.0.113.50

filebase> whitelist remove 10.0.0.5
✓ IP removed from whitelist

# Exit
filebase> exit
```

### FileBase API

```bash
# List files
curl "https://db.xibs.space:3000/q?q=filebase.list&ses=aQx2n"

# Upload file
curl -X POST "https://db.xibs.space:3000/upload?ses=aQx2n" \
  -F "file=@image.jpg" \
  -F "description=Profile picture" \
  -F "visibility=public"

# Download public file (no session needed)
curl "https://db.xibs.space:3000/files/image_123.jpg"

# Download private file (session required)
curl "https://db.xibs.space:3000/files/secret.pdf?ses=aQx2n"

# Get file info
curl "https://db.xibs.space:3000/q?q=filebase.info.report.pdf&ses=aQx2n"

# Delete file
curl "https://db.xibs.space:3000/q?q=filebase.delete.report.pdf&ses=aQx2n"

# Whitelist operations
curl "https://db.xibs.space:3000/q?q=filebase.whitelist.add.192.168.1.100&ses=aQx2n"
curl "https://db.xibs.space:3000/q?q=filebase.whitelist.list&ses=aQx2n"
curl "https://db.xibs.space:3000/q?q=filebase.whitelist.remove.192.168.1.100&ses=aQx2n"
```

---

## Time Travel Guide

### Travel to Past

```bash
# Absolute date
nullname> travel 2026-05-20

🕰️ Traveling to 2026-05-20 00:00:00...
📌 Viewing data as it was on that date
⚠️ Type 'back' to return to present

# Relative time
nullname> travel 2h ago
nullname> travel 7d ago
nullname> travel 30m ago
nullname> travel 1y ago

# To specific commit
nullname> travel commit a3f2b1c

# View specific table in past
nullname> travel get shop users 2026-05-20

# View specific record in past
nullname> travel get shop users 5 2026-05-20

# View specific cell in past
nullname> travel get shop users 5 email 2026-05-20
```

### Restore from Past

```bash
# Restore entire database
nullname> restore 2026-05-20
⚠ This will overwrite current data. Continue? (y/n): y
✓ Database restored to 2026-05-20

# Restore single table
nullname> restore shop users 2026-05-20
✓ Table 'users' restored to 2026-05-20

# Restore single record
nullname> restore shop users 5 2026-05-20
✓ Record 5 restored to 2026-05-20

# Restore single cell
nullname> restore shop users 5 email 2026-05-20
✓ Cell email restored to 'john@oldemail.com'
```

### Timeline & Diff

```bash
# Show timeline
nullname> timeline shop

📅 Timeline for database 'shop'
┌─────────────────────────────────────────────────────────────────┐
│ ●─────●─────●─────●─────●─────●─────●─────●                     │
│ │     │     │     │     │     │     │     │                     │
│ May1  May5  May10 May15 May20 May25 May30 Jun3                  │
│                    ▲                                            │
│              [You are here]                                     │
└─────────────────────────────────────────────────────────────────┘

Commits:
  a3f2b1c - May 20 - "Added user authentication"
  b4g3c2d - May 15 - "Created users table"
  c5h4d3e - May 10 - "Initial commit"

# Compare two points
nullname> diff 2026-05-20 now

📊 Changes between 2026-05-20 and now:
   Added: 3 records
   Modified: 2 records
   Deleted: 1 record

Detailed changes:
  + users: record 6 (name: Sarah)
  + users: record 7 (name: Mike)
  ~ users: record 1 (name: John → Johnny)
  - users: record 3 (name: Tom)
```

---

## Version Control Guide

### Git-like Commands

```bash
# Create commit
nullname> commit "Added user authentication"

✓ Commit created: a3f2b1c
   Author: xibs
   Date: 2026-05-29 14:30:00
   Changes: +3 records, -0 records

# View commit history
nullname> commits

┌─────────────────────────────────────────────────────────────────┐
│ Commit: a3f2b1c                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-29 14:30:00                                      │
│ Message: Added user authentication                             │
│ Changes: +3 records, -0 records                                │
├─────────────────────────────────────────────────────────────────┤
│ Commit: b4g3c2d                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-28 10:00:00                                      │
│ Message: Created users table                                   │
│ Changes: +5 records, -0 records                                │
└─────────────────────────────────────────────────────────────────┘

# Create branch
nullname> branch feature/payments
✓ Branch 'feature/payments' created

# List branches
nullname> branches

  ▶ main
    feature/payments
    experimental/big-change

# Switch branch
nullname> checkout feature/payments
✓ Switched to branch 'feature/payments'

# Merge branches
nullname> merge feature/payments main

🔀 Merging feature/payments into main...
✓ Merge completed successfully
   Commit: c5h4d3e
   Changes: +2 records

# Undo last change
nullname> undo
✓ Undid last commit (a3f2b1c)

# Redo undone change
nullname> redo
✓ Redid commit (a3f2b1c)

# Force recovery (admin only)
nullname> f1     # 1 commit back
nullname> f2     # 2 commits back
nullname> f3     # 3 commits back
```

---

## Session Management

### Create Session

```bash
# Create session with different durations
nullname> session.create xibs mypassword 10min
✓ Session created: aQx2n (expires in 10 minutes)

nullname> session.create xibs mypassword 1h
✓ Session created: bR3p9 (expires in 1 hour)

nullname> session.create xibs mypassword 1d
✓ Session created: cS4q0 (expires in 1 day)

nullname> session.create xibs mypassword 30d
✓ Session created: dT5r1 (expires in 30 days)

nullname> session.create xibs mypassword 1y
✓ Session created: eU6s2 (expires in 1 year)
```

### Session Access Control

```bash
# Configure session access
nullname> session.configure aQx2n

⚙️ Session: aQx2n
   User: xibs
   Expires: 2026-06-28 14:30:00 (30 days)

Access Type:
  1) Public - Anyone with session can connect
  2) Whitelist - Only specific IPs/domains

Select [1/2]: 2

Enter allowed IPs/domains (comma separated):
> 192.168.1.100, db.xibs.space, 10.0.0.5

✓ Whitelist updated

# List all sessions
nullname> session.list

📋 Active Sessions
┌─────────┬──────────┬─────────────────────┬────────────┬─────────────────┐
│ ID      │ User     │ Expires             │ Status     │ Access          │
├─────────┼──────────┼─────────────────────┼────────────┼─────────────────┤
│ aQx2n   │ xibs     │ 2026-06-28 14:30:00 │ 🟢 active  │ whitelist (3)   │
│ bR3p9   │ john     │ 2026-05-30 10:00:00 │ 🟢 active  │ public          │
│ cS4q0   │ mary     │ 2026-05-29 15:00:00 │ 🟢 active  │ public          │
│ dT5r1   │ guest    │ EXPIRED             │ 🔴 expired │ -               │
└─────────┴──────────┴─────────────────────┴────────────┴─────────────────┘

# Revoke session
nullname> session.revoke bR3p9
⚠ Revoke session for user 'john'? (y/n): y
✓ Session revoked

# Extend session
nullname> session.extend aQx2n 15d
✓ Session extended to 2026-07-13
```

### External Access

```bash
# From anywhere (if session is public)
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"

# From whitelisted IP only
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n"

# With password (extra security layer)
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&pass=mypassword"

# From another server
ssh user@server2
curl "https://db.xibs.space:3000/q?q=status&ses=aQx2n"
```

---

## User Management

### Admin Commands

```bash
# List all users
nullname@admin:~> user list

👥 Users on db.xibs.space
┌──────────┬─────────────┬──────────────┬─────────────────────┬─────────────┐
│ Username │ Role        │ Session      │ Last Active         │ Status      │
├──────────┼─────────────┼──────────────┼─────────────────────┼─────────────┤
│ xibs     │ admin       │ aQx2n        │ 2026-05-29 14:30:00 │ 🟢 online   │
│ john     │ user        │ bR3p9        │ 2026-05-29 13:00:00 │ 🟢 online   │
│ mary     │ viewer      │ cS4q0        │ Never               │ ⚪ offline  │
│ guest    │ viewer      │ -            │ Never               │ 🔴 disabled │
└──────────┴─────────────┴──────────────┴─────────────────────┴─────────────┘

# Create user
nullname@admin:~> user create john --password john123 --role user
✓ User 'john' created
   Session: bR3p9

nullname@admin:~> user create mary --password mary123 --role viewer
✓ User 'mary' created
   Session: cS4q0

# Delete user
nullname@admin:~> user delete mary
⚠ Confirm delete user 'mary'? (y/n): y
✓ User 'mary' deleted

# Change role
nullname@admin:~> user role john admin
⚠ Promote user 'john' to admin? (y/n): y
✓ User 'john' is now admin

# Disable user
nullname@admin:~> user disable guest
✓ User 'guest' disabled

# Enable user
nullname@admin:~> user enable guest
✓ User 'guest' enabled

# Revoke user session
nullname@admin:~> user revoke bR3p9
✓ Session revoked for user 'john'

# Extend user session
nullname@admin:~> user extend cS4q0 30d
✓ Session for 'mary' extended to 30 days

# View user details
nullname@admin:~> user view john

👤 User: john
   Role: admin
   Session: bR3p9
   Created: 2026-05-29 10:00:00
   Last Active: 2026-05-29 13:00:00
   Permissions: read, write, delete, create, manage_users
```

### User Roles & Permissions

| Role | Permissions |
| :--- | :--- |
| **admin** | `read`, `write`, `delete`, `create`, `manage_users`, `manage_sessions`, `backup`, `restore` |
| **user** | `read`, `write`, `update` (own data only) |
| **viewer** | `read` only |

### User Self-Service Commands

```bash
# Show current user info
nullname> whoami
👤 xibs (admin) on db.xibs.space

# Show your session
nullname> my session
🔐 Your Session: aQx2n
   Expires: 2026-06-28 14:30:00 (30 days)
   Access: whitelist (3 IPs)

# Show your permissions
nullname> my permissions
📋 Your Permissions:
   ✓ read
   ✓ write
   ✓ delete
   ✓ create
   ✓ manage_users
   ✓ manage_sessions

# Change your own password
nullname> passwd
Current password: ••••••••
New password: ••••••••
Confirm: ••••••••
✓ Password changed

# View your activity
nullname> my activity

📊 Your Recent Activity
┌─────────────────────┬──────────────────────────────────┬──────────┐
│ Time                │ Action                           │ Status   │
├─────────────────────┼──────────────────────────────────┼──────────┤
│ 2026-05-29 14:30:00 │ get.shop.users                   │ ✓ success│
│ 2026-05-29 14:28:00 │ add.shop.users.name.John         │ ✓ success│
│ 2026-05-29 14:25:00 │ commit "Added users"             │ ✓ success│
└─────────────────────┴──────────────────────────────────┴──────────┘
```

---

## Backup & Restore

### Backup Commands

```bash
# Create manual backup
nullname> backup

✓ Backup created: backup_20260529_143000
   Size: 2.4 MB
   Location: /opt/nullname/database/backups/

# List all backups
nullname> backups

┌─────────────────────────┬─────────────────────┬──────────┬──────────┐
│ Name                    │ Created             │ Size     │ Type     │
├─────────────────────────┼─────────────────────┼──────────┼──────────┤
│ backup_20260529_143000  │ 2026-05-29 14:30:00 │ 2.4 MB   │ full     │
│ backup_20260528_120000  │ 2026-05-28 12:00:00 │ 2.3 MB   │ full     │
│ backup_20260527_090000  │ 2026-05-27 09:00:00 │ 2.2 MB   │ inc      │
└─────────────────────────┴─────────────────────┴──────────┴──────────┘

# Restore backup
nullname> restore backup_20260529_143000

⚠ WARNING: This will overwrite current data!
   Continue? (y/n): y

✓ Database restored from backup_20260529_143000
   Duration: 1.2s
   Records restored: 247

# Schedule automatic backups
nullname> backup schedule --interval 24h

✓ Automatic backups scheduled
   Interval: every 24 hours
   Retention: keep last 10 backups
   Next backup: 2026-05-30 14:30:00

# Backup specific database only
nullname> backup --db shop

✓ Backup created: backup_shop_20260529_143000
   Database: shop only
   Size: 1.2 MB

# Backup without files (data only)
nullname> backup --no-files

✓ Backup created: backup_20260529_143000 (data only)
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
    {"id": 1, "name": "John", "email": "john@email.com", "age": 25},
    {"id": 2, "name": "Mary", "email": "mary@email.com", "age": 30}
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
┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘
2 rows returned (12ms)
```

### CSV

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=csv"
```

```csv
id,name,email,age
1,John,john@email.com,25
2,Mary,mary@email.com,30
```

### Markdown

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=markdown"
```

```markdown
| id | name | email | age |
|----|------|-------|-----|
| 1  | John | john@email.com | 25 |
| 2  | Mary | mary@email.com | 30 |
```

### YAML

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=yaml"
```

```yaml
data:
  - id: 1
    name: John
    email: john@email.com
    age: 25
  - id: 2
    name: Mary
    email: mary@email.com
    age: 30
count: 2
time_ms: 12
```

### XML

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=xml"
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<result>
  <data>
    <row>
      <id>1</id>
      <name>John</name>
      <email>john@email.com</email>
      <age>25</age>
    </row>
    <row>
      <id>2</id>
      <name>Mary</name>
      <email>mary@email.com</email>
      <age>30</age>
    </row>
  </data>
  <count>2</count>
  <time_ms>12</time_ms>
</result>
```

### Plain Text

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=text"
```

```
id: 1
name: John
email: john@email.com
age: 25

id: 2
name: Mary
email: mary@email.com
age: 30
```

### Vertical Format

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=vertical"
```

```
Record 1:
  id: 1
  name: John
  email: john@email.com
  age: 25

Record 2:
  id: 2
  name: Mary
  email: mary@email.com
  age: 30
```

### AI-Friendly Format

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=aQx2n&format=ai"
```

```json
{
  "success": true,
  "query": "get.users",
  "timestamp": "2026-05-29T14:30:00Z",
  "summary": "2 records returned",
  "columns": ["id", "name", "email", "age"],
  "count": 2,
  "data": [
    {"id": 1, "name": "John", "email": "john@email.com", "age": 25},
    {"id": 2, "name": "Mary", "email": "mary@email.com", "age": 30}
  ],
  "natural_language": "Found 2 records. Each record has fields: id, name, email, age.",
  "metadata": {
    "format": "ai_friendly",
    "version": "2.0.0"
  }
}
```

---

## Complete Examples

### Example 1: E-commerce Database

```bash
# Start CLI
$ nullname

# Login
nullname> login xibs mypassword
✅ Connected as xibs (admin)

# Create database
nullname> create ecommerce

# Switch to database
nullname> use ecommerce

# Create tables using NullName SQL
nullname> add ecommerce users name John
nullname> add ecommerce users email john@email.com
nullname> add ecommerce users age 25

nullname> add ecommerce users name Mary
nullname> add ecommerce users email mary@email.com
nullname> add ecommerce users age 30

nullname> add ecommerce products name Laptop
nullname> add ecommerce products price 999.99
nullname> add ecommerce products category Electronics

nullname> add ecommerce products name Mouse
nullname> add ecommerce products price 29.99
nullname> add ecommerce products category Electronics

# Query data
nullname> get ecommerce users

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘

# Filtering
nullname> get ecommerce users[age>25]

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘

# Standard SQL
nullname> sql
Choose SQL type: 1 (Standard SQL)

nullname/sql> SELECT * FROM users WHERE age > 25

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘

# Commit changes
nullname/sql> commit "Initial ecommerce setup"
✓ Commit created: a3f2b1c

# Create backup
nullname/sql> backup
✓ Backup created: backup_20260529_143000

# Exit
nullname/sql> q
nullname> exit
```

### Example 2: FileBase Document Management

```bash
# Start CLI
$ nullname

# Login
nullname> login xibs mypassword
✅ Connected as xibs (admin)

# Enter FileBase mode
nullname> filebase

# Upload public files
filebase> upload ./profile.jpg "Profile picture" public
✓ Uploaded: profile.jpg (public)

filebase> upload ./cover.png "Cover image" public
✓ Uploaded: cover.png (public)

# Upload private files
filebase> upload ./contract.pdf "Customer contract" private
✓ Uploaded: contract.pdf (private)

filebase> upload ./report.pdf "Q2 Financial Report" private
✓ Uploaded: report.pdf (private)

# Add whitelist IPs for private files
filebase> whitelist 192.168.1.100
✓ IP added to whitelist

filebase> whitelist 10.0.0.5
✓ IP added to whitelist

# List all files
filebase> list

┌──────────────┬────────────────────────┬─────────────────────┬────────────┐
│ name         │ link                   │ description         │ visibility │
├──────────────┼────────────────────────┼─────────────────────┼────────────┤
│ profile.jpg  │ /files/profile_123.jpg │ Profile picture     │ public     │
│ cover.png    │ /files/cover_456.png   │ Cover image         │ public     │
│ contract.pdf │ /files/contract_789.pdf│ Customer contract   │ private    │
│ report.pdf   │ /files/report_012.pdf  │ Q2 Financial Report │ private    │
└──────────────┴────────────────────────┴─────────────────────┴────────────┘

# Get file info
filebase> info contract.pdf

📄 File: contract.pdf
   Link: /files/contract_789.pdf
   Description: Customer contract
   Visibility: private
   Whitelist IPs: 192.168.1.100, 10.0.0.5
   Uploaded by: xibs
   Size: 1.2 MB
   Uploaded: 2026-05-29 14:30:00

# Exit
filebase> exit
```

### Example 3: Time Travel & Recovery

```bash
# Start CLI
$ nullname

# Login
nullname> login xibs mypassword
✅ Connected as xibs (admin)

# View current data
nullname> get shop users

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
│ 2  │ Mary    │ mary@email.com    │ 30  │
│ 3  │ Tom     │ tom@email.com     │ 22  │
└────┴─────────┴───────────────────┴─────┘

# Travel to yesterday
nullname> travel 1d ago

🕰️ Traveling to 2026-05-28 14:30:00...
📌 Viewing data as it was on that date

nullname/travel> get shop users

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘

# Tom was added today! Let's restore
nullname/travel> restore

⚠ Restore database to 2026-05-28? (y/n): y
✓ Database restored to 2026-05-28

nullname/travel> back
✓ Returned to present

# Verify Tom is gone
nullname> get shop users

┌────┬─────────┬───────────────────┬─────┐
│ id │ name    │ email             │ age │
├────┼─────────┼───────────────────┼─────┤
│ 1  │ John    │ john@email.com    │ 25  │
│ 2  │ Mary    │ mary@email.com    │ 30  │
└────┴─────────┴───────────────────┴─────┘

# Show timeline
nullname> timeline shop

📅 Timeline for database 'shop'
┌─────────────────────────────────────────────────────────────────┐
│ ●─────●─────●─────●─────●─────●─────●                           │
│ │     │     │     │     │     │     │                           │
│ May22 May24 May26 May28 May30 Jun1  Jun3                        │
│                              ▲                                  │
│                        [You restored here]                      │
└─────────────────────────────────────────────────────────────────┘
```

### Example 4: Version Control Workflow

```bash
# Start CLI
$ nullname

# Login
nullname> login xibs mypassword
✅ Connected as xibs (admin)

# Create initial data
nullname> add shop users name John
nullname> add shop users email john@email.com

# Commit
nullname> commit "Added John user"
✓ Commit created: a3f2b1c

# Create branch for feature
nullname> branch feature/email-validation
✓ Branch 'feature/email-validation' created

# Switch to feature branch
nullname> checkout feature/email-validation
✓ Switched to branch 'feature/email-validation'

# Make changes
nullname> add shop users email_verified false

# Commit feature
nullname> commit "Added email_verified field"
✓ Commit created: b4g3c2d

# Switch back to main
nullname> checkout main
✓ Switched to branch 'main'

# Merge feature into main
nullname> merge feature/email-validation main

🔀 Merging feature/email-validation into main...
✓ Merge completed successfully
   Commit: c5h4d3e
   Changes: +1 record

# View history
nullname> commits

┌─────────────────────────────────────────────────────────────────┐
│ Commit: c5h4d3e                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-29 14:35:00                                      │
│ Message: Merge feature/email-validation into main              │
├─────────────────────────────────────────────────────────────────┤
│ Commit: b4g3c2d                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-29 14:33:00                                      │
│ Message: Added email_verified field                            │
├─────────────────────────────────────────────────────────────────┤
│ Commit: a3f2b1c                                                │
│ Author: xibs                                                   │
│ Date: 2026-05-29 14:30:00                                      │
│ Message: Added John user                                       │
└─────────────────────────────────────────────────────────────────┘

# Undo last commit if needed
nullname> undo
✓ Undid commit c5h4d3e
```

### Example 5: API Integration

```bash
# Get session token
SESSION=$(curl -s "https://db.xibs.space:3000/q?q=login.xibs.mypassword" | jq -r '.session')

# Create database
curl "https://db.xibs.space:3000/q?q=create.api_demo&ses=$SESSION"

# Add multiple records
curl "https://db.xibs.space:3000/q?q=add.api_demo.users.name.John&ses=$SESSION"
curl "https://db.xibs.space:3000/q?q=add.api_demo.users.age.25&ses=$SESSION"
curl "https://db.xibs.space:3000/q?q=add.api_demo.users.name.Mary&ses=$SESSION"
curl "https://db.xibs.space:3000/q?q=add.api_demo.users.age.30&ses=$SESSION"

# Query as table
curl "https://db.xibs.space:3000/q?q=get.api_demo.users&ses=$SESSION&format=table"

# Query as JSON
curl "https://db.xibs.space:3000/q?q=get.api_demo.users&ses=$SESSION&format=json"

# SQL query
curl "https://db.xibs.space:3000/q?q=sql SELECT * FROM users WHERE age > 25&ses=$SESSION"

# Filtering
curl "https://db.xibs.space:3000/q?q=get.api_demo.users[age>25]&ses=$SESSION&format=table"

# Get statistics
curl "https://db.xibs.space:3000/q?q=stats&ses=$SESSION"

# Create backup
curl "https://db.xibs.space:3000/q?q=backup&ses=$SESSION"

# Commit changes
curl "https://db.xibs.space:3000/q?q=commit \"API demo complete\"&ses=$SESSION"
```

---

## Error Codes

| Code | Name | Meaning | Solution |
| :--- | :--- | :--- | :--- |
| 200 | OK | Success | - |
| 400 | Bad Request | Invalid query syntax | Check your query format |
| 401 | Unauthorized | Not authenticated | Login or provide valid session |
| 403 | Forbidden | Insufficient permissions | Contact admin to upgrade role |
| 404 | Not Found | Database/table/record doesn't exist | Check name or create first |
| 409 | Conflict | Resource already exists | Use different name |
| 429 | Too Many Requests | Rate limit exceeded | Slow down, wait and retry |
| 500 | Internal Server Error | Server error | Check server logs |
| 503 | Service Unavailable | Server maintenance | Try again later |

### Error Response Examples

```json
{
  "error": "Unauthorized",
  "message": "Authentication required",
  "code": 401
}
```

```json
{
  "error": "Not Found",
  "message": "Database 'shop' not found",
  "code": 404
}
```

```json
{
  "error": "Forbidden",
  "message": "User 'john' does not have write permission",
  "code": 403
}
```

---

## FAQ

### Is it really free?

**Yes.** Completely free. No premium tiers. No payment. Forever. MIT licensed.

### Where is my data stored?

As JSON files in `/opt/nullname/database/` on your VPS. You own the data. You can backup, export, or delete anytime.

### What's the difference between NullName SQL and Standard SQL?

| Feature | NullName SQL | Standard SQL |
| :--- | :--- | :--- |
| Syntax | `add.db.table.col.value` | `INSERT INTO table (col) VALUES (value)` |
| Learning curve | Very low (5 minutes) | Moderate (hours) |
| Power | Basic CRUD + filters | Full SQL (JOINs, subqueries, window functions) |
| Best for | Quick operations, scripts, beginners | Complex queries, analytics |

### Can I use both SQL formats?

**Yes.** You can switch between them anytime using the `sql` command and selecting the mode.

### How do I get a session token?

```bash
curl "https://db.xibs.space:3000/q?q=login.username.password"
```

### How long do sessions last?

Sessions can be created for: 10min, 1h, 1d, 7d, 30d, 1y.

### Can I share my session with others?

Yes, but be careful. You can configure session access as:
- **Public** - Anyone with the session ID can connect
- **Whitelist** - Only specific IPs/domains can connect

### Can I use NullName DB from another server?

**Yes.** Use the API with the session token:

```bash
curl "https://db.xibs.space:3000/q?q=get.users&ses=YOUR_SESSION"
```

### How do I backup my data?

```bash
nullname> backup
# or
curl "https://db.xibs.space:3000/q?q=backup&ses=YOUR_SESSION"
```

### How do I restore from backup?

```bash
nullname> restore backup_20260529_143000
```

### Can I undo mistakes?

**Yes.** Use `undo` command or time travel to any point in history.

### How is this different from other databases?

| Feature | NullName DB | MySQL | PostgreSQL | MongoDB | Firebase |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SQL + NoSQL | ✅ | ❌ | ❌ | ❌ | ❌ |
| Version control | ✅ | ❌ | ❌ | ❌ | ❌ |
| Time travel | ✅ | ❌ | ❌ | ❌ | ❌ |
| FileBase (3 columns) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Built-in CLI | ✅ | ❌ | ❌ | ❌ | ❌ |
| Zero config | ✅ | ❌ | ❌ | ❌ | ❌ |
| Free forever | ✅ | ✅ | ✅ | ❌ | ❌ |

### What's the maximum database size?

No hard limit. JSON files can scale to gigabytes. For larger datasets, consider sharding.

### Can I use NullName DB in production?

**Yes.** It's used by startups, internal tools, and side projects. For mission-critical systems, ensure you have backups and monitoring.

### How do I get support?

- GitHub Issues: https://github.com/nullnamedb/system/issues
- Documentation: https://github.com/nullnamedb/system/docs
- Discord: https://discord.gg/nullname

### How do I contribute?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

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
# Quick start
nullname set hello world
nullname get hello
# Returns: world

# Create database
nullname create shop

# Add data
nullname add shop users name John

# Query
nullname get shop users

# Commit
nullname commit "First commit"

# Backup
nullname backup

# Exit
nullname exit
```

**Start building. Now.**

---

*Made with ❤️ for developers who want simplicity without sacrifice.*


