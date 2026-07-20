# SQL Server on Ubuntu EC2 — Migration Guide (Copy-Paste Ready)

Prepared for EmployeeApp training demo | Scope: Install SQL Server on Ubuntu EC2 and migrate `sprint3db` with zero schema changes.

> **Primary path in this version: SQL Server 2025 on Ubuntu 24.04 LTS** (switched from the original SQL Server 2022 / Ubuntu 22.04 plan because the EC2 AMI picker's free-tier Quick Start list no longer surfaces a plain 22.04 image). SQL Server 2025 reached general availability on Ubuntu 24.04 as of CU1, so this is a fully supported, production-grade combination — not a workaround.
>
> If you still have an environment running Ubuntu 22.04 / SQL Server 2022, see **Appendix A** at the bottom for those exact commands instead.

---

## 1. Objective

- **Method**: Full backup and restore (`.bak`) — preserves schema, constraints, indexes, identity settings, and data exactly.
- **Source**: SQL Server (current environment)
- **Target**: SQL Server 2025 on Ubuntu 24.04 EC2
- **App impact**: Only the connection string host changes.

## 2. Prerequisites

- AWS account with permission to launch EC2 and configure Security Groups
- Current SQL Server access with `BACKUP DATABASE` permission
- Ubuntu EC2 with outbound internet access
- A secure SA password ready
- Optional: S3 bucket for backup transfer

| Component | Recommended |
|---|---|
| OS | Ubuntu 24.04 LTS |
| EC2 Size | t3.medium (minimum; t2.micro/t3.micro if staying strictly free-tier for a quick demo) |
| Storage | 40 GB+ |
| SQL Edition | Developer (demo only — not for production licensing) |

## 3. Step A — Launch EC2 & Network Setup

- AMI: **Ubuntu Server 24.04 LTS (HVM), SSD Volume Type** — plain image, no bundled SQL Server (bundled AMIs use paid Standard edition)
- Instance type: t3.medium (or t2.micro/t3.micro for free tier)
- Disk: 40 GB gp3 or more

**Security group inbound rules:**

| Port | Source | Purpose |
|---|---|---|
| 22 | Your current public IP only | SSH admin access |
| 1433 | Elastic Beanstalk security group ID | App-to-DB connectivity |
| 1433 (optional) | Your public IP only | Temporary SSMS demo access |

⚠️ Never open port 1433 to `0.0.0.0/0`.

## 4. Step B — Install SQL Server 2025 on Ubuntu 24.04

**B.1 Connect to EC2**
```bash
ssh -i your-key.pem ubuntu@<ec2-public-ip>
```

**B.2 Update OS**
```bash
sudo apt update
sudo apt upgrade -y
```

**B.3 Add Microsoft GPG key & repo**

⚠️ **Ubuntu 24.04 removed `apt-key` and no longer honors `/etc/apt/trusted.gpg.d/`** the way 22.04 did. The key must be dearmored into a binary keyring and explicitly linked via `signed-by=` in the repo line, or you'll hit `NO_PUBKEY EB3E94ADBE1229CF`.

```bash
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
curl -fsSL https://packages.microsoft.com/config/ubuntu/24.04/mssql-server-2025.list | sudo tee /etc/apt/sources.list.d/mssql-server-2025.list
sudo sed -i 's#\[arch=#[signed-by=/usr/share/keyrings/microsoft-prod.gpg arch=#' /etc/apt/sources.list.d/mssql-server-2025.list
```
The `sed` command rewrites the fetched repo line to explicitly point at the dearmored key (turns `deb [arch=amd64,...]` into `deb [signed-by=/usr/share/keyrings/microsoft-prod.gpg arch=amd64,...]`).

> ⚠️ Make sure this is the **production** `mssql-server-2025.list`, not a leftover `mssql-server-preview.list` from an earlier preview install — mixing the two causes package conflicts. If you'd previously added a preview repo on this box, remove it first: `sudo rm -f /etc/apt/sources.list.d/mssql-server-preview.list`

**B.4 Install SQL Server**
```bash
sudo apt update
sudo apt install -y mssql-server
```

**B.5 Configure SQL Server** (interactive: choose Developer edition, accept license, set SA password)
```bash
sudo /opt/mssql/bin/mssql-conf setup
```

**B.6 Verify service**
```bash
sudo systemctl status mssql-server
sudo ss -tulnp | grep 1433
```

**B.7 Install sqlcmd / bcp tools**

Same `signed-by=` requirement applies here — this repo is unsigned by default too.

```bash
curl -fsSL https://packages.microsoft.com/config/ubuntu/24.04/prod.list | sudo tee /etc/apt/sources.list.d/mssql-release.list
sudo sed -i 's#\[arch=#[signed-by=/usr/share/keyrings/microsoft-prod.gpg arch=#' /etc/apt/sources.list.d/mssql-release.list
sudo apt update
sudo apt install -y mssql-tools18 unixodbc-dev
echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
source ~/.bashrc
```

**B.8 Test local login**
```bash
sqlcmd -S localhost -U sa -P "<YourStrongPassword>" -C
```
At the `1>` prompt:
```sql
SELECT @@VERSION;
GO
```

## 5. Step C — Backup source database

Run on your **existing** SQL Server instance (not on EC2):
```sql
BACKUP DATABASE sprint3db
TO DISK = 'C:\temp\sprint3db_full.bak'
WITH INIT, COPY_ONLY, COMPRESSION, STATS = 10;
```
`COPY_ONLY` avoids disrupting your regular backup chain. Confirm the resulting `.bak` file is non-trivial in size.

## 6. Step D — Transfer backup to EC2

**Option 1 — via S3**

If `aws` isn't installed yet, install it first (pick one):

*Recommended — AWS CLI v2, installed directly from AWS (always current, doesn't depend on Ubuntu's repo):*
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install -y unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

*Alternative — via apt (if Ubuntu's `universe` repo isn't enabled, `awscli` won't resolve until you enable it):*
```bash
sudo apt update
sudo add-apt-repository universe
sudo apt update
sudo apt install -y awscli
```

Then transfer the backup:
```bash
sudo mkdir -p /var/opt/mssql/backup
aws s3 cp s3://<your-bucket>/sprint3db_full.bak /var/opt/mssql/backup/sprint3db_full.bak
```

**Option 2 — via SCP** (run from your local machine)
```bash
scp -i your-key.pem sprint3db_full.bak ubuntu@<ec2-public-ip>:/tmp/
```
Then on EC2:
```bash
sudo mv /tmp/sprint3db_full.bak /var/opt/mssql/backup/
```

**D.1 Fix ownership/permissions**
```bash
sudo chown mssql:mssql /var/opt/mssql/backup/sprint3db_full.bak
sudo chmod 660 /var/opt/mssql/backup/sprint3db_full.bak
```

## 7. Step E — Restore sprint3db on EC2

**E.1 Check logical file names**
```bash
sqlcmd -S localhost -U sa -P "<YourStrongPassword>" -C -Q "RESTORE FILELISTONLY FROM DISK = '/var/opt/mssql/backup/sprint3db_full.bak';"
```

**E.2 Restore using MOVE**

⚠️ Replace `'sprint3db'` and `'sprint3db_log'` below with whatever E.1 actually returned — don't assume these placeholder names match your backup.

```bash
sqlcmd -S localhost -U sa -P "<YourStrongPassword>" -C -Q "RESTORE DATABASE sprint3db FROM DISK = '/var/opt/mssql/backup/sprint3db_full.bak' WITH MOVE 'sprint3db' TO '/var/opt/mssql/data/sprint3db.mdf', MOVE 'sprint3db_log' TO '/var/opt/mssql/data/sprint3db_log.ldf', RECOVERY, REPLACE, STATS = 10;"
```

**E.3 Verify restore**
```bash
sqlcmd -S localhost -U sa -P "<YourStrongPassword>" -C -Q "SELECT name, state_desc FROM sys.databases WHERE name='sprint3db';"
sqlcmd -S localhost -U sa -P "<YourStrongPassword>" -C -Q "DBCC CHECKDB('sprint3db') WITH NO_INFOMSGS;"
```

## 8. Step F — App connectivity from Elastic Beanstalk

Only the connection string host needs updating (`ConnectionStrings:DbCon`).

**Connection string:**
```
Server=<EC2-PRIVATE-IP>,1433;Database=sprint3db;User Id=sa;Password=<StrongPassword>;TrustServerCertificate=True;
```

**EB environment variable** (double underscore for nested .NET config keys):
```
ConnectionStrings__DbCon=Server=<EC2-PRIVATE-IP>,1433;Database=sprint3db;User Id=sa;Password=<StrongPassword>;TrustServerCertificate=True;
```

## 9. Post-Migration Validation Checklist

- [ ] Application starts without DB connection errors
- [ ] Login/auth endpoints work
- [ ] Employee CRUD operations succeed
- [ ] Primary table row counts match source DB
- [ ] Identity inserts continue normally after migration
- [ ] No firewall timeout from EB to EC2:1433

## 10. Common Issues and Fixes

| Issue | Likely Cause | Fix |
|---|---|---|
| Cannot connect from app | Security group for 1433 missing | Allow inbound 1433 from EB security group |
| Login failed for sa | Wrong password or auth disabled | Reset SA password via `mssql-conf` |
| Restore failed: logical file mismatch | Wrong MOVE logical names | Use exact names from `RESTORE FILELISTONLY` |
| Permission denied reading backup | Wrong file owner/permissions | `chown` to mssql and `chmod 660` |
| `NO_PUBKEY EB3E94ADBE1229CF` on `apt update` (Ubuntu 24.04) | `apt-key`/`trusted.gpg.d` removed in 24.04; repo has no `signed-by=` | Dearmor key to `/usr/share/keyrings/microsoft-prod.gpg` and add `signed-by=` via `sed` (see B.3/B.7) |
| Preview/production package conflicts | Leftover `mssql-server-preview.list` from an earlier preview install | Remove the preview `.list` file, keep only the production one |

## 11. CI/CD Readiness Notes (Jenkins / GitHub Actions)

- Do not hardcode connection strings in the repository
- Keep DB target stable (same EC2 SQL host) for training demos
- Pipeline only deploys the app artifact; DB migration is a separate controlled step
- Store secrets in GitHub Secrets / Jenkins Credentials, inject at deploy time

## 12. Recommended Demo Flow for Trainees

1. Show source DB backup creation
2. Show backup transfer to cloud
3. Restore to EC2 SQL Server live
4. Change only the app config endpoint and redeploy
5. Execute API calls proving same data and schema behavior

---

## 13. RabbitMQ — Creating a User for Remote Access

RabbitMQ's default `guest`/`guest` account only works from `localhost` (a built-in security restriction since RabbitMQ 3.3+) — connecting as `guest` from a remote host (e.g. your app talking to RabbitMQ on this EC2 box) fails with `ACCESS_REFUSED: User 'guest' can only connect via localhost`.

**Create a dedicated admin user instead:**
```bash
sudo rabbitmqctl add_user your_admin_user YourStrongPassword
sudo rabbitmqctl set_user_tags your_admin_user administrator
sudo rabbitmqctl set_permissions -p / your_admin_user ".*" ".*" ".*"
```

**Point your app's connection string / MassTransit config at the new user** instead of `guest`.

**Optional — disable `guest` once you're done testing**, rather than leaving it dormant:
```bash
sudo rabbitmqctl clear_permissions -p / guest
```

---

## Appendix A — Original path: SQL Server 2022 on Ubuntu 22.04

Kept for reference if you ever provision an Ubuntu 22.04 box instead (e.g. via "Browse more AMIs" → search `ubuntu-jammy-22.04`, Owner: Canonical).

**A.3 Add Microsoft GPG key & repo**
```bash
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | sudo tee /etc/apt/trusted.gpg.d/microsoft.asc
curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list | sudo tee /etc/apt/sources.list.d/mssql-server-2022.list
```

**A.4 Install SQL Server**
```bash
sudo apt update
sudo apt install -y mssql-server
```

**A.7 Install sqlcmd / bcp tools**
```bash
curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/prod.list | sudo tee /etc/apt/sources.list.d/msprod.list
sudo apt update
sudo apt install -y mssql-tools18 unixodbc-dev
echo 'export PATH="$PATH:/opt/mssql-tools18/bin"' >> ~/.bashrc
source ~/.bashrc
```

All other steps (B.1, B.2, B.5, B.6, B.8, and Steps C through F) are identical regardless of which OS/SQL Server version you use — only the repository URLs differ.

---
*Document version: 2.3 (added RabbitMQ remote-access user setup section) | Original version: 1.0, 2026-07-20*
