>[!question] why dont BOOLEAN work in Azure SQL

In **Azure SQL**, use `BIT` for a Boolean-style column. It stores `1` (true), `0` (false), or `NULL`. Microsoft documents that `'TRUE'` and `'FALSE'` can also be converted, but using `1` and `0` in your `INSERT` is clear and reliable. [Microsoft Learn](https://learn.microsoft.com/en-us/sql/t-sql/data-types/bit-transact-sql?view=sql-server-ver17&utm_source=chatgpt.com)

Change this line:

```sql
is_verified BIT NOT NULL DEFAULT 0
```

Then insert `1` or `0` for that column:

```sql
INSERT INTO zomato_customers_india
    (id, name, email, is_verified)
VALUES
    (1, 'Asha', 'asha@example.com', 1);
```

Here’s your table definition with that change and a couple of useful SQL Server adjustments:

```sql
CREATE TABLE zomato_customers_india (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(30),
    address VARCHAR(MAX),
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(20),
    created_at DATE,
    is_verified BIT NOT NULL DEFAULT 0,
    preferred_payment VARCHAR(50),
    last_login DATETIME,
    total_orders INT,
    total_spent DECIMAL(12, 2),
    favourite_cuisine VARCHAR(50)
);
```

>[!note]  `BIT` is the Azure SQL type used for Boolean values. I also replaced `TEXT` with `VARCHAR(MAX)` for the address, and `FLOAT` with `DECIMAL(12, 2)` for money, which avoids floating-point rounding issues.

![[Pasted image 20260927013240.png|700]]

# HTAP
## **Hybrid Transactional and Analytical Processing**


**HTAP** means **Hybrid Transactional and Analytical Processing**. It describes a system that supports both:

- **Transactional work:** frequent, small operations such as placing an order, updating a customer record, or checking an order’s status.
- **Analytical work:** questions over lots of data, such as “How many orders did each city receive this month?”

For your Zomato customer example, placing an order is transactional. Calculating monthly orders and spending by city is analytical.

The goal of HTAP is to let a business analyze recent operational data without slowing down the app that’s handling live transactions. In Cosmos DB, one approach keeps the operational data in a row-oriented transactional store and syncs it to a separate column-oriented analytical store, which is better for large scans and summaries. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cosmos-db/analytical-store-introduction?utm_source=chatgpt.com)

So, **HTAP describes the combination of workloads, not a particular data format**. The data may be represented differently in the transactional and analytical stores to suit each kind of work.

One Cosmos-specific note: Microsoft’s latest guidance says **Synapse Link isn’t supported for new projects** and points to Cosmos DB Mirroring in Microsoft Fabric for its zero-ETL analytics approach.

## Acess Tier 
|Tier|Use it for|Cost trade-off|
|---|---|---|
|**Hot**|Files accessed often, such as current profile pictures or popular videos|Higher storage cost, lower access cost|
|**Cool**|Files accessed occasionally, such as older reports or backups|Lower storage cost, higher access cost; plan to keep data here for at least 30 days|
|**Cold**|Files accessed rarely but still needed quickly, such as old records you may need to look up|Lower storage cost than Cool, higher access cost; plan to keep data here for at least 90 days|

## Azure Files

provides shared folders that clients access using **SMB** (commonly Windows) or **NFS** (commonly Linux).

| Option                                    | What it means                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Enable Managed Identity for SMB**       | Allows supported Azure VMs or applications to authenticate to an SMB file share using an Azure identity, instead of storing a username and password or using a storage account key. You still need to assign that identity the right permissions. Leave it off if you don’t need that setup. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/files/files-managed-identities?utm_source=chatgpt.com "Use Managed Identities with Azure Files")) |
| **Require Encryption in Transit for SMB** | Requires SMB connections to encrypt data while it travels between the client and the file share. Your screenshot has this enabled. Clients that don’t support encrypted SMB connections may be unable to connect. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/files/files-smb-protocol?utm_source=chatgpt.com "SMB File Shares in Azure Files"))                                                                                           |
| **Require Encryption in Transit for NFS** | Requires TLS encryption for NFS connections. It’s unchecked and unavailable here because the selected account configuration doesn’t support it. NFS encryption also requires a compatible client setup. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/files/encryption-in-transit-for-nfs-shares?utm_source=chatgpt.com "How to Encrypt Data in Transit for NFS shares"))                                                                    |


# Linked Service vs Dataset in Azure Data Factory

> [!summary] Core Idea  
> **Linked Service = HOW / WHERE ADF connects.**  
> **Dataset = WHAT data inside that connected system ADF should use.**

Think of it this way:

```
Linked Service
"How do I connect to Azure SQL?"

        ↓

Dataset
"Which table in that Azure SQL database?"

        ↓

Pipeline Activity
"What should I do with that table?"
```

## 1. Linked Service

A **Linked Service** contains the connection information ADF needs to connect to an external resource.

Suppose we have an Azure SQL Database:

```
Server:
myserver.database.windows.net

Database:
zomato_db

Table:
customers
```

The Linked Service is concerned mainly with:

```
Server
Database
Authentication
Credentials / Identity
Connection configuration
```

Conceptually:

```
ADF
 │
 │ Linked Service
 │
 ↓
Azure SQL Database
```

It answers:

> **"How can ADF reach this system?"**

Another example with ADLS:

```
ADF
 ↓
Linked Service
 ↓
Storage Account
 ↓
ADLS Gen2
```

The Linked Service connects ADF to the **storage service**, not specifically to `customers.csv`.

---

# 2. Dataset

Once ADF can connect to the system, it needs to know **which data you mean**.

That's the Dataset.

Suppose the SQL database contains:

```
zomato_db
│
├── customers
├── restaurants
├── orders
└── payments
```

The Linked Service says:

```
Connect to → zomato_db
```

A Dataset might say:

```
Use → dbo.customers
```

Another Dataset could use the **same Linked Service**:

```
Use → dbo.orders
```

Therefore:

```
            Azure SQL Linked Service
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
     Customers    Orders     Payments
      Dataset     Dataset     Dataset
```

That's an important relationship:

> **One Linked Service can be used by multiple datasets.**

### A Simple Analogy

Imagine going to a library.

```
Linked Service
     =
Library address + how you enter

Dataset
     =
The particular book you want

Pipeline Activity
     =
What you do with the book
```

Or in DE language:

```
Linked Service
"CONNECT"

Dataset
"IDENTIFY DATA"

Activity
"DO SOMETHING"

Pipeline
"ORCHESTRATE THE STEPS"
```

## Interview distinction

|Concept|Main question|
|---|---|
|**Linked Service**|How/where do I connect?|
|**Dataset**|What data do I want to reference?|
|**Activity**|What operation should happen?|
|**Pipeline**|In what workflow/order should activities execute?|

For example:

```
Pipeline: SQL_to_Bronze

        COPY ACTIVITY
          /       \
         /         \
    SOURCE          SINK

SQL Dataset      ADLS Dataset
     ↓                ↓
SQL Linked       ADLS Linked
Service          Service
     ↓                ↓
Azure SQL            ADLS
```

> [!question] **Interview: What is the difference between a Linked Service and Dataset in ADF?**
> 
> **A Linked Service defines the connection information required for Azure Data Factory to connect to an external data store or compute service. A Dataset represents the particular data structure or location that an activity will use, such as a SQL table, CSV file, or folder. Multiple datasets can reference the same Linked Service.**

### One-line memory trick

> **Linked Service = CONNECT to the system.**  
> **Dataset = POINT to the data.**  
> **Activity = PROCESS/COPY the data.**  
> **Pipeline = ORCHESTRATE the workflow.**