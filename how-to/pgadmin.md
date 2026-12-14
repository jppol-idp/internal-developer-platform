---
title: pgAdmin Database Management
nav_order: 24
parent: How to...
domain: public
layout: last-reviewed
last_reviewed_on: 2026-12-14
review_in: 6 months
---
# pgAdmin Database Management

## Introduction

pgAdmin is a web-based administration tool for PostgreSQL databases. IDP runs a pgAdmin instance on every cluster so you can inspect and manage the Aurora PostgreSQL databases created with the [idp-postgresql chart](/how-to/postgresql.html) directly from the browser.

## Access

pgAdmin is available at the following URL (replace `<cluster>` with your cluster name):

```
https://pgadmin.<cluster>.idp.jppol.dk
```

Examples:

- `https://pgadmin.idp-test.idp.jppol.dk`
- `https://pgadmin.koa-dev.idp.jppol.dk`

Each cluster has its own Aurora cluster, so use the pgAdmin instance on the same cluster as your database.

## Login

pgAdmin uses JP/Pol Entra (Azure AD) for authentication. Click the **"Login with JPPol"** button and sign in with your JP/Pol account.

Your user is created automatically on first login. Server connections and saved passwords belong to your own pgAdmin user and are not shared with other users.

## Add Database Server

After login, you need to add a server connection to connect to your database.

### 1. Get Credentials

The credentials for each database role are stored in AWS Secrets Manager in your cluster's AWS account as `customer/<namespace>/<database>-<role>`, where `<role>` is `read`, `write` or `admin`. For example, the read role for `my-db` in the `idp-dev` namespace is stored as `customer/idp-dev/my-db-read`.

The secret contains the keys `endpoint`, `port`, `db`, `username` and `password`.

Pick the role with the least privileges you need: `read` for browsing data, `write` for changing data, and `admin` only for schema changes. See [Database roles](/how-to/postgresql.html#database-roles) for what each role can do.

### 2. Create Server in pgAdmin

1. Right-click **Servers** in the left panel
2. Select **Register → Server**
3. Fill in the **General** tab:
   - **Name**: Any name you prefer (e.g., `idp-dev-my-db-read`)
4. Fill in the **Connection** tab:
   - **Host name/address**: `endpoint` from the secret
   - **Port**: `port` from the secret (`5432`)
   - **Maintenance database**: `db` from the secret, which is `<namespace>-<database>` (e.g., `idp-dev-my-db`)
   - **Username**: `username` from the secret
   - **Password**: `password` from the secret
   - **Save password**: Check this to save the password (see below)
5. Click **Save**

### Saving Passwords

If you check **Save password**, pgAdmin will prompt you to create a **Master Password** the first time. This master password encrypts all your saved database passwords.

**First time saving a password:**

1. Check "Save password" when adding a server
2. You'll be prompted to create a master password
3. Enter and confirm your new master password
4. The database password is now saved

**If you have forgotten your master password**, click **Reset Master Password** in the prompt. This clears all your saved database passwords, so you have to enter them again.

## Features

With pgAdmin you can:

- **Browse data**: View and edit table contents
- **Run SQL queries**: Use Query Tool to execute SQL
- **View schema**: Inspect tables, views, functions etc.
- **Export data**: Download query results as CSV

Database roles are managed by IDP through the idp-postgresql chart. Do not create or alter roles from pgAdmin.

## Tips

### Query Tool

Right-click on a database and select **Query Tool** to open a SQL editor.

### Saved Connections

pgAdmin saves your server connections, so you don't need to enter credentials every time.

### Multiple Databases

You can add multiple server connections to different databases in the same pgAdmin session.

### Large Exports

pgAdmin runs in the browser and is not suited for very large result sets or full table extracts. Use the [RDS proxy](/how-to/postgresql.html#connect-via-local-development-environment-or-database-tool) with psql, DBeaver or DataGrip instead.

## Troubleshooting

### Cannot Connect to Database

- Verify that endpoint, username and password match the secret
- Check that you use the pgAdmin instance on the same cluster as your database
- Check that your database exists and is accessible

### Login Fails

- Make sure to use your JP/Pol Entra account
- Contact the IDP team if you experience persistent login issues
