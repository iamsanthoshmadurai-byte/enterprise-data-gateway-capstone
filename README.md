# Enterprise Data Gateway Capstone

## Project Overview

Enterprise Data Gateway Capstone is a private AI assistant designed to help users generate safe, read-only PostgreSQL SQL queries for the VeloScale database.

## Main Features

- Generate PostgreSQL SELECT queries.
- Follow the approved database schema.
- Enforce a maximum LIMIT of 100 rows.
- Prevent INSERT, UPDATE, DELETE, DROP and other database modifications.
- Protect against SQL injection.
- Never expose database credentials.
- Provide clear explanations of generated SQL queries.

## Database Tables

The project uses three documented tables:

1. `tenants`
2. `orders`
3. `failed_jobs`

## Security Rules

- Read-only queries only.
- No database modifications.
- No invented tables or columns.
- No fabricated query results.
- Use verified MCP tools only.

## Project Status

Private plugin project. Live database execution requires a verified VeloScale MCP connection with read-only permissions.

## Repository Structure

- `README.md`
- `plugin.json`
- `SKILL.md`
- `Database_Schema_Dictionary.md`
- `SQL_Safety_Rules.md`
