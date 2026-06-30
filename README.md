# PostgreSQL for Admin
## Part 1: Installation, Directory Layout, and Service Control

**Objective:** Learn how to install PostgreSQL, locate critical configuration files, and manage the database server life cycle using `pg_ctl`.

1. **Step 1: Install PostgreSQL Server:** Run on OS Terminal.
Update package repositories and install the latest PostgreSQL server along with additional utilities.

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```


2. **Step 2: Check Service Status via Systemd:** Run on OS Terminal.
Verify that the database instance is automatically up and running.

```bash
sudo systemctl status postgresql
# Expected output: "active (running)"

```


3. **Step 3: Locate Crucial Configurations and Paths:** Admin Knowledge.
Familiarize students with the standard layout of a PostgreSQL environment:

```
sudo -u postgres psql -c "SHOW data.directory"
ls -ld /usr/lib/postgresql/18/bin/postgres
sudo -u postgres psql
postgres=# SHOW config_file;
postgres=# SHOW hba_file;
postgres=# SHOW ident_file;
```

* **Data Directory:** `/var/lib/postgresql/18/main/` *(Stores the actual data)*
* **Main Config:** `/etc/postgresql/18/main/postgresql.conf` *(Memory, ports, logging settings)*
* **HBA Config:** `/etc/postgresql/18/main/pg_hba.conf` *(Client authentication & network security)*

4. **Step 4: Change Configuration via SQL Command**
```bash
SHOW log_min_duration_statement;

ALTER SYSTEM SET log_min_duration_statement = 2000;

SELECT pg_relead_conf();

SELECT name,setting,source FROM pg_settings
WHERE name='log_min_duration_statement'; 
```
Check the configuration
```
cat /etc/postgresql/18/main/postgresql.conf

sudo -i -u postgres
cat /var/lib/postgresql/18/main/postgresql.auto.conf
```

5. **Step 5: Control Database Clusters via pg_ctl:** Run on OS Terminal.
Switch to the `postgres` system user and manage the server life cycle directly without relying on OS systemd.

```bash
# Switch to postgres user
sudo -i -u postgres

# Check instance status
pg_ctl status -D /var/lib/postgresql/18/main/

# Stop the server safely but fast
pg_ctl stop -D /var/lib/postgresql/18/main/ -m fast

# Start the server
pg_ctl start -D /var/lib/postgresql/18/main/

# Reload configurations without disconnecting current users
pg_ctl reload -D /var/lib/postgresql/18/main/

```

6. **Step 6:**. `pg_isready` (Connection Health Check)

Checks whether the database instance is accepting requests without logging in. Ideal for automation and orchestration scripts.
```bash
pg_isready -h localhost -p 5432
# Expected Output: localhost:5432 - accepting connections
```

---

## Part 2: Interactive Terminal Mastery (psql Cheat Sheet)

**Objective:** Master the `psql` interactive terminal using meta-commands to inspect database schema metadata efficiently.

1. **Step 1: Connect via psql:** Run on OS Terminal.
```bash
psql -U postgres

```


2. **Step 2: Explore System Meta-commands:** Type inside psql prompt.
Execute these built-in short shortcuts to list and describe database objects:

```sql
\l            -- List all available databases
CREATE DATABASE company_db; -- Create a demo DB
\c company_db -- Connect to the company_db database
\dt           -- List all tables in the current database
\du           -- List all users (Roles) and their attributes

```


3. **Step 3: Exit Terminal:** Type inside psql prompt.
```sql
\q            -- Quit the psql terminal

```


---

## Part 3: User Roles and Privileges Management (Security)

**Objective:** Implement Role-Based Access Control (RBAC) and demonstrate Column-Level Security.

1. **Step 1: Create Confident Data Table:** Run as postgres superuser.
Create a sensitive `salaries` table containing payroll details.

```sql
\c company_db;

CREATE TABLE salaries (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    salary NUMERIC
);

INSERT INTO salaries VALUES (1, 'Alice', 95000), (2, 'Bob', 75000);

```


2. **Step 2: Provision a Restricted User:** Run as postgres superuser.
Create a `junior_admin` account with network access, but no explicit data access yet.

```sql
CREATE USER junior_admin WITH PASSWORD 'SecurePass123';
GRANT CONNECT ON DATABASE company_db TO junior_admin;

```
If you want to create group of user, You must using role instead

```sql
CREATE ROLE app_user WITH NOLOGIN;
GRANT app_user TO junior_admin;

GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT, INSERT ON salaries TO app_user;
```

If you want to assume role
```sql
SET ROLE app_user;
```

Or you want to go back to normal role using
```sql
RESET ROLE;
```

3. **Step 3: Test Access Restriction:** Open a new terminal tab.
Log in as `junior_admin` and try to query all information from the sensitive table.

```bash
psql -U junior_admin -d company_db

```

Execute the query:

```sql
SELECT * FROM salaries;
-- Expected Output: ERROR: permission denied for table salaries

```


4. **Step 4: Grant Column-Level Privileges:** Switch back to postgres terminal.
Grant the user visibility to the employee index and names, while completely hiding the actual salaries.

```sql
GRANT USAGE ON public TO junior_admin;
GRANT SELECT ON salaries TO junior_admin;

GRANT SELECT(emp_id, emp_name) ON salaries TO junior_admin;

```


5. **Step 5: Verify Fine-Grained Security:** Switch back to junior_admin terminal.
Test queries with and without the prohibited column.

```sql
-- This must still fail
SELECT * FROM salaries; 
-- ERROR: permission denied for table salaries

-- This must succeed!
SELECT emp_id, emp_name FROM salaries; 
-- Successfully lists IDs and Names only.

```


---

## Part 4: Performance Diagnostics and Optimization (Indexing)

**Objective:** Use `EXPLAIN ANALYZE` to pinpoint slow sequential scans and observe performance shifts after index creation.

1. **Step 1: Generate Large Dummy Dataset:** Run as postgres superuser.
Populate a sample `app_logs` table with 1,000,000 randomized records.

```sql
CREATE TABLE app_logs (
    log_id SERIAL PRIMARY KEY,
    user_id INT,
    log_level VARCHAR(10),
    created_at TIMESTAMP
);

INSERT INTO app_logs (user_id, log_level, created_at)
SELECT 
    (random() * 10000)::INT,
    (ARRAY['INFO', 'WARNING', 'ERROR'])[floor(random() * 3) + 1],
    NOW() - (random() * interval '30 days')
FROM generate_series(1, 1000000);
```

2. **Step 2: Profile Performance via Sequential Scan:** Run SQL Query.
Trace a query execution before optimizing.

```sql
EXPLAIN ANALYZE 
SELECT * FROM app_logs WHERE user_id = 5555;
```

> 💡 **Instructor Note:** Direct students to spot `Seq Scan` (Table Scan) and note the `Execution time` (typically 40–80ms).


3. **Step 3: Apply Database Optimization:** Run SQL Query.
Create a standard B-Tree index targeted at the filtered column.

```sql
CREATE INDEX idx_logs_user_id ON app_logs(user_id);

```


4. **Step 4: Profile Performance via Index Scan:** Run SQL Query.
Re-run the execution plan analyzer.

```sql
EXPLAIN ANALYZE 
SELECT * FROM app_logs WHERE user_id = 5555;

```

> 💡 **Instructor Note:** Point out that `Seq Scan` converted into an `Index Scan`. The execution time will plummet to $< 1\text{ ms}$, scaling speed by magnitudes.


---

## Part 5: Essential CLI Utilities & Maintenance

**Objective:** Understand external administrative command-line tools for healthy database upkeep (`vacuumdb`, `reindexdb`).

These commands are run directly from your OS terminal to keep database health in peak shape:

* ### **1. `vacuumdb` (Garbage Collection & Statistics Updates)**


Removes dead tuples left behind by deleted/updated rows to free up space.
```bash
vacuumdb -U postgres -z -v company_db
```
| Vavuumdb commands                  | Used for               |
| ----------------------- | ---------------------- |
| `vacuumdb -d dbname`    | Vacuum all tables in db   |
| `vacuumdb -z -d dbname` | Vacuum + Analyze       |
| `vacuumdb -f -d dbname` | Vacuum Full            |
| `vacuumdb -t table`     | Vacuum only one table      |
| `vacuumdb -j 4`         | Use 4 Workers          |
| `vacuumdb -v`           | Vacuum with verbose message |
| `vacuumdb --freeze`     | Freeze Transaction IDs |
| `vacuumdb --all`        | Vacuum every databases |

```sql
SELECT 
    schemaname AS schema,
    relname AS table_name,
    n_live_tup AS live_tuples,
    n_dead_tup AS dead_tuples,
    ROUND((n_dead_tup::numeric / NULLIF(n_dead_tup + n_live_tup, 0)) * 100, 2) AS dead_tuple_ratio
FROM 
    pg_stat_user_tables
ORDER BY 
    n_dead_tup DESC;
```

* ### **2. `reindexdb` (Rebuilding Bloated Indexes)**

Reconstructs corrupted or heavily bloated indexes to optimize processing speeds.
```bash
reindexdb -U postgres -d company_db
```

---

## Part 6: Backup, Disaster Simulation, and Recovery

**Objective:** Perform full logical backups using custom compressed formats and practice database recovery workflows.

1. **Step 1: Export Logical Backup via pg_dump:** Run on OS Terminal.
Back up the entire `company_db` schema and data into a compressed file format.

```bash
pg_dump -U postgres -Fc -v -f "company_db_backup.dump" -d company_db
```

2. **Step 2: Simulate Disaster Recovery Scenario:** Run in psql console.
Accidentally wipe out the complete database.

```sql
\c postgres
DROP DATABASE company_db;

```


3. **Step 3: Recreate Target Blank Database:** Run in psql console.
Before restoring custom directory dumps, create an empty container base.

```sql
CREATE DATABASE company_db;
```


4. **Step 4: Restore Data via pg_restore:** Run on OS Terminal.
Populate the database again using the extracted backup dump.

```bash
pg_restore -U postgres -d company_db -v "company_db_backup.dump"
```

5. **Step 5: Get information from dump file**

```bash
pg_restore -l company_db_backup.dump
```

6. **Step 6: Inspect Restored Integrity:** Run in psql console.
Verify whether the tables and the massive log records were successfully recovered.

```sql
\c company_db
\dt
SELECT COUNT(*) FROM app_logs;
-- Expected Output: 1,000,000 rows restored intact.
```
Here is a comprehensive, step-by-step workshop script for **Point-in-Time Recovery (PITR)**. This lab demonstrates how a PostgreSQL Admin can restore a database to a specific millisecond before a critical human error occurred (e.g., an accidental `DROP TABLE` or `DELETE` without a `WHERE` clause).

---

## Part 7: Advanced Disaster Recovery via Point-in-Time Recovery (PITR)

**Objective:** Learn how to configure Write-Ahead Logging (WAL) archiving, take a base backup, simulate a mid-day data disaster, and perform a successful time-travel recovery to the exact moment before the data was lost.

### Lab Infrastructure Setup

To successfully perform PITR, we need three separate storage directories on our server. Run these commands on your Linux Terminal to set up the lab environment:

```bash
# Create directories for our WAL Archives and Base Backups
sudo mkdir -p /var/lib/postgresql/archives
sudo mkdir -p /var/lib/postgresql/backups

# Grant permissions to the postgres system user
sudo chown -R postgres:postgres /var/lib/postgresql/archives
sudo chown -R postgres:postgres /var/lib/postgresql/backups

```

---

1. **Step 1: Enable Continuous WAL Archiving:** Edit postgresql.conf.
Open your configuration file `/etc/postgresql/18/main/postgresql.conf` and update these parameters to activate log archiving.

```ini
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /var/lib/postgresql/archives/%f && cp %p /var/lib/postgresql/archives/%f'

```

*Note: Restart the PostgreSQL service via `pg_ctl` or systemd to apply these foundational changes.*


2. **Step 2: Take a Baseline Physical Backup:** Run on OS Terminal.
Switch to the `postgres` user and establish a starting state using `pg_basebackup`. This clones the entire running data cluster.

```bash
sudo -i -u postgres
pg_basebackup -D /var/lib/postgresql/backups/base_backup -Fp -P -v

```


3. **Step 3: Perform Normal Business Transactions:** Run in psql console.
Create a production dataset and take careful note of the real system clock time right after valid data entries.

```sql
\c company_db;

CREATE TABLE customer_accounts (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50),
    balance NUMERIC
);

INSERT INTO customer_accounts (name, balance) VALUES ('Alice', 5000.00), ('Bob', 7200.00);

-- IMPORTANT: Check and copy the exact timestamp right now!
SELECT NOW(); 
-- Let's assume the output is: '2026-06-29 14:30:15.123456+00'

```

4. **Step 4: Simulate the Critical Disaster:** Run in psql console.
A negligent administrator accidentally wipes out the database records shortly after the previous step.

```sql
-- The Disaster Statement
DELETE FROM customer_accounts; 

-- Verify the table is completely empty
SELECT COUNT(*) FROM customer_accounts; -- Result: 0

```

5. **Step 5: Shut Down the Damaged Database Instance:** Run on OS Terminal.
Stop the live PostgreSQL server immediately to prevent any further WAL writes or checkpoints from overwriting unallocated disk blocks.

```bash
pg_ctl stop -D /var/lib/postgresql/18/main/ -m fast

```


6. **Step 6: Replace Live Cluster Data with Base Backup:** Run on OS Terminal.
Clear out the corrupted operational data directory and replace it with the clean baseline backup taken in Step 2.

```bash
# Wipe the active corrupted data folder
rm -rf /var/lib/postgresql/18/main/*

# Copy the baseline backup files over
cp -r /var/lib/postgresql/backups/base_backup/* /var/lib/postgresql/18/main/

```

7. **Step 7: Configure Recovery Targets:** Run on OS Terminal.
Instruct PostgreSQL to target a recovery timeline instead of standard cluster initialization.

Create a signal file to trigger recovery mode:

```bash
touch /var/lib/postgresql/18/main/recovery.signal

```

Append these recovery settings to `/var/lib/postgresql/18/main/postgresql.conf` (or inside `restore.conf` depending on your specific engine deployment):

```ini
restore_command = 'cp /var/lib/postgresql/archives/%f %p'
recovery_target_time = '2026-06-29 14:30:15.123456+00' # The timestamp from Step 3!
recovery_target_action = 'promote'

```

8. **Step 8: Start Database and Verify Success:** Run on OS Terminal.
Fire up the engine. PostgreSQL will scan the baseline backup, read the continuous WAL log streams up to the microsecond target time, and halt right before the `DELETE` transaction.

```bash
pg_ctl start -D /var/lib/postgresql/18/main/

```

Connect via `psql` and check the data:

```sql
\c company_db
SELECT * FROM customer_accounts;
-- Expected Outcome: Alice and Bob are fully recovered with balances intact!

```

---

### 🎓 Instructor Insight Note

> When guiding students through this lab, emphasize that PITR behaves similarly to a video playback scrub function. The `base_backup` provides the historical background image, while the files inside `/archives/` replay individual operations sequentially up until the precise frame designated by `recovery_target_time`.

## Part 8: Using Log file to monitor PostgreSQL
1. **Step 1:** Open postgres config file
    ```bash
    sudo -u postgres vim /etc/postgresql/18/main/postgresql.conf
    ```

2. **Step 2:** Enable Log
    ```ini
    log_destination = 'stderr'
    logging_collector = on
    log_directory = 'log'
    log_filename = 'Sql-%Y-%m-%d_%H%M%S.log'
    log_rotation_age = 1d
    log_rotation_size = 10MB
    log_truncation_on_rotation = on
    log_minmessage = warning
    log_min_duration_statement = 500
    ```

3. **Step 3:** Restart PostgreSQL
    ```bash
    sudo systemctl restart postgresql
    ```

4. **Step 4:** Validate Output
    ```bash
    sudo -i -u postgres ls -l /var/lib/postgresql/18/main/log
    tail -f /var/lib/postgresql/18/main/log/Sql-*.log
    psql -u fakeuser -d company_db
    tail -f /var/lib/postgresql/18/main/log/Sql-*.log
    SELECT pg_sleep(1)
    tail -f /var/lib/postgresql/18/main/log/Sql-*.log
    ```

