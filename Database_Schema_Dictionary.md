
# VeloScale PostgreSQL Schema Dictionary (Read-Only Replica)

## Table: tenants
- tenant_id (UUID, PK)
- company_name (TEXT)
- plan_tier (TEXT: 'starter' | 'growth' | 'enterprise')
- created_at (TIMESTAMPTZ)

## Table: orders
- order_id (UUID, PK)
- tenant_id (UUID, FK -> tenants.tenant_id)
- amount_usd (NUMERIC)
- status (TEXT: 'paid' | 'refunded' | 'pending')
- created_at (TIMESTAMPTZ)

## Table: failed_jobs
- job_id (SERIAL, PK)
- workflow_name (TEXT)
- error_message (TEXT)
- failed_at (TIMESTAMPTZ)
